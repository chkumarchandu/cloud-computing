3. Procedure

Step 1: Install Multipass

Ubuntu/Linux: sudo snap install multipass
Windows/macOS: download the installer from multipass.run.

Check with multipass version.

Step 2: Launch two VMs

bash
multipass launch --name vm1
multipass launch --name vm2
multipass list

multipass list shows the name, state, and IP address of each VM. Note the IPs.

Step 3: Create a file inside vm1

bash
multipass shell vm1
echo "Hello from VM1" > test.txt
exit

(Use multipass exec vm1 -- bash -c 'echo "Hello from VM1" > test.txt' as a non-interactive alternative.)

Method A: multipass transfer via the host

bash
# 1. VM1 -> host
multipass transfer vm1:/home/ubuntu/test.txt .

# 2. host -> VM2
multipass transfer test.txt vm2:/home/ubuntu/

The format is multipass transfer <source> <destination>, and a VM path is written as vmname:/path. Use -r to copy folders on recent Multipass versions.

Method B: Direct VM-to-VM using SCP

Generate a key on vm1 and add its public key to vm2:
bash
multipass shell vm1
ssh-keygen -t rsa             # press Enter for defaults
cat ~/.ssh/id_rsa.pub         # copy this output
exit

multipass shell vm2
echo "<paste public key here>" >> ~/.ssh/authorized_keys
exit
From vm1, copy straight to vm2 using vm2's IP from multipass list:
bash
multipass shell vm1
scp test.txt ubuntu@<VM2_IP>:/home/ubuntu/

Multipass VMs use key-based login by default, so the key setup above is needed. Passwords are not enabled.

Method C: Shared folder using mount

bash
mkdir ~/shared
multipass mount ~/shared vm1:/home/ubuntu/shared
multipass mount ~/shared vm2:/home/ubuntu/shared

Anything placed in the folder on one VM instantly appears on the other. Remove it with multipass umount vm1.

Step 4: Verify on vm2

bash
multipass exec vm2 -- cat /home/ubuntu/test.txt

The output should be "Hello from VM1". You can also compare md5sum test.txt on both.

Cleanup

bash
multipass stop vm1 vm2
multipass delete vm1 vm2
multipass purge