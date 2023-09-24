# Budowa języka:
Podstawowy program musi definiować użyty profil i punkt wejściowy
```c
#profile pm1 // pm1 wymaga jednego punktu wejściowego - CORE0

.CORE0
    nop 
```
* `#profile` - Określa nazwę profilu z jakim ma być kompilowany program
* `.CORE0` - To punkt wejściowy, definicja sekcji
* `nop` - Kod programu

## Konfiguracja programu
Program może być konfigurowany przez wbudowane dyrektywy
### Profile
Komenda `#profile` określa nazwę profilu procesora który zawiera definicje między innymi komend. Komendy i ich wygląd zależą od profilu.
```c
#profile <NAZWA_PROFILU>
```
Przykładowo aby używać profilu pm1.jsonc należy wpisać:
```c
#profile pm1.jsonc
```
Jeżeli profil jest zdefiniowany w folderze można pominąć `.jsonc`
```
#profile pm1
```
Profilem może być również link do git'a
```
#profil "https://github.com/Lord225/potados.git"
```
Wtedy automatycznie sklonuje repo i zapisze w folderze `profiles`

Program ogląda się za profilami w głównym repo i w aktualnie otworzonym folderze, podkatalogu `profiles` (`./profiles`)

### Init
Komenda `#init` służy do dodawania ustawień do programu
Przykładowo linijka
```c
#init settings/settings_override.ini
```
Wczyta ustawienia w pliku settings_override.ini i zreloaduje program
## Komendy i Składnia
### Budowa Komend
Ogólnie komendy są definiowane dla każdego profilu oddzielnie i mogą mieć praktycznie dowolną strukturę.
W większości przypadków komendy będą miały formę nazwy komendy i argumentów oddzielonych przecinkami
ale nie jest to w żadnym wypadku reguła. 
```
CMD ARG1, ARG2, ARG3
```
Komendy ignorują nadmiarowe znaki białe czyli te dwie komendy będą zinterpretowane tak samo
```asm
mov 0xFF, reg[1]
mov     0xFF      ,      reg     [   1     ]
```
Ale znaki białe w słowach nie będą ignorowane:
```asm
m o v 0xFF, reg[1] // To już jest inna komenda
mov 0xFF, reg 1    // To też, brakuje `[` i `]`
```
Znaki białe mogą być również umieszczone między znakami które nie są używane w słowach. Na przykład między `[]!@#$%^&*()`
### Komentarze
Komentarze są definiowane przez podwójny ukośnik `//`. Wszystko za podwójnym ukośnikiem do końca linii będzie ignorowane
### Liczby
Jeżeli argument ma typ liczbowy, może on zostać w jednym z wybranych formatów. Dostępne formaty to:
* Liczba dziesiętna - na przykład `1`, `2`, `10`
* Liczba hexadecymalna - na przykład `0x1`, `0x2`, `0xA`
* Liczba binarna - na przykład `0b1`, `0b10`, `0b1010`
### Labelki i Sekcje
Etykiety (eng. Labels) służą do nazwania punktów w programie umożliwając odwoływanie się do nich
Podstawowa składnia etykiet to nazwa (bez spacji i znaków specjalnych, dozwolone są jedynie `_` `litery` i `cyfry`) i `:` na końcu
```c
    [KOD]
NAZWA_ETYKIETY: // to jest etykieta o nazwie NAZWA_ETYKIETY
    [KOD]
```
Etykiety mogą być używane w na przykład skokach do określenia punktu do jakiego należy skoczyć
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

Sekcje działają bardzo podobnie do Labelek ale pozwalają na ręczne ustalenie **fizycznego** adresu. Są używane jako punkty wejściowe. Każdy profil może zdefiniować swoje **domylśne** sekcje które mogą być wykorzystywane przez na przykład różne rdzenie. 

Sekcje definiuje się kropką `.` i jej nazwa z takimi samymi regułami nazywania jak Labelki
```asm
[KOD]
.NAZWA_SEKCJI  // NOWA SEKCJA
[KOD]
```
Ponadto sekcje pozwalają na opcjonalne podanie stałego adresu sekcji i offsetu wpisu
```asm
[KOD]
.NAZWA_SEKCJI <ADDRESS> <OFFSET> // Sekcja z offsetem
[KOD]
```
Dla przykładu
```asm
#profile potados.jsonc // ten profil wymaga sekcji o nazwie CORE0 i posiada adres 1

.CORE0
    mov 0, reg[1]   // ADRES 1
    mov 1, reg[2]   // ADRES 2

.SECTION1
    mov 2, reg[3]   // ADRES 3
.SECTION2 100
    mov 3, reg[4]   // ADRES 100
    mov 4, reg[5]   // ADRES 101
```



## Preprocesor
Kilka podstawowych instrukcji preprocesora już zaprezentowano wcześniej. Zaczynają się one od `#` i są to `#global`, `#init` i `#profile`
Preprocesor pozwala na znacznie więcej.
### Define
Instrukcja `#define` działa tak samo jak w C/C++. Pozwala na tworzenie definicji które zostaną potem zastąpione w całym programie.
```cpp
#define <NAZWA_DEFINICJI> <WARTOŚĆ...
```
Pierwszym argumentem jest nazwa, `MUSI BYĆ ZAPISANA DUŻYMI LITERAMI` następnie podaje się wartość.
```c
#define INPUT_VALUE 0xF0
#define OUTPUT_VALUE 0xA0

mov ram[INPUT_VALUE], reg[0]
// Process data
mov reg[0], ram[OUTPUT_VALUE]
```
Przy kompilacji zostanie zastąpione na:
```c
mov ram[0xF0], reg[0]
// Process data
mov reg[0], ram[0xA0]
```
Jeżeli nie poda się wartości, czyli stworzy się definicję z samą nazwą 
```c
#define DEBUG
```
Będzie ona służyła jako flaga dla instrukcji `#ifdef`
### ifdef, else, endif
Struktura `#ifdef`, `#else`, `#endif` działa tak samo jak w C/C++
```cpp
#define DEBUG

#ifdef DEBUG
  // KOD JEŻELI DEBUG ZDEFINIOWANY
#else
  // KOD JEŻELI DEBUG NIE ZDEFINIOWANY
#endif
```
```c
#ifndef DEBUG
  // KOD JEŻELI DEBUG NIE ZDEFINIOWANY
#else
  // KOD JEŻELI DEBUG ZDEFINIOWANY
#endif
```
### Makra
(Funkcjonalność rzadko używana - jeżeli chcesz używać makr, preferowałbym użycie makr w profilach. 
Posiadają znacznie wygodniejszą składnie, są szybsze i przeźroczyste dla programisty, to narzędzie może służyć przy 
bardzo specyficznym kodzie który ogólnie nie jest potrzebny) 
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
```c
mov ram[OUTER_COUNTER], reg[2]
add reg[1], reg[2]
xor reg[1, reg[2]
xor reg[2], reg[1]
xor reg[1], reg[2]
mov reg[2],  ram[OUTER_COUNTER]
mov 15, reg[3]
```
Pamiętaj że niektóre komendy mogą być w rzeczywistości `makrem` zdefiniowanym w profilu i mogą zajmować wiele linijek po rozwinięciu
