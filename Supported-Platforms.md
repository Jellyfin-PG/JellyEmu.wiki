# Supported Platforms

JellyEmu uses [RetroKit](https://github.com/Jellyfin-PG/RetroKit) for browser-based emulation across Libretro/EmulatorJS WASM cores and standalone web runtimes.

---

## All Platforms Supported by RetroKit

RetroKit registers cores for the following systems across consoles, handhelds, arcade boards, home computers, fantasy consoles, and standalone engines:

### Nintendo
| Platform | Cores |
| :--- | :--- |
| **NES** | Nestopia (`nestopia`), FCEUmm (`fceumm`), QuickNES (`quicknes`) |
| **SNES** | Snes9x (`snes9x`), Snes9x 2010 (`snes9x2010`), Snes9x 2005 (`snes9x2005`), Snes9x 2002 (`snes9x2002`) |
| **Nintendo 64** | Mupen64Plus-Next (`mupen64plus_next`), ParaLLEl N64 (`parallel_n64`) |
| **Game Boy / Color** | Gambatte (`gambatte`), Gearboy (`gearboy`), DoubleCherryGB (`DoubleCherryGB`), TGB Dual (`tgbdual`) |
| **Game Boy Advance** | mGBA (`mgba`), VBA Next (`vba_next`) |
| **Nintendo DS** | DeSmuME (`desmume`), melonDS (`melonds`) |
| **Nintendo 3DS** | Azahar (`azahar`) |
| **Virtual Boy** | Beetle VB (`mednafen_vb`) |
| **Game & Watch** | GW (`gw`) |

### Sega
| Platform | Cores |
| :--- | :--- |
| **Master System / Game Gear** | Gearsystem (`gearsystem`), SMS Plus (`smsplus`), Genesis Plus GX (`genesis_plus_gx`) |
| **Genesis / Mega Drive / Sega CD / 32X** | Genesis Plus GX (`genesis_plus_gx`), Genesis Plus GX Wide (`genesis_plus_gx_wide`), PicoDrive (`picodrive`), ClownMDEmu (`clownmdemu`) |
| **Sega Saturn** | Yabause (`yabause`) |

### Sony
| Platform | Cores |
| :--- | :--- |
| **PlayStation** | PCSX ReARMed (`pcsx_rearmed`), Beetle PSX HW (`mednafen_psx_hw`) |
| **PlayStation 2** | Play! (`play`) |
| **PSP** | PPSSPP (`ppsspp`) |

### Arcade & SNK
| Platform | Cores |
| :--- | :--- |
| **Arcade** | FinalBurn Neo (`fbneo`), MAME 2003-Plus (`mame2003_plus`), MAME 2003 (`mame2003`), MAME 2000 (`mame2000`), FB Alpha 2012 (`fbalpha2012`, `fbalpha2012_cps1`, `fbalpha2012_cps2`, `fbalpha2012_neogeo`), DICE (`dice`) |
| **Neo Geo CD** | NeoCD (`neocd`) |
| **Neo Geo Pocket / Color** | Beetle NeoPop (`mednafen_ngp`) |

### Atari
| Platform | Cores |
| :--- | :--- |
| **Atari 2600** | Stella 2014 (`stella2014`), Tia (`tia`) |
| **Atari 5200** | Atari 5200 (`a5200`) |
| **Atari 7800** | ProSystem (`prosystem`) |
| **Atari Lynx** | Handy (`handy`), Beetle Lynx (`mednafen_lynx`) |
| **Atari Jaguar** | Virtual Jaguar (`virtualjaguar`) |

### Other Consoles & Handhelds
| Platform | Cores |
| :--- | :--- |
| **3DO** | Opera (`opera`) |
| **PC Engine / TurboGrafx-16 / CD** | Beetle PCE FAST (`mednafen_pce_fast`), Geargrafx (`geargrafx`) |
| **PC-FX** | Mednafen PC-FX (`mednafen_pcfx`) |
| **WonderSwan / Color** | Beetle Wonderswan (`mednafen_wswan`) |
| **ColecoVision** | Gearcoleco (`gearcoleco`) |
| **Intellivision** | FreeIntv (`freeintv`) |
| **Magnavox Odyssey2** | O2EM (`o2em`) |
| **Fairchild Channel F** | FreeChaF (`freechaf`) |
| **Philips CD-i** | SAME CD-i (`same_cdi`) |
| **Vectrex** | Vecx (`vecx`) |
| **Arduboy** | Ardens (`ardens`), Arduous (`arduous`) |
| **Tamagotchi P1** | TamaLIBretro (`tamalibretro`) |

### Home Computers & Calculators
| Platform | Cores |
| :--- | :--- |
| **MS-DOS** | DOSBox Pure (`dosbox_pure`) |
| **Commodore Amiga** | PUAE (`puae`) |
| **Commodore 64 / 128 / VIC-20 / PLUS/4 / PET / SuperCPU** | VICE (`vice_x64sc`, `vice_x64`, `vice_x128`, `vice_xvic`, `vice_xplus4`, `vice_xpet`, `vice_xscpu64`) |
| **Macintosh II** | Mini vMac (`minivmac`) |
| **NEC PC-8800** | QUASI88 (`quasi88`) |
| **Sharp X1** | X Millennium (`x1`) |
| **Thomson MO/TO** | Theodore (`theodore`) |
| **Philips P2000T** | M2000 (`m2000`) |
| **Elektronika BK-0010** | BK (`bk`) |
| **Galaksija** | Galaksija (`galaksija`) |
| **Palm OS** | Mu (`mu`) |
| **TI-83** | Numero (`numero`) |

### Fantasy Consoles, Web Runtimes & Game Engines
| Platform / Engine | Cores |
| :--- | :--- |
| **PICO-8** | Official Lexaloffle (`pico8`), Retro8 (`retro8`) |
| **TIC-80** | TIC-80 (`tic80`) |
| **WASM-4** | WASM-4 (`wasm4`) |
| **LowRes NX** | LowRes NX (`lowresnx`) |
| **MicroW8** | MicroW8 (`uw8`) |
| **Uzebox** | Uzem (`uzem`) |
| **VaporSpec** | VaporSpec (`vaporspec`) |
| **CHIP-8** | JAXE (`jaxe`) |
| **Adobe Flash** | Ruffle (`ruffle`) |
| **LÖVE / ChaiLove / Lutro** | love.js (`love`), ChaiLove (`chailove`), Lutro (`lutro`) |
| **ScummVM** | ScummVM (`scummvm`) |
| **Doom / Quake / Quake II / Wolfenstein 3D** | PrBoom (`prboom`), TyrQuake (`tyrquake`), vitaQuake 2 (`vitaquake2`, `vitaquake2-rogue`, `vitaquake2-xatrix`, `vitaquake2-zaero`), ECWolf (`ecwolf`) |
| **Standalone / Homebrew** | 2048 (`2048`), Anarch (`anarch`), Cave Story / NXEngine (`nxengine`), Craft (`craft`), GAM4980 (`gam4980`), Game Music Emu (`gme`), Gong Pong (`gong`), Mr.Boom (`mrboom`), PocketCDG (`pocketcdg`), Rick Dangerous / XRick (`xrick`) |

---

## JellyEmu Pre-Configured Platforms (`PlatformCoreRegistry`)

In JellyEmu's Jellyfin UI (**JellyEmu Settings → System Cores**), the following **30 platforms** are pre-mapped with selectable core options:

- **Nintendo:** NES, SNES, N64, Game Boy, Game Boy Color, Game Boy Advance, Nintendo DS, Nintendo 3DS, Virtual Boy
- **Sega:** Master System, Game Gear, Sega Genesis, Sega CD, Sega 32X, Sega Saturn
- **Sony:** PlayStation, PlayStation 2, PSP
- **Arcade:** Arcade, MAME 2003
- **Atari:** Atari 2600, Atari 5200, Atari 7800, Atari Lynx, Atari Jaguar
- **Computers & Other:** 3DO, DOS, Commodore Amiga, Commodore 64, PICO-8
