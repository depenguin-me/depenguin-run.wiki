# Check out the depenguin-builder source
This is for FreeBSD only!
```
git clone --recurse-submodules https://github.com/depenguin-me/depenguin-builder.git
cd depenguin-builder
cp settings.cfg.sample settings.cfg
```
Set remote host settings
```
remoteuser="username"
remotehost="your.remote.host"
remoteport="22"
remotepath="/path/to/www/files/"
```
Adjust files in ```customfiles/*```

(expert only) adjust variables in ```build.sh```

# Build ISO

When ready run the build script. **On first run it will download the FreeBSD-DVD install disk at 4GB!**

To build the basic setup and upload to your remote destination:
```
chmod +x build.sh
./build.sh -u 1
```