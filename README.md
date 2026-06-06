## Rumble Stars live_data files
* Collection of live_data files from Rumble Stars Production and Staging content servers

### What is live_data?
live_data is a single compressed JSON file (usually distributed as `live_data.z` over a CDN) that contains all of the game's clientside logic, parameters, translations, and settings.

If you are familiar with Supercell's `fingerprint.json` update system (like in Clash of Clans or Brawl Stars), this works very similarly [2]. The game still uses a `fingerprint.json` file to track resource hashes and verify file integrity [2]. However, instead of downloading dozens of individual `.csv` or `.json` files from the CDN, Frogmind bundles all of them into this single compressed JSON document [2]. On startup, the game just downloads this single file and unpacks all the update files at once [2].


### Disclaimer
This repository is for educational, research, and archival purposes only. All assets and files belong to Frogmind / Supercell.