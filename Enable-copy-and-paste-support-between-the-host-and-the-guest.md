

In macOS 13 and later, the Virtualization framework supports copy-and-paste of text and images between the Mac host and Linux guests through the SPICE agent clipboard-sharing capability.

> To use the copy-and-paste capability in Linux, the user needs to install the spice-vdagent package, which is available through most Linux package managers. Developers need to communicate this requirement to users of their apps.

## Linux guest

See: [Enable copy-and-paste support between the host and the guest](https://developer.apple.com/documentation/virtualization/running_gui_linux_in_a_virtual_machine_on_a_mac?language=objc#:~:text=Enable%20copy%2Dand%2Dpaste%20support%20between%20the%20host%20and%20the%20guest).

### Troubleshooting

1. Check the `/sys/class/virtio-ports` directory. If it works correctly, the following directories are created.

```
$ ls /sys/class/virtio-ports
vport5p0
```

## Mac guest

WIP