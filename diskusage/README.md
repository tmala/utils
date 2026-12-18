# diskusage

Et shell-verktøy for macOS som gjør det samme som `du -sh * 2>/dev/null | sort -hr | head -50`, men som viser en levende fremdriftsindikator med spinner og hvilken mappe som skannes underveis.

## Bruk

Kjør i gjeldende mappe (viser topp 50):

```sh
diskusage
```

Eller angi antall, inkluder skjulte filer, eller oppgi en annen sti:

```sh
diskusage -n 20
diskusage -a ~/Projects
```

### Flagg

- `-n <antall>` – Maks antall linjer som vises (standard: `50`)
- `-a` – Inkluder skjulte filer og mapper (dotfiles)
- `--help` – Vis hjelpetekst

Under skanning vises fremdrift på `stderr` (f.eks. `⠋ [3/18] Skanner node_modules (4s)...`), slik at `stdout` forblir ren hvis du vil sende resultatet videre i en pipe.

## Oppsett av symlink

Først, sørg for at skriptet er kjørbart:

```sh
chmod +x /sti/til/utils/diskusage/diskusage
```

### Alternativ 1: Symlink til `~/.local/bin` (anbefalt, krever ikke `sudo`)

```sh
mkdir -p ~/.local/bin
ln -sf /sti/til/utils/diskusage/diskusage ~/.local/bin/diskusage
```

### Alternativ 2: Symlink til `/usr/local/bin`

```sh
sudo ln -sf /sti/til/utils/diskusage/diskusage /usr/local/bin/diskusage
```
