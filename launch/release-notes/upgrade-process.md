<a name="upgrade-process"></a>

## Upgrade Process

<a name="backup"></a>

### Backup your configuration

If you are on [openHABian](https://www.openhab.org/docs/installation/openhabian.html), `sudo openhabian-config` menu option 50 will do for you,
else use `sudo openhab-cli backup`. Get the resulting file from `$OPENHAB_USERDATA/backups`, `$OPENHAB_USERDATA` is accessible as a Samba share. Using SSH it is `/var/lib/openhab/` on your system.

If you run a Raspberry, get another SD card (an "Endurance" labelled one) and create a mirror copy.
`openhabian-config` menu option 54 will do for you on the live system, else there's tools such as `dd` or WinDiskImager. 
Should you ever need to revert to your old openHAB system or to redo the upgrade process, simply change SD cards and start over from where you had started.

<a name="openhabian"></a>

### openHABian

If you are working with an [openHABian](https://www.openhab.org/docs/installation/openhabian.html) setup,

<a name="openhabian-compatibility"></a>

#### check for compatibility
openHABian will refuse to install or upgrade to openHAB @minorVersion@ when it detects a 32 bit operating system.
This is because openHAB needs Java 21 but as of today, there is no JVM 21 package available known to work on 32 bit ARM platforms.
Note: this is not about the processor type but about 32/64 bitness of the operating system.
There have been both types of openHABian images for Raspberries and many of you users will still be on the 32 bit OS.
Check the output of `getconf LONG_BIT` to see what you're on.

If you are on 64 bit, proceed to

<a name="openhabian-upgrade"></a>

#### upgrade
1. Use SSH to connect to the command line and run `sudo openhabian-config`.
1. When being asked, answer that you want to update openHABian (note that’s not about openHAB itself).
1. If on Raspberry, it's optional but recommended to create an image copy of your SD card using menu option 54.
1. Switching to openHAB @version@ release depends on what version you’re upgrading from:<br>
   a) If you have been running a 4.x or 5.x release version, select menu entry 03 “Install or upgrade to latest openHAB” option.<br>
   b) If you have been running a snapshot or milestone release of 5.x, select the first entry in menu option 41 (“Release”).

If you are still on 32 bit OS, you can stay with your current openHAB 4 setup or do the upgrade to 64 bit as described in the [openHAB 5.0.0 Release Notes](https://github.com/openhab/openhab-distro/releases/tag/5.0.0).

<a name="package-based-installations"></a>

### Package-based Installations

##### APT (Debian / Ubuntu and derivatives)

Make sure that openHAB is sourced from the latest location, has the correct GPG signing key and that your system can download .deb packages via HTTPS by following the instructions for a stable installation [in the docs](https://www.openhab.org/docs/installation/linux.html).

If the above is correct, simply upgrade by using:

```sh
sudo apt-get update
sudo apt-get upgrade
```

Alternatively, you can force apt to install @version@ and its optional add-ons with:

```sh
sudo apt-get install openhab=@version@-1

## optional add-ons for offline installation ##
sudo apt-get install openhab-addons=@version@-1
```

<a name="rpm"></a>

#### RPM

openHAB is also distributed in RPM packages. To use them, make sure that openHAB is sourced from the latest location, and has the correct GPG signing key for verification by following the stable installation instructions outlined [in the docs](https://www.openhab.org/docs/installation/linux.html).

If the above is correct, then simply upgrade using your systems package manager (yum, dnf, etc.)

```sh
sudo yum update
```

Alternatively, you can force apt to install @version@ and its optional add-ons with:

```sh
sudo yum install openhab-@version@-1

## optional add-ons for offline installation ##
sudo yum install openhab-addons-@version@-1
```

<a name="manual-installations"></a>

### Manual Installations

Official update scripts are available that let you update your 5.x installation to version @minorVersion@:

#### Linux/macOS

1. Change to your openHAB root directory (e.g. `cd /opt/openhab`)
2. Create a backup by calling `sudo ./runtime/bin/backup`.
2. Run the update command:

  ```
  sudo ./runtime/bin/update @version@
  ```

#### Windows

1. Make a backup of your openHAB installation folder.
2. Run PowerShell as administrator and change to your openHAB root directory (e.g. `cd C:\openHAB`)
3. Run the update command:

  ```
. .\runtime\bin\update.ps1
Update-openHAB -OHVersion @version@
  ```

<a name="breaking-changes-that-require-manual-interaction-after-the-upgrade"></a>

### Breaking Changes that Require Manual Interaction after the Upgrade
