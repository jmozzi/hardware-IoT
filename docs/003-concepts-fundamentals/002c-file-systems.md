## Common filesystems on embedded devices:

1. **`squashfs`** (Read-Only):
    - Often used to store the **main firmware** of embedded devices.
    - **Key Point**: `squashfs` is read-only, so you cannot modify its contents on the running device.
    - You can extract and analyze the `squashfs` image from the router’s firmware file you downloaded, **locally on your machine**. There's no need to use the UART shell for this.
    - Use tools like `unsquashfs` or mount it locally to inspect its contents, such as the default configuration files or binaries.
        
2. **`ramfs`** (Read/Write):
    - The `ramfs` file system exists entirely in **RAM**. This means that anything stored in `ramfs` is lost when the router is powered off or restarted.
    - It is typically used to store temporary data or configurations that are set up on boot.
    - **Key Point**: All folders and files in `ramfs`, such as `/var`, are initialized at boot time. The initialization process usually reads through various **config files** (typically located in `/etc` or similar) to populate the file system.
    - This means that by analyzing the live `/var` folder while the router is running, you can directly observe how the configuration files are being used to populate the `ramfs`. This eliminates the need to reverse-engineer the firmware from the `squashfs` file system.
    **Example Insight**:
    - You can look at the files in `/var` to gain an understanding of how the router's configuration files are setting up the `ramfs`. This can be especially useful if you're trying to figure out runtime configurations or service setups.
        
1. **`/proc` and `/sys`** (Virtual File Systems):
    - These are **virtual file systems** that exist for system-level information. They represent kernel and process data, and do not contain regular files.
    - **`/proc`**: Contains information about processes and kernel parameters (e.g., `/proc/cpuinfo`, `/proc/meminfo`).
    - **`/sys`**: Exposes information and control settings for the kernel (e.g., hardware configuration, system settings).
    - **Important**: You cannot modify these file systems directly because they are not “real” files but interfaces to system and kernel data.
    - These virtual file systems are essential for interacting with the operating system but are not useful for data storage or configurations in the traditional sense.
### Summary of Key Points:
- **`squashfs`**: Read-only file system in the firmware, best for analysis via downloaded firmware image.
- **`ramfs`**: Read/write, temporary file system stored in RAM that contains data initialized on boot (e.g., `/var` folder). This is useful for analyzing live configurations.
- **`/proc` & `/sys`**: Virtual file systems that represent live system and kernel information but cannot be modified.
