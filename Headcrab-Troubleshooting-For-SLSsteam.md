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


**PlayNotOwnedGames:**
* Enable PNOG (rip)
```
sed -i "s/^PlayNotOwnedGames:.*/PlayNotOwnedGames: yes/" config.yaml
```
* Disable PNOG (Best For 3rd Party Downloaders)
```
sed -i "s/^PlayNotOwnedGames:.*/PlayNotOwnedGames: no/" config.yaml
```
## Editing Your Config.
* First Open Your SLSsteam config.yaml With The Command Below.
```bash
curl -fsSL headcrab.pages.dev/config | bash
```
## Setting Up SLSonline.
Some games allow for mp sessions by leveraging spacewar.

This will be a short tutorial on how to set it up so you can be gaming with your friends.

- Step1: Finding and opening your config.yaml with the power of xdg-open
```bash
curl -fsSL headcrab.pages.dev/config | bash
```
- Once your config is open in your default texteditor we can proceed to the next step.
- Step2: Finding the appid of the game you want to spacewar.
- Find Your Game on Steamdb, and copy the appid.
ex. https://steamdb.info/app/480/

- Now for this we will have a example for this one we will be using spacewar.
- In your config.yaml look for FakeAppIds: Section.
- Now for the example when we are adding a game to the FakeAppIds Section.
- We will do this create a line under it.
- FakeAppIds works this way we have the appid of the game we want to have through spacewar then redirect it spacewar.
-   RealAppid: 480 # Game Name. The example will be below
```
FakeAppIds:
  480: 480 #Spacewar
```
- Step3: Exeptions from missmatched appid's.
- Some Games Use A Newer check that needs a additional launch option so it can bind to spacewar correctly.
- Headcrab Bundles in the latest netsock lib to alleviate this.
- For games that do this we will use the netsock lib.
- How to use Netsock Lib.
- Navigate to your steamclient and go the game properties.
- Paste this as the launch option.
```
LD_AUDIT="$HOME/.config/SLSsteam/tools/netsock/netsock.so" %command%
```
- After that launch the game and invite your friend via the in game overlay.



 
