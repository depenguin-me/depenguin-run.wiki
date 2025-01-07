This page will contain a list of common errors and solutions.

## Something went wrong wiping disks

When running `./mfsbsd_clean.sh zroot ada0 ada1` and there is an error like this:
```
gpart: arg0 'ada1': Invalid argument
```

Solution: check the output of `gpart show`. If it only shows `ada0` and `diskid/DISK-QM00001` then `ada1` might have already been wiped. 

Re-run the command with `./mfsbsd_clean.sh zroot ada0` and check `gpart show` again. There shouldn't be any `ada0` or `ada1`. 

For reference, a successful run of `./mfsbsd_clean.sh zroot ada0 ada1` should look like this:

```
root@mfsbsd:~ # ./mfsbsd_clean.sh zroot ada0 ada1
YOU ARE ABOUT TO DESTROY ZPOOL 'zroot' AND PARTITIONS ada0 ada1
THIS OPERATION MEANS DATA LOSS AND CANNOT BE UNDONE
Please type 'ACCEPTDATALOSS' and press enter to continue.
ACCEPTDATALOSS
cannot open 'zroot': no such pool
cannot open 'zroot': no such pool
failed to clear label for /dev/ada0p1
failed to clear label for /dev/ada0p2
failed to clear label for /dev/ada0p3
failed to open /dev/ada0p5: No such file or directory
failed to open /dev/ada0p6: No such file or directory
failed to open /dev/ada0p7: No such file or directory
failed to open /dev/ada0p8: No such file or directory
failed to open /dev/ada0p9: No such file or directory
ada0 destroyed
failed to clear label for /dev/ada1p1
failed to clear label for /dev/ada1p2
failed to clear label for /dev/ada1p3
failed to open /dev/ada1p5: No such file or directory
failed to open /dev/ada1p6: No such file or directory
failed to open /dev/ada1p7: No such file or directory
failed to open /dev/ada1p8: No such file or directory
failed to open /dev/ada1p9: No such file or directory
ada1 destroyed
DONE
```

## Installer run but no ssh to mfsbsd

You've run the installer, and it's stuck waiting here:
```
Starting qemu...
Please wait, booting... 30s
Please wait, booting... 25s
Please wait, booting... 20s
Please wait, booting... 15s
Please wait, booting... 10s
Please wait, booting... 5s
Waiting for sshd to become available...
```

This happens when the mfsbsd image is not correctly created or fully uploaded. This should crop up in development testing, and has happened a few times.

A new image needs to be created and uploaded for testing to continue.

## Installation completed but host stays down after reboot

It can take 2-3 minutes in some cases for the host to respond to ping. If it still doesn't come up after that, then the most useful diagnostic step is to get a remote console view of what's happening on the screen and make an issue on the this github.

In cases where the network isn't working, there might be a driver issue or typo somewhere. Check the remote console output.

