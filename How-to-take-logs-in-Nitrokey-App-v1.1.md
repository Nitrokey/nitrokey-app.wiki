### Taking logs with Nitrokey App v1.1

To take logs please run the application with following arguments:
```
nitrokey-app --df debug-file.txt --dl 3
```
where `--df` means saving debug log to file and `--dl` is to set debug verbosity level (0-4). 
It is also possible to open the `Debug` window similarly to earlier Application versions - please use `--dw` instead of `--df` in that case. On Linux please use `nitrokey-app.debug` application name instead.

The parameters might be renamed in later versions - in case it would not work please run `nitrokey-app --help` for current names.
