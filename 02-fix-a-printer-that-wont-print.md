# How to Fix a Printer That Won't Print (Windows)

**Applies to:** Windows 10/11, network or USB printers
**Time:** 10-20 minutes
**Skill level:** Beginner

## Symptoms
- Print jobs sit in the queue and never print
- Printer shows "Offline" or "Error"
- Nothing happens when you press Print

## Steps (work through in order)

### 1. Check the basics
1. Printer is powered on, has paper and ink or toner, and shows no error light.
2. USB printer: cable is firmly connected. Network printer: Ethernet or Wi-Fi is connected.
3. Try printing a **test page** from the printer's own menu. If that fails, it's a printer hardware problem.

### 2. Check the printer in Windows
1. **Settings** > **Bluetooth & devices** > **Printers & scanners**.
2. Select the printer > **Print test page**.
3. Make sure the right printer is set as the **default**.

### 3. Clear a stuck print queue
Open **Command Prompt as administrator** and run:

```
net stop spooler
del /Q /F /S "%systemroot%\System32\spool\PRINTERS\*.*"
net start spooler
```

Then print a test page again.

### 4. Test the network connection (network printers)
1. Find the printer's IP address on its display or configuration page.
2. From your PC, run `ping PRINTER-IP`.
3. No reply: the printer isn't on the network. Check its network connection or router.
4. If the printer's IP address changed, remove and re-add the printer (next step).

### 5. Remove and re-add the printer
1. **Printers & scanners** > select the printer > **Remove**.
2. Click **Add device**. If it isn't found, choose **Add manually** > **Add a printer using an IP address or hostname** and enter the printer's IP.
3. Install the latest driver from the manufacturer's website if Windows asks for one.

## Verify it worked
- A test page prints and the queue is empty.

## Escalate if
- The printer test page fails (hardware repair or replacement).
- Only one user is affected after all steps (check their account and permissions).
- The printer shows an error code. Look it up in the manufacturer's manual.
