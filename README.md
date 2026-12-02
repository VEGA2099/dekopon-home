# dekopon-home

[Dekopon](https://github.com/PalindromicBreadLoaf/dekopon) (3DS emulator for the Switch, based on Azahar) with two additions:

1. **Add to HOME Menu** – in a game's options (`X` on the game), a shortcut with the game's box art (or its 3DS icon) is created on the HOME Menu. It starts Dekopon straight into the game and closes back to the HOME Menu when the game ends. Each shortcut has its own title ID, so Horizon OC / sys-clk can keep a profile per game.
2. **tico-dekopon's performance changes** – Vulkan from switch-dev's mesa-switch NVK, a second shader worker on core 3, anisotropic filtering off by default.

This repository holds only patches on top of upstream Dekopon (`patches/`) and the GitHub Actions workflow that builds the NRO. The build result is under **Actions → latest run → Artifacts → dekopon-home**.

## SteamGridDB artwork

To use SteamGridDB artwork for the shortcut icons, enter your own free SteamGridDB API key
(steamgriddb.com → Preferences → API) in the app: Library tools → **SteamGridDB API Key**,
or when the first shortcut asks for it. It is kept in `sdmc:/switch/dekopon/steamgriddb.txt`.
Without it, the GameTDB box art or the game's own 3DS icon is used. The key is never
stored in this repository.

## Install

Copy `switch/dekopon.nro` to `sdmc:/switch/dekopon.nro`. Everything else (ROMs, saves, settings) stays in `sdmc:/switch/dekopon/` as with upstream Dekopon. Shortcuts keep their launch settings in `sdmc:/switch/dekopon/forwarders/`.

Do not use the in-app updater: it would replace this build with upstream Dekopon.

## Credits and licences

- Dekopon by PalindromicBreadLoaf, based on Azahar – GPL-2.0-or-later.
- HOME Menu shortcut builder adapted from NaGaa95's [Vita3K-nx](https://github.com/NaGaa95/Vita3K-nx) (GPL-2.0), as also used by aks796's [Vista](https://github.com/aks796/Vista). The stub is derived from nx-hbloader (ISC, see `forwarder/hbl/LICENSE.md` in the patch).
- Performance patches from danfromtico's [tico-dekopon](https://github.com/danfromtico/tico-dekopon).

---

### Español

Dekopon con **"Agregar al menú HOME"** (opción `X` sobre el juego → *Add to HOME Menu*) y las mejoras de rendimiento de tico-dekopon. El `.nro` se descarga en **Actions → última ejecución → Artifacts**. Cópialo a `sdmc:/switch/dekopon.nro`. No uses el actualizador interno de Dekopon, porque lo reemplazaría por la versión oficial. Para portadas de SteamGridDB, escribe tu API key en la app (herramientas de la biblioteca → *SteamGridDB API Key*), o cuando el primer acceso te la pida.
