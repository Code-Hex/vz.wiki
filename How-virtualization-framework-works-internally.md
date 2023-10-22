There are multiple frameworks at different levels of abstractions in macOS:

- Hypervisor framework is a low level framework to provide abstractions for CPU (vCPU) and memory (intermediate physical address).
- IOUSBHost framework is a low level framework to capture USB devices.
- vmnet framework is a low level framework that abstract networking operations for virtual machines.
- Virtualization framework is a high level framework that provides abstraction for complete virtual machine, with all the hardware emulation, CPU emulation, etc

Developers are building apps on top of Hypervisor, Virtualization or both, to provide various level of integration, features, and performance.

> Is there a way to simulate key sending with Virtualization framework?

Injecting events in the VZVirtualMachineView should work like any other view.

> I have create a 64Gb disk (VZDiskImageStorageDeviceAttachment). I have a 64Gb file on my host mac, but i am using only 10Gb on the virtual machine at this moment. Is there a way to optimize the disk image file size ?

APFS files are sparse so you have to look at the actual disk usage for that file. If you open the file information for a file, it will indicate the logical size, and the size on disk. If there are only 10Gb of space actually used, the file would use 10Gb on disk despite having a logical size of 64Gb.

Virtualization framework always uses sparse APFS files if the guest OS issues the trim/unmap commands. There is no configuration needed.

> VZVirtualMachine provides a "pause" method. I don't understand where the virtual machine state (RAM memory, ...) is saved on the host.

The "pause" method suspends the execution of the virtual machine. It does not save it on disk. When paused, the virtual machine doesn't use the CPU to execute the guest, and it can be resumed as needed.

To save the state of a paused virtual machine to disk, you can use saveMachineStateTo: https://developer.apple.com/documentation/virtualization/vzvirtualmachine/4168516-savemachinestateto. As of macOS Sonomac 14.0, that API doesn't support the Virtio GPU used by GUI Linux.

Saving and restoring a live virtual machine is covered in ["Create seamless experiences with Virtualization".](https://developer.apple.com/videos/play/wwdc2023/10007/).

I hope this helps!


ref: https://developer.apple.com/forums/thread/739477