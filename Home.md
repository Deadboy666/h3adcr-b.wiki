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
## Fix A Broken Install From Downloader Apps.

* First We Gotta Reset The Client By Returning To A Vanilla State.

* Uninstall Headcrab

Step 1. Exit Out Of Steam Then Run This.
```
curl -fsSL "https://raw.githubusercontent.com/Deadboy666/h3adcr-b/refs/heads/main/reset2vanilla.sh" | bash
```
Then Reopen Steam And The Client Will Revert Back To Normal.

* Then Go Into Accela If You Have It Installed Go To Intergrations.
- Disable SLSsteam-intergration (The Config Toggle Still Works)
- Use Download To Steam libraries Option Instead.
- Press OK To Apply The Changes Exit Accela.

* Now Repatch With Headcrab
```
curl -fsSL "https://raw.githubusercontent.com/Deadboy666/h3adcr-b/refs/heads/main/headcrab.sh" | bash
```
Now Test In Steam To Make Sure It Has Loaded Correctly.



