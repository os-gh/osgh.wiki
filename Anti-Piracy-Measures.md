The Anti-Piracy Measures are pretty tough to get around. **The measures are real, and this is not an April Fools joke. It's only December.**
## The 2 measures
### Anti-Piracy Checker
The Anti-Piracy Checker is hardcoded, and you cannot modify it. The checker runs a few checks to avoid piracy on OS-GH. It is stored in the BIOS and triggers when the shell detects piracy, either against OS-GH or software. The check takes about 2 minutes.

The bootup screen when irregularities have been detected during use of the Unix shell displays:
```
Sorry, but we have locked down this computer due to possible piracy.
To access this computer, select an option.
If you do not have WiFi, we will lock you down during the check.
```
### AP screen
This screen appears when the computer was no longer able to use the OS-GH unix shell due to a failure of the Anti-Piracy Checker. In this screen, the user is invited to report their computer as well as any pirated CD-installed software on the system. The screen also operates [on the BIOS or UEFI manager](#alternate-ap-screen-biosuefi-manager).

This screen displays the following:
```
It is a very serious crime to pirate OS-GH.
You have violated the OS-GH License terms.
The OS-GH Team and your local authorities have been notified of this action and your location has been sent to them.
We or they will sue or otherwise arrest you.
To continue, you must install a legal version of OS-GH provided by the OS-GH Team.
Your computer has been locked due to this illegal action.
Thanks for using OS-GH.
SHUT DOWN AND REPORT NOW!
```
#### Alternate AP screen (BIOS/UEFI manager)
```
It is a serious crime to pirate OS-GH.
This computer can no longer be used.
Please shut down now.
```
