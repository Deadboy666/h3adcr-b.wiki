Welcome to the h3adcr-b wiki!


## How To Uninstall Headcrab
Step 1. Exit Out Of Steam Then Run This.
**Native Install**: Ex. Everything Except Flatpak.
```
rm ~/.steam/steam/steam.cfg
```
**Flatpak Install**
```
rm ~/.var/app/com.valvesoftware.Steam/.steam/steam/steam.cfg
```
Then Reopen Steam And The Client Will Revert Back To Normal.

## How To Force A Client Install On Native Installs.
Step1. Exit Steam Then Run Theese Commands
```
rm ~/.steam/steam/package/*
```
```
echo "tempfile" > ~/.steam/steam/package/tempfile.txt
```
```
steam -headcrab
```
