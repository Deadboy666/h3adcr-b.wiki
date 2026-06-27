Step 1 Use Native Install Of The Steam Client

Step 2 Enable CloudRedirect In Your SLSsteam Config.
- Open Up Your SLSsteam Config With This Command.

```
curl -fsSL headcrab.pages.dev/config | bash
```
Then Enable CloudRedirect By Setting A Flag From Yes To No.

```
DisableCloud: no
```
save config.

Then Rerun Headcrab Installer And It Will Migrate To Headcrab-cr mode.
