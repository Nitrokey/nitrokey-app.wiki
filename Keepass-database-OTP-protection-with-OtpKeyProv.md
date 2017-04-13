Tested under Ubuntu 16.10, Nitrokey App v0.6.3 and Nitrokey Storage v0.45. Here is the link to test video: https://vimeo.com/213067136 (I have made a mistake around time 4:22 - this will be described later below).

### Keepass installation

1. Install Keepass 2.3.5. Since in main repository there is 2.3.4, you have to use some other source like this private PPA (please run these commands in terminal):


```bash
sudo add-apt-repository ppa:jtaylor/keepass
sudo apt-get update
sudo apt-get install keepass2
```

2. Install OtpKeyProv plugin (http://keepass.info/plugins.html#otpkeyprov) by downloading archive, unzipping and copying the content to Keypass' Plugin directory:


```bash
 sudo cp OtpKeyProv.plgx /usr/lib/keepass2/Plugins/
```


3. (optional) Install `mono-complete` package if plugin is not detected when running Keepass2 (you can check that in `Tools/Plugins`).

```bash
sudo apt-get install mono-complete
```

### Keepass OTP configuration

#### Existing database
1. Open database as usual
2. Select `File/Change Master Key...`
#### New database
1. Create new database as usual

#### Common

2. Insert Master Password (optional)
3. Set `Key file / provider:` to `One-Time Passwords (OATH HOTP)`
4. Click OK
1. With Nitrokey App: select HOTP slot and generate HOTP secret (it will be copied to clipboard automatically). 
2. Paste the secret to Keepass OTP Plugin window
3. Make sure the `Counter` field and digits count are set the same in both windows. Click `OK` in Nitrokey App to save the slot.
3. Select secret type: `Base32`
4. Set the other settings as you like. Please consult plugin's manual (should be in same downloaded archive). I would recommend to set `look-ahead` value to non-zero to prevent locking up the database after accidental code request from used HOTP slot. In that case counters on the device and in Keepass would be out of sync and OTP codes will not be the same with expected.

### Unlocking database
1. Open database
2. Insert Master Password (if set)
3. `Key file / provider:` to `One-Time Passwords (OATH HOTP)`
4. Press `OK`
5. Insert HOTP codes by repeatedly choosing proper HOTP slot from the Nitrokey Application and pasting the clipboard content to proper field (the order of the codes is important).
6. Press `OK`

### Issues
1. Due to nature of HOTP solution it is possible to get counters desynchronized (by selecting wrong OTP slot during day-to-day use). Using `look-ahead` plugin's setting should prevent that (value 10 or so should suffice - depends on desired security requirements - this would allow to 10 accidental requests). 
TOTP is not having that problem.
2. Setting the OTP protection could be error-prone. There is no secret validation on `OtpKeyProv` side. In the test movie at 4:22 I have managed to set the `Base32` coded secret as `Hex` (which was not a proper hex value) and it has not complaint about it. There is no information what happened to database and how it is now configured. I have not noticed until I have watched the movie.