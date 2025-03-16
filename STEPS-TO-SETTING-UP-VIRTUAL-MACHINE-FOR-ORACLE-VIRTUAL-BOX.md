**Step 1: Download VirtualBox**
Open your web browser and go to the [Oracle VirtualBox download page](https://www.virtualbox.org/).
Scroll down to the "VirtualBox platform packages" section.
Click on "Windows hosts" to download the latest version of VirtualBox for Windows.

**Step 2: Install VirtualBox**
Once the installer is downloaded, open the file (usually named something like VirtualBox-<version>-Win.exe).
If prompted by Windows User Account Control (UAC), click Yes to allow the installer to make changes to your computer.
Follow the on-screen instructions in the VirtualBox setup wizard:
Select Next on the welcome screen.
Choose the components you want to install (the default options should be fine for most users).
Select the installation location (the default location is usually fine).
Click Install to begin the installation process.
During installation, you may receive a warning about network interfaces being reset. Click Yes to proceed.
When the installation completes, click Finish.

**Step 3: Download a Virtual Machine (VM) Operating System**
Download an ISO file of the operating system (OS) you want to install on the virtual machine. Popular options include:
[Ubuntu Linux](https://ubuntu.com/download)
[Windows 10 ISO](https://www.microsoft.com/en-us/software-download/windows10ISO)
[Other OS ISOs](https://www.osboxes.org/)
Save the ISO file on your computer.

**Step 4: Create a New Virtual Machine**
Open Oracle VirtualBox.
Click the New button in the top-left corner to start creating a new VM.
In the "Name and Operating System" window:
Enter a name for your VM (e.g., “Ubuntu VM” or “Windows 10 VM”).
Choose the appropriate OS type and version (VirtualBox will try to auto-select this based on your VM name).
Click Next.

**Step 5: Allocate Memory (RAM)**
Select how much memory (RAM) you want to allocate to your VM. A good rule of thumb is to allocate at least 2GB (2048MB) for modern operating systems.
Click Next.

**Step 6: Create a Virtual Hard Disk**
Choose Create a virtual hard disk now and click Create.
In the "Hard disk file type" screen, select VDI (VirtualBox Disk Image) and click Next.
Select Dynamically Allocated or Fixed Size depending on your needs:
Dynamically allocated means the virtual hard disk will grow in size as you use it, up to the maximum you set.
Fixed size means the virtual hard disk will take up the full amount of disk space immediately.
Set the size of your virtual hard disk (e.g., 20GB or more, depending on the OS you want to install) and click Create.

**Step 7: Attach the ISO to the VM**
With the VM selected in VirtualBox, click Settings in the top toolbar.
Go to the System tab and ensure the boot order has the CD/DVD drive (ISO) first, followed by the hard disk.
Go to the Storage tab on the left.
Under Controller: IDE, click the empty CD icon.
On the right, click the CD icon next to Optical Drive and select Choose a disk file.
Browse to the location of your downloaded ISO file and select it.

**Step 8: Start the Virtual Machine**
With the VM selected, click the Start button at the top.
The VM will boot from the ISO file, and you’ll see the OS installation process begin.
Follow the on-screen instructions to install the operating system inside the virtual machine.

**Step 9: Install VirtualBox Guest Additions (Optional but Recommended)**
Once your OS is installed and running, it’s a good idea to install VirtualBox Guest Additions for improved performance and additional features like shared clipboard and better screen resolution.
From the top menu, select Devices > Insert Guest Additions CD image.
Follow the installation steps that appear within the VM to install Guest Additions.
After installation, restart the VM.

**Step 10: Done!**
You now have a Virtual Machine running on Oracle VirtualBox! You can start using your virtual machine just like a regular computer.