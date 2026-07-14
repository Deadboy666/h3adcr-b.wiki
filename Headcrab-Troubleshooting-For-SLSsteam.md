## Check For Your SLSlog
> > Regular SLSsteam Log Location
```
cat ~/.SLSsteam.log
```
> > Flatpak SLSsteam Log Location
```
cat ~/.var/app/com.valvesoftware.Steam/.SLSsteam.log
```
## Using Original Config. *Prevents Headcrab From Overwriting User Settings*
```
curl -fsSL "https://raw.githubusercontent.com/Deadboy666/plzfindmyconfigforme/refs/heads/main/headcrabd.sh" | bash
```
## Finding The Config Directory.
  
  * * First Navigate To Your SLSsteam config folder

**FlatpakConfigDirectory:** For Flatpak Steam Installations.
```
cd ~/.var/app/com.valvesoftware.Steam/.config/SLSsteam/
```
**NativeConfigDirectory:** For Native Steam Installations.
```
cd ~/.config/SLSsteam/
```
* * Once you have found where your config is located you can use the edit config section.

## Editing The Config.

**SafeMode:**

* Enable SafeMode (Default Behavior For H3adcr-b.)
```
sed -i "s/^SafeMode:.*/SafeMode: yes/" config.yaml
``` 

* Disable SafeMode (Dont Do This For Atomic/Steamos Like Distros.)
```
sed -i "s/^SafeMode:.*/SafeMode: no/" config.yaml
```

**PlayNotOwnedGames:**
* Enable PNOG (May Have A SideEffect Of Showing Extra Games Default Behavior In Headcrab.)
```
sed -i "s/^PlayNotOwnedGames:.*/PlayNotOwnedGames: yes/" config.yaml
```
* Disable PNOG (Best For 3rd Party Downloaders)
```
sed -i "s/^PlayNotOwnedGames:.*/PlayNotOwnedGames: no/" config.yaml
```

**Notifications:**
* Enable Notifications (Notifications For SLSsteam Missing Config Entries.)
```
sed -i "s/^Notifications:.*/Notifications: yes/" config.yaml
```
* Disable SLSloading Notification (Faster Gamemode Loading From Wayland.)
```
sed -i "s/^NotifyInit:.*/NotifyInit: no/" config.yaml
```
* Enable SLSloading Notification (Shows SLSsteam Loaded Notif* *Hangs On Distros Using Gamescope Session With Pure Wayland*)
```
sed -i "s/^NotifyInit:.*/NotifyInit: yes/" config.yaml
```
## Missing Config Options.
* First Open Your SLSsteam config.yaml With The Command Below.
```bash
curl -fsSL headcrab.pages.dev/config | bash
```

* Then match the section to find what would be missing in the config. 

* Paste the missing section in a newline in your config to update it fixing the error.
* Finally save the config.yaml restart steam.

Config Error "Issues during config loading encountered! Missing key(s)"
```
#Custom ingame statuses. Set AppId to 0 to disable
IdleStatus:
  AppId: 0
  Title: ""
```
```
#Changes your account's E-Mail clientsided. Leave blank to disable
FakeEmail: ""

#Changes your wallet's balance clientsidedly. 0 to turn off
FakeWalletBalance: 0
```
```
#Override game titles. Only works with owned appIds! For injected appIds combine them with FakeAppIds.
GameTitles:
```
```
#Override purchase time stamps added in SLSsteam-(20260408184420)
SubscriptionTimestamps:
```
```
#Disable Cloud saves set to no if using CloudRedirect added in SLSsteam-(20260509200917)
DisableCloud: yes
```
```
#Automatically grab Achievement schemas from Steams CDN which makes them always up to date
#Slows down game's loading page the first time you click them
#If you don't want this set it to 0 and use tools/schema-grabber instead to grab them outside of steam
#to get the achievement schemas. Doing so will revert to the previous behaviour of falling back to
#the offline cache (appcache/stats) when a GetUserStats request fails
MaxSchemaTries: 10
```
```
#Override Depot manifest IDs
#Use this to download older game versions or to lock a game to a specific version
ManifestIds:

#Never download these depots
DepotBlacklist:
```
```
#Disable updates for AppIds on AdditionalApps
#Only works for unowned games, since those do not get any depots from CUserAppManager::BuildDepotDependency.
#For owned games use ManifestIds
DisableUpdates: yes
```




 
