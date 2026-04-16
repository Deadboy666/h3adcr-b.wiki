Config Error "Missing GameStatus"
```
#Custom ingame statuses. Set AppId to 0 to disable
IdleStatus:
  AppId: 0
  Title: ""

UnownedStatus:
  AppId: 0
  Title: ""
```
Config Error "Missing GameTitles"
```
#Override game titles. Only works with owned appIds! For injected appIds use either UnownedStatus or combine them with FakeAppIds
GameTitles:
```
Config Error "Issues during config loading encountered! Missing key(s)"
```
#Override purchase time stamps
SubscriptionTimestamps:
```
Config Error "Missing FakeEmail/FakeWallet"
```
#Changes your account's E-Mail clientsided. Leave blank to disable
FakeEmail: ""

#Changes your wallet's balance clientsidedly. 0 to turn off
FakeWalletBalance: 0
```
