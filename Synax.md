# Budowa języka:
## Synax komend
Komendy zapisuje się podając w oddzielnych linijkach pierw ich nazwę i po przecinku argumenty:
```
NAZWA arg1, arg2, arg3 
```
Każdy procesor definiuje swoje komendy, dlatego w zależności od architektury komendy mogą zachowywać się różnie (lub przyjmować argumenty w innej kolejności/inaczej je interpretować)

Przykładowe komendy:
```
mov reg[0], reg[1]
add 1, reg[3]
jmp JUMP_HERE
mov reg[0], ram[reg[1]]
```
## Argumenty

Domyślnie istnieją 5 typy argumentów 
* Liczby ('stałe') - sama wartość (np `0`, `69`, `0xFF`)
* Rejestry - `reg[]` (`reg[10]` (rejestr 10))
* Adresy pamięci - `ram[]` (np `ram[10]`, `ram[20]`)
* Pośredni adres pamięci - `ram[reg[]]` (np `ram[reg[0]]`, `ram[reg[1]]`)
* Znaczniki - odnośnik do odpowiedniej linijki programu, bez dwukropków, sama nazwa np `SKOCZ_TU`, `OUTER_LABEL`

Indeksy w argumentach zawsze są podawane w nawiasach kwadratowych `[` i `]`

Wszystkie liczby można podawać w 3 formach:
* DEC - bez przedrostka przed liczbą - (np `10` liczba 10)
* HEX - z `0x` przed liczbą - (np `0xFF` liczba 255)
* BIN - z `0b` przed liczbą - (np `0b1100` liczba 12)
np:
```cpp
reg[0xF] // Rejestr 15
ram[reg[0b111] // Wskaźnik na komórkę ramu w rejestrze 7
0xFF // Wartość 255
ram[0xcc] // Komórka pamięci numer 204
```
Wszystkie komendy są rozpoznawane według ich nazwy i typów argumentów. Nie można zdefiniować dwóch takich samych komend (zawierających takie same argumenty i nazwy)

Przykładowo program może zawierać wiele różnych wersji komendy `mov` tak długo jak każda z tych komend posiada różne typy argumentów:
```
//Trzy różne komendy posiadające takie same nazwy
mov val, reg[]
mov reg[], reg[]
mov ram[reg[]], reg[]
```
To samo tyczy się argumentów:
```
//Takie same argumenty, różne nazwy
add reg[], reg[]
sub reg[], reg[]
```
Komedy są szukane według tej zasady. Więc błąd 'cannot match' oznacza że nie występuje określona kombinacja nazwy i argumentów w definicji procesora.
## Komentarze
Komentarze to podwójne ukośniki:
```cpp
//KOMENTARZ
KOD //KOMENTARZ
//KOMENTARZ KOMENTARZ
```
## Struktura Programu
Podstawowa struktura programu wygląda następująco:
```
[PROFILE profile_name.json]

:CORE0
[...]
:CORE1
[...]
```
Pierwsza linijka to ustawienia charakterystyczne dla pliku ale zazwyczaj podaje się tam nazwę profilu architektury dla którego został stworzony program. Więcej o tym w zakładce USTAWIENIA.

Następnie należy zaznaczyć punkt wejścia dla każdego podprogramu/rdzenia (poprzez odpowiedni znacznik poprzedzony ':'). Dalej programista ma wolną rękę. 
## Stałe
W programach można definiować stałe, działają jak definicje z c++:
```cpp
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
Wartości mogą zawierać spacje
```cpp
#define MOV mov reg[0b1101], ram[reg[0b1111]
```
należy uważać z nazwnictwem:
```cpp
#define reg reg[10]
//zastąpi wszystkie wystąpienia 'reg' na reg[10] np:
mov reg[0], reg[1] 
//zostanie zastąpione na
mov reg[10][0], reg[10][0] (błąd)
```
Każde `#ifdef` trzeba zamknąć `#endif`.
`#ifdef`, `#else`, `#endif` można zagnieżdżać ze sobą:
```cpp
#ifdef DEBUG_0
   //Ten fragment kodu zostanie użyty jeżeli DEBUG_0 jest zdefiniowany.
   #ifdef DEBUG_2
      //Ten fragment kodu zostanie użyty jeżeli DEBUG_0 i DEBUG_2 jest zdefiniowany.
   #endif
#else 
   //Ten fragment kodu zostanie zignorowany jeżeli DEBUG_0 jest zdefiniowany.
#endif
```
## Makra
Makra działają podobnie stałych ale ich definicje mogą zawierać wiele linijek i mogą przyjmować parametry.
Definicje otwiera się `#macro NAZWA_MAKRA(<PARAMETR1>,<PARAMETR2>, ...)` (Słowo #macro + nazwa + parametry w nawiasach)
I zamyka się #endmacro
Na przykład:
```cpp
//definicja makra o nazwie SWAP i argumentach x i y
#macro SWAP(x, y)
    //Smart swap rejestrów używając xor
    xor reg[x], reg[y], reg[x]
    xor reg[x], reg[y], reg[y]
    xor reg[x], reg[y], reg[x]
#endmacro //Koniec makra

:CORE0
   mov 0, reg[1]
   mov 1, reg[2]
   SWAP(1,2) //'Wywołaj' makro
```
Po zbudowaniu:
:CORE0
   mov 0, reg[1]
   mov 1, reg[2]
   xor reg[1], reg[2], reg[1]
   xor reg[1], reg[2], reg[2]
   xor reg[1], reg[2], reg[1]
Nie można odwoływać się do marka w makrze:
```cpp
#macro XD(x)
X(x) //Nie zostanie wykryte jako marko
#endmacro
```
Ale można do definicji:
```cpp
#define FIRST 0b01100111
#macro OK(x)
mov reg[x], ram[FIRST]
#endmacro
```
Makro może nie posiadać argumentów:
```cpp
#define TO_PUSH_REG 0
#define STACK_PTR 15
#macro PUSH_STACK() //Włoży na stos wartość w rejestrze 0
    mov reg[TO_PUSH_REG ], ram[reg[STACK_PTR]]
    add 1, reg[STACK_PTR]
#ifdef DEBUG
    je 15, reg[STACK_PTR], ERROR //softwereowy safe-check dla stosu. Skok jeżeli stack overflow (tylko w DEBUG)
#endif
#endmacro
```
Odwołanie do makra musi posiadać taką samą ilość argumentów:
```cpp
#macro MAKRO(x, y, z)
    //some stuff
#endmakro

:CORE0
    MAKRO(1) //Błąd
    MAKRO(1,2,3,4) //Błąd
    MAKRO(1,2,3) //Ok
```
Argumenty w makrze mogą posiadać dowolne wartości:
```
#macro CO(x)
    mov x, reg[0]
#endmacro

:CORE0
    CO(reg[0])      //rozwijane do mov reg[0], reg[0]
    CO(0)          //rozwijane do mov 0, reg[0]
    co(ram[reg[0]]) //rozwijane do mov ram[reg[0]], reg[0]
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
* #ramslice(a:b) - Wyświetla komórki ram od a do b
* #log <LOG> - Wyświetla customowy log, zastąpi wszystkie znaczniki odpowiednimi wartościami

```
#log Jestem customowym logiem i wyswietlam rejestry: {Regs}, I długość stosu: {stack_len}
//Wyświetli w konsoli: Jestem customowym logiem i wyswietlam rejestry: {[0 0 0 0 0 0 0 0 0]}, I długość stosu: {0}
```
Można odwołać się do komponentów emulatora takich jak rejestry, flagi, ect. Ważny jest rozmiar liter.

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
W 32 kolumnach, podzielonych na 4 bloki, wartości w hex, bez podglądu ascii:
```
Ram =
 0x00: 00 01 02 03 04 05 06 07  0x08: 08 09 0a 0b 0c 0d 0e 0f  0x10: 10 11 12 13 14 00 00 00  0x18: 00 00 00 00 00 00 00 00
 0x20: 48 65 6c 6c 6f 20 57 6f  0x28: 72 6c 64 00 00 00 00 00  0x30: 00 00 00 00 00 00 00 00  0x38: 00 00 00 00 00 00 00 00
 0x40: 00 00 00 00 00 00 00 00  0x48: 00 00 00 00 00 00 00 00  0x50: 00 00 00 00 00 00 00 00  0x58: 00 00 00 00 00 00 00 00
 0x60: 00 00 00 00 00 00 00 00  0x68: 00 00 00 00 00 00 00 00  0x70: 00 00 00 00 00 00 00 00  0x78: 00 00 00 00 00 00 00 00
 0x80: 00 00 00 00 00 00 00 00  0x88: 00 00 00 00 00 00 00 00  0x90: 00 00 00 00 00 00 00 00  0x98: 00 00 00 00 00 00 00 00
 0xa0: 00 00 00 00 00 00 00 00  0xa8: 00 00 00 00 00 00 00 00  0xb0: 00 00 00 00 00 00 00 00  0xb8: 00 00 00 00 00 00 00 00
 0xc0: 00 00 00 00 00 00 00 00  0xc8: 00 00 00 00 00 00 00 00  0xd0: 00 00 00 00 00 00 00 00  0xd8: 00 00 00 00 00 00 00 00
 0xe0: 00 00 00 00 00 00 00 00  0xe8: 00 00 00 00 00 00 00 00  0xf0: 00 00 00 00 00 00 00 00  0xf8: 00 00 00 00 00 00 00 00
```
Wartość w bin, bez podglądu ascii
```
Ram =
 0x00: 00000000
 0x01: 00000001
 0x02: 00000010
 0x03: 00000011
 0x04: 00000100
 0x05: 00000101
 0x06: 00000110
 0x07: 00000111
 0x08: 00001000
 0x09: 00001001
 0x0a: 00001010
 ...
```
Zaleca się by jako ilości kolumn używać wielokrotności 2.
Ilość kolumn powinna być podzielna przez ilość bloków.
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
