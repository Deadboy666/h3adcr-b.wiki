Step 1 Use Native Install Of The Steam Client

Step 2 Disable CloudRedirect In Your SLSsteam Config.
- Open Up Your SLSsteam Config With This Command.

```
curl -fsSL headcrab.pages.dev/config | bash
```
Then Disable CloudRedirect By Setting A Flag From no To yes.

```
DisableCloud: yes
```
save config.

Then Rerun Headcrab Installer And It Will Migrate back to vanilla Headcrab.

- sadly will prolly be deprecated in future h3adcr-b update
