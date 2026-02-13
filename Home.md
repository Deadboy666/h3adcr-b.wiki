Welcome to the h3adcr-b wiki!


## How To Uninstall Headcrab
Step 1. Exit Out Of Steam Then Run This.
```
curl -fsSL "https://raw.githubusercontent.com/Deadboy666/h3adcr-b/refs/heads/main/reset2vanilla.sh" | bash
```
Then Reopen Steam And The Client Will Revert Back To Normal.

## How To Force A Client Update On Native Installs.
Step1. Exit Steam Then Run Theese Commands
```
rm ~/.steam/steam/package/*
```
```
echo "headcrab" > ~/.steam/steam/package/headcrab.txt
```
```
steam -headcrab
```
