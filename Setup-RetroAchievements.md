# RetroAchievements Setup Guide

JellyEmu supports [RetroAchievements](https://retroachievements.org) so you can view game achievement lists, track progress, and unlock achievements directly while playing in your browser.

---

## Prerequisites

- A free account on [retroachievements.org](https://retroachievements.org).
- Properly named/standard ROM files (such as No-Intro or Redump sets) so Jellyfin's metadata scan can match your ROM's MD5 hash to a RetroAchievements game ID.

---

## Step-by-Step Setup

### 1. Copy Your RetroAchievements Web API Key
1. Sign in to [retroachievements.org](https://retroachievements.org).
2. Go to **Settings → Keys**.
3. Copy your **Web API Key**.

### 2. Open JellyEmu Settings in Jellyfin
1. Open Jellyfin and go to your user menu / settings sidebar.
2. Select **JellyEmu Settings** (or navigate directly to `#/jellyemu-settings`).
3. Click the **RetroAchievements** tab.

### 3. Enter and Verify Your Credentials
1. Enter your **RA Username** (your RetroAchievements.org username).
2. Paste your **Web API Key / Token**.
3. Click **Save**.
4. Click **Test Connection** to confirm Jellyfin can authenticate with RetroAchievements.org.

### 4. Generate Your In-Game Connect Token
RetroAchievements requires a **Connect Token** to fetch achievement memory logic and award unlocks during gameplay.

1. In the **In-Game Unlock Connect Token** section, enter your **RA Account Password** (stored encrypted on your Jellyfin server so JellyEmu can generate and refresh your token).
2. Click **Generate Connect Token**.
3. Wait for the status badge to change from **Not Generated** to **Token Active**.

> [!TIP]
> If your Connect Token ever expires or stops unlocking achievements, return to **JellyEmu Settings → RetroAchievements** and click **Refresh Connect Token**.

---

## Supported Providers & Provider IDs

JellyEmu resolves RetroAchievements game IDs using the following Jellyfin metadata providers and External Provider IDs:

| Provider / Source | Provider ID (`Key`) | Purpose & Behavior |
| :--- | :--- | :--- |
| **RetroAchievements** (`RetroAchievementGameExternalId`) | `RetroAchievements` | Direct RetroAchievements Game ID (links to `https://retroachievements.org/game/{id}`). Used first if present on the item. |
| **Local ROM Provider** (`LocalRomProvider` / `LocalRomExternalId`) | `MD5` | Computes the ROM file's `MD5` hash locally. If `RetroAchievements` is not set, JellyEmu queries `retroachievements.org` with this `MD5` to resolve and save the `RetroAchievements` Game ID. |
| **Hasheous Metadata Provider** (`HasheousProvider`) | `Hasheous`, `MD5`, `RetroAchievements` | Looks up the ROM by `Hasheous` ID or `MD5` hash and automatically populates `Hasheous`, `MD5`, and `RetroAchievements` (when Hasheous has a RetroAchievements match). |

> [!TIP]
> You can also set or override `RetroAchievements` or `MD5` manually in Jellyfin under **Edit Metadata → External IDs**. Make sure **Local ROM Provider** and/or **Hasheous Metadata Provider** are enabled in your Jellyfin library settings for automatic matching.

---

## Supported Systems for RetroAchievements

In-game RetroAchievements requires a Libretro WASM core compiled with memory exports enabled (published in RetroKit's `cores-latest` release across both the 2D and 3D core build workflows). The following JellyEmu platforms and cores support RetroAchievements:

| Category | Supported Systems & Cores |
| :--- | :--- |
| **Nintendo** | **NES** (`nestopia`, `fceumm`), **SNES** (`snes9x`), **N64** (`mupen64plus_next`, `parallel_n64`), **Game Boy** (`gambatte`, `mgba`), **Game Boy Color** (`gambatte`, `mgba`), **Game Boy Advance** (`mgba`), **Nintendo DS** (`desmume`, `melonds`), **Virtual Boy** (`mednafen_vb`) |
| **Sega** | **Master System** (`genesis_plus_gx`, `smsplus`), **Game Gear** (`genesis_plus_gx`, `smsplus`), **Sega Genesis** (`genesis_plus_gx`, `picodrive`), **Sega CD** (`genesis_plus_gx`, `picodrive`), **Sega 32X** (`picodrive`), **Sega Saturn** (`yabause`) |
| **Sony** | **PlayStation** (`pcsx_rearmed`, `mednafen_psx_hw`), **PSP** (`ppsspp`) |
| **Arcade** | **Arcade** (`fbneo`, `mame2003_plus`), **MAME 2003** (`mame2003_plus`, `mame2003`, `fbneo`) |
| **Atari** | **Atari 2600** (`stella2014`), **Atari 5200** (`a5200`), **Atari 7800** (`prosystem`), **Atari Lynx** (`handy`) |
| **Other** | **3DO** (`opera`) |

> [!NOTE]
> Availability of achievement sets for a specific title depends on [retroachievements.org](https://retroachievements.org) hosting a set for that game and ROM hash. RetroKit's `cores-latest` release also includes `mednafen_pce_fast`, `mednafen_wswan`, `mednafen_ngp`, `mednafen_pcfx`, and `gearcoleco` with memory exports enabled.

---

## Troubleshooting

- **"Game does not support RetroAchievements" or no achievements shown:**
  - Verify your ROM matches a recognized hash on RetroAchievements.org (unrecognized hacks, trimmed ROMs, or bad dumps may not match).
  - Run a metadata refresh on the game in Jellyfin so the `MD5` / `RetroAchievements` provider IDs are populated.
- **Achievements appear in the list, but don't unlock in-game:**
  - Make sure **Token Active** is shown under **In-Game Unlock Connect Token** in **JellyEmu Settings → RetroAchievements**.
  - Confirm you are using one of the supported cores listed above (from RetroKit's `cores-latest` memory-exports release).
