# Virtual Private Server (VPS)

When shopping for a VPS provider, sites like [LowEndBox.com](https://lowendbox.com/) are handy for finding coupon codes and limited time specials.  MMSGate has very low resource requirements, allowing use of the lowest priced services.  The following are items to look for:

- [ ] 512Mb or more memory:  Most offerings start at 1Gb and is more than enough.

- [ ] Public IPv4 address:  Some discounted VPS offerings are just IPv6 or have a NAT IPv4.  VoIP.ms is not yet IPv6 compliant so IPv4 is required.  A NAT or masqueraded IPv4 will not work.  The IPv4 address can be dynamic, the builtin DDNS will keep up with any changes.  

- [ ] Full root access: This is usually provided for a VPS.  If it is not, you will have issues.

- [ ] Ubuntu 26.04:  Version 26.04 is the latest out this year and provides Long Term Support (LTS).  Steps in this document have not been tested with older versions of Ubuntu.  

- [ ] Disk Space: The disk space needed is based on the number of images and videos shared via MMS.  How long they are retained also has a significant impact.  

Once ordered, you should receive an IPv4 address and a root password.  Use your favorite SSH client to connect using the provided IPv4 address, logging in as root.  

Setup the new Ubuntu 26.04 VPS by pasting the following commands into the SSH session as needed:

1. Install some software using this command:

```bash
apt update && apt install -y htop rsyslog nano traceroute ufw wireguard wireguard-tools curl
```

2. Use these commands to allow only SSH in and activate the Uncomplicated Firewall (UFW):

```bash
ufw default deny incoming
ufw allow OpenSSH
ufw allow 38443/tcp
ufw allow 5061/tcp
ufw enable
```

3. Install Docker as per the hosting provider recommendations.  Docker is so common for a VPS, most providers have a button or tab for Docker install.  Use that if provided.  If not, use the steps [Install Docker Engine on Ubuntu | Docker Docs](https://docs.docker.com/engine/install/ubuntu) from Docker's web site.  You'll want to use the "Install using the apt repository" method.

4. Setup a user account to use.  Call it something like jimmy or user1 or anything you like.  When prompted, give it a strong password.  Use these commands:

```bash
read -p "Enter new user ID: " NEWUSER
adduser --verbose $NEWUSER
adduser --verbose $NEWUSER sudo
adduser --verbose $NEWUSER docker
```

5. Log out of root from your SSH client and back in using your new ID and password.  Confirm you see your new ID in the command prompt.

6. Since you don't need root any more, we'll lock it with this command:

```bash
sudo passwd -l root
```

7. From your SSH client, generate a ssh key.  For MacOS, it will be a terminal command like "ssh-keygen -t ed25519 -C my@email.com" or for newer Windows, it's that same command, but from PowerShell.  The public SSH key is stored in the ".ssh" folder under your home and called "id_ed25519.pub".  It's contents will look something like:

```bash
ssh-ed25519 AbC..[long.string]..5k my@email.com
```

8. From the SSH prompt on the VPS, setup the authentication for the public key you just created using these commands:

```bash
mkdir .ssh
touch ~/.ssh/authorized_keys
chmod go-w ~/.ssh/authorized_keys
nano ~/.ssh/authorized_keys
```

9. At the nano screen, paste the SSH client's public key.  Press Ctrl-s to save and Ctrl-x to exit.  
10. Log out of your VPS user ID from your SSH client and back in to the VPS using same ID but with SSH key authentication. Confirm that you did **not** have to enter a password.  If you **did** get a password prompt, then you need to search the internet for your SSH client type and confirm the SSH keys are setup properly.  
11. Once SSH key authentication has been confirmed, we can turn off password authentication from SSH on the VPS.  Enter this command:

```bash
sudo nano /etc/ssh/sshd_config
```

12. Use Ctrl-w to search the config file.  Find "PasswordAuthentication" and set it to "no".  Find "PermitRootLogin" and set it to "no".  If they were marked as comments with a "#" prefix, remove it.  Press Ctrl-s and Ctrl-x to save and exit.  
13. Depending on the VPN's original deployment, there may be another config file in /etc/ssh/sshd_config.d to be edited that same way.  Try this command:

```bash
sudo nano /etc/ssh/sshd_config.d/*
```

14. Check for errors in the config file with this command:

```bash
sudo sshd -t
```

15. If no error, restart the SSH server using this command:

```bash
sudo systemctl restart ssh.service
```

16. The MMSGate2 admin web interface is not available via the Internet.  We'll setup a VPN on the VPS for access to it from your client.  We'll use [WireGuard.com](https://www.wireguard.com/) VPN software.  Paste these commands to generate the key pair:

```bash
wg genkey | sudo tee /etc/wireguard/privatekey
sudo cat /etc/wireguard/privatekey | wg pubkey | sudo tee /etc/wireguard/publickey
```

17. We'll need a random port that will not conflict with MMSGate and the public IP address for the VPS WireGuard endpoint.  Plus, allow the port in via UFW.  Paste these commands:

```bash
RANDOM=$(date +%s); WGPORT=$((38444+RANDOM/2)); echo WGPORT=$WGPORT
PUBIP=$(curl https://icanhazip.com 2>/dev/null); echo PUBIP=$PUBIP
echo VPS Endpoint will be $PUBIP:$WGPORT
sudo ufw allow in $WGPORT/udp
```

18. We can create the WireGuard service now with these commands:

```bash
sudo tee /etc/wireguard/wg0.conf <<EOF
[Interface]
Address = 192.168.200.1/24
ListenPort = $WGPORT
PrivateKey = $(sudo cat /etc/wireguard/privatekey)
EOF
sudo wg-quick up wg0
```

19. On your client, download the WireGuard software from [WireGuard Installation](https://www.wireguard.com/install/) and install it.  Open the client app, and configure it.  Use these commands on the VPS to help setup the connection between the client and the VPS:

```bash
I=10
echo -e "SETUP client as:\n  Address = 192.168.200.$I/24\nClient's PEER:\n  Public Key = $(sudo cat /etc/wireguard/publickey)\n  End Point = $PUBIP:$WGPORT\n  Allowed IPs = 192.168.200.1/32"
read -p "Enter client generated public key: " CPUBKEY; echo "Client's public key is: $CPUBKEY"
sudo wg set wg0 peer $CPUBKEY allowed-ips "192.168.200.$I/32"
```

20. For multiple clients, adjust the first line above (`I=10`) to `I=11`, then `I=12` etc and paste again for each client to configure.  *Note: If your VPS has a IPv4 address that can change, i.e. dynamic, at a later time when MMSGate2 is operational, you should edit the WireGuard config on your client and use the MMSGate2 DDNS name in the peer definition.*  Once each client is configured, paste these commands into the VPS to save the config and start on boot:

```bash
sudo wg-quick save wg0
sudo systemctl enable wg-quick@wg0.service
```

21. For WireGuard status, use these commands:

```bash
sudo wg
ip a show wg0
```

22. If the client is activated and working, the "`wg`" command will show tx/rx stats for it.  Try to SSH to the 192.168.200.1 address from your client.  If you need to make adjustments, you can edit the config and apply any changes using these commands:

```bash
sudo nano /etc/wireguard/wg0.conf
sudo wg-quick down wg0
sudo wg-quick up wg0
```

23. Once you have confirmed WireGuard VPN is working, reboot the VPS.  After it is back up, confirm operations again.
24. Optionally, if you are satisfied with the WireGuard VPN and have confidence in the connectivity, you can block SSH from the VPS's public IP address.  This will require you to exclusively SSH to 192.168.200.1.  Use these commands:

```bash
sudo ufw allow in on wg0 to any port 22 proto tcp
sudo ufw delete allow OpenSSH
sudo ufw status verbose
```

25. You now have a locked down VPS ready for deploying MMSGate2.  

Note: By default, Ubuntu has automatic updates enabled for security patches.  To confirm it's operation or to make changes, refer to [Automatic updates - Ubuntu OS documentation](https://ubuntu.com/os/docs/latest/how-to/software/updates/automatic-updates/)
