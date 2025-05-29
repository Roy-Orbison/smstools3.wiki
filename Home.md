This fork exists purely to work around a modem registration bug, and the original author seems to have abandoned the project.
My logs contained lines like these:
```none
May 13 16:25:25 boxen smsd[12345]: 2025-05-13 16:25:25,6, GSM: Checking if Modem is registered to the network
May 13 16:25:25 boxen smsd[12345]: 2025-05-13 16:25:25,7, GSM: -> AT+CREG?
May 13 16:25:25 boxen smsd[12345]: 2025-05-13 16:25:25,7, GSM: Command is sent, waiting for the answer. (10)
May 13 16:25:25 boxen smsd[12345]: 2025-05-13 16:25:25,7, GSM: <- +CREG: 2,6,0123,BEEFCAFE OK
May 13 16:25:25 boxen smsd[12345]: 2025-05-13 16:25:25,5, GSM: MODEM IS NOT REGISTERED, WAITING 1 SEC. BEFORE RETRYING 1. TIME
```
I could send messages manually, using AT commands, but smstools refused to communicate further with the modem.
According to these pages, the `6` meant a valid registration mode as SMS-only:  
https://m2msupport.net/m2msupport/atcreg-network-registration/  
https://onomondo.com/blog/at-command-cgreg/#defined-values  
I patched the extra modes in, compiled it, and now it runs as well as before.
I actually compiled based on the Debian sources, which were already patched to work correctly and be installable as a `.deb` package.

---
Update: This patch has been [accepted into Debian unstable][0], so should be available, eventually.

[0]: https://alioth-lists.debian.net/pipermail/debian-mobcom-maintainers/Week-of-Mon-20250526/002281.html