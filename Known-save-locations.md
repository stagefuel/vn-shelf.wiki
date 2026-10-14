# Known save locations

Where games from common Japanese VN developers keep their saves. Auto-detect finds most of these,
and the list helps when you set a location by hand. `<title>` is usually the game's Japanese title.

| Developer / engine | Save location |
|---|---|
| light (Malie engine: Dies irae, 相州戦神館學園…) | `<appdata>/light/<title>` **and** `<savedgames>/light/<title>`: add both |
| age (rUGP: マブラヴ, 君が望む永遠…) | `<documents>/age/<name>` (holds `Vmreg/`) |
| 枕 / ケロQ (サクラノ詩/刻, 終ノ空) | `<appdata>/枕/<title>`, `<appdata>/ケロQ/<title>`; サクラノ詩 and 素晴らしき日々 HD (BGI) use `<game>/UserData` |
| みなとそふと (まじこい) | `<documents>/みなとそふと/<title>` or `<documents>/Minato Soft/<title>` |
| WillPlus releases (CROSS†CHANNEL…) | `<savedgames>/WillPlus/<title>` |
| AQUAPLUS / Leaf (うたわれるもの, WHITE ALBUM2) | `<documents>/AQUAPLUS/<title>/Save`, `<documents>/Leaf/<title>` |
| Nitroplus (装甲悪鬼村正, 刃鳴散らす) | `<appdata>/Nitroplus/<title or English name>` |
| GIGA (BALDR SKY) | `<documents>/GIGA/<title>/Save` |
| AliceSoft (Rance…) | `<game>/SaveData` or `<documents>/AliceSoft/<title>/SaveData` |
| Setoguchi Renya (SWAN SONG, MUSICUS!) | `<game>/savedata`, `<documents>/My Games/<title>` |
| BLACK SHEEP TOWN (Unity) | `<locallow>/MoralityLine/Bst` |
| Type-Moon (Fate/stay night [Réalta Nua]) | `<game>/faterealtanua_savedata` |

When a game isn't here and auto-detect finds nothing, pressing **Play** (VN Shelf finds the save folder while you play) almost always does. Please
[open an issue](https://github.com/stagefuel/vn-shelf/issues) with what it found, so it can be added.
