# Run Ollama in a Slicer VM with an NVIDIA GPU

We asked `qwen3.5:0.8b` for the capital of France in two Slicer VMs.
Both answered "Paris". Only one had a GPU.

How can you tell which one used it? Run `ollama ps` whilst the model is
still loaded and check the `PROCESSOR` column.

| VM | Processor |
| --- | --- |
| QEMU without a GPU | `100% CPU` |
| QEMU with an NVIDIA RTX PRO 5000 Blackwell | `100% GPU` |

We used Slicer 0.1.251, QEMU, and an Ubuntu 24.04 guest with Linux 6.1.90.
Here's how we gave the second VM exclusive access to the GPU through VFIO.

## Set up your VM configuration

On an **x86_64 Linux host**, install QEMU with KVM support and follow the
[VFIO guide](../reference/vfio.md) to release the GPU
from its current driver. Check that the GPU and its audio function both show
`vfio-pci` in `sudo slicer pci list`.

Generate a configuration with the QEMU kernel and root filesystem. A 40 GB
disk leaves room for the driver and several small models.

```bash
mkdir -p ~/ollama-gpu
cd ~/ollama-gpu
slicer new gpu --qemu --count 0 --gpus 1 --cpu 12 --ram 16 \
  --storage image --storage-size 40G --socket "$PWD/api.sock" > gpu.yaml
```

The GPU on our test machine exposed a 64 GiB PCI memory region (BAR).
Check the size on your host using the PCI address from `slicer pci list`.

```console
$ sudo lspci -vv -s 0b:00.0 | grep 'Region 1'
        Region 1: Memory at 6000000000 (64-bit, prefetchable) [size=64G]
```

We used a 128 GiB window to leave room for the card and the other PCI
devices. For a similar card, add `qemu` under `config` in `gpu.yaml`, at
the same indentation as the existing `hypervisor` field.

```yaml
config:
  hypervisor: qemu
  qemu:
    pci_hole64_size: "128G"
```

This sets the PCI address space. The VM still has 16 GiB of RAM.

```bash
sudo -E slicer up ./gpu.yaml
```

In another terminal on the host, use the same socket to launch a
persistent VM. This keeps the driver and models on disk between runs. Allow some extra time for PCI devices
to initialise on boot.

```bash
export SLICER_URL="$HOME/ollama-gpu/api.sock"
slicer vm launch gpu --name ollama --persistent --gpus 1
slicer vm ready ollama --timeout 2m
slicer vm shell ollama
```

With two GPUs you could allocate one to each of two VMs, or both to one VM.
See [running a task in Slicer](../platform/ephemeral-tasks.md) for short-lived jobs.

## Install the NVIDIA driver

Run the following commands **inside the VM**. The PCI addresses can differ
from the ones on the host. Check the vendor and device IDs.

```console
$ lspci -nn | grep NVIDIA
00:03.0 VGA compatible controller [0300]: NVIDIA Corporation Device [10de:2bb3] (rev a1)
00:04.0 Audio device [0403]: NVIDIA Corporation Device [10de:22e8] (rev a1)
```

[Blackwell requires NVIDIA's open kernel modules](https://developer.nvidia.com/blog/nvidia-transitions-fully-towards-open-source-gpu-kernel-modules/).
The [nvidia-run installer](https://github.com/self-actuated/nvidia-run) uses
them by default. The Slicer QEMU image includes a compiler and the headers
for the running kernel.

```bash
curl -fsSLO https://raw.githubusercontent.com/self-actuated/nvidia-run/master/setup-nvidia-run.sh
sh ./setup-nvidia-run.sh
sudo modprobe nvidia_uvm
nvidia-smi
```

For Maxwell, Pascal, or Volta, replace the installer command with
`NVIDIA_KERNEL_MODULE_TYPE=proprietary sh ./setup-nvidia-run.sh`.
The script calls `sudo` itself.

Check the loaded module and the memory available to the guest.

```console
$ head -1 /proc/driver/nvidia/version
NVRM version: NVIDIA UNIX Open Kernel Module for x86_64  580.76.05 ...
$ nvidia-smi --query-gpu=name,memory.total --format=csv
name, memory.total [MiB]
NVIDIA RTX PRO 5000 Blackwell, 48935 MiB
```

## Run a model

Install [Ollama for Linux](https://docs.ollama.com/linux) in the guest.
We'll start it on demand and keep the API on the guest's loopback address.

```bash
sudo apt-get update -qq
sudo apt-get install -y zstd
curl -fsSL https://ollama.com/download/ollama-linux-amd64.tar.zst -o ollama.tar.zst
sudo tar --zstd -xf ollama.tar.zst -C /usr/local
rm ollama.tar.zst
exit
```

Back on the **host**, start Ollama as a [background process](../tasks/execute-commands.md#long-running-commands-bg-exec).
Use `jq` to save the exec ID so you can inspect the logs and stop the server later.

```bash
EX=$(slicer vm bg exec ollama --json --env OLLAMA_CONTEXT_LENGTH=4096 \
  -- /usr/local/bin/ollama serve | jq -er .exec_id)
slicer vm bg list ollama
```

Once the server is ready, run a small model. Allow time for the initial
download and warm-up. We saw the first generation take over a minute
on Blackwell even with the model already on disk.

```console
$ slicer vm exec ollama --shell="" -- ollama run qwen3.5:0.8b --think=false "What is the capital of France? Reply with the city name only."
Paris
$ slicer vm exec ollama -- ollama ps
NAME            ID              SIZE      PROCESSOR    CONTEXT    RUNNER      UNTIL
qwen3.5:0.8b    de63045f2975    551 MB    100% GPU     4096       llamacpp    4 minutes from now
```

On Blackwell we could also see all 25 layers in the server logs.

```console
$ slicer vm bg logs ollama "$EX" 2>&1 | grep 'offloaded'
load_tensors: offloaded 25/25 layers to GPU
```

If you see `100% CPU`, check the [VFIO troubleshooting guide](../reference/vfio.md#troubleshooting).

## Access the API from the host

In another terminal with the same `SLICER_URL`, forward the API to a local port.

```bash
slicer vm forward ollama -L 127.0.0.1:21134:127.0.0.1:11434
```

Leave the forward running and try a request from the host.

```bash
curl -fsS http://127.0.0.1:21134/api/generate -d '{
  "model": "qwen3.5:0.8b",
  "prompt": "Why is the sky blue?",
  "stream": false
}'
```

[![Ollama generating a story about a microVM's first day at school](../images/ollama.png)](../images/ollama.png)

## Release the GPU

Stop the port forward with Ctrl+C. In the terminal where you set `EX`,
stop Ollama and shut down the VM.

```bash
slicer vm bg kill ollama "$EX" --signal TERM
slicer vm bg wait ollama "$EX"
slicer vm bg remove ollama "$EX"
slicer vm shutdown ollama
```

The GPU stays assigned to QEMU until the VM stops. To use the GPU on the
host again, [rebind it to its original driver](../reference/vfio.md#rebind-a-device-to-its-original-driver).

To use the same VM again, make sure its GPU is bound to VFIO, then run
`slicer vm relaunch ollama` and `slicer vm ready ollama --timeout 2m`.
Start Ollama again with `slicer vm bg exec`.
