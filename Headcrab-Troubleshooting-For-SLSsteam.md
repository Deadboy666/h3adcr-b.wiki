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

* Enable SafeMode (Default Behavior For Headcrab.)
```
sed -i "s/^SafeMode:.*/SafeMode: yes/" config.yaml
``` 

* Disable SafeMode (Dont Do This For Atomic/Steamos Like Distros.)
```
sed -i "s/^SafeMode:.*/SafeMode: no/" config.yaml
```

 
