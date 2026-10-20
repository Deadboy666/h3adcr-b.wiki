## Fix A Broken Client Install

*latest steam.sh defaulted steamrt3 so you need to create a marker to tell it not to use it

```
echo "" &> ~/.steam/steam/.steam-disable-steamrt64-client
```

* Then Reset The SteamClient: (Unlinks Millennium,Resets Steam Install)

```bash
curl -fsSL "https://cdn.jsdelivr.net/gh/Deadboy666/h3adcr-b-modul3s@refs/heads/main/reset2vanilla.sh" | bash
```
* Then Launch The Client: (So It Can Reconfigure Its Bootstrap.)
```
steam
```
* Now Exit Client And Repatch With Headcrab
```bash
curl -fsSL "https://runn.i.ng/Deadboy666/h3adcr-b/refs/heads/main/headcrab.sh" | bash
```
