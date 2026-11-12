TLDR Linux stable steam client is still 32bit, even tho several distros stopped including the libcrypto.so.3.

ex. CachyOS,Bazzite,Anatase

There is multiple ways to get around this limitation

## First Solution (Linking the 32bit from SLR4.0)

Now in this process you are going to first install Steam Linux Runtime 4.0 from this link click the Owned Button.

https://steamdb.info/app/4183110/

It will popup a install page like a steam game install.

I would suggest installing to your main Steam Folder for sake of convenience.

Now if you did that, The runtime is installed, Now link the lib to where Steam can see it.

You can paste this command if you installed slr4.0 to the main steam library.

If not change the command to where you have slr4.0 installed.

```
ln -sf ~/.steam/steam/steamapps/common/SteamLinuxRuntime_4/steamrt4_platform_4.0.20261021.265997/files/lib/i386-linux-gnu/libcrypto.so.3 ~/.steam/steam/ubuntu12_32/
```
after that restart steam and SLSsteam should Load Properly Now.

## Second Solution (Opting into SteamRT3 with The Prerelease)
* soon


