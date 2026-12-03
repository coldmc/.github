<div align="center">
  <img src="https://home.coldmc.com/assets/logo/coldmc-512.png" alt="ColdMC" width="88" />
  <h1>ColdMC</h1>
  <p><strong>A custom Minecraft Java MMORPG server at <code>coldmc.com</code></strong></p>
  <p>
    Classes, races, elemental magic, custom gear, nine realms, dungeons, and summonable bosses — built for Java 1.21.11 with no client mods required.
  </p>
  <p>
    <a href="https://coldmc.com">Website</a> ·
    <a href="https://wiki.coldmc.com">Wiki</a> ·
    <a href="https://discord.coldmc.com">Discord</a> ·
    <a href="https://shop.coldmc.com">Shop</a> ·
    <a href="https://vote.coldmc.com">Vote</a> ·
    <a href="https://forum.coldmc.com">Forums</a>
  </p>
</div>

---

## About ColdMC

ColdMC is a custom survival and MMORPG network on Minecraft Java Edition. Players pick a profile, choose from 3 base classes and 9 subclasses, progress through 12 races, craft custom items and gear sets, explore nine Norse-inspired realms, and challenge summonable bosses — all delivered through a server resource pack.

- **Server IP:** `coldmc.com` (Java 1.21.11; supports versions 1.7+)
- **Community & Socials:** [Discord](https://discord.coldmc.com) · [Instagram](https://www.instagram.com/coldmcserver/) · [Reddit](https://www.reddit.com/r/coldmc/) · [Forums](https://forum.coldmc.com)

## Public Repositories

This organization hosts the public source code for ColdMC's custom server plugins and extensions.

| Repository | Description |
| --- | --- |
| [`coldmc-kitpvp`](https://github.com/coldmc/coldmc-kitpvp) | Custom Kit PvP arena plugin: tiered kits, rarities, kit shop, soup, duels, challenges, and kit abilities. |
| [`coldmc-prison`](https://github.com/coldmc/coldmc-prison) | Prison mines plugin for Paper 1.21.11: schematic pasting, weighted vanilla and Nexo block refills, mining XP, and dungeon mobs/bosses. |
| [`coldmc-vaultbridge`](https://github.com/coldmc/coldmc-vaultbridge) | Core integration plugin bridging Vault, Towny, MMOProfiles, Nexo, and CoreTools (chat prefixes, town/nation banks, eras, mastery, custom station recipes, and reward holds). |
| [`coldmc-coretoolsextension`](https://github.com/coldmc/coldmc-coretoolsextension) | Typewriter extension binding quest facts and PremiumAdvancements progress to individual MMOProfiles character profiles. |
| [`coldmc-coldplayersplus`](https://github.com/coldmc/coldmc-coldplayersplus) | ColdMC's additions for simulated players: auto-join rotation, alias controls, Kit PvP bot combat, and offline model training tools. |

## Building & Licensing

- **Platform:** Paper 1.21.11 (compiled targeting Java 21).
- **Building:** Standalone plugins build with `./build.sh` against the server's plugin API jars (set `COLDMC_SERVER` to your local server directory). See each repository's `README.md` for plugin-specific setup.
- **License:** ColdMC's public repositories are licensed under the MIT License (see each repository's `LICENSE`). `coldmc-coldplayersplus` publishes ColdMC's own additions only and excludes third-party plugin code.
