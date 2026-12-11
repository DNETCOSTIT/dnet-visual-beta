# Zasady projektu

## Platformy: jedna wersja, wszystkie platformy jednocześnie

Zasada firmy DNET. Obowiązuje w każdym projekcie.

- **Jeden kod, jedna gałąź, jeden numer wersji** dla wszystkich platform, na które projekt jest wydawany:
  Windows i macOS, a iOS, Android i web tam, gdzie projekt je ma. Nie zakładamy gałęzi „tylko Mac”
  ani „tylko Windows”, bo się rozjeżdżają.
- **Podział między platformami jest w kodzie i w wydaniach, a nie w historii gita:**
  - kod zależny od systemu jest w osobnych plikach dla każdej platformy, za wspólnym interfejsem
    (np. `platform/windows/…`, `platform/macos/…`). Kod wspólny woła interfejs i nie ma rozsianych
    po funkcjach warunków na system (`#[cfg(windows)]`, `process.platform === "win32"` i podobnych);
  - konfiguracja wspólna jest w jednym pliku, a różnice w plikach dla poszczególnych platform
    (np. w Tauri: `tauri.conf.json` oraz `tauri.windows.conf.json` / `tauri.macos.conf.json`);
  - każda platforma ma swoje pliki wydania (instalator Windows, `.app` / `.dmg` …), ale zbudowane
    **z tego samego commitu i z tym samym numerem wersji**.
- **Każda funkcja trafia na wszystkie platformy w tym samym wydaniu.** Jeśli na którejś się nie da,
  dopisujemy ją do tabeli zgodności `docs/PLATFORMY.md`: co nie działa, dlaczego i kiedy będzie.
  Nigdy po cichu.
- **Odbiór wersji = build i test na każdej platformie.** Wyniki pomiarów trafiają do opisu commitu
  albo PR. Liczby tylko zmierzone.
- **Numer wersji zmieniamy w jednym commicie, we wszystkich plikach naraz** (np. `package.json`,
  `Cargo.toml`, `Cargo.lock`, `tauri.conf.json`).
- **Aktualizacje:** jeden kanał z wpisami dla wszystkich platform (np. jeden `latest.json`).
  Publikujemy go dopiero wtedy, gdy pliki każdej platformy są zbudowane i podpisane.
