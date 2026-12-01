# Active Usb-c Port On ZLT 5G CPE Modem Tested on ZLT X21

by default Usb-c in ZLT Modem is an engineering and diagnostics feature (AT, DIAG and LOG ports,Firmware Restore)

This port USB 2.0 high-speed And Max Speed Is 480Mb Lan is 1Gb

I Trying To Use This Port For Connect To internet Like LAN and WiFi


<img width="1222" height="743" alt="5" src="https://github.com/user-attachments/assets/be520189-614c-4121-a553-4af3cd2a8e9c" />


# WebGUI

1- Login to Web GUI via https://192.168.1.1/index.html

2-Login  Username：superadmin Password：******

3-Managment -> System Settings -> Active ADB Switch

<img width="1156" height="717" alt="1" src="https://github.com/user-attachments/assets/926138cc-b806-4d11-b2aa-6a36c1f7c724" />

# Install Diver

[SPD_Driver_R4.20.4201.zip](https://spreadtrumdriver.com/spd-driver-r4-20-4201/)

<img width="270" height="213" alt="2" src="https://github.com/user-attachments/assets/b489bd01-6756-447e-994b-c63306400aad" />

# Time to login ADB 

try to login with root username: superadmin password: ******

<img width="897" height="395" alt="3" src="https://github.com/user-attachments/assets/cd035782-d36a-4fa7-9c9d-e87b483b7ea3" />



C:\windows\system32>adb devices

C:\windows\system32>adb shell

Login:superadmin

Password:sh-4.4#

sh-4.4# uname -a

Linux udx710-module-pi 4.14.98 #1 SMP PREEMPT Thu Jun 23 08:12:36 UTC 2022 aarch64 GNU/Linux


# Step & Guide to Active usb0 interface and bridge sipa_usb0

sh-4.4#ip link set usb0 up

sh-4.4#ip link set sipa_usb0 up

sh-4.4#brctl addif br0 sipa_usb0

usb0 up makes Windows see the RNDIS adapter as connected. Give it no IP, and don't add it to the bridge.
sipa_usb0 up and in br0 carries the data, and dnsmasq's existing DHCP on br0 serves the PC (192.168.1.100 to 200).
On the Windows side nothing special is needed. The "Remote NDIS based Internet Sharing Device" adapter just needs to be set to obtain an address automatically.

This Commands Saved onto Ram Memory and When Reboot Clean 

# Making it survive reboots

Copy and Paste On shell (sh-4.4#)

```
cat > /mnt/data/usb_up.sh <<'EOF'
#!/bin/sh
i=0
while [ $i -lt 60 ]; do
  [ -d /sys/class/net/br0 ] && [ -d /sys/class/net/sipa_usb0 ] && [ -d /sys/class/net/usb0 ] && break
  sleep 2; i=$((i+1))
done
ip link set usb0 up
ip link set sipa_usb0 up
brctl addif br0 sipa_usb0 2>/dev/null
echo "usb_up ran: $(date)" >> /mnt/data/usb_up.log
EOF
chmod +x /mnt/data/usb_up.sh

mount -o remount,rw /
printf '#!/bin/sh\nsh /mnt/data/usb_up.sh &\n' > /usr/bin/test_entry.sh
chmod +x /usr/bin/test_entry.sh
sync
mount -o remount,ro /
```

# Result

<img width="359" height="450" alt="4" src="https://github.com/user-attachments/assets/a76bbf2c-6ab2-46f3-9c4b-ad917c2b6cd6" />




