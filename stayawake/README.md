# stayawake

Et lite shell-verktøy for macOS som bruker `caffeinate -i` til å hindre at systemet går i dvale, samtidig som det viser en nedtellingsklokke (`hh:mm`) i terminalen.

## Bruk

Uten tidsargumenter holdes systemet våkent helt til du avbryter med `Ctrl+C`, og tiden telles oppover (`hh:mm`):

```sh
stayawake
```

Med tidsargumenter vises en nedtelling (`hh:mm`):

```sh
stayawake -h 4
```

### Flagg

- `-h <timer>` – Antall timer (støtter desimaltall, f.eks. `-h 1.5`)
- `-m <minutter>` – Antall minutter (støtter desimaltall)
- `-s <sekunder>` – Antall sekunder
- `--help` – Vis hjelpetekst

Flaggene kan kombineres, for eksempel:

```sh
stayawake -h 1 -m 30
```

Trykk `Ctrl+C` når som helst for å avbryte. Da stoppes `caffeinate` umiddelbart slik at maskinen kan gå i dvale igjen.

## Oppsett av symlink

Først, sørg for at skriptet er kjørbart:

```sh
chmod +x /sti/til/utils/stayawake/stayawake
```

Velg deretter én av metodene under for å kunne kjøre `stayawake` fra hvor som helst.

### Alternativ 1: Symlink til `~/.local/bin` (anbefalt, krever ikke `sudo`)

```sh
mkdir -p ~/.local/bin
ln -sf /sti/til/utils/stayawake/stayawake ~/.local/bin/stayawake
```

Pass på at `~/.local/bin` ligger i `PATH` i `~/.zshrc`:

```sh
export PATH="$HOME/.local/bin:$PATH"
```

Last inn `~/.zshrc` på nytt:

```sh
source ~/.zshrc
```

### Alternativ 2: Symlink til `/usr/local/bin`

```sh
sudo ln -sf /sti/til/utils/stayawake/stayawake /usr/local/bin/stayawake
```
