# Lord's ASM for minecraft
Zestaw narzędzi do interpretowania, kompilowania i symulacji programów w języku asemblero-podobnym z możliwością wybierania customowych profilów by dopasować działanie zachowanie do procesora.
Główne funkcje:
* Emulowanie programów w konsoli
* Budowanie i kompilacja do binarki
* Proste debugowanie

# Przykłady Uruchomienia
Prawdopodobnie będziesz chciał to uruchomić w jeden z następujących sposobów:

Uruchom i zapisz.
```
python compile.py --run --comments --save bin 
```
Uruchom ze wszystkimi narzędziami do debugowwania
```
python compile.py --run --const DEBUG --logs
```
Skompiluj inny plik niż domylśny, zapisz z inną nazwą
```
python compile.py --file src/nazwa_pliku.lor --outfile compiled/output.txt --save bin
```
Zapisz jako pythonowy dict
```
python compile.py --save py --onefile
```

# [Składnia](https://github.com/Lord225/Lord-s-asm-for-mc/wiki/Synax)
Składnia kompilowana przez program jest opisana [tutaj](https://github.com/Lord225/Lord-s-asm-for-mc/wiki/Synax)

# [Ustawienia](https://github.com/Lord225/Lord-s-asm-for-mc/wiki/Settings)
Sposoby uruchamiania, ustawienia są opisane [tutaj](https://github.com/Lord225/Lord-s-asm-for-mc/wiki/Settings)

# [Instalacja Wtyczki](https://github.com/Lord225/Lord-s-asm-for-mc/wiki/Synax-Highlight-(VS-Code-Install))
Instalacja wtyczki do rozszerzenia `.lor` jest opisana [tutaj](https://github.com/Lord225/Lord-s-asm-for-mc/wiki/Synax-Highlight-(VS-Code-Install))

# [Błędy](https://github.com/Lord225/Lord-s-asm-for-mc/wiki/Errors)
Składnia kompilowana przez program jest opisana [tutaj](https://github.com/Lord225/Lord-s-asm-for-mc/wiki/Errors)

# [Tworzenie Profili](https://github.com/Lord225/Lord-s-asm-for-mc/wiki/Tworzenie-profili)
Struktura plików `.json` i emulatorów jest opisana [tutaj](https://github.com/Lord225/Lord-s-asm-for-mc/wiki/Tworzenie-profili)