# Provider Testing
When testing out a new provider, please make use of the steps outlined at 
* https://depenguin.me/
* https://depenguin.me/bsdinstall.html

then:
* log issues for problems
* or submit a PR for inclusions to [SUPPORTED-SERVERS.md](https://github.com/depenguin-me/depenguin-run/blob/main/SUPPORTED-SERVERS.md)

# Prerequisites for testing Pull Requests
* your ssh pubkey is added to your git settings
* _{ID}_ is the pull request number

# Depenguin-builder Pull Requests

## Check out the repo, make a test branch with the PR
```
git clone --recurse-submodules https://github.com/depenguin-me/depenguin-builder.git testing-rc1
cd testing-rc1
git fetch origin pull/{ID}/head:testing-rc1
git checkout testing-rc1
```
Create, or copy an earlier settings.sh file
```
CFG_SSH_REMOTEHOST="your.remote.host"
CFG_SSH_REMOTEPATH=""
```

If earlier runs, save time by copying an existing ISO
```
cp ~/FreeBSD-14.0-RELEASE-amd64-disc1.iso .
```

edit build.sh and set
```
MYRELEASE="14.0-RELEASE-rc1"
```

Finally test and upload the build with the following
```
./build.sh -u 14.0
```

### Test process
1. make a default build, confirm defaults work as expected
2. confirm a local run of run.sh with flag for rc1 iso (no install), connect to host, sudo to root etc
3. confirm a freebsd installation with this build on live server
4. build with the introduced changes active (enable flags / options introduced)
5. confirm a local run of run.sh with flag for rc1 iso (no install), connect to host, sudo to root etc
6. confirm a freebsd installation with the changes
7. update github wiki docs if documentation has changed

### Debugging process
1. run individual commands and check output
2. run shellcheck on scripts and installer scripts
3. run firstboot scripts in isolated environment

# Depenguin-install Script Pull Requests
mfsbsd script

## Check out this repo, make a test branch with the PR
```
git clone git@github.com:depenguin-me/depenguin-run.git testing001
cd testing001
git fetch origin pull/ID/head:testing001
git checkout testing001
cp depenguinme.sh /path/to/www/test.sh
```

### Test process
1. on test hardware, adjust and run the qa.sh script to download and run.sh, and execute with expected defaults
2. confirm a freebsd installation with defaults
3. on test hardware, run the qa.sh script to download and run test.sh with introduced changes active (enable flags / options introduced)
4. confirm freebsd installation with the changes
5. after changes go live, test again, by visiting [https://depenguin.me](https://depenguin.me) and complete a freebsd installation as new user would
6. update github wiki docs if documentation has changed

### Debugging process
1. run individual commands and check output
2. run shellcheck on script

