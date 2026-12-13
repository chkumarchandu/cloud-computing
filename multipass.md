# Transferring Files Between VMs Using Multipass

Create two Ubuntu VMs with Multipass and transfer files between them.

**Requirements:** Multipass installed on the host machine, internet access to download the Ubuntu image.

## Key Idea

`multipass transfer` does **not** copy VM to VM directly. It copies between the **host machine and a VM**. To move a file from VM1 to VM2 this way, it goes through the host:

```
VM1  --transfer-->  Host  --transfer-->  VM2
```

For a direct VM-to-VM copy, use **SCP** over the Multipass private network (Method B).

## Procedure

### Step 1: Install Multipass

- Ubuntu/Linux: `sudo snap install multipass`
- Windows/macOS: download the installer from [multipass.run](https://multipass.run)

Verify:

```bash
multipass version
```

### Step 2: Launch two VMs

```bash
multipass launch --name vm1
multipass launch --name vm2
multipass list
```

`multipass list` shows the name, state, and IP address of each VM. Note the IPs.

### Step 3: Create a file inside vm1

```bash
multipass shell vm1
echo "Hello from VM1" > test.txt
exit
```

Non-interactive alternative:

```bash
multipass exec vm1 -- bash -c 'echo "Hello from VM1" > test.txt'
```

## Method A: `multipass transfer` via the host

```bash
# 1. VM1 -> host
multipass transfer vm1:/home/ubuntu/test.txt .

# 2. host -> VM2
multipass transfer test.txt vm2:/home/ubuntu/
```

Format: `multipass transfer <source> <destination>`. A VM path is written as `vmname:/path`. Use `-r` to copy folders on recent Multipass versions.

## Method B: Direct VM-to-VM using SCP

**1. Generate a key on vm1 and add its public key to vm2**

```bash
multipass shell vm1
ssh-keygen -t rsa             # press Enter for defaults
cat ~/.ssh/id_rsa.pub         # copy this output
exit

multipass shell vm2
echo "<paste public key here>" >> ~/.ssh/authorized_keys
exit
```

**2. Copy straight from vm1 to vm2** using vm2's IP from `multipass list`

```bash
multipass shell vm1
scp test.txt ubuntu@<VM2_IP>:/home/ubuntu/
```

Multipass VMs use key-based login by default (passwords are not enabled), so the key setup above is needed.

## Method C: Shared folder using `mount`

```bash
mkdir ~/shared
multipass mount ~/shared vm1:/home/ubuntu/shared
multipass mount ~/shared vm2:/home/ubuntu/shared
```

Anything placed in the folder on one VM appears on the other. Remove a mount with:

```bash
multipass umount vm1
```

## Verify on vm2

```bash
multipass exec vm2 -- cat /home/ubuntu/test.txt
```

Expected output:

```
Hello from VM1
```

You can also compare checksums on both VMs:

```bash
md5sum test.txt
```

## Cleanup

```bash
multipass stop vm1 vm2
multipass delete vm1 vm2
multipass purge
```

## Useful Commands

| Command | Purpose |
|---|---|
| `multipass launch --name x` | Create and start a VM |
| `multipass list` | Show VMs and IPs |
| `multipass shell x` | Open a terminal inside the VM |
| `multipass exec x -- cmd` | Run one command in the VM |
| `multipass transfer` | Copy files between host and VM |
| `multipass mount` | Share a host folder with a VM |
| `multipass info x` | Show details of a VM |
| `multipass stop / start / delete / purge` | Lifecycle management |

## Common Errors

| Error | Fix |
|---|---|
| `launch failed` or timeout | Hypervisor not enabled (Hyper-V, or virtualization off in BIOS), or slow network while downloading the image |
| `scp: Permission denied (publickey)` | The public key of vm1 was not added to `authorized_keys` of vm2 |
| `transfer` says the file doesn't exist | Wrong path. The home directory is `/home/ubuntu` |
| `mount` fails | On Windows, mounting depends on the driver. Use `transfer` instead |
| Cannot reach the other VM | Check IPs with `multipass list`, since they can change after a restart |

## Viva Questions

1. **What is Multipass?** A tool to quickly launch and manage Ubuntu VMs on a local machine.
2. **Does `multipass transfer` copy VM to VM directly?** No. It copies between the host and a VM, so VM to VM goes through the host.
3. **How do you copy directly between VMs?** Use `scp` with the other VM's IP, after setting up SSH keys.
4. **What does `multipass mount` do?** It shares a host directory with a VM.
5. **Default user in Multipass VMs?** `ubuntu`.
6. **How do you see the IP of a VM?** `multipass list` or `multipass info <name>`.
7. **How is Multipass different from VirtualBox?** It launches ready-made Ubuntu images from the command line, with no manual installation.
8. **Why use SSH keys?** They are more secure than passwords, and Multipass VMs don't use password login by default.
9. **What is a hypervisor?** Software that creates and runs VMs, such as Hyper-V, KVM, or VirtualBox.
