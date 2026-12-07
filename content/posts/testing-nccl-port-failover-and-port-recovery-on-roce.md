+++
title = "Testing NCCL Port Failover and Port Recovery on RoCE"
date = "2026-12-07"
draft = false
ogImage = "/images/og/testing-nccl-port-failover-and-port-recovery-on-roce.png"
tags = ["rdma", "kubernetes", "nccl", "gpu", "oke"]
description = "NCCL can move traffic off a failed RDMA port and return to it later. I took ports down under a running all_reduce on two A100 nodes. Failover worked. Recovery worked only with the GPUDirect flush off."
+++

NCCL has two opt-in features for a failed RDMA port. Port failover moves the traffic of the failed port to another port. Port recovery returns the traffic to the port when it works again. Failover came in NCCL 2.29.7, and recovery came in 2.30.

I tested both on two A100 nodes with NCCL 2.32.3, on 2026-11-11 and 2026-11-12 UTC. I took a port down under a running `all_reduce` and watched what the job did. This post shows the results.

The short version:

- With both features off, a dead port either stalls the job or kills it. `NCCL_IB_TIMEOUT` and the length of the outage decide which one. I left `NCCL_IB_RETRY_CNT` at its default of 7.
- Failover worked for one failed port in every test at timeout 17. The job continued on the other port of the NIC at half the bandwidth.
- Recovery with only its own variable never gave a good result once it started. The job crashed or hung when the port came back, or it stayed at half the bandwidth.
- Recovery worked for 20 and 60 second outages with the GPUDirect flush off. With the flush off, a 5 minute outage recovered in two runs with more recovery attempts and more `ibv_modify_qp` retries.
- A second outage in the same job broke recovery again.

Open issues in the NCCL repository report related failures. I link them below.

These results are for a single plane network with IPv4 rails, like the one these nodes use. The same logic applies to Oracle Cloud shapes on the multiplanar network, but their configuration is different.

## What the two features do

Both features are in the InfiniBand and RoCE transport of NCCL. The user guide in the NCCL repository does not list their variables. I took the names and the defaults from the [failover source](https://github.com/NVIDIA/nccl/blob/v2.32.3-1/src/transport/net_ib/p2p_resiliency.cc) and the [recovery source](https://github.com/NVIDIA/nccl/blob/v2.32.3-1/src/transport/net_ib/p2p_resiliency_recovery.cc) of 2.32.3.

Failover needs two or more devices in one virtual device. NCCL merges the ports of one NIC into one virtual device by default. When a queue pair (QP) on one port reports an error, NCCL marks that device as failed. It then moves the traffic to the QPs it already has on the other port. It asks the peer which data arrived and sends the rest again. NCCL accepts only two error types here, `IBV_WC_RETRY_EXC_ERR` and `IBV_WC_WR_FLUSH_ERR`. A second failed device in the same virtual device is fatal.

Recovery runs in a background thread. The sender sends small "alive" messages over the failed port, and the receiver answers. When enough of them arrive in order, both sides restore the original QPs. Each failed try counts as an attempt. After the last attempt, NCCL marks the device as permanently failed for that connection.

| Variable | Default | Meaning |
|---|---|---|
| `NCCL_IB_RESILIENCY_PORT_FAILOVER` | 0 | Turns failover on |
| `NCCL_IB_RESILIENCY_PORT_FAILOVER_MAX_ATTEMPTS` | 1 | Failed probes allowed for a send request |
| `NCCL_IB_RESILIENCY_PORT_FAILOVER_PROBE_DELAY` | 10 ms | Wait before a probe |
| `NCCL_IB_RESILIENCY_PORT_RECOVERY` | 0 | Turns recovery on. It needs failover |
| `NCCL_IB_RESILIENCY_PORT_RECOVERY_START_DELAY` | 200 ms | Wait before recovery starts |
| `NCCL_IB_RESILIENCY_PORT_RECOVERY_ALIVE_MSG_BATCH_INTERVAL` | 500 ms | Time between batches of alive messages |
| `NCCL_IB_RESILIENCY_PORT_RECOVERY_ALIVE_MSG_BATCH_SIZE` | 5 | Declared, but 2.32.3 does not read it |
| `NCCL_IB_RESILIENCY_PORT_RECOVERY_ALIVE_MSG_SEQUENCE_SIZE` | 5 | Alive messages in a batch. The receiver needs more than this many in order |
| `NCCL_IB_RESILIENCY_PORT_RECOVERY_ALIVE_MSG_TIMEOUT` | 4000 ms | The receiver ends an attempt after this time with no alive message |
| `NCCL_IB_RESILIENCY_PORT_RECOVERY_ACK_TIMEOUT` | 5000 ms | A side that waits for an ACK ends an attempt after this time |
| `NCCL_IB_RESILIENCY_PORT_RECOVERY_ATTEMPTS_MAX` | 20 | Attempts before the device is permanently failed |

Four older variables matter too:

| Variable | Default | Why it matters |
|---|---|---|
| `NCCL_IB_TIMEOUT` | 20 | Sets how long a QP waits before it reports a dead port |
| `NCCL_IB_RETRY_CNT` | 7 | Retries before the QP reports the error. I did not change it |
| `NCCL_GDR_FLUSH_DISABLE` | 0 | Turns the GPUDirect flush off. Recovery failed in my tests with the flush on |
| `NCCL_IB_MQP_RETRY_CNT` | 34 | Retries of a QP state change. The default was too low for a 5 minute outage |

## The test setup

- 2 x BM.GPU.B4.8 on OKE v1.36.4. Each node has 8 A100 GPUs and 16 RoCE rails at 100 Gb/s.
- The rails are the two ports of 8 ConnectX-5 Ex NICs. NCCL merges each pair into one device of 200 Gb/s.
- The NVIDIA GPU Operator 26.3.3 gives the GPUs to the pods.
- The image is `iad.ocir.io/idxzjcdglx2s/nccl-tests:cuda-13.4.1-ubuntu-24.04-nccl-2.32.3-100526.0`, with NCCL 2.32.3 and nccl-tests 2.21.1.
- The pods use `hostNetwork`, as in [part 1 of my RDMA series](/posts/getting-rdma-into-kubernetes-pods-part-1-hostnetwork/). That post explains the annotation and the RuntimeClass in the job.

The job runs `all_reduce_perf` at 8 GiB on all 16 GPUs in a loop. Each row takes about 5.4 seconds and reports the bus bandwidth and the count of wrong values. With no fault, the job gave 188.69 to 190.91 GB/s over 86 rows.

This is the job for failover plus recovery with `NCCL_IB_TIMEOUT=17`. The other jobs differ in the NCCL variables. The jobs for the 5 minute outages also run for 14 minutes.

{{< code language="yaml" title="nccl-recovery-t17.yaml" open="false" >}}
# NCCL all_reduce at 8 GiB on 2 nodes x 8 GPUs, in a loop until the timeout. Port failover and port recovery are on. NCCL_IB_TIMEOUT is 17.
apiVersion: kubeflow.org/v2beta1
kind: MPIJob
metadata:
  name: nccl-recovery-t17
  namespace: nccl-ports
spec:
  slotsPerWorker: 8
  launcherCreationPolicy: WaitForWorkersReady
  runPolicy:
    cleanPodPolicy: Running
  mpiReplicaSpecs:
    Launcher:
      replicas: 1
      template:
        spec:
          containers:
            - name: launcher
              image: iad.ocir.io/idxzjcdglx2s/nccl-tests:cuda-13.4.1-ubuntu-24.04-nccl-2.32.3-100526.0
              env:
                # Open MPI 5 takes the ssh port of the workers from this variable.
                - { name: PRTE_MCA_plm_ssh_args, value: "-p 2222" }
              command: ["bash", "-c"]
              args:
                - |
                  # Wait until sshd in both workers answers.
                  for host in $(awk '{print $1}' /etc/mpi/hostfile); do
                    until ssh -p 2222 -o ConnectTimeout=5 "$host" true 2>/dev/null; do sleep 2; done
                  done
                  # -N 0 repeats the test until the timeout stops it.
                  timeout --signal=INT --kill-after=30s 8m stdbuf -oL \
                  mpirun --allow-run-as-root --hostfile /etc/mpi/hostfile \
                    -np 16 --map-by ppr:8:node --bind-to none \
                    -x NCCL_DEBUG=INFO -x NCCL_DEBUG_SUBSYS=INIT,ENV,NET \
                    -x NCCL_SOCKET_IFNAME=eth0 \
                    -x NCCL_IB_HCA==mlx5_1,mlx5_2,mlx5_3,mlx5_4,mlx5_5,mlx5_6,mlx5_7,mlx5_8,mlx5_9,mlx5_10,mlx5_11,mlx5_12,mlx5_14,mlx5_15,mlx5_16,mlx5_17 \
                    -x NCCL_IB_GID_INDEX=3 -x NCCL_IB_TC=41 -x NCCL_IB_SL=0 -x NCCL_IB_TIMEOUT=17 \
                    -x NCCL_IB_QPS_PER_CONNECTION=4 -x NCCL_IB_SPLIT_DATA_ON_QPS=0 \
                    -x NCCL_IB_RESILIENCY_PORT_FAILOVER=1 -x NCCL_IB_RESILIENCY_PORT_RECOVERY=1 \
                    /workspace/nccl-tests/build/all_reduce_perf -b 8G -e 8G -f 2 -g 1 -w 5 -n 20 -N 0 -c 1
                  # 124 means the timeout stopped a job that was still running.
                  echo "### mpirun exit status: $?"
                  # Exit 0 always, so a failed run is not started again.
                  exit 0
    Worker:
      replicas: 2
      template:
        metadata:
          annotations:
            # CRI-O adds these devices. The runc-nohostdev handler allows the annotation.
            io.kubernetes.cri-o.Devices: "/dev/infiniband/uverbs0,/dev/infiniband/uverbs1,/dev/infiniband/uverbs2,/dev/infiniband/uverbs3,/dev/infiniband/uverbs4,/dev/infiniband/uverbs5,/dev/infiniband/uverbs6,/dev/infiniband/uverbs7,/dev/infiniband/uverbs8,/dev/infiniband/uverbs9,/dev/infiniband/uverbs10,/dev/infiniband/uverbs11,/dev/infiniband/uverbs12,/dev/infiniband/uverbs13,/dev/infiniband/uverbs14,/dev/infiniband/uverbs15,/dev/infiniband/uverbs16,/dev/infiniband/uverbs17,/dev/infiniband/rdma_cm"
        spec:
          runtimeClassName: runc-nohostdev
          hostNetwork: true
          dnsPolicy: ClusterFirstWithHostNet
          tolerations:
            - { key: nvidia.com/gpu, operator: Exists, effect: NoSchedule }
          containers:
            - name: worker
              image: iad.ocir.io/idxzjcdglx2s/nccl-tests:cuda-13.4.1-ubuntu-24.04-nccl-2.32.3-100526.0
              # The node's own sshd already listens on port 22.
              command: ["bash", "-c", "mkdir -p /run/sshd && exec /usr/sbin/sshd -De -p 2222"]
              ports:
                - { name: ssh, containerPort: 2222 }
              securityContext:
                capabilities:
                  add: ["IPC_LOCK"]
              resources:
                limits:
                  nvidia.com/gpu: 8
              volumeMounts:
                - { name: dshm, mountPath: /dev/shm }
          volumes:
            - { name: dshm, emptyDir: { medium: Memory } }
{{< /code >}}

The fault is on `rdma0` of one node, and one test also takes `rdma1` down. `rdma0` and `rdma1` are the two ports of the NIC at `0000:0c:00`, and their RDMA devices are `mlx5_5` and `mlx5_6`. A sampler on both nodes records the port state and the data counters each second. The counters show which port carries traffic.

{{< code language="bash" title="sample-ports.sh" open="false" >}}
#!/bin/bash
# Print the state, the data counters and GID 3 of RDMA ports once a second.
# Usage: sample-ports.sh <samples> <device>...
set -euo pipefail
samples=$1
shift
echo "time,device,state,phys_state,port_xmit_data,port_rcv_data,gid3"
for ((i = 0; i < samples; i++)); do
  now=$(date -u +%FT%T.%3NZ)
  for dev in "$@"; do
    p=/sys/class/infiniband/$dev/ports/1
    echo "$now,$dev,$(<"$p/state"),$(<"$p/phys_state"),$(<"$p/counters/port_xmit_data"),$(<"$p/counters/port_rcv_data"),$(<"$p/gids/3")"
  done
  sleep 1
done
{{< /code >}}

## Taking a port down

This was harder than I expected, for two reasons.

First, `mlxlink --port_state DN` did nothing. The command printed an error, and the port stayed Active. The NIC firmware has a setting named `KEEP_ETH_LINK_UP_P1`, and it was on. I turned it off for both ports of that one NIC and rebooted the node:

```bash
sudo mlxconfig -d 0000:0c:00.0 -y set KEEP_ETH_LINK_UP_P1=0 KEEP_ETH_LINK_UP_P2=0
```

I set both back to 1 after the tests. That needs another reboot.

Second, the port came back by itself after 11 to 14 seconds. The rails of these nodes use 802.1X. About 7 seconds after the link dropped, a service on the node restarted `wpa_supplicant` for that rail. The restart brought the interface down and up, and that enabled the port again. I did not find which service does it.

So my script holds the port down. It sends the down command again each time the port leaves the Disabled state. A systemd timer brings the port back, even if the script dies.

The hold is not perfect. The script had to send the port down again in 22 of the 23 runs with a hold. In at least 9 runs, the port was Active for about a second in between. I do not know if that changed a result.

Most tests ran with an earlier version of this script. Its hold could end too close to the restore timer, and I fixed that for the last 3 runs.

{{< code language="bash" title="port-down.sh" open="false" >}}
#!/bin/bash
# Take NIC ports down with mlxlink, hold them down, and bring them back after a delay.
# Usage: port-down.sh <name> <down-seconds> <pci-address>...
set -euo pipefail
name=$1
down=$2
shift 2
now() { date -u +%FT%T.%3NZ; }
mlxlink=$(command -v mlxlink)
start=$SECONDS

# Arm the restore timers first, so the ports come back even if this script dies.
for pci in "$@"; do
  unit="$name-up-${pci//[:.]/-}"
  sudo systemd-run --quiet --unit="$unit" --on-active="${down}s" \
    --timer-property=AccuracySec=1s \
    "$mlxlink" -d "$pci" -p 1 --port_state UP
  echo "$(now) restore timer armed for $pci in ${down}s ($unit)"
done

for pci in "$@"; do
  sudo "$mlxlink" -d "$pci" -p 1 --port_state DN | grep -E -A2 'Configuring|rror' || true
  echo "$(now) port down sent to $pci"
done

# A service on the node restarts the interface a few seconds after the link drops, and that
# enables the port again. Send the port down again each time it leaves the Disabled state.
# Stop 6 seconds before the first restore timer, so a late down command cannot undo the restore.
end=$((start + down - 6))
while [ "$SECONDS" -lt "$end" ]; do
  for pci in "$@"; do
    [ "$SECONDS" -lt "$end" ] || break
    dev=$(ls "/sys/bus/pci/devices/$pci/infiniband")
    if [ "$(<"/sys/class/infiniband/$dev/ports/1/phys_state")" != "3: Disabled" ]; then
      sudo "$mlxlink" -d "$pci" -p 1 --port_state DN > /dev/null
      echo "$(now) $dev left the Disabled state, port down sent again"
    fi
  done
  sleep 0.2
done
echo "$(now) hold ended"
{{< /code >}}

I name the outages by the timer. From the first Down to the last Active, a 60 second outage took 63 to 65 seconds.

An administrative port down is not the same as a pulled cable or a failed switch port. I did not test those.

## NCCL_IB_TIMEOUT decides if failover starts

A QP reports a dead port only after its retries run out. `NCCL_IB_TIMEOUT` sets the wait for each retry, and each step up doubles it. I measured the time from port down to the first `IBV_WC_RETRY_EXC_ERR`. The port state is sampled once a second, so these times can be a second off.

| `NCCL_IB_TIMEOUT` | Time until the QP reports the error |
|---|---|
| 17 | 6 to 7 s |
| 20 (NCCL default) | 57 s |
| 22 (my earlier posts) | 226 s |

My earlier posts use 22. With that value, a 60 second outage never reached the failover code. I ran all three modes, and they behaved the same:

| Mode, timeout 22 | Outage | Longest gap between rows | Median busbw after | Wrong values |
|---|---|---|---|---|
| Both features off | 11 s | 21.1 s | 190.22 GB/s | 0 |
| Failover | 14 s | 21.7 s | 190.38 GB/s | 0 |
| Failover and recovery | 12 s | 21.7 s | 190.29 GB/s | 0 |
| Both features off | 60 s | 101.3 s | 190.44 GB/s | 0 |
| Failover | 60 s | 93.3 s | 190.32 GB/s | 0 |
| Failover and recovery | 60 s | 102.0 s | 190.19 GB/s | 0 |

The job stalled, and then it continued on the same port at full speed. NCCL did not mark any device as failed. The QPs kept their retries going until the port answered again. After the 60 second outages, `rdma0` carried traffic again 24 to 33 seconds after it was Active. Three 30 second outages in one job gave three stalls of 64 to 73 seconds. The job was back at full speed after each one.

So a long timeout is its own kind of protection. In these tests, the job sat through outages of up to 64 seconds. But it did no work in that time.

## Failover with a short timeout

With `NCCL_IB_TIMEOUT=17`, the same 60 second outage gave three different results.

| Mode, timeout 17 | Result | busbw after the fault |
|---|---|---|
| Both features off | The job failed 7 s after the port went down | none |
| Failover | The job continued on `rdma1` | 97.67 to 97.83 GB/s |
| Failover and recovery | The job ran on `rdma1` and failed when the port came back | about 97.8 GB/s until the failure |

With both features off, the first QP error ended the job:

```text
NCCL WARN NET/IB: Got completion from peer 10.140.82.106<55855> with status=IBV_WC_RETRY_EXC_ERR(12) opcode=IBV_WC_SEND(0) vendor_err=129 qp_num=3253 ...
```

With failover on, NCCL logged the failed device and went on:

```text
NCCL WARN NET/IB: Device 0 marked as failed. Initiating recovery? No (send comm=0x7e8dc409d000, outstandingRecovery=0)
```

NCCL logs this line for the send side and the receive side of each connection. I call each side an endpoint. The failed port had 8 endpoints in these jobs.

The first row after the fault came 20.3 seconds after the last row before it. From then on, each row gave about 97.8 GB/s, half of the 190 GB/s before. The job finished 6 rows while the port was down. The count of wrong values stayed at 0. The job stayed at half speed after the port was back, because recovery was off.

Failover covers one failed device. I also took `rdma0` and `rdma1` down together, and the job failed 14 seconds later:

```text
NCCL WARN NET/IB: Fatal error. Detected 2 failed devices out of 2 devices on the send communicator (comm=0x7cf73809d000). No support for more than a single failed device.
```

## Recovery with only its own variable

I set `NCCL_IB_RESILIENCY_PORT_RECOVERY=1` and changed nothing else. No run gave a good result.

| Timeout | Outage | Result | Runs |
|---|---|---|---|
| 17 | 60 s | The job failed 6 to 7 s after the port was Active | 3 of 3 |
| 17, with 1 QP per connection | 60 s | The same failure | 1 of 1 |
| 20 | 60 s | The same failure, 56 s after the port was Active | 1 of 1 |
| 17 | 20 s | The job hung when the first 4 endpoints recovered | 1 of 1 |
| 17 | 5 min | The job continued at 97.8 GB/s, and the port was not used again | 1 of 1 |
| 22 | 5 min | The job continued at 97.8 GB/s after a gap of 473 s between rows | 1 of 1 |

At timeout 17, these jobs ran like the failover job while the port was down, at about 97.8 GB/s. In the 60 and 20 second outages, the trouble started when the port came back. At timeout 20 and 22, the jobs stalled through the outage, because the QP error came late.

In the failed runs, a send failed while NCCL was restoring the QPs. NCCL logged the recovery as successful a few milliseconds later, and then the test ended:

```text
NCCL WARN ibv_post_send() failed with error Cannot allocate memory, Bad WR 0x7f4b107e8dd0, First WR 0x7f4b107e8dd0
NCCL INFO transport/net_ib/p2p.cc:602 (ncclIbIflush) -> 2
NCCL INFO NET/IB: ncclIbPortRecoveryQpsRestore: Restored Flush QP on device 0 (comm=0x7f4b08097000)
...
NCCL INFO NET/IB: ncclIbPortRecoveryContextProgress: Port recovery succeeded for devIndex=0 (recv comm=0x7f4b08097000)
```

In one of the three runs, 3 endpoints also gave up 10 seconds into the outage. A QP state change failed there with "Network is unreachable", and NCCL does not retry that error. It may come from the interface restart that I described above.

In the hung run, traffic stopped when the first 4 endpoints logged a successful recovery. The other 4 logged it 4 seconds later. No row finished in the 6 minutes after that, until the timeout stopped the job.

The two 5 minute runs did not crash.

At timeout 17, all 8 endpoints gave up while the port was still down. The 4 on the other node ran out of attempts after 76 to 100 seconds. The 4 on the node with the dead port failed a QP state change. The 5 minute section below shows that error.

At timeout 22, 6 endpoints saw the failure after 226 seconds, within about a second of each other. One receive endpoint on each node saw it about 4 minutes later. Of the 8 endpoints, 6 ran out of attempts, and 5 of those did so after the port was back. The other 2 recovered, and `rdma0` then received about 25 Gb/s. The bus bandwidth stayed at 97.8 GB/s.

That recovery happened with the flush on, and the job did not crash. The job was stalled at that moment, so it finished no row then.

## The GPUDirect flush

The failed call is in `ncclIbIflush`. After a receive, NCCL posts a small RDMA read, which is the GPUDirect flush. The source of 2.32.3 posts that read on every device of the connection:

```c
// We don't know which devIndex the recv was on, so we flush on all devices
```

Recovery also restores the flush QP of the failed device. The log above shows the failed send in the same few milliseconds. So I suspected the flush, and I ran the same tests with `NCCL_GDR_FLUSH_DISABLE=1`.

| Timeout 17, flush off | Recovery | Longest gap between rows | Median busbw after | Wrong values |
|---|---|---|---|---|
| 60 s outage, 2 runs | All 8 endpoints, 6 to 11 s after Active | 20.2 and 24.5 s | 190.43 and 190.26 GB/s | 0 |
| 20 s outage | All 8 endpoints, 6 to 8 s after Active | 20.0 s | 190.42 GB/s | 0 |

This is the result I was looking for. The job failed over, ran at 97.8 GB/s while the port was down, and went back to full speed. The counters showed traffic on `rdma0` again 7 to 9 seconds after the port was Active.

These runs show that the flush is involved. They do not prove the cause. The failover job also had the flush on, and it ran for 7 minutes with a failed device. The 5 minute run at timeout 22 restored a flush QP with the flush on and did not crash. So the timing of the flush seems to matter.

I do not recommend this setting from these tests alone. The flush exists for data correctness, and I do not know when it is safe to turn it off. My runs showed 0 wrong values, but that is one workload on one system. NVIDIA confirmed a flush problem after recovery in [issue 2555](https://github.com/NVIDIA/nccl/issues/2555) and said it is working on a fix.

## A second outage

With the flush off, I took the port down three times for 30 seconds each.

The first outage recovered on all 8 endpoints, and the job went back to full speed. The second outage did not. NCCL could not post a receive request when it started recovery:

```text
NCCL WARN ibv_post_recv() failed with error Cannot allocate memory
```

The 4 receive endpoints failed this way, 7 and 14 seconds after the port went down. NCCL marked the device as permanently failed for them. The 4 send endpoints gave up when their attempts ran out. The job continued at 97.8 GB/s and did not use `rdma0` again. [Issue 2554](https://github.com/NVIDIA/nccl/issues/2554) reports the same error on the second outage, on other hardware.

## A 5 minute outage

I ran the 5 minute outage five times at timeout 17. In all five, the job ran at about 97.8 GB/s while the port was down. The runs differ in what happened when the port came back.

| Settings | Recovery | Median busbw after |
|---|---|---|
| Recovery with its defaults | Gave up on all 8 endpoints | 97.81 GB/s |
| Flush off, `ATTEMPTS_MAX=100` | Gave up on all 8 endpoints | 97.81 GB/s |
| Flush off, `ATTEMPTS_MAX=1000` | Did not recover | 97.81 GB/s |
| Flush off, `ATTEMPTS_MAX=100`, `NCCL_IB_MQP_RETRY_CNT=500` | All 8 endpoints, 13 s after Active | 190.38 GB/s |
| Flush off, `ATTEMPTS_MAX=1000`, `NCCL_IB_MQP_RETRY_CNT=500` | All 8 endpoints, 10 to 12 s after Active | 190.26 GB/s |

In the run with the defaults, the 20 attempts lasted 76 to 100 seconds. So they ran out during the outage. But more attempts alone did not help, with 100 or with 1000. The node with the dead port could not prepare its probing QPs, because the state change timed out:

```text
NCCL INFO Call to ibv_modify_qp failed with 110 Connection timed out, on dev mlx5_5:1, curr state INIT, next state RTR, local GID index 3, local GID ::ffff:10.224.18.106, remote GID ::ffff:10.224.2.66, retrying 34/35 after 3400 msec of sleep
```

The 4 endpoints on that node gave up after 95 to 192 seconds, long before the port was back. The other node kept trying, but it had no partner left.

`NCCL_IB_MQP_RETRY_CNT` sets the number of those retries. With 500 retries, recovery held for the whole outage, with 100 attempts and with 1000. The job went back to full speed after the port returned, with 0 wrong values. So the retries were the limit here, not the attempts. I did not test 500 retries with the default 20 attempts.

## What worked and what did not

- **Check `NCCL_IB_TIMEOUT` first.** With 22, my jobs sat through a 60 second outage with no NCCL feature at all. With 17, the same outage killed the job in 7 seconds.
- **Failover is the part that worked.** A short timeout starts it sooner. It needs two devices in one merged device, like the two ports of a NIC here. It covers one failed device, at half the bandwidth.
- **Recovery is not ready on this setup.** Alone, it crashed or hung when the port came back, or it stayed at half the bandwidth. With the flush off, recovery worked in 6 of 8 first outages and failed on a second one.
- **Recovery did not slow the job during the outage.** At timeout 17, the job ran at half speed with or without it.

The limits of these tests:

- Two nodes, one NIC type, one NCCL version, and one workload.
- Most results are single runs. The crash at timeout 17 ran 3 times, and the 60 second recovery with the flush off ran twice.
- Some failures do not show in every run. [Issue 2567](https://github.com/NVIDIA/nccl/issues/2567) reports a hang in 2 to 7% of runs, so a few good runs prove little. NVIDIA said on 2026-12-04 that a fix is coming.

NCCL 2.32.6 came out two days before these tests, and 2.32.7 came out on 2026-11-24. I did not test them.
