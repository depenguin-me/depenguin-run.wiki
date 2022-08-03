# Prerequisites
* your ssh pubkey is added to your git settings
* _ID_ below is the pull request number

# Depenguin-builder

## Check out the repo, make a test branch with the PR
```
git clone --recurse-submodules git@github.com:depenguin-me/depenguin-builder.git testing-rc1
cd testing-rc1
git fetch origin pull/ID/head:testing-rc1
git checkout testing-rc1
cp ~/settings.cfg .
cp ~/FreeBSD-13.1-RELEASE-amd64-dvd1.iso .
nano build.sh   # edit to MYRELEASE="13.1-RELEASE-rc1"
chmod +x build.sh
./build.sh -u 1
```

### Test process
1. make a default build, confirm expected defaults not broken
2. confirm freebsd installation with this build
3. build with the introduced changes active (enable flags / options introduced)
4. confirm freebsd installation with the changes

# Depenguin-install script

## Check out this repo, make a test branch with the PR
```
git clone git@github.com:depenguin-me/mfsbsd-13.1-script.git testing001
cd testing001
git fetch origin pull/ID/head:testing001
git checkout testing001
cp depenguinme.sh /path/to/www/test.sh
```

### Test process
1. on test hardware, run the qa script to download and run test.sh with expected defaults
2. confirm freebsd installation with defaults
3. on test hardware, run the qa script to download and run test.sh with introduced changes active (enable flags / options introduced)
4. confirm freebsd installation with the changes
5. after changes go live, test again, by visiting [https://depenguin.me](https://depenguin.me) and complete freebsd installation as new user would
