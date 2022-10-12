1. Disable SIP (boot into recovery mode by holding the power button when booting, login your account, open the terminal, type `csrutil disable`, agree) (Note: doing this lowers system security, e.g. you may not be able to use google chrome or electron based apps, such as discord)
2. Restart
3. Open Terminal, type `sudo nvram boot-args="amfi_get_out_of_my_way=0x1 ipc_control_port_options=0"` (Note: this command lowers system security, e.g. you may not be able to use google chrome or electron based apps, such as discord)
4. Restart
5. Add `com.apple.private.virtualization` entitlement and set value as `true`
6. Run `codesign` and `go build` your binary with `-tags private`
7. Enjoy your debugging
8. After debugging, run the following command in terminal to reset your boot-args: `sudo nvram boot-args=""`
9. After debugging, you should enable SIP again: run `csrutil enable` from recovery mode. (Note: some apps, such as Netflix, will stop working after you enable SIP, so you may have to keep SIP disabled to use specific apps, although this is not recommended)

Note: If you have problems with csrutil command (failed). Go to System Preferences, Privacy & Security, disable FileVault, enable it, and choose to allow unlock disk from iCloud option. If you have multiple macOS installations, you should set the startup disk to the macOS install that you're changing SIP for.

(This article is based on https://www.applegamingwiki.com/wiki/PlayCover#Login_Fixes)