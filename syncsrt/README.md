# syncsrt

Et lite shell-verktøy for macOS som forskyver alle tidsstempler i en SRT-undertekstfil frem eller tilbake i tid, med automatisk sikkerhetskopi (`.bak`).

## Bruk

Forskyv undertekster slik at de vises **senere** (`-l` / `--later`) eller **tidligere** (`-e` / `--earlier`):

```sh
syncsrt -l 3.25 film.srt
syncsrt -e 0.5 film.srt
```

Justeringstiden angis i sekunder med inntil to desimaler (både punktum og komma godtas, f.eks. `3.25` eller `3,25`).

Som standard lages det en sikkerhetskopi (`film.srt.bak`, eller `.bak2`, `.bak3` hvis den allerede finnes) før filen oppdateres på stedet.

### Flagg

- `-l`, `--later <sek>` – Vis teksten senere (øker tidspunktene)
- `-e`, `--earlier <sek>` – Vis teksten tidligere (reduserer tidspunktene)
- `-o <utfil>` – Skriv resultatet til en ny fil uten å endre originalen
- `-h`, `--help` – Vis hjelpetekst

### Detaljer

- Bevarer antall desimaler etter komma i filen (1, 2 eller 3 sifre).
- Bevarer CRLF-linjeslutt, BOM og tegnkoding.
- Tider som ville blitt negative settes til `00:00:00,00` med en advarsel.

## Oppsett av symlink

Først, sørg for at skriptet er kjørbart:

```sh
chmod +x /sti/til/utils/syncsrt/syncsrt
```

### Alternativ 1: Symlink til `~/.local/bin` (anbefalt, krever ikke `sudo`)

```sh
mkdir -p ~/.local/bin
ln -sf /sti/til/utils/syncsrt/syncsrt ~/.local/bin/syncsrt
```

### Alternativ 2: Symlink til `/usr/local/bin`

```sh
sudo ln -sf /sti/til/utils/syncsrt/syncsrt /usr/local/bin/syncsrt
```
