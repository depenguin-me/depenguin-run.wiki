# Prerequisites
* your ssh pubkey is added to your git settings
* _ID_ below is the pull request number

# Check out this repo, make a test branch with the PR
```
git clone git@github.com:depenguin-me/mfsbsd-13.1-script.git testing001
cd testing001
git fetch origin pull/ID/head:testing001
git checkout testing001
cp depenguinme.sh /path/to/www/test.sh
```

# Run qa script to test install
Separately, on test hardware, run the qa script to download and run test.sh, which will perform an installation with the parameters specified in qa.sh