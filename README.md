# LineageOS-priv_keys-template

# Usage

```bash
git clone https://github.com/ectowy/vendor_lineage-priv_keys.git vendor/lineage-priv/keys
```
## Put this in your lineage_codename.mk

```bash
nano device/nothing/Tetris/lineage_Tetris.mk
```

```bash
-include vendor/lineage-priv/keys/keys.mk
```
### Then

```bash
cd vendor/lineage-priv/keys
```

```
./keys.sh
```
