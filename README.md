# Sheru Bhai Life Simulator — Unity Data Asset Pack (extracted)

**Package:** `com.Skorax.SheruBhaiGame`  
**Split name:** `UnityDataAssetPack.config.astc`  
**versionCode:** 17  
**Type:** Android App Bundle / Play Asset Delivery style **Unity Data Asset Pack** (`android:hasCode="false"`)

This is **not** the main APK. There is no `classes.dex`, no Java/Kotlin source, and nothing for jadx to decompile. It is a signed Unity asset pack containing:

- `datapack.unity3d` — UnityFS bundle (engine **6000.3.23f1**)
- `resources.resource` / `sharedassets1.resource`

## Decoded AndroidManifest

```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest android:versionCode="17" configForSplit="UnityDataAssetPack"
  package="com.Skorax.SheruBhaiGame" split="UnityDataAssetPack.config.astc"
  xmlns:android="http://schemas.android.com/apk/res/android">
    <application android:hasCode="false" />
</manifest>
```

## Layout of this repo

| Path | Purpose |
|------|---------|
| `apktool-decoded/` | Output of `apktool d` (readable manifest + original META-INF) |
| `extracted/` | Raw files from the XAPK zip |
| `split-binaries/` | Large Unity assets split into ≤40 MB parts for GitHub |
| `docs/` | Inventory, SHA-256, string samples from the UnityFS |

## Reassemble the big Unity bundle

```bash
cd split-binaries
cat datapack.unity3d.*.part > datapack.unity3d
# optional verify size ≈ 172211853 bytes
```

## Tools used

- apktool 2.11.1 (manifest decode)
- OpenJDK 21
- strings / xxd for UnityFS header inspection

## Notes

- Original XAPK SHA-256 is in `docs/original_sha256.txt`.
- This pack is ASTC texture config (`config.astc`).
- For full game analysis you still need the base APK (code + native libs / IL2CPP metadata). This upload is only the asset pack that was provided.
