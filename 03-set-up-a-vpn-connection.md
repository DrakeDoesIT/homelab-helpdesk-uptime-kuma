# How to Set Up a VPN Connection (Windows built-in VPN and WireGuard)

**Applies to:** Windows 10/11, plus phones using WireGuard
**Time:** 10 minutes
**Skill level:** Beginner/Intermediate

You need the VPN details from your IT team or provider: **server address**, **VPN type**, and **sign-in information** (username/password, certificate, or a config file).

## Option A: Windows built-in VPN
1. **Settings** > **Network & internet** > **VPN** > **Add VPN**.
2. **VPN provider:** Windows (built-in).
3. **Connection name:** anything recognizable, such as `Work VPN`.
4. **Server name or address:** the address from IT.
5. **VPN type:** choose the type IT gave you (or *Automatic*).
6. **Type of sign-in info:** username and password, certificate, or smart card, as instructed.
7. Enter the username and password if required, then **Save**.
8. Select the new VPN > **Connect**.

## Option B: WireGuard (config file or QR code)
**Computer**
1. Install the official WireGuard client from wireguard.com.
2. Click **Add Tunnel** > **Import tunnel(s) from file** and pick the `.conf` file.
3. Click **Activate**.

**Phone (iPhone or Android)**
1. Install the WireGuard app.
2. Tap **+** > **Scan from QR code** and scan the code from your VPN admin.
3. Name the tunnel and switch it on.

## Verify it worked
- The VPN shows **Connected**.
- You can reach an internal resource (a shared drive, an internal website, or a device on the home network).
- Check your IP: `ipconfig` should show the VPN adapter with an address from the VPN network.

## Troubleshooting
| Problem | Fix |
|---------|-----|
| Won't connect | Check the server address for typos and that you have internet access without the VPN. |
| Authentication failed | Re-enter credentials; check whether the password was recently reset. |
| Connects but can't reach internal resources | Check DNS settings and that the VPN profile includes the right network routes. |
| Home WireGuard never connects from outside | The router must forward the WireGuard UDP port (default 51820) to the VPN server. |

## Escalate if
- Many users can't connect at once (VPN server or firewall issue).
- The user receives certificate errors.
