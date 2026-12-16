# surfacepro4

A collection of tools for experimenting with the Surface Pro 4 (not my tools).

## Install Windows 8.1

These notes follow [this video](https://www.youtube.com/watch?v=eu-FV7zRfsQ&t=601s). The files used in the video are in the [archive folder](https://drive.google.com/drive/folders/1frizsmtULuI-f51tTsVZWlUhNrGjkZqh).

Windows 8.1 is out of support. Back up anything you need before changing partitions or installing, and make sure you have a way to restore your current system. The steps below can erase data if you choose the wrong partition.

### Prepare the USB drive

Use a USB drive of at least 8 GB. Download the files and drivers from the archive folder and extract the tools, including WinNTSetup and Universal Watermark Disabler (UWD). Put the Windows image (`install.wim`) in the USB drive's `sources` folder.

### Make room for Windows (dual boot only)

In Windows, open Disk Management, shrink the main volume, and create a new simple volume for Windows 8.1. Double-check the selected volume before continuing. If you are replacing Windows rather than dual booting, skip this step and be especially careful to select the right target later.

### Install with WinNTSetup

The straightforward route is to run WinNTSetup from the USB drive while Windows is running. Point it to `install.wim`, choose the EFI/boot drive and the partition where Windows 8.1 should go, select the USB drive's root folder under **Add Drivers**, choose the boot menu style, and start the install.

If you need to launch it from the USB instead, boot from the drive and press **Shift+F10** for Command Prompt. Type `notepad`, then use Notepad's **File > Open** dialog to browse the USB and start WinNTSetup as administrator. The video shows both methods: [in Windows, 04:13](https://www.youtube.com/watch?v=eu-FV7zRfsQ&t=253s) and [from USB, 06:14](https://www.youtube.com/watch?v=eu-FV7zRfsQ&t=374s).

### If Intel PEP causes a blue screen

If the first boot blue-screens with an Intel PEP-related error, boot into recovery or from the USB and open Command Prompt with **Shift+F10**. Use `notepad` and its file browser to find the installed Windows folder. In `Windows\System32\DriverStore\FileRepository`, remove the Intelpep driver package (`Intelpep.inf`) as shown in the video.

Then run `regedit`. Select `HKEY_LOCAL_MACHINE`, choose **File > Load Hive**, and load the offline Windows hive at `Windows\System32\config\SYSTEM`. Give it a temporary name, find and delete the `Intelpep` service entry under the loaded hive's `ControlSet00x\Services` keys, then select the loaded hive and choose **File > Unload Hive**. Restart and try booting again. Take care to edit only the offline Windows hive and the Intelpep entries; these changes affect startup. The video covers this fix from [12:15](https://www.youtube.com/watch?v=eu-FV7zRfsQ&t=735s).

### Finish setup

Complete the first-run setup with the keyboard if touch or the mouse is not working. Once you're at the desktop, open an administrator Command Prompt, run `bcdedit /set testsigning on`, and restart; this restores touch and mouse functionality in the video. Then run `UWD.exe` from the USB drive to remove the test-mode watermark, and install any remaining drivers through Device Manager.

See the video from [18:05](https://www.youtube.com/watch?v=eu-FV7zRfsQ&t=1085s) for setup and the post-install steps.