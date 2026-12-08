# Linux Interview Concepts

A practical review of frequently asked Linux concepts for system administration, DevOps, and software engineering interviews. Commands and service managers can vary by distribution; check `man <command>` for local details.

## Linux fundamentals

- **Linux kernel**: The core that manages processes, memory, devices, networking, and system calls. A distribution combines the kernel with user-space tools, libraries, and a package manager.
- **Kernel space vs. user space**: The kernel runs with privileged access; applications run with restricted access and request kernel services through system calls.
- **Shell**: A command interpreter such as Bash or Zsh. A terminal provides the interface to the shell; it is not the shell itself.
- **Distribution examples**: Ubuntu and Debian commonly use `apt`; RHEL and Fedora commonly use `dnf`. Alpine uses `apk`.
- **Boot process**: Firmware (BIOS/UEFI) starts a bootloader such as GRUB, which loads the kernel and usually an initramfs. The kernel starts PID 1, often `systemd`, which starts services and reaches a target.

## Files and directories

Linux presents files and devices under a single directory tree rooted at `/`.

| Path | Typical purpose |
| --- | --- |
| `/etc` | System-wide configuration |
| `/home` | User home directories |
| `/root` | Root user's home directory |
| `/var` | Variable data such as logs and caches |
| `/tmp` | Temporary files; retention depends on system configuration |
| `/dev` | Device files |
| `/proc` | Virtual process and kernel information |
| `/sys` | Virtual kernel and device information |
| `/usr` | Most user-space programs, libraries, and shared data |
| `/boot` | Bootloader and kernel files |

- An **absolute path** starts at `/`; a **relative path** starts from the current directory. `.` means current directory and `..` means parent.
- An **inode** stores file metadata, including ownership, permissions, and pointers to data. Directory entries map names to inode numbers; filenames are not stored in the inode itself.
- A **hard link** is another name for the same inode on the same filesystem. A **symbolic link** stores a path and can cross filesystems or become dangling.
- Deleting a filename removes a directory entry. File data remains accessible while another hard link or an open file descriptor references it.

```bash
pwd                     # Current directory
ls -lah                 # Include hidden files and human-readable sizes
stat file.txt           # Metadata and inode information
find /var/log -type f -name '*.log'  # Find matching files
file file.txt           # Identify file content type
ln file.txt hardlink    # Hard link
ln -s file.txt symlink  # Symbolic link
```

## Permissions and ownership

Every file has an owner, a group, and permissions for owner, group, and others. For files, `r`, `w`, and `x` mean read, write, and execute; for directories they mean list names, modify entries, and traverse respectively. Directory entry changes generally require both write and execute permissions on the directory.

```bash
ls -l file.txt
chmod 640 file.txt          # Owner read/write, group read, others none
chmod u+x script.sh         # Add execute permission for owner
chown alice:developers file.txt
umask                       # Display permission mask for new files
```

- Numeric permissions add `r=4`, `w=2`, and `x=1` for each class. `755` is `rwxr-xr-x`.
- `umask` removes permissions from the creation mode requested by an application; regular files are usually created without execute bits.
- **Setuid** on an executable runs it with the file owner's effective user ID. **Setgid** on an executable uses the file's group; on a directory, new entries normally inherit the directory's group.
- The **sticky bit** on a shared directory such as `/tmp` restricts deletion or renaming of entries to the entry owner, directory owner, or a privileged user.
- **ACLs** provide finer-grained permissions (`getfacl`, `setfacl`). Root privileges and Linux capabilities may bypass normal permission checks.

## Users, groups, and privilege

- Users have a UID and one or more groups identified by GIDs. UID 0 is the superuser.
- `/etc/passwd` contains account information; password hashes and related settings are normally in the restricted `/etc/shadow`. Group information is in `/etc/group`.
- `sudo` runs a command with delegated privileges according to policy; `su` switches user identity. Prefer least privilege and avoid routine root sessions.

```bash
id                      # Current UID and groups
whoami                  # Effective username
getent passwd alice     # Query configured account sources
sudo -l                 # List permitted sudo commands
```

## Processes, jobs, and signals

- A **process** is a running program with its own address space and resources. Threads share a process's address space and resources while having their own execution state.
- `fork()` creates a child process; `exec()` replaces a process's program image. A parent collects a child's exit status using `wait()`.
- A **zombie** has exited but still has an uncollected exit status. An **orphan** outlives its parent and is adopted by an appropriate reaper, often PID 1.
- A **daemon** is a long-running background service. Shell jobs can run in the foreground or background; `&`, `jobs`, `bg`, and `fg` control jobs in the current shell.
- `SIGTERM` requests graceful termination and can be handled; `SIGKILL` cannot be caught or ignored. `SIGHUP` is often used to request configuration reload, depending on the application.
- **Load average** counts runnable and uninterruptible tasks averaged over 1, 5, and 15 minutes; it is not CPU utilization. Interpret it relative to CPU count and workload.

```bash
ps aux                  # Process snapshot
top                     # Live process/resource view
ps -ef --forest         # Process tree
kill -TERM <pid>        # Request graceful shutdown
nice -n 10 command      # Start with lower CPU scheduling priority
```

## Memory and performance

- **Virtual memory** gives processes isolated address spaces mapped to physical memory or other backing storage. **Swap** can hold inactive memory pages on disk; excessive swapping can hurt performance.
- Linux uses available RAM for page cache. Cached memory is generally reclaimable, so low `free` memory alone does not mean a shortage; inspect `available` in `free -h`.
- The **OOM killer** may terminate processes when memory cannot be allocated and reclaim is insufficient.
- Investigate CPU, memory, disk I/O, and network separately; a high load can be caused by blocked I/O as well as CPU contention.

```bash
free -h
vmstat 1                # Memory, runnable tasks, and I/O over time
uptime                  # Uptime and load averages
top
```

## Storage and filesystems

- A **partition** divides a disk; a filesystem such as ext4 or XFS organizes files on a block device. A filesystem is attached to the directory tree at a **mount point**.
- `/etc/fstab` describes filesystems intended for mounting, often by UUID. `mount` shows mounted filesystems; `findmnt` displays their relationships.
- `df` reports filesystem usage; `du` estimates space used by directory entries. They can differ because of deleted-but-open files, filesystem metadata, reserved blocks, or mount boundaries.
- Running out of **inodes** can prevent creating files even when disk space remains (`df -i`).
- **LVM** groups physical volumes into volume groups and allocates logical volumes from them. Resizing a logical volume and resizing its filesystem are separate operations; supported operations depend on the filesystem.
- **RAID** combines disks for performance and/or availability, depending on its level. It is not a substitute for backups.

```bash
lsblk -f                # Block devices and filesystems
findmnt                 # Mounted filesystem tree
df -h                   # Filesystem capacity
df -i                   # Inode usage
du -sh /var/log         # Estimated directory usage
```

## Networking

- An IP address identifies a network interface; a subnet and routing table determine how traffic reaches its destination. A default gateway handles destinations without a more specific route.
- **DNS** translates names to records such as A, AAAA, and CNAME. DNS resolution can also involve local configuration such as `/etc/hosts` and the system resolver.
- **TCP** is connection-oriented and provides ordered, reliable byte delivery. **UDP** is connectionless and does not guarantee delivery or ordering.
- A **port** identifies a service endpoint; a listening socket and a firewall rule are separate concerns. A service bound only to `127.0.0.1` is not directly reachable from other hosts.
- **SSH** provides encrypted remote access; key-based authentication uses a private key kept secret and a public key installed on the server.

```bash
ip addr                 # Addresses and interfaces
ip route                # Routing table
ss -tuln                # Listening TCP/UDP sockets
getent hosts example.com  # Resolve using configured system sources
dig example.com         # Query DNS (if installed)
curl -I https://example.com  # HTTP response headers
```

## Services, logs, and scheduling

On systems using `systemd`, a unit describes a service or other resource. Starting a service affects its current state; enabling it configures it to start automatically when its enablement conditions are met. Some services are activated by sockets, timers, or dependencies rather than enabled directly.

```bash
systemctl status nginx
sudo systemctl start nginx
sudo systemctl enable nginx
journalctl -u nginx --since '1 hour ago'
journalctl -b           # Logs from current boot
```

Logs may also be stored under `/var/log`. Use `tail -f` to follow a log and `journalctl -f` for the journal. **Cron** runs scheduled jobs; a typical crontab entry has minute, hour, day of month, month, day of week, and command fields:

```cron
0 2 * * * /usr/local/bin/backup
```

This runs daily at 02:00 according to the scheduler's configured timezone. Cron jobs often have a limited environment, so use explicit paths. `systemd` timers are an alternative on systems that use it.

## Shell, text processing, and scripting

- Standard input, output, and error use file descriptors `0`, `1`, and `2`. `>` overwrites a file, `>>` appends, `2>` redirects errors, and `|` passes standard output to another command.
- Exit status `0` conventionally means success; nonzero indicates failure. `$?` holds the status of the most recently completed command.
- Quote variables (`"$value"`) to prevent unintended word splitting and glob expansion. Single quotes preserve literal text; double quotes allow variable and command expansion.
- Environment variables are inherited by child processes when exported. A child process cannot directly change its parent's environment.

```bash
grep -i 'error' app.log | sort | uniq -c
awk '{print $1}' access.log
sed 's/old/new/g' file.txt  # Prints transformed text; does not edit the file
command >output.log 2>error.log
```

`grep` filters matching lines, `awk` processes fields, and `sed` transforms text. For scripts, use a suitable shebang such as `#!/usr/bin/env bash`, validate inputs, quote expansions, and check errors. In a pipeline, Bash normally reports the last command's status; `set -o pipefail` makes failures in earlier commands visible.

## Package management and security

- Package managers install software and resolve dependencies from configured repositories. Examples: `apt install <package>` on Debian-based systems and `dnf install <package>` on RHEL-based systems, typically with administrative privileges.
- **SELinux** and **AppArmor** provide mandatory access controls in addition to ordinary file permissions. An access denial can occur even when Unix permissions appear correct; inspect their status and audit logs before changing policy.
- Firewalls filter traffic using configured rules; common frontends include `firewalld` and `ufw`. Check the active firewall and the service's listening address when diagnosing connectivity.
- Apply updates, restrict privileges, protect secrets and SSH keys, and verify backups and recovery. Avoid disabling security controls as a first troubleshooting step.

## Common interview questions

1. **What is the difference between Linux and a distribution?** Linux is the kernel; a distribution packages it with user-space software and management tools.
2. **How do hard and symbolic links differ?** Hard links name the same inode on one filesystem; symbolic links contain a path and can cross filesystems or point to a missing target.
3. **Why can `df` show a full disk after a large file is deleted?** A process may still hold the deleted file open. Check `sudo lsof +L1`, then safely restart or otherwise release the responsible process's file descriptor.
4. **How do you diagnose a service that is down?** Check `systemctl status`, service logs, configuration, dependencies, resource availability, and listening sockets; test the endpoint after correcting the cause.
5. **How do you investigate high CPU or load?** Use `top`, `ps`, and `uptime` to identify busy processes and compare load with CPU count; use `vmstat` and storage diagnostics to check whether tasks are blocked on I/O.
6. **What is the difference between `SIGTERM` and `SIGKILL`?** `SIGTERM` allows a process to handle termination; `SIGKILL` terminates it without allowing cleanup.
7. **What happens when a command is run?** The shell parses input, performs expansions and redirections, locates the command using built-ins or `PATH`, and executes it. External programs typically run in a child process.
8. **How would you troubleshoot an unreachable web service?** Check DNS, routing, the server's service status and listening address, local connectivity, and firewall rules, then inspect application and system logs.
9. **What does `chmod 755` mean?** The owner has read, write, and execute; group and others have read and execute.
10. **What is the difference between `cron` and a `systemd` timer?** Both schedule work; cron uses crontab schedules, while systemd timers activate units and integrate with systemd's service management and logging.

## Worked Linux examples

The outputs below are illustrative: usernames, IDs, sizes, timestamps, addresses, and service names will differ on your system. Commands that inspect a file assume it exists; create practice files in a disposable directory.

### Paths, files, and links

```bash
mkdir -p ~/linux-practice
cd ~/linux-practice
printf 'hello Linux\n' > notes.txt
ln notes.txt hard-notes.txt
ln -s notes.txt soft-notes.txt
ls -li notes.txt hard-notes.txt soft-notes.txt
```

Example output (some columns omitted):

```text
12345 -rw-r--r-- 2 alice alice 12 ... hard-notes.txt
12345 -rw-r--r-- 2 alice alice 12 ... notes.txt
12346 lrwxrwxrwx 1 alice alice  9 ... soft-notes.txt -> notes.txt
```

The first number is the inode. The hard link and original share inode `12345` and have a link count of `2`; the symbolic link has its own inode and stores a path. If `notes.txt` is removed, `hard-notes.txt` still works, but `soft-notes.txt` becomes dangling because its target path no longer exists.

### Reading permissions

```bash
chmod 640 notes.txt
ls -l notes.txt
```

Example output:

```text
-rw-r----- 2 alice alice 12 ... notes.txt
```

The first `-` means a regular file. The next three characters are owner permissions (`rw-`), followed by group (`r--`) and others (`---`). Thus Alice can read and write, group members can read, and others have no access under the ordinary permission bits. For a directory, execute means permission to traverse it; write plus execute generally permits changing its entries.

**Interview question:** Why can a user read a file but not access it? The user also needs execute permission on every directory in the path. ACLs, mount options, or mandatory access controls can impose additional restrictions.

### Finding and filtering text

```bash
printf 'INFO started\nERROR disk full\nERROR timeout\n' > app.log
grep 'ERROR' app.log | sort | uniq -c
```

Example output:

```text
      1 ERROR disk full
      1 ERROR timeout
```

`grep` selects matching lines, `sort` groups identical lines together, and `uniq -c` counts adjacent identical lines. To find files by name rather than content, use `find . -type f -name '*.log'`.

### Processes and exit status

```bash
sleep 60 &
jobs -l
kill -TERM %1
wait %1
printf 'exit status: %s\n' "$?"
```

Example output from an interactive Bash session (job number and PID vary):

```text
[1] 2450
[1]+ 2450 Running                 sleep 60 &
exit status: 143
```

The shell starts `sleep` in the background. `SIGTERM` requests termination; in Bash, a process terminated by signal 15 commonly produces status `128 + 15 = 143`. Job control and notification messages depend on the shell and whether it is interactive. Prefer `SIGTERM` before `SIGKILL`, so an application has a chance to clean up.

### Disk and memory investigation

```bash
df -h /
du -sh /var/log
free -h
```

Example output (one result per command, abbreviated):

```text
Filesystem      Size  Used Avail Use% Mounted on
/dev/sda1        40G   25G   13G  66% /
800M    /var/log
              total        used        free      shared  buff/cache   available
Mem:           7.7Gi       2.0Gi       1.0Gi       100Mi       4.7Gi       5.2Gi
```

`df` reports usage of the entire mounted filesystem; `du` estimates usage beneath a particular path. `available` estimates memory available for new applications without swapping; cache makes low `free` memory alone normal. If `df` is full but `du` cannot account for the space, inspect deleted-but-open files with `sudo lsof +L1`. Check `df -i` for inode exhaustion too.

### Services and logs

On a system using systemd, replace `nginx` with the actual service name:

```bash
systemctl is-active nginx
journalctl -u nginx -n 3 --no-pager
```

Example output:

```text
active
Dec 08 10:00:00 host systemd[1]: Starting A high performance web server...
Dec 08 10:00:01 host systemd[1]: Started A high performance web server.
```

`active` indicates the unit is running according to systemd; it does not prove that the application responds correctly. Check the logs and test the actual endpoint. Reading some logs may require privileges.

## Networking: concepts and interview examples

### Layers and encapsulation

The OSI model has seven layers: physical, data link, network, transport, session, presentation, and application. The TCP/IP model groups these more loosely into link, internet, transport, and application layers. For example, HTTP data is carried in TCP segments, inside IP packets, inside link-layer frames. Each layer adds information needed by its counterpart; the receiving host removes it in reverse order.

| Layer | Examples | Main question |
| --- | --- | --- |
| Link | Ethernet, MAC, ARP | How do I reach the next device on this local link? |
| Internet/network | IPv4, IPv6, ICMP | How do packets reach another network? |
| Transport | TCP, UDP, ports | Which application endpoint receives the data? |
| Application | HTTP, DNS, SSH | What protocol do applications speak? |

**Interview question:** What is the difference between a switch and a router? A switch typically forwards Ethernet frames within a LAN using MAC addresses; a router forwards IP packets between networks using routes. Layer-3 switches can also route.

### IP addresses, subnets, and routing

An IPv4 address has 32 bits. In `192.168.10.25/24`, the prefix length `/24` identifies the first 24 bits as the network portion: network `192.168.10.0`, broadcast `192.168.10.255`, and ordinary host addresses `192.168.10.1`–`192.168.10.254`. A `/24` therefore has 256 total addresses and normally 254 usable host addresses. Special prefixes such as `/31` have different rules. IPv6 uses 128-bit addresses; `::1` is IPv6 loopback.

Private IPv4 ranges include `10.0.0.0/8`, `172.16.0.0/12`, and `192.168.0.0/16`. They are not globally routed on the public Internet. `127.0.0.1` is IPv4 loopback; `0.0.0.0` as a bind address means all local IPv4 interfaces, not an address to connect to remotely.

```bash
ip -br addr
ip route
ip route get 203.0.113.10
```

Example output:

```text
lo               UNKNOWN        127.0.0.1/8 ::1/128
eth0             UP             192.168.10.25/24
default via 192.168.10.1 dev eth0
192.168.10.0/24 dev eth0 proto kernel scope link src 192.168.10.25
203.0.113.10 via 192.168.10.1 dev eth0 src 192.168.10.25
```

The route lookup shows the chosen interface, source address, and next hop. The most specific matching route wins; the default route is used when no more specific route matches. `203.0.113.10` is a documentation address, not a real test destination.

### MAC addresses, ARP, and DHCP

A MAC address identifies a link-layer interface. IPv4 uses ARP to discover the MAC address of a local next hop; IPv6 uses Neighbor Discovery instead. When a destination is outside the subnet, the host normally resolves the gateway's MAC, not the remote server's MAC. `ip neigh` displays the neighbor cache.

DHCP commonly supplies an address, subnet prefix, default gateway, and DNS servers. The familiar IPv4 DHCP sequence is **Discover → Offer → Request → Acknowledge** (DORA). A lease can expire or be renewed; static addressing is configured separately.

### TCP, UDP, and ports

TCP establishes a connection with **SYN → SYN-ACK → ACK**, then provides an ordered byte stream with retransmission and flow/congestion control. A TCP connection is identified by its source and destination IP addresses and ports. UDP sends independent datagrams without a connection handshake or built-in delivery guarantees; applications can implement reliability themselves.

| Protocol | Common port | Purpose |
| --- | --- | --- |
| SSH | TCP 22 | Encrypted remote login |
| DNS | UDP and TCP 53 | Name resolution; TCP is also used for some large responses and zone transfers |
| HTTP / HTTPS | TCP 80 / 443 | Web traffic; HTTP/3 uses QUIC over UDP, commonly port 443 |
| DHCP | UDP 67 / 68 | IPv4 server / client |

```bash
ss -tuln
```

Example output:

```text
Netid State  Recv-Q Send-Q Local Address:Port Peer Address:Port
tcp   LISTEN 0      128    127.0.0.1:8080    0.0.0.0:*
tcp   LISTEN 0      128    0.0.0.0:22        0.0.0.0:*
```

The first service listens only on IPv4 loopback; remote hosts cannot directly reach it. The second listens on all local IPv4 interfaces, but a firewall, cloud security group, or routing problem can still block access. Use `sudo ss -tulpn` to identify owning processes when permitted.

**Interview question:** What is the difference between a timeout and connection refused? A refusal usually means the destination or an intermediary actively rejected the connection; a timeout means no timely response arrived, possibly due to filtering, routing, or an unresponsive host. Neither alone proves the exact cause.

### DNS resolution

A DNS resolver finds records by querying DNS infrastructure, potentially using cached results. Common records include `A` (IPv4), `AAAA` (IPv6), `CNAME` (alias), `MX` (mail exchanger), `NS` (authoritative nameserver), and `TXT` (text such as domain verification). TTL controls how long a record may be cached; changes need not appear everywhere immediately.

```bash
getent hosts example.com
dig example.com A +short
```

Illustrative output for the second command:

```text
192.0.2.10
```

The address shown is a documentation example; actual answers vary. `getent` follows the system's configured name-service sources, potentially including `/etc/hosts`; `dig` queries DNS and may not reproduce the application's full lookup path. `NXDOMAIN` means the queried domain name does not exist; a successful response with no requested record is different. `dig` may need to be installed.

### HTTP, HTTPS, and TLS

HTTP is an application protocol using requests and responses. Common status codes include `200` (success), `301`/`302` (redirect), `404` (resource not found), `500` (server error), and `502` (a gateway received an invalid upstream response). HTTPS uses TLS to encrypt traffic and authenticate the server through a certificate chain; encryption alone does not establish that an unverified server is trustworthy.

```bash
curl -I https://example.com
```

Example output:

```text
HTTP/2 200
content-type: text/html
```

`-I` requests headers using HTTP HEAD; some servers handle HEAD differently from GET. For redirects, use `curl -IL https://example.com`. Avoid bypassing certificate verification as a permanent fix; check the hostname, certificate chain, expiry, and system clock instead.

### NAT and firewalls

Network address translation (NAT) rewrites addresses and sometimes ports. A common outbound configuration lets multiple private hosts share a public address using different source ports. Port forwarding maps incoming traffic to an internal endpoint; it still requires a listening service and appropriate firewall rules. A stateful firewall tracks connection state, while rules may apply at the host, router, or cloud network layer.

### Troubleshooting an unreachable website

Work from the client toward the service, recording the first failing step:

1. **Resolve the name:** `getent hosts example.com` and `dig example.com`. Compare system resolution with DNS; inspect `/etc/hosts` and resolver configuration if they differ.
2. **Check the path:** `ip route get <server-ip>` shows the route. `ping <server-ip>` tests ICMP reachability, but blocked ICMP does not prove TCP is blocked. `traceroute <server-ip>` or `tracepath <server-ip>` can help locate a path issue; missing hop replies are not necessarily failures.
3. **Test the application:** `curl -v --connect-timeout 5 https://example.com` shows connection, TLS, and HTTP details. A DNS failure, TCP timeout, TLS error, and HTTP error point to different layers.
4. **Inspect the server:** `systemctl status <service>` and `sudo ss -tulpn` check service state, port, and bind address. Test locally, then from another host.
5. **Check policy and logs:** Review host firewall and cloud rules, reverse proxy and application logs, and upstream health. Change only the specific cause and retest end to end.

**Interview question:** What happens when you enter a URL in a browser? The browser resolves the name (possibly from cache), selects a route, establishes a transport connection, negotiates TLS for HTTPS, sends an HTTP request, receives a response, and renders the content. Additional resources may cause further requests; caches and protocol versions change the details.

**Interview question:** Why does `ping` work but HTTPS fail? ICMP and HTTPS use different protocols and filtering rules. The HTTPS service could be down, bound to loopback, blocked on TCP port 443, or failing TLS.

**Interview question:** What is the difference between a forward proxy and a reverse proxy? A forward proxy acts on behalf of clients accessing destinations; a reverse proxy accepts requests in front of servers and forwards them to backends, often providing TLS termination or load balancing.

## Further practice

Use a disposable Linux VM or container to practice inspecting processes, permissions, logs, and networking. Be careful with commands that change permissions, terminate processes, install packages, or modify services: they can affect the system and may require privileges.