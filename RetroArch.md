# JellyEmu RetroArch Buildbot Setup

JellyEmu can act as a Buildbot Assets Server for RetroArch. This allows RetroArch's Online Updater to download content and core system files from JellyEmu.

## 1. Open JellyEmu Configuration

Open the JellyEmu configuration page.

Go to the **API Doc** tab and find the **Buildbot Assets URL**.

The URL is based on the URL you use to access your Jellyfin web instance.

For example, if your Jellyfin web instance is:

```text
http://localhost:8096
```

The JellyEmu Buildbot Assets URL is:

```text
http://localhost:8096/jellyemu/retroarch/
```

If your Jellyfin web instance is:

```text
http://192.168.1.100:8096
```

The Buildbot Assets URL would be:

```text
http://192.168.1.100:8096/jellyemu/retroarch/
```

If you access Jellyfin through a domain or reverse proxy, use that URL as the base.

For example:

```text
https://jellyfin.example.com
```

becomes:

```text
https://jellyfin.example.com/jellyemu/retroarch/
```

## 2. Copy the Buildbot Assets URL

Copy the Buildbot Assets URL shown in the JellyEmu **API Doc** tab.

Make sure the URL ends with:

```text
/jellyemu/retroarch/
```

## 3. Configure RetroArch

Open RetroArch and go to:

**Settings → Network → Updater**

Find:

**Buildbot Assets URL**

Replace the existing URL with your JellyEmu Buildbot Assets URL.

For example:

```text
http://192.168.1.100:8096/jellyemu/retroarch/
```

Save the setting.

## 4. Use the Online Updater

Go to:

**Main Menu → Online Updater**

The following options can now use JellyEmu's content:

* **Content Downloader**
* **Core System Files Downloader**

Download the content you need normally.

## 5. Verify the Setup

Try downloading content through RetroArch's Online Updater.

If the download completes successfully, RetroArch is using JellyEmu as its Buildbot Assets Server.

## Important

If RetroArch is running on a different device than Jellyfin, do not use `localhost`.

For example, this will only work when RetroArch and Jellyfin are running on the same device:

```text
http://localhost:8096/jellyemu/retroarch/
```

For another device, use the address you normally use to access your Jellyfin web instance from that device.

For example:

```text
http://192.168.1.100:8096/jellyemu/retroarch/
```
