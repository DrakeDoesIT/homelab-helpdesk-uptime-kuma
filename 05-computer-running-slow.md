# How to Fix a Slow Computer (Windows)

**Applies to:** Windows 10/11 laptops and desktops
**Time:** 20-30 minutes
**Skill level:** Beginner

## Step 1: See what is using resources
1. Press **Ctrl + Shift + Esc** to open **Task Manager**.
2. On the **Processes** tab, sort by **CPU**, **Memory**, and **Disk**.
3. Anything near 100% for a long time is the clue:
   - One app using a lot: close it or restart it.
   - **Disk at 100%**: often Windows Update, antivirus scanning, or a failing drive.
   - **Memory above about 85-90%** constantly: too many apps open, or not enough RAM.

## Step 2: Cut startup load
1. Task Manager > **Startup apps**.
2. Right-click apps you don't need at sign-in (chat apps, game launchers, updaters) > **Disable**.
3. Restart the PC.

## Step 3: Free up disk space
1. **Settings** > **System** > **Storage**.
2. Turn on **Storage Sense** or open **Temporary files** and delete what you don't need.
3. Aim to keep **at least 15-20% of the drive free**.

## Step 4: Update and scan
1. **Settings** > **Windows Update** > install pending updates and restart.
2. Open **Windows Security** > **Virus & threat protection** > **Quick scan**. Run a **Full scan** if it still seems suspicious.
3. Update drivers (especially graphics and storage) from the manufacturer's site.

## Step 5: Check the hardware
- **Hard drive (HDD) in a modern PC:** replacing it with an SSD is the biggest speed upgrade.
- **4 GB of RAM or less:** upgrading to 8-16 GB helps a lot.
- Laptop fans loud and hot? Dust may be blocking airflow. Clean the vents.

## Verify it worked
- Boot to desktop is faster and Task Manager shows CPU/disk/memory back to normal at idle.

## Escalate if
- Disk stays at 100% at idle after all steps (possible failing drive, back up data right away).
- Unknown programs appear using CPU (possible malware).
