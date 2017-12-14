The command line arguments can be parsed from the module. Note that the command line exists in the system input buffer. If you call gets() then you will overwrite the command line.
# args.plh
## The API:
```
argFirst()
argNext(str)
```