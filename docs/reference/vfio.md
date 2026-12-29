# VFIO (Virtual Function I/O) passthrough

VFIO lets a VM take exclusive control of a PCI device, such as a GPU or a
[network adapter](../examples/router-firewall.md). Slicer supports GPU
passthrough on x86_64 Linux with QEMU and Cloud Hypervisor. The
[Ollama example](../examples/gpu-ollama.md) uses QEMU.

Run the commands on this page **on the host**. The NVIDIA driver runs
inside the VM whilst the host uses `vfio-pci` for the same card.

## Enable VFIO on start-up

Enable Intel VT-d or AMD-Vi in the BIOS or UEFI. Check for IOMMU groups
before changing any boot parameters.

```bash
sudo slicer pci list
```

If your devices already have IOMMU groups, skip to
[choosing a device](#view-pci-devices-and-their-iommu-groups).

On a host using GRUB, add the appropriate parameters to the existing
`GRUB_CMDLINE_LINUX_DEFAULT` in `/etc/default/grub`. Keep your other options.

| CPU | Example kernel parameters |
| --- | --- |
| Intel | `intel_iommu=on iommu=pt` |
| AMD | `amd_iommu=on iommu=pt` |

On Ubuntu, run `sudo update-grub`, then reboot the host when convenient.
Check `cat /proc/cmdline` and `sudo dmesg | grep -Ei 'DMAR|IOMMU'` after boot.

### Optional: Bind devices to VFIO on start-up

For a dedicated device, you can add a parameter such as
`vfio-pci.ids=10de:2204,10de:1aef` to the kernel command line and load
`vfio-pci` before the host drivers. These IDs match **every** card with
the same vendor and device IDs. To select one of two identical GPUs,
use `slicer pci bind` with its PCI address instead.

## View PCI devices and their IOMMU groups

```console
$ sudo slicer pci list
ADDRESS      CLASS    VENDOR   DEVICE   DESCRIPTION                              IOMMU GROUP  VFIO GROUP   DRIVER
0000:0b:00.0 0300     10de     2bb3     VGA compatible controller: NVIDIA Cor... 27                        nvidia
0000:0b:00.1 0403     10de     22e8     Audio device: NVIDIA Corporation Devi... 27                        snd_hda_intel
```

Our RTX PRO 5000 Blackwell has two PCI functions in group 27. Check the
**whole group**, even if you only intend to use the GPU for compute.
Substitute your own addresses and group number throughout.

```console
$ ls /sys/kernel/iommu_groups/27/devices/
0000:0b:00.0  0000:0b:00.1
```

The [IOMMU group](https://docs.kernel.org/driver-api/vfio.html) is the unit
of isolation. If the group also contains a storage controller, management
NIC, or another device the host needs, leave it attached and try another
PCI slot. Record the original drivers so you can return the card later.

## Bind a device to VFIO

If the host already uses the GPU, check which processes have it open.
Stop the relevant model server or container first. Our host was running
vLLM. Even after vLLM stopped, `nvidia-persistenced` still held the device.

```bash
nvidia-smi
sudo fuser -v /dev/nvidia*
```

On a **headless, single-GPU host** we used the following commands after
stopping the workload. Skip the persistence steps if it is already off.
Unloading modules affects every NVIDIA GPU on the host. If another card
is in use, leave the modules loaded and bind only the free card by address.

```bash
sudo nvidia-smi -i 0000:0b:00.0 -pm 0
sudo systemctl stop nvidia-persistenced
sudo fuser -v /dev/nvidia*
```

On the single-GPU host, once no processes were using the devices, we unloaded the host modules.

```bash
sudo modprobe -r nvidia_drm nvidia_modeset nvidia_uvm nvidia
```

Bind both functions. `slicer pci bind` releases the previous driver for
each address and defaults to `vfio-pci`.

```bash
sudo modprobe vfio-pci
sudo slicer pci bind 0000:0b:00.0
sudo slicer pci bind 0000:0b:00.1
sudo slicer pci list
```

Check that both rows show `vfio-pci` and the same VFIO group. You can now
[launch a VM with a GPU](../examples/gpu-ollama.md#set-up-your-vm-configuration).
Once the VM is running, verify which process owns the group on the host.

```console
$ sudo fuser -v /dev/vfio/27
                     USER        PID ACCESS COMMAND
/dev/vfio/27:        root       8718 F.... qemu-system-x86
```

## Unbind a device from VFIO

Shut down the VM and wait for `sudo fuser -v /dev/vfio/27` to show no
owners. To leave a device without a driver, run the following for each
function.

```bash
sudo slicer pci unbind 0000:0b:00.0
sudo slicer pci unbind 0000:0b:00.1
```

## Rebind a device to its original driver

Once the VM has released the group, you can switch directly from
`vfio-pci` back to the drivers you recorded earlier. The separate unbind
step is optional.

```bash
sudo modprobe nvidia
sudo modprobe snd_hda_intel
sudo slicer pci bind 0000:0b:00.0 --driver=nvidia
sudo slicer pci bind 0000:0b:00.1 --driver=snd_hda_intel
sudo slicer pci list
nvidia-smi
```

Restore any persistence settings and services you stopped if you want to
resume the original workload.

## Troubleshooting

* **Device busy** — check `sudo fuser -v /dev/nvidia*` before binding and
  `sudo fuser -v /dev/vfio/27` before returning the device to the host.
* **Group unavailable** — compare `sudo slicer pci list` with the full
  group in sysfs. Check the audio function as well as the GPU.
* **Slow boot or PCI allocation errors** — follow the VM's serial log under
  `/var/log/slicer/`. For cards with large PCI memory regions, check the
  [QEMU PCI window](../examples/gpu-ollama.md#set-up-your-vm-configuration).
  If a launch times out, check `slicer vm list` before launching again.
* **The GPU appears in the guest but CUDA is unavailable** — check
  `lspci -nnk`, `nvidia-smi`, and `sudo dmesg | grep -i NVRM` inside the
  guest. Check the [kernel module type](../examples/gpu-ollama.md#install-the-nvidia-driver)
  and make sure `nvidia_uvm` is available.
