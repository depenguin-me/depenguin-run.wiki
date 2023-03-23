If your patch didn't get accepted, you can reset your fork as follows:

```
git remote add upstream https://github.com/depenguin-me/depenguin-builder
git fetch upstream
git checkout master
git reset --hard upstream/main
git push origin main --force 
```

Or
```
git remote add upstream https://github.com/depenguin-me/mfsbsd-13.1-script
git fetch upstream
git checkout master
git reset --hard upstream/main
git push origin main --force 
```