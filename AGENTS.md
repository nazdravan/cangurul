# AGENTS.md

Cangurul 3: rescrierea în Rust a programului „Cangurul” (versiunea 2), executant pentru
învățarea algoritmilor. Limba proiectului: română (commituri, comentarii, documentație).

## Comenzi

```sh
cargo test                                   # limbajul, exemplele originale, interfața, licențele
cargo clippy --all-targets -- -D warnings    # ca în CI
python3 -m unittest discover -s site/tests   # pagina de prezentare
node --test 'site/tests/*.test.mjs'
CANGURUL_SHOTS=docs/assets cargo test site_screenshots   # capturile din README/site
CANGURUL_DEMO=<dosar cu voice.json și voice.mp3> cargo test --release demo -- --ignored --nocapture
python3 assets/art/make.py                   # sprite-urile, logo-ul, iconițele
```

## Ce trebuie știut

- Codul: `src/lang.rs` (lexer, parser tolerant la erori, compilator), `src/check.rs` (avertismente,
  sugestii), `src/vm.rs` (execuția pe pași), `src/world.rs` (câmpul), `src/app.rs` (interfața),
  `src/i18n.rs` (textele RO/RU/EN).
- Compatibilitatea cu versiunea veche e regula principală: fișierele `.cng` vechi (Windows-1250 sau
  Windows-1251) se deschid și rulează fără modificări. Testele `vm::tests::original_examples_run` și
  `check::tests::original_examples_are_clean` rulează exemplele din `examples/`.
- Deciziile luate unde originalul nu era documentat (câmpul 20 × 20, `E_LINIE` adevărat la margine,
  o singură comandă după `DACĂ` / `ALTFEL`) sunt descrise în README; nu le schimba fără motiv.
- Glifele din etichete trebuie să existe în fonturi (egui panichează altfel; testele de UI prind asta).
- `UpgradeCode` din `packaging/windows/cangurul.wxs` nu se schimbă niciodată și nu se copiază în
  alt program: după el, o versiune nouă o înlocuiește pe cea veche.
- Build-ul pentru Windows 7 se face fără feature-ul `accessibility` (cere Windows 8+).
- Versiunea e doar în `Cargo.toml` (`packaging/version.sh set <versiune>`); un push pe `main` cu
  o versiune nepublicată face release-ul (`docs/releasing.md`).

## Git

- Commituri în română, propoziții simple.
- `main` e protejat pe GitHub printr-un ruleset („Protect main”): push-ul direct, force-push-ul și
  ștergerea lui sunt respinse (`GH013: Repository rule violations found`). Orice modificare merge
  doar prin PR, de pe un branch separat (`git switch -c <tip>/<nume>`, `gh pr create --base main`).
  Nu împinge direct pe `main` și nu propune `--force`.
