# Testing & Verifisering

- **Ikke-interaktive bakgrunnsprosesser:** Når du tester skript som kjører på ubestemt tid (som `stayawake` uten argumenter) i bakgrunnen med `&`, **ikke bruk `kill -INT "$PID"`** – bakgrunnsprosesser i ikke-interaktive shell ignorerer `SIGINT` som standard og vil henge evig på `wait`.
- **Bruk i stedet:** `kill -TERM "$PID"` (eller en `timeout`-wrapper) for å avslutte prosessen rent under automatisert testing.
- **Tidsbegrensede tester:** Bruk alltid korte testtider (f.eks. `-s 2`) når du verifiserer modus med nedtelling.
