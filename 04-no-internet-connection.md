# How to Troubleshoot "No Internet Connection" (Windows)

**Applies to:** Windows 10/11, Wi-Fi and Ethernet
**Time:** 10-15 minutes
**Skill level:** Beginner

## Step 1: Find out how wide the problem is
- Do **other devices** on the same network have internet? If none do, the problem is the router or ISP, not this PC.
- Is it **Wi-Fi only** or does Ethernet fail too?

## Step 2: Quick fixes
1. Turn **Airplane mode** off, then toggle Wi-Fi off and on.
2. Disconnect and reconnect to the network ("Forget" the network and rejoin if needed).
3. Restart the PC.
4. If all devices are affected, unplug the router and modem for 30 seconds, then plug them back in and wait a few minutes.

## Step 3: Work out where it breaks (Command Prompt)
Run these in order:

```
ipconfig
ping 127.0.0.1
ping YOUR-GATEWAY-IP
ping 8.8.8.8
ping google.com
```

| Result | What it means |
|--------|---------------|
| IP starts with 169.254.x.x | PC can't get an address from the router (DHCP problem) |
| Can't ping your gateway | Problem between the PC and router (cable, Wi-Fi, router) |
| Gateway works, 8.8.8.8 fails | Problem with the router's internet connection or ISP |
| 8.8.8.8 works, google.com fails | **DNS problem**. Try the DNS fix below |

## Step 4: Reset the network stack
Open **Command Prompt as administrator**:

```
ipconfig /release
ipconfig /renew
ipconfig /flushdns
netsh winsock reset
netsh int ip reset
```

Restart the PC afterward.

## Step 5: Network reset (last resort)
**Settings** > **Network & internet** > **Advanced network settings** > **Network reset**.
This removes saved Wi-Fi networks and VPN settings, so you will have to set them up again.

## Verify it worked
- A website loads and `ping google.com` replies.

## Escalate if
- Multiple devices have no internet after a router restart (contact the ISP).
- The network adapter is missing in Device Manager (driver or hardware problem).
