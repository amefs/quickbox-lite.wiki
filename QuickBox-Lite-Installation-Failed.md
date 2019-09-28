Even I have finished many tests, I can not promises a successfully deployment of QuickBox Lite in your server. If you have problem with installation, please check following things:

1. The distro version: This script only support Debian 9/10, Ubuntu 16.04/18.04 amd64 version.
2. Software source list: Some system work with a special source list gave by your server provider, not all these sources are update, some links may even fail. So you can try to replace the source list while installing.
3. dpkg lock: Sometimes the dpkg lock will prevent you from installing new software, which can cause installation failed. Please restart your system, it will be resolved in most case.
4. Other fail: When you still failed to install after reinstall the system and checked the method above, please give me the `/root/quickbox.$PID.log` for further analyzation.

