TLDR Linux stable steam client is still 32bit, even tho several distros stopped including the libcrypto.so.3.

ex. CachyOS,Bazzite,Anatase

There is multiple ways to get around this limitation

## First Solution (Linking the 32bit from SLR4.0)

Now In This This Process you are going to first install Steam Linux Runtime 4.0 from this link click the Owned Button and Open the Link.

https://steamdb.info/app/4183110/

It Will Popup a Install Page Like a Steam game Install, I would Suggest Installing To Your main Steam Folder For Sake Of Convenience.

Now If You Did That And The Runtime Is Installed Now We Are going to Link The Lib To Where Steam can See It.

You can Paste This command If You Selected Your Main Drive.

```
ln -sf ~/.steam/steam/steamapps/common/SteamLinuxRuntime_4/steamrt4_platform_4.0.20261021.265997/files/lib/i386-linux-gnu/libcrypto.so.3 ~/.steam/steam/ubuntu12_32/
```
after that restart steam and SLSsteam should Load Properly Now.

## Second Solution (Opting into SteamRT3 and Swapping the libs From the Prerelease)


