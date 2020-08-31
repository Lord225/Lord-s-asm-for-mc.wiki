### Lord's ASM for minecraft
Zestaw narzędzi do interpretowania, kompilowania i symulacji programów w języku asemblero-podobnym z możliwością wybierania customowych profilów by dopasować działanie zachowanie do procesora.
Główne funkcje:
* Emulowanie programów w konsoli
* Budowanie i kompilacja do binarki
* Proste debugowanie

## Budowa języka:
Komendy zapisuje się podając w oddzielnych linijkach pierw ich nazwę i po przecinku argumenty:
```
NAZWA arg1, arg2, arg3 
```
Znaczniki skoków zaczynają się od ':' na przykład:
```
:znacznik
jmp znacznik //Skok do 'znacznik'
```

Program na razie rozpoznaje 4 typy argumentów:
* Liczby ('stałe') - rozpoczynające się od dolara (np $0, $1, $2)
* Rejestry - sama liczba lub z przedrostkiem 'reg[]' (np 0 (rejestr 0), reg[10] (rejestr 10))
* Adresy pamięci - przedrostek 'ram' (np ram[10], ram[20])
* Znaczniki - odnośnik do odpowiedniej linijki programu
Adresy pamięci można zagnieżdżać z rejestrami:
ram[reg[x]]
Wszystkie liczby można podawać w 3 formach:
* DEC - bez przedrostka przed liczbą
* HEX - z '0x' przed liczbą
* BIN - z '0b' przed liczbą
np:
0xFF  - 255
0b111 - 7

 