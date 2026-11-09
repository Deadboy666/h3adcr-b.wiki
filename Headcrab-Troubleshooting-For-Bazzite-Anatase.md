For Bazzite 45/Anatase these Distro's Stopped Shipping libcrypto.so.3 which is a dependency needed by SLSsteam.

The Solution Is Quite Easy Tho Basically You Just Need to Link It from somewhere else.

Luckily Steam Runtime 4.0 Has That Lib Included So You can Just grab it from there.

Now In This This Process you are going to first install Steam Linux Runtime 4.0 from this link click the Owned Button and Open the Link.

https://steamdb.info/app/4183110/

It Will Popup a Install Page Like a Steam game Install, I would Suggest Installing To Your main Steam Folder For Sake Of Convenience.

Now If You Did That And The Runtime Is Installed Now We Are going to Link The Lib To Where Steam can See It.

You can Paste This command If You Selected Your Main Drive.

```
ln -sf ~/.steam/steam/steamapps/common/SteamLinuxRuntime_4/steamrt4_platform_4.0.20261021.265997/files/lib/i386-linux-gnu/libcrypto.so.3 ~/.steam/steam/ubuntu12_32/
```
after that restart steam and SLSsteam should Load Properly Now.

