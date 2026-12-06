# Linux Filesystem Guide
A practical guide to Linux directories on Azure VMs, explaining where system files, applications, websites, repositories, and data typically live. Linux directory conventions remain the same on Azure; disk persistence depends on whether the underlying storage is an OS disk, data disk, or temporary disk.

| Folder / location | Purpose and utility | Typical contents or examples |
|---|---|---|
| `/` | **System:** root of the entire filesystem; all other paths start here. | System folders, mounted disks, and network filesystems. |
| `/bin` | **Users/system:** essential executable commands; often links to `/usr/bin`. | `ls`, `cp`, `cat`, `sh`. |
| `/sbin` | **Administration:** system-management commands; often links to `/usr/sbin`. | Disk, filesystem, and networking utilities. |
| `/boot` | **System:** files needed to start Linux. | Kernel, initial RAM filesystem, bootloader configuration. |
| `/dev` | **System/applications:** special files providing access to devices. | `/dev/sda` for a disk, `/dev/null` for discarding output. |
| `/etc` | **System/applications:** system-wide configuration, rather than application code or ordinary data. | User accounts, networking settings, service configuration. |
| ↳ `/etc/ssh` | **Administration:** SSH client and server configuration. | Remote-login settings and server host keys. |
| ↳ `/etc/nginx` | **Web services:** Nginx configuration. | Website routing, document-root paths, proxy and TLS settings. |
| ↳ `/etc/myapp` | **Applications:** example location for a service’s system-wide settings. | Database connection settings and application configuration. |
| `/home` | **Users:** home directories containing personal files and development work. | `/home/alice`, `/home/bob`. |
| ↳ `~/projects/my-app` | **Development:** conventional, user-chosen location for a code repository. | Source code, tests, dependencies, and build output. |
| ↳ `~/projects/my-app/.git` | **Development:** Git’s repository metadata and version history. | Commits, branches, repository configuration. |
| ↳ `~/.config` | **User applications:** conventional location for per-user configuration. | Editor preferences and application settings. |
| ↳ `~/.local/share` | **User applications:** conventional location for persistent per-user data. | Application databases, downloaded resources, user-installed assets. |
| ↳ `~/.local/bin` | **Users:** conventional location for user-installed executables. | Personal scripts and command-line tools; may need adding to `PATH`. |
| ↳ `~/.cache` | **User applications:** cached data that can generally be regenerated. | Thumbnails, downloaded caches, tool caches. |
| `/root` | **Administrator:** root user’s home directory—not the filesystem root `/`. | Administrator settings, scripts, and personal files. |
| `/lib`, `/lib64` | **System/applications:** essential shared libraries; often linked into `/usr`. | Libraries loaded by programs; `lib64` is architecture-dependent. |
| ↳ `/lib/modules` | **System:** kernel modules, conventionally organized by kernel version. | Hardware drivers and filesystem modules. |
| `/media` | **Users:** commonly used for automatically mounted removable storage. | USB drives and external disks, often under `/media/alice/`. |
| `/mnt` | **Users/administration:** conventional location for manual or temporary mounts. | Mounted disks, network shares, maintenance mounts. |
| `/opt` | **Applications:** optional or third-party software, often packaged in its own directory. | `/opt/vendor/product`, self-contained application deployments. |
| `/proc` | **System/diagnostics:** virtual filesystem exposing processes and kernel information. | `/proc/cpuinfo`, `/proc/meminfo`, `/proc/<PID>`; not ordinary disk files. |
| `/sys` | **System/administration:** virtual interfaces for devices, drivers, and kernel features. | Hardware information and some controllable kernel/device settings. |
| `/run` | **Services:** short-lived runtime state, usually recreated at boot. | Sockets, PID files, service coordination data. |
| ↳ `/run/myapp` | **Applications:** example service-specific runtime directory. | Application socket and PID file. |
| ↳ `/run/media` | **Users:** removable-storage mount location used by some distributions. | `/run/media/alice/USB-name`. |
| `/srv` | **Services:** data made available by services hosted on the machine. | Website content, shared files, service datasets. |
| ↳ `/srv/www/example` | **Websites:** possible location for deployed website content. | HTML, CSS, JavaScript, static assets; configured in the web server. |
| `/tmp` | **Users/applications:** temporary working files; cleanup policies vary. | Scratch files and intermediate output—not important permanent data. |
| `/usr` | **System/applications:** most installed software and shared resources; not personal user files. | Executables, libraries, documentation, application assets. |
| ↳ `/usr/bin` | **Users/applications:** most distribution-installed executable commands. | Python, Git, editors, and other installed commands. |
| ↳ `/usr/sbin` | **Administration:** installed system-management executables. | Service daemons and administrative utilities. |
| ↳ `/usr/lib` | **Applications:** libraries and supporting program files. | Shared libraries and application-specific components. |
| ↳ `/usr/share` | **Applications/users:** architecture-independent shared resources. | Icons, translations, documentation, static application assets. |
| ↳ `/usr/local` | **Administration:** locally installed software, separate from distribution-managed files. | Administrator-installed programs and libraries. |
| ↳ `/usr/local/bin` | **Users/administration:** locally installed executable commands. | Custom scripts and manually installed command-line tools. |
| `/var` | **System/applications:** changing operational data, including persistent state. | Logs, databases, caches, queues. |
| ↳ `/var/lib` | **Services/applications:** persistent application-managed state. | Database storage, service metadata, application data. |
| ↳ `/var/lib/myapp` | **Applications:** example location for persistent service data. | Uploads, application state, internal databases. |
| ↳ `/var/lib/postgresql` | **Data systems:** common PostgreSQL storage location; exact layout varies. | Database-managed files; use database tools rather than editing directly. |
| ↳ `/var/lib/mysql` | **Data systems:** common MySQL/MariaDB storage location. | Database-managed tables and supporting files. |
| ↳ `/var/log` | **System/applications:** logs for troubleshooting and auditing. | Service logs and system logs; some logging uses the system journal. |
| ↳ `/var/log/nginx` | **Web services:** common Nginx log location. | Access logs and error logs. |
| ↳ `/var/cache` | **Applications:** cached data intended to be regenerable. | Package downloads and application caches. |
| ↳ `/var/spool` | **Services:** queued work awaiting processing. | Mail queues, print jobs, scheduled work. |
| ↳ `/var/tmp` | **Users/applications:** temporary files intended to survive reboots, but still subject to cleanup. | Longer-lived temporary working data. |
| ↳ `/var/www` | **Websites:** commonly used website deployment location, though not mandatory. | Static websites and deployed web application files. |
| `/lost+found` | **Filesystem recovery:** recovered objects after filesystem repair on some filesystems. | Recovered files or fragments; normally left alone. |
| `/afs` | **Users/organizations:** mount point for the distributed Andrew File System. | Network-hosted files organized into administrative domains called *cells*. |
| ↳ `/afs/example.org` | **Shared storage:** example AFS cell namespace. | Organization-wide shared files and user directories. |
| `/data` *(custom)* | **Users/data systems:** optional, administrator-created location for large or shared data. | Datasets, database storage, analytics output; often a dedicated disk mount. |
| `/app` *(often in containers)* | **Applications:** common but nonstandard location for application code inside a container. | Application executable, source, and dependencies. |
| Container volumes / bind mounts *(configured paths)* | **Applications/data systems:** preserve data outside a container’s replaceable filesystem. | Databases and uploads; container paths may map to different host locations. |

