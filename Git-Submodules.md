You will also probably want to use the --init option which will make it initialize any uninitialized submodules. Note that if you use the --init option, any already-initialized submodules will not be updated. You will also have to run the command without --init afterwards.

```
git clone ...
git submodule update --init
# Then to update to current remote repository state:
git submodule update --remote
```
