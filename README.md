
### 1. Generate the SSH Key

```bash
ssh-keygen -t ed25519 -C "raniv2057@gmail.com"
```

### 2. Add the Key to the SSH Agent


```bash
eval "$(ssh-agent -s)"
```

```bash
ssh-add ~/.ssh/id_ed25519
```

### 3. Add the Public Key to GitHub


```bash
cat ~/.ssh/id_ed25519.pub
```


### 4. Test the Connection


```bash
ssh -T git@github.com
```

### 5. Local Manifests

Each ROM has its own folder in `main`: `<rom>/device_manifest.xml`.
`build_roms.sh` picks it up automatically. To do it by hand (replace `lineage` with your ROM):

```bash
git clone git@github.com:ansh-m14x/topaz_manifest.git -b main .repo/topaz_manifest
mkdir -p .repo/local_manifests
cp .repo/topaz_manifest/lineage/device_manifest.xml .repo/local_manifests/
```

Folders: axion, clover, crdroid, derpfest, evolution, halcyon, infinity, lightning, lineage, lunaris, mist, penguin, pixelos, synkaeon.
