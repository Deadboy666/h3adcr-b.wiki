## Check For Your SLSlog
> > Regular SLSsteam Log Location
```
cat ~/.SLSsteam.log
```
> > Flatpak SLSsteam Log Location
```
cat ~/.var/app/com.valvesoftware.Steam/.SLSsteam.log
```

## Finding The Config Directory.
  
  * * First Navigate To Your SLSsteam config folder

**Flatpak_DIR**
```
cd ~/.var/app/com.valvesoftware.Steam/.config/SLSsteam/
```
**Regular_DIR**
```
cd ~/.config/SLSsteam/
```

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
* Disable Notification Of SLSloading (Faster Gamemode Loading From Wayland.)
```
sed -i "s/^NotifyInit:.*/NotifyInit: no/" config.yaml
```
* Enable SLSloading Notification (Shows SLSsteam Loaded Notif* *Hangs On Distros Using Gamescope Session With Pure Wayland*)
```
sed -i "s/^NotifyInit:.*/NotifyInit: yes/" config.yaml
```





 
