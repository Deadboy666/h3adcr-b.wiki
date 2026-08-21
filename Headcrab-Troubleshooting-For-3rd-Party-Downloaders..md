## Fix A Broken Client Install

* Reset The SteamClient: (Unlinks Millennium,Resets Steam Install)

```bash
curl -fsSL "https://raw.githubusercontent.com/Deadboy666/h3adcr-b-modul3s/refs/heads/main/reset2vanilla.sh" | bash
```
* Then Launch The Client: (So It Can Reconfigure Its Bootstrap.)
```
steam
```
* Now Exit Client And Repatch With Headcrab
```bash
curl -fsSL "https://raw.githubusercontent.com/Deadboy666/h3adcr-b/refs/heads/main/headcrab.sh" | bash
```
