## Fix A Broken Client Install

* Then Reset The SteamClient: (Unlinks Millennium,Resets Steam Install,Disables SteamRT3 for now)

```bash
curl -fsSL "https://runn.i.ng/Deadboy666/h3adcr-b-modul3s/blob/main/reset2vanilla.sh" | bash
```
* Then Launch The Client: (So It Can Reconfigure Its Bootstrap.)
```
steam
```
* Now Exit Client And Repatch With Headcrab
```bash
curl -fsSL "https://runn.i.ng/Deadboy666/h3adcr-b/refs/heads/main/headcrab.sh" | bash
```
