# Lord's ASM for minecraft
Zestaw narzędzi do interpretowania, kompilowania i symulacji programów w języku asemblero-podobnym z możliwością wybierania customowych profilów by dopasować działanie zachowanie do procesora.
Główne funkcje:
* Emulowanie programów w konsoli
* Budowanie i kompilacja do binarki
* Proste debugowanie

# Budowa języka:
## synax komend
Komendy zapisuje się podając w oddzielnych linijkach pierw ich nazwę i po przecinku argumenty:
```
NAZWA arg1, arg2, arg3 
```
## Argumenty

Program na razie rozpoznaje 4 typy argumentów:
* Liczby ('stałe') - rozpoczynające się od dolara (np $0, $1, $2)
* Rejestry - sama liczba lub z przedrostkiem 'reg[]' (np 0 (rejestr 0), reg[10] (rejestr 10))
* Adresy pamięci - przedrostek 'ram' (np ram[10], ram[20])
* Znaczniki - odnośnik do odpowiedniej linijki programu

Adresy pamięci można zagnieżdżać z rejestrami: 
```
ram[reg[x]]
```
Wszystkie liczby można podawać w 3 formach:
* DEC - bez przedrostka przed liczbą
* HEX - z '0x' przed liczbą
* BIN - z '0b' przed liczbą
np:
```cpp
reg[0xF] // Rejestr 15
ram[reg[0b111] // Wskaźnik na komórkę ramu w rejestrze 7
0xFF // Wartość 255
ram[0xCC] // Komórka pamięci numer 204
```
## Komentarze
Podwójny ukośnik:
```cpp
//KOMENTARZ
KOD //KOMENTARZ
//KOMENTARZ KOMENTARZ
```
## Stałe
W programach można definiować stałe, działają jak definicje z c++:
```
#define NAZWA_STALEJ <OPCJONALNA_WARTOSC>
```
Jeżeli stałej została nadana wartość wszystkie następnie powtórzenia nazwy w programie zostaną zastąpione jej wartością
Stała bez wartości może zostać używa przy używaniu #ifdef, #else i #endif pozwalają one na wyłączanie/wyłączanie fragmentów kodu pod warunkiem zdefiniowania stałej:
```cpp
#define VAL0 ram[0xAC]
#define VAL1 ram[0xFA]
#define USE_VAL0

:CORE0
#ifdef USE_VAL0 //Jeżeli stała USE_VAL0 jest zdefiniowana użyj kodu niżej:
    mov VAL0, reg[1] //Po zbudowaniu: mov ram[0xAC], reg[1] (skopuj wartość z komórki pamięci 0xAC do rejestru 1)
#else //Jeżeli ta stała nie jest zdefiniowana użyj tego kodu:
    mov VAL1, reg[1] //Po zbudowaniu: mov ram[0xFA], reg[2] (skopuj wartość z komórki pamięci 0xFA do rejestru 1)
#endif
```
Wartości mogą zawierać spacje:
```
#define MOV mov reg[0b1101], ram[reg[0b1111]
```
## Makra
Makra działają podobnie stałych ale ich definicje mogą zawierać wiele linijek i mogą przyjmować parametry.
Definicje otwiera się `#macro NAZWA_MAKRA(<PARAMETR1>,<PARAMETR2>, ...)` (Słowo #macro + nazwa + parametry w nawiasach)
I zamyka się #endmacro
Na przykład:
```cpp
//definicja makra o nazwie SWAP
#macro SWAP(x, y)
    //Smart swap rejestrów używając xor
    xor reg[x], reg[y], reg[x]
    xor reg[x], reg[y], reg[y]
    xor reg[x], reg[y], reg[x]
#endmacro //Koniec makra

:CORE0
   mov $0, reg[1]
   mov $1, reg[2]
   SWAP(1,2) //Wywyłaj makro, przy budowaniu ta linijka zostanie zastąpiona całym makrem z zastąpionymi parametrami
```
## Skoki
Znaczniki skoków zaczynają się od ':' na przykład:
```
:znacznik
jmp znacznik //odwołanie do 'znacznik'
```
Błąd - nie można definować dwa razy tego samego znacznika!
```
:CORE0 //Wykonaj na rdzeniu 1
    :SKOCZ_TU
    //Stuff w pętli
    jmp SKOCZ_TU

    :SKOCZ_TU
```
Błąd - nie można definiować tego samego znacznika nawet na 2 rdzeniach (TODO)
```
:CORE0 //Wykonaj na rdzeniu 1
    :SKOCZ_TU
    //Stuff w pętli
:CORE1
    :SKOCZ_TU
    //Stuff w pętli
    jmp SKOCZ_TU
```

Błąd - Tak się nie robi!
```
:CORE0 //Wykonaj na rdzeniu 1
    :SKOCZ_TU
    //Stuff w pętli
:CORE1
    jmp SKOCZ_TU
```
## Debugowanie
W programach można użyć następujących komend, przy zapisywaniu są one ignorowane
* #regs     - Wyświetla rejestry w fromacie Core{} regs = [reg0 reg1 reg2 reg3 ...]
* #break    - Przerywanie
* #ram      - Wyświetla wszystkie komórki ram
* #ramslice[a:b] - Wyświetla komórki ram od a do b
* #log <LOG> - Wyświetla customowy log, zastąpi wszystkie znaczniki odpowiednimi wartościami

```
#log Jestem customowym logiem i wyswietlam rejestry: {Regs}, I długość stosu: {stack_len}
//Wyświetli w konsoli: Jestem customowym logiem i wyswietlam rejestry: {[0 0 0 0 0 0 0 0 0]}, I długość stosu: {0}
```
Możliwe znaczniki:
* {regs}
* {rom_stack}
* {rom_stack_len}
* {stack}
* {stack_len}
* {flags}
* {rom}
* {overflow}
* {sign}
* {zero}
* {partity}
#ram wyświetli zawartość pamięci w postaci (W tym przypadku każda komórka została zainicjowana z wartością równą swojemu adresowi tzn ram[0] = 0, ram[1] = 1 ect):
```
Ram =
 0x00:   0   1   2   3   4   5   6   7   8   9  10  11  12  13  14  15  ................
 0x10:  16  17  18  19  20   0   0   0   0   0   0   0   0   0   0   0  ................
 0x20:   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0  ................
 ...
```
Blok z prawej strony (kropki) to reprezentacja wartości z pamięci w postaci ASCII
"Hello World" Zaczynając od adresu 0 wyglądało by następująco:
```
Ram =
 0x00:  72 101 108 108 111  32  87 111 114 108 100   0   0   0   0   0  Hello World.....
 0x10:   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0  ................
 0x20:   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0  ................
```
Liczby o wartości poniżej 32 będą wyświetlane jako '.'
Wyświetlanie można customizować:
w 24 kolumnach:
```
Ram =
 0x00:   0   1   2   3   4   5   6   7   8   9  10  11  12  13  14  15  16  17  18  19  20   0   0   0  ........................
 0x18:   0   0   0   0   0   0   0   0  72 101 108 108 111  32  87 111 114 108 100   0   0   0   0   0  ........Hello World.....
 0x30:   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0  ........................
 0x48:   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0  ........................
 0x60:   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0  ........................
 0x78:   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0  ........................
 0x90:   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0  ........................
 0xa8:   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0  ........................
 0xc0:   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0  ........................
 0xd8:   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0  ........................
 0xe0:   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0  ........................
```
W 8 kolumnach, adres w dec i wartości w hex:
```
Ram =
 0x00: 00 01 02 03 04 05 06 07  ........
 0x08: 08 09 0a 0b 0c 0d 0e 0f  ........
 0x10: 10 11 12 13 14 00 00 00  ........
 0x18: 00 00 00 00 00 00 00 00  ........
 0x20: 48 65 6c 6c 6f 20 57 6f  Hello Wo
 0x28: 72 6c 64 00 00 00 00 00  rld.....
 ...
 0xd8: 00 00 00 00 00 00 00 00  ........
 0xe0: 00 00 00 00 00 00 00 00  ........
 0xe8: 00 00 00 00 00 00 00 00  ........
 0xf0: 00 00 00 00 00 00 00 00  ........
 0xf8: 00 00 00 00 00 00 00 00  ........
```
W 16 Kolumnach, przedzielonych na 2, z wartościami jako bin i bez podglądu ASCII:
```
Ram =
 0x00: 00000000 00000001 00000010 00000011  0x04: 00000100 00000101 00000110 00000111
 0x08: 00001000 00001001 00001010 00001011  0x0c: 00001100 00001101 00001110 00001111
 0x10: 00010000 00010001 00010010 00010011  0x14: 00010100 00000000 00000000 00000000
 0x18: 00000000 00000000 00000000 00000000  0x1c: 00000000 00000000 00000000 00000000
 0x20: 01001000 01100101 01101100 01101100  0x24: 01101111 00100000 01010111 01101111
 0x28: 01110010 01101100 01100100 00000000  0x2c: 00000000 00000000 00000000 00000000
 0x30: 00000000 00000000 00000000 00000000  0x34: 00000000 00000000 00000000 00000000
 0x38: 00000000 00000000 00000000 00000000  0x3c: 00000000 00000000 00000000 00000000
 0x40: 00000000 00000000 00000000 00000000  0x44: 00000000 00000000 00000000 00000000
 ...
 0xa0: 00000000 00000000 00000000 00000000  0xa4: 00000000 00000000 00000000 00000000
 0xa8: 00000000 00000000 00000000 00000000  0xac: 00000000 00000000 00000000 00000000
 0xb0: 00000000 00000000 00000000 00000000  0xb4: 00000000 00000000 00000000 00000000
 0xb8: 00000000 00000000 00000000 00000000  0xbc: 00000000 00000000 00000000 00000000
 0xc0: 00000000 00000000 00000000 00000000  0xc4: 00000000 00000000 00000000 00000000
 0xc8: 00000000 00000000 00000000 00000000  0xcc: 00000000 00000000 00000000 00000000
 0xd0: 00000000 00000000 00000000 00000000  0xd4: 00000000 00000000 00000000 00000000
 0xd8: 00000000 00000000 00000000 00000000  0xdc: 00000000 00000000 00000000 00000000
 0xe0: 00000000 00000000 00000000 00000000  0xe4: 00000000 00000000 00000000 00000000
 0xe8: 00000000 00000000 00000000 00000000  0xec: 00000000 00000000 00000000 00000000
 0xf0: 00000000 00000000 00000000 00000000  0xf4: 00000000 00000000 00000000 00000000
 0xf8: 00000000 00000000 00000000 00000000  0xfc: 00000000 00000000 00000000 00000000
```
## Datablocki
W programie można zdefiniować jakie dane mają się pojawić w pamięciprzed uruchomieniem procesora.
Datablocki definiuje się następująco:
```
#data ADRES_STARTOWY data1, data2, data3, data4, ...
#data ADRES_STARTOWY "STRING"
```
Podanie wielu liczb sprawi że zostaną one wpisanie do kolejnych adresów w pamięci
dla przykładu:
```
#data 0x00 1, 2, 3, 0xcc, 0xcc, 0xcc
#data 0x10 "Hello World"
```
Sprawi że pamięć zostanie zainicjowana jako:
```
 0x00:   1   2   3 204 204 204   0   0   0   0   0   0   0   0   0   0  ...ÌÌÌ..........
 0x10:  72 101 108 108 111  32  87 111 114 108 100   0   0   0   0   0  Hello World.....
 0x20:   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0  ................
 0x30:   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0  ................
 0x40:   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0  ................
 0x50:   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0  ................
 ...
```
