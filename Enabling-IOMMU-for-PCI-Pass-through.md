## Edit /etc/default/grub

On the line `GRUB_CMDLINE_LINUX_DEFAULT`, add after the flag `quiet` two more flags:

### For Intel CPU

intel_iommu=on iommu=pt

### For AMD CPU

amd_iommu=on iommu=pt

The second flag allows higher performance when using SR-IOV VFs.

## Update grub

update-grub

## Next, add the vfio modules to /etc/modules

vfio
vfio_iommu_type1
vfio_pci
vfio_virqfd

# IOMMU interrupt remapping

echo "options vfio_iommu_type1 allow_unsafe_interrupts=1" > /etc/modprobe.d/iommu_unsafe_interrupts.conf
echo "options kvm ignore_msrs=1" > /etc/modprobe.d/kvm.conf

# Step 5: Adding GPU to VFIO

Run this command:

lspci -v

Your shell window should output a bunch of stuff. Look for the line(s) that show your video card. It'll look something like this:

01:00.0 VGA compatible controller: NVIDIA Corporation GP104 [GeForce GTX 1070] (rev a1) (prog-if 00 [VGA controller])
01:00.1 Audio device: NVIDIA Corporation GP104 High Definition Audio Controller (rev a1)

Make note of the first set of numbers (e.g. 01:00.0 and 01:00.1). We'll need them for the next step.

Run the command below. Replace `01:00` with whatever number was next to your GPU when you ran the previous command:

lspci -n -s 01:00

Doing this should output your GPU card's Vendor IDs, usually one ID for the GPU and one ID for the Audio bus. It'll look a little something like this:

01:00.0 0000:10de:1b81 (rev a1)
01:00.1 0000:10de:10f0 (rev a1)

What we want to keep are these vendor id codes: `10de:1b81` and `10de:10f0`.

Now we add the GPU's vendor id's to the VFIO (remember to replace the id's with your own!):

echo "options vfio-pci ids=10de:1b81,10de:10f0 disable_vga=1"> /etc/modprobe.d/vfio.conf

Finally, we run this command:

update-initramfs -u

Reboot the PVE host:

reboot
