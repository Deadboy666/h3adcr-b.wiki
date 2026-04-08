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

**Safemode** **(Dont Do This On Deck)**
 
* Disable SafeMode
```
sed -i "s/^SafeMode:.*/SafeMode: no/" config.yaml
```
* Enable SafeMode
```
sed -i "s/^SafeMode:.*/SafeMode: yes/" config.yaml
```
 
