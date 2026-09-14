This guide details the process for integrating an emulation collection into Jellyfin for metadata management and direct playback.

---

## 1. Plugin Configuration
Before adding your media, you should configure the plugin to communicate with external game databases.

* Navigate to **Dashboard** and select **JellyEmu**.
* Locate and select the **Settings** tab.
* Input your **IGDB API Key** (Client ID and Client Secret).
* Input your **RAWG API Key**.
* Input your **SteamDBGrid API Key**.
* Save your changes. This ensures the metadata providers are authenticated and ready to fetch game data.

---

## 2. Library Creation
With the plugin configured, you can now create the library to house your ROMs.

* Go to **Dashboard** and select **Libraries**.
* Click **Add Media Library**.
* Select **Books** as the Content Type. Note: This specific type is required for the plugin to map game data correctly within the Jellyfin database.
* Assign a name such as **Video Games** and add the folder path where your ROMs are stored.
* Under the **Metadata Downloaders** section, ensure that **IGDB** and **RAWG** are checked/enabled.
* Finalize the library creation by clicking **OK**.
