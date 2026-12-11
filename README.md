# DeadlockHolo

English · [Русский](README.ru.md) · [日本語](README.ja.md)

Deadlock character mods by Amakitsune. Take aim with Botan’s rifle, fire carrots from Pekora’s bazooka or grapple with Bijou’s crystal hook. The collection covers 11 heroes.

[Download the mods](https://github.com/Amakitsune404/DeadlockHolo/releases/tag/v1.0.0)

## Hero replacements

Each replacement in the full collection has a character model, voice lines and hero UI. The VPK numbers match the files in the collection archive.

| Deadlock hero → hololive talent | What changes in game | VPK |
|---|---|---|
| **Vindicta → Shishiro Botan** | Botan carries a rifle inspired by hololive Alternative. Her twin tails and coat move with her. Throw a grenade to hear “Poi!” and look for the SSRB bomb on its ability icon. | 88, 91 |
| **Deadman Danny → Usada Pekora** | Pekora wears a carrot rocket pack and aims the Peko Bazooka through bunny-ear sights. Carrot Salvo fires carrots that stick in the ground as mines. Her laugh plays during the ultimate. | 89, 90 |
| **Drifter → Hoshimachi Suisei** | Suisei wears her maid outfit with an animated braid, ribbons and layered skirt. The claw gets new artwork in the HUD. A player caught in Drifter’s ultimate hears one of four ghostly laughs. | 82 |
| **Infernus → Takanashi Kiara** | Kiara fires golden phoenix flames edged in scarlet. Her ability icons show a phoenix and its feathers. Flame Dash becomes Phoenix Rush, and the ultimate is renamed Rebirth. | 83 |
| **Haze → Sakamata Chloe** | Chloe carries suppressed Uzis and throws an orca-fin knife with Sleep Dagger. Her ability effects turn scarlet, with dark smoke and dust. | 84 |
| **Silver → Ookami Mio** | Mio wears her queen outfit and carries a shotgun with dark red lacquer and gold tarot motifs. Her ultimate transforms her into a black wolf with a bow. | 85 |
| **Mina → Yozora Mel** | Mel keeps Mina’s umbrella. Golden effects accompany a swarm of little black bats with amber eyes, fangs and Mel’s red and blue star clips. The bats also appear during reloads. | 86 |
| **Yamato → Koseki Bijou** | Bijou wields the TOMATO katana. Her grapple sends a pointed crystal toward the target and trails a chain of crystal beads. Her footsteps chime. | 92, 93 |
| **Victor → Kureiji Ollie** | Ollie fires the Udin Launcher, a hand puppet whose mouth is the muzzle. Her third ability surrounds her with an acid-green aura. Her voice is packaged separately in VPK 95. | 94, 95 |
| **Paige → Shiori Novella** | Shiori carries custom books. Saved Bookmark summons talisman bookmarks in place of the shield and sword. Spoiler Alert drops a giant pair of purple scissors at the impact point. | 96, 97 |
| **Calico → Vestia Zeta** | Zeta’s first ability throws a white spy grenade with black bands and a red flash. Her third ability transforms her into a grey tabby matching the cat on her shoulder. | 99, 98 |

## Installation

**Winter build 27303976.** Close the game and back up `game/citadel/gameinfo.gi`. In `FileSystem > SearchPaths`, preserve the language paths and use the following block for addons, citadel and core. Adding only the addons line caused a startup error reading `user_keys_default`. Steam verification restores the stock configuration.

```
Game    citadel/addons
Mod     citadel
Write   citadel
Game    citadel
Mod     core
Write   core
Game    core
```

1. Close Deadlock. Extract `DeadlockHolo-collection.zip` for the whole collection. For Botan or Pekora alone, choose her `full` archive (skin, voice and names) or `skin_only` archive (skin and UI).
2. Open the game folder through Steam. Manual installation requires addon loading from `game/citadel/addons/`. Copy the selected VPKs there. Keep the numbered filenames for the collection. If a number is occupied, back up the conflicting mod first. For the standalone archives, give each selected VPK a free name such as `pak60_dir.vpk`.
3. Start the game and try the hero in the sandbox. To uninstall, close the game, remove the VPKs you added and restore any files you backed up.

Install the shared `pak87_dir.vpk` once with the collection. It contains localization, voice response rules and hero selection resources. For Botan or Pekora alone, use the files from her standalone archive. Name packs override each other. Mods that replace the same character model or voice can also conflict.

## Credits and verification

Mods by Amakitsune. Deadlock belongs to Valve. The hololive characters belong to their respective rights holders. This is a non-commercial fan project. The standalone Botan and Pekora archives include model credits, voice sources and disclosures for AI-generated artwork.

VPK entry checksums and ZIP integrity were verified. The collection uses locally installed packages.

On build 27303976, the game launched and Botan appeared with her rifle in the winter hideout. The other ten replacements have not been individually tested on this build.
