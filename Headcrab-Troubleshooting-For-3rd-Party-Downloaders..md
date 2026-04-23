## Fix A Broken Client Install

* Reset The SteamClient: (Unlinks Millennium,Resets Steam Install)

```bash
curl -fsSL headcrab.pages.dev/reset | bash
```
* Then Launch The Client: (So It Can Reconfigure Its Bootstrap.)
```
steam
```
* Now Exit Client And Repatch With Headcrab
```
curl -fsSL headcrab.pages.dev | bash
```
