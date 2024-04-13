# Check out the depenguin-builder source
This is for FreeBSD only!

    git clone --recurse-submodules \
    https://github.com/depenguin-me/depenguin-builder.git

Set remote host settings in `~/.ssh/config`:

    Host depenguin-me
      User myuser
      HostName myactualhost.example.org
      IdentityFile ~/.ssh/id_rsa

Then set remote host and path in `settings.sh`; this file must be created:

    cd depenguin-builder
    cat >settings.sh <<EOF
    CFG_SSH_REMOTEHOST="your.remote.host"
    CFG_SSH_REMOTEPATH="/path/to/www"
    EOF

The script will `scp` the output image file to the location specified when the `-u` flag is added to `build.sh`.

Adjust files in ```customfiles/*```

(expert only) adjust variables in ```build.sh```

# Build ISO

When ready run the build script.

> On first run it will download the FreeBSD-DVD install disk at 4GB!

To build the basic setup without upload:
```
./build.sh 14.0
```

To build the basic setup and upload to your remote destination:
```
./build.sh -u 14.0
```