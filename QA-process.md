# Prerequisites
* your ssh pubkey is added to your git settings
* _ID_ below is the pull request number

# Depenguin-builder

## Check out the repo, make a test branch with the PR
```
git clone --recurse-submodules https://github.com/depenguin-me/depenguin-builder.git testing-rc1
cd testing-rc1
git fetch origin pull/ID/head:testing-rc1
git checkout testing-rc1
cp ~/settings.cfg .
cp ~/FreeBSD-13.1-RELEASE-amd64-dvd1.iso .
nano build.sh   # edit to MYRELEASE="13.1-RELEASE-rc1"
chmod +x build.sh
./build.sh -u 1
```

# Depenguin-install script

## Check out this repo, make a test branch with the PR
```
git clone git@github.com:depenguin-me/mfsbsd-13.1-script.git testing001
cd testing001
git fetch origin pull/ID/head:testing001
git checkout testing001
cp depenguinme.sh /path/to/www/test.sh
```

## Run qa script to test install
Separately, on test hardware, run the qa script to download and run test.sh, which will perform an installation with the parameters specified in qa.sh

## Test the live scripts after updating
Just because the tests worked, and the production script updated, doesn't mean the QA process is over. Test again, by visiting [https://depenguin.me](https://depenguin.me), and follow the documented process to confirm it works as a public user would see it.
