# File inventory

## Original package
- SheruBhaiGame.xapk (from Google Drive) — Unity Data Asset Pack split
- SHA-256: see original_sha256.txt

## Decoded AndroidManifest
```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest android:versionCode="17" configForSplit="UnityDataAssetPack" package="com.Skorax.SheruBhaiGame" split="UnityDataAssetPack.config.astc"
  xmlns:android="http://schemas.android.com/apk/res/android">
    <application android:hasCode="false" />
</manifest>
```

## Contents of the XAPK
| Path | Size | Notes |
|------|------|-------|
| AndroidManifest.xml | 784 B | Binary AXML → decoded above |
| assets/bin/Data/datapack.unity3d | ~165 MB | UnityFS 6000.3.23f1 asset bundle |
| assets/bin/Data/resources.resource | ~2.9 MB | Unity resources |
| assets/bin/Data/sharedassets1.resource | ~6.4 MB | Shared assets |
| stamp-cert-sha256 | 32 B | Cert stamp |
| META-INF/* | — | BNDLTOOL signing |

## Split parts (for GitHub <100 MB limit)
- `split-binaries/datapack.unity3d.00.part` … `.04.part` (40 MB chunks)
- Reassemble: `cat datapack.unity3d.*.part > datapack.unity3d`
