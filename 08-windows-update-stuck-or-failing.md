# How to Fix Windows Update Stuck or Failing

**Applies to:** Windows 10/11
**Time:** 20-40 minutes
**Skill level:** Intermediate

## Symptoms
- Update stays at the same percentage for hours
- "We couldn't complete the updates, undoing changes"
- Update fails with an error code

## Steps (try in order)

### 1. Wait and restart
Some updates take a long time. If there's no disk activity for **2+ hours**, restart the PC and check again.

### 2. Run the built-in troubleshooter
**Settings** > **System** > **Troubleshoot** > **Other troubleshooters** > **Windows Update** > **Run**.

### 3. Make sure there's enough space and a stable connection
You'll typically need **10 GB or more** free. Disconnect unnecessary USB devices and use a wired connection if possible.

### 4. Reset Windows Update components
Open **Command Prompt as administrator**:

```
net stop wuauserv
net stop bits
ren C:\Windows\SoftwareDistribution SoftwareDistribution.old
net start wuauserv
net start bits
```

Restart the PC and check for updates again.

### 5. Repair system files
In the same admin Command Prompt:

```
sfc /scannow
DISM /Online /Cleanup-Image /RestoreHealth
```

Wait for both to finish (this can take a while), restart, and try the update again.

### 6. Look up the error code
Search the exact error code (for example `0x80070002`) on Microsoft's support site.

## Verify it worked
- **Settings** > **Windows Update** shows "You're up to date."

## Escalate if
- Updates fail after all steps (consider an in-place repair install with the Windows installation media, after backing up data).
- Many PCs fail on the same update (a bad update or a network/proxy issue).
