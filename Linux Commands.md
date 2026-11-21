
Inspect active inhibitors - To see everything currently blocking shutdown or reboot:

```
systemd-inhibit --list
```

Finish interrupted APT configuration interactively in your current terminal:

```
sudo dpkg --configure -a
```
