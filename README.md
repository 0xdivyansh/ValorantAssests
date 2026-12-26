# Valorant Assets

Map and model archives for the client, published as GitHub Release assets.

| Archive | Contents | Compressed | Unpacked |
|---|---|---|---|
| `maps.tar.zst` | 36 Valorant collision `.glb` + 20 CS2 `.tri` | 389 MB | 1.50 GB |
| `models.tar.zst` | agent + bot models | 545 MB | 626 MB |

Format: `tar` + `zstd`. Each archive unpacks to a single top-level
directory (`maps/` or `models/`).

Integrity is verified by the client against SHA-256 digests published in the
asset manifest; these files are not meant to be downloaded by hand.