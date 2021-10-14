# Budowa języka:
Minimalny program wygląda następująco
```
#profile pm1.jsonc

#global CORE0 entry_point 0

entry_point:
     mov 0, reg[1]
```
* `#profile` - Określa nazwę profilu z jakim ma być kompilowany program
* `#global` - Określa punkt wejściowy do programu
* `entry_point:` - To punkt wejściowy
* `mov 0, reg[1]` - Kod programu

## Konfiguracja programu
Program może być konfigurowany przez trzy wbudowane komendy
### Profile
Komenda `#profile` określa nazwę profilu procesora który zawiera definicje między innymi komend. Komendy i ich wygląd zależą od profilu.
```
#profile <NAZWA_PROFILU>
```
Przykładowo aby używać profilu pm1.jsonc należy wpisać:
```
#profile pm1.jsonc
```
### Global
Komenda `#global` określa punkt wejściowy do danego programu i posiada taką strukturę
```
#global <KEYWORD> <LABEL> <OFFSET>
```
* <KEYWORD> - To używana przez procesor nazwa danego punktu wejścia, dla przykładu procesor może definiować dwa punktu `CORE0` i `CORE1`
* <LABEL> - Etykieta która będzie używana jako punkt wejściowy.
* <OFFSET> - Przesunięcie całego programu w ROMIE, określa jaki adres będzie miała pierwsza komenda ROM'u

Przykładowo:
```
#profile pm1.jsonc
#global CORE0 entry_point_for_core_1 0
#global CORE1 entry_point_for_core_2 182 //Drugi rdzeń zaczyna od 128 komórki

entry_point_for_core_1:
     //PROGRAM DLA RDZENIA 1 TUTAJ
entry_point_for_core_2:
     //PROGRAM DLA RDZENIA 2 TUTAJ
```
### Init
Komenda `#init` służy do dodawania ustawień do programu
Przykładowo linijka
```
#init settings/settings_override.ini
```
Wczyta ustawienia w pliku settings_override.ini i zreloaduje program
## Komendy i Składnia
### Budowa Komend
Ogólnie komendy są definiowane dla każdego profilu oddzielnie i mogą mieć praktycznie dowolną strukturę.
W większości przypadków komendy będą miały formę:
```asm
CMD ARG1, ARG2, ARG3
```
Ogólnie komendy ignorują nadmiarowe znaki białe czyli:
```asm
mov 0xFF, reg[1]
```
Będzie zinterpretowana tak samo jak
```asm
mov     0xFF      ,      reg     [   1     ]
```
Ale znaki białe w słowach nie będą ignorowane:
```asm
m o v 0xFF, reg[1] ;To już jest inna komenda
mov 0xFF, reg 1    ;To też, brakuje `[` i `]`
```
Znaki białe mogą być również umieszczone między znakami które nie są używane w słowach. Na przykład między `[]!@#$%^&*()`
### Komentarze
Komentarze są definiowane przez podwójny ukośnik `//`. Wszystko za podwójnym ukośnikiem do końca linii będzie ignorowane
### Liczby
Jeżeli argument ma typ liczbowy, może on zostać w jednym z wybranych formatów. Dostępne formaty to:
* Liczba dziesiętna - na przykład `1`, `2`, `10`
* Liczba hexadecymalna - na przykład `0x1`, `0x2`, `0xA`
* Liczba binarna - na przykład `0b1`, `0b10`, `0b1010`
### Labelki
Etykiety (eng. Labels) służą do jednoznacznego określania punktów w programie ułatwiając zadanie przy używaniu na przykład skoków.
Podstawowa składnia to:
```asm
    [KOD]
NAZWA_ETYKIETY:
    [KOD]
```
Jest to po prostu nazwa i `:` na końcu. Do etykiet można się odwoływać w komendach jeżeli taka komenda posiada odpowiedni typ argumentu
Dla przykładu:
```asm
jg reg[2], reg[1], SKIP_SWAP  ;skok omijający następne 5 instrukcji.
    mov reg[1], ram[reg[0]]
    mov 1, reg[1]
    sub reg[1], reg[0]
    mov reg[2], ram[reg[0]]
    add reg[1], reg[0]
SKIP_SWAP:                    ;etykieta dla skoku
    mov ram[ARR_END], reg[2]
```
Potem w miejsce tego argumentu zostanie wpisany indeks komendy lub jej fizyczny adres w rom'ie. Parametr `OFFSET` na początku programu w intrukcji `#global` określa przesunięcie tej wartości.

Wcięcia są opcjonalne aby ułatwić czytanie.
## Preprocesor
Kilka podstawowych instrukcji preprocesora już zaprezentowano wcześniej. Zaczynają się one od `#` i są to `#global`, `#init` i `#profile`
Preprocesor pozwala na znacznie więcej.
### Define
Instrukcja `#define` działa tak samo jak w C/C++. Pozwala na tworzenie definicji które zostaną potem zastąpione w całym programie.
```cpp
#define <NAZWA_DEFINICJI> <WARTOŚĆ...
```
Pierwszym argumentem jest nazwa, `MUSI BYĆ ZAPISANA DUŻYMI LITERAMI` następnie podaje się wartość.
```asm
#define INPUT_VALUE 0xF0
#define OUTPUT_VALUE 0xA0

mov ram[INPUT_VALUE], reg[0]
; Process data
mov reg[0], ram[OUTPUT_VALUE]
```
Przy kompilacji zostanie zastąpione na:
```asm
mov ram[0xF0], reg[0]
; Process data
mov reg[0], ram[0xA0]
```
Jeżeli nie poda się wartości, czyli stworzy się definicję z samą nazwą 
```
#define DEBUG
```
Będzie ona służyła jako flaga dla instrukcji `#ifdef`
### ifdef, else, endif
Struktura `#ifdef`, `#else`, `#endif` działa tak samo jak w C/C++
```cpp
#define DEBUG

#ifdef DEBUG
  KOD JEŻELI DEBUG ZDEFINIOWANY
#else
  KOD JEŻELI DEBUG NIE ZDEFINIOWANY
#endif
```
```
#ifndef DEBUG
  KOD JEŻELI DEBUG NIE ZDEFINIOWANY
#else
  KOD JEŻELI DEBUG ZDEFINIOWANY
#endif
```
### Makra
Makra działają jak definicje ale przyjmują argumenty.
Struktura makra wygląda następująco:
```asm
#macro SWAP_REGS(arg1, arg2)
    xor reg[arg1], reg[arg2]
    xor reg[arg2], reg[arg1]
    xor reg[arg1], reg[arg2]
#endmacro
```
potem w kodzie można odwołać się do makra:
```asm
mov ram[OUTER_COUNTER], reg[2]
add reg[1], reg[2]
SWAP_REGS(1, 2)
mov reg[2],  ram[OUTER_COUNTER]
mov 15, reg[3]
```
Zostanie rozwinięte do:
```asm
mov ram[OUTER_COUNTER], reg[2]
add reg[1], reg[2]
xor reg[1, reg[2]
xor reg[2], reg[1]
xor reg[1], reg[2]
mov reg[2],  ram[OUTER_COUNTER]
mov 15, reg[3]
```
Nie można używać makr w makrach. Każde makro musi mieć nazwę i zostać zamknięte `#endmacro`. Marko może nie posiadać argumentów, ma taką przewagę nad
definicjami że może się składać z wielu linijek.