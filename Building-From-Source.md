# Building from source

> Applies to all versions.

The content of the pack lives in `resourcepack/` (with `pack.mcmeta` and one `assets/<namespace>/lang/es_es.json` per mod). The build script validates every JSON file and zips the folder with `pack.mcmeta` at the root, so the zip loads directly:

```bash
python build_pack.py
# → build/EnchantVenture_Pack-<version>.zip
```

The version comes from `version.txt`. The source is on the `minecraft/26.2/resourcepack/main` branch of [codex-skd/enchantventure-pack](https://github.com/codex-skd/enchantventure-pack).
