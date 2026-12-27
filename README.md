# sejf

Program w języku [Blood](https://github.com/anomalyco/blood) (0.0.25), który pilnuje porządku w sejfie Obsidian: martwe linki, osierocone notatki, brak tagów, pauzy, numery PESEL i kont. Zakłada też notatkę dzienną z szablonu.

```sh
sejf lint --changed      # po edycji notatek
sejf lint                # cały sejf
sejf lint --fix          # podgląd zamiany pauz, zapis dopiero z --write
sejf dzis                # dzisiejsza notatka
sejf --help
```

## Budowanie

Potrzebny jest Blood 0.0.25 i Clang 16+.

```sh
blood check && blood lint && blood test
blood build sejf.main -o build/sejf      # na Windows: build/sejf.exe
install build/sejf ~/.local/bin/sejf
```

## Wyjątki

Plik `.agents/sejf-wyjatki.txt` obok folderu sejfu. W linii nazwa reguły (`*` to wszystkie) i wzorzec ścieżki, w którym `*` obejmuje też podfoldery:

```
orphan_note  *learning-records/*
```

Nazwy reguł są w `rules.blood` i w wyniku `--json`.

## Ograniczenia

- `--changed` obejmuje zmiany niezacommitowane i commity z ostatnich 24 godzin.
- Link z błędnym folderem przechodzi, jeśli notatka o tej nazwie istnieje gdzie indziej.
- Numery kont są sprawdzane tylko w polskim formacie.
- `--fix` nie rusza pauz w linkach, adresach i kodzie ani na początku linii.
