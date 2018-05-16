This is a cheat sheet for taking macOS platform details. The commands, meant to run in a terminal window, are:
```
# lists connected devices via USB and their details
system_profiler SPUSBDataType
ioreg -p IOUSB 

# lists macOS version and platform details
sw_vers -productVersion 
system_profiler SPSoftwareDataType

# runs Nitrokey App v1.2 and prints a log to console
/Applications/Nitrokey\ App\ v1.2.app/Contents/MacOS/nitrokey-app --dl 4
```