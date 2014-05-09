```
git clone ...
git submodule update --init --recursive
```

To update from current repository state:
```git submodule update --remote```




```git submodule update --recursive```

You will also probably want to use the --init option to which will make it initialize any uninitialized submodules:

```git submodule update --init --recursive```

Note that if you use the --init option, the already-initialized submodules will not be updated. You will also have to run the command without --init afterwards.
