# JSON
Struktura profilu wygląda następująco
```jsonc
"CPU":
{
        "Name": "",   // Nazwa profilu
        "Arch": "", // Nazwa archutektury
        "Author": "", // Autor
        "emulator":"", // Plik z emulatorem (bez rozszerzenia)
        "time_per_cycle":0, // Prędkość procesora w hertzach

        "ARGUMENTS":{"variants":{}}, // Budowa romu z jego wariantami (patrz niżej)
        "ADRESSING":{}, // Metoda mapowania pamięci
        "SCHEMATIC":{}, // Sposób budowania schematiców.

        "DEFINES":[], // Definicje dodawane do programu
        "KEYWORDS": [], // Oczekiwane punkty wejściowe
        "COMMANDS": {} // Lista Komend (patrz niżej)
}
```
Pierwsze 3 pola to są po prostu ciągi znaków. Mogą być równe przykładowo `LorDOS_3`, `LorDOS`, `Lord225`
## Emulator
Pole `emulator` zazwyczaj przyjmuje `null` jeżeli emulator nie jest dostępny lub nazwę emulatora w folderze `profiles` w postaci `str`, bez rozszerzenia.
Można zdefiniować tutaj ustawienia emulacji z użyciem zewnętrznego emulatora korzystając ze schematu poniżej:
```jsonc
"emulator":{
    "output": // Ustawienia wyjścia
    {
        "save":{ // Nadpisanie ustawień kompilatora przy zapisywaniu
            "save":"raw",
            "comments":"False",
            "output":"output/binary.txt" // Plik wyjściowy będzie miał nazwę output/binary_NAZWA_ENTRY_POINTA.txt
        },
        "data":{ // Ustawienia zapisywania danych (#data)
            "save": "hex",
            "output": "output/data.txt"
        }
    },
    "emulation": // Ścieżka emulacji
    { 
        "path": "profiles/example_emulator.exe", // Scieżka do emulatora (plik wykonywalny)
        "args": ["-i", "output/binary_ENTRY.txt", "-o", "output/emulation_output.txt"] // Argumenty emulacji (odwołanie do outputu z emulatora)
    }
},
```
Plik wykonywalny zostanie wywołany z folderu domowego emulatora (tego samego w którym jest plik `compile.py`. 
## Argumenty
Argumenty definiują w jaki sposób ma być reprezentowany ROM w pamięci i jakie N-bitowe argumenty on posiada.
Do każdego argumentu można dodać opcjonalne enkodowanie. Dostępne to:
* `bin` - Zwykła liczba binarna z LSB z prawej strony (Automatycznie używa U2 jeżeli liczby są ujemne)
* `binrev` - Liczba binarna z LSB z lewej strony (np `2`, na 4 bitach to: `0100`)
* `onehot` - Kod 1 z n, aktywny jest tylko n-ty bit od prawej
* `onehotrev` - Kod 1 z n, aktywny jest tylko n-ty bit od lewej
* `unsignedbin` - Kod binarny nie przyjmujący liczb ujemnych (zwraca jako błąd)
* `signmodulebin` - Moduł liczby z bitem znaku.
* `u2bin` - Liczba binarna zapisana przy użyciu u2 (Liczby dodatnie poza zakresem oznaczają błąd)
Domyślnym enkoderem jest `bin`

Przykładowym 'Layoutem' ROMU może być:
```jsonc
"ARGUMENTS":{
    "variants":{
        "short":{ // Wariant 'short', krótka 8-bitowa komenda zawierająca - Jeden 4 bitowy argument "CU" i dwa dwubitowe "r1" i "r2"
            "CU":{
                "size":4
            },
            "r2":{
                "size":2
            },
            "r1":{
                "size":2
            }
        },
        "long":{ // Wariant 'long', Długa 16-bitowa komenda zawierająca - Jeden 4 bitowy argument "CU" i dwa dwubitowe "r1" i "r2" i 8 bitową wartość "n1"
            "CU":{
                "size":4
            },
            "r2":{
                "size":2
            },
            "r1":{
                "size":2
            },
            "n1":{
                "size":8
                "encoding":"binrev" // Określenie innego sposobu zapisu liczby
            }
        }
    }
}
```
Każdy argument musi mieć zdefiniowany rozmiar. Kolejność argumentów definiuje sposób ich pojawiania się w wynikowym pliku.
## DEFINES & KEYWORDS
```jsonc
"DEFINES":[
    "__MY_DEF_1__"
],
"KEYWORDS":[
    "CORE0",
    "CORE1"
],
```
## Adressing
W polu `ADRESSING` określa się sposób adresowania pamięci programu.
```jsonc
"ADRESSING":
{
    "mode":"packed",
    "bin_len":8,
    "offset":1
}
```
Finalny adres jest obliczany ze wzoru:
```label_adress = command_adress_in_bits/bin_len + offset```
Dostępne opcje to:
### mode
`mode` pozwala określić sposób zapisywania komend w romie. Można wyprać:
* `align` - Oznacza że szerokość słowa maszyny będzie definiowana przez najdłuższą możliwą komendę.
* `packed` - Oznacza że szerokość komend będzie zmienna i będą one 'upchane' bit za bitem.
### bin lenght
`bin_len` pozwala określić jak długi jest jeden adres. gdy `mode` jest ustawiony na `align` to domyślnie `bin_len` jest równy najdłuższej operacji gdy `mode` jest ustawiony na `packed` domyślnie jest on równy `1`.
Adres jest obliczany w bitach, zostawienie `bin_len` na 1 sprawi że każdy bit będzie oddzielnym adresem. Aby uzyskać adresy co bajt należy ustawić tą wartość na `8`
### offset 
Offset określa przesunięcie finalnego adresu
## Przykłady
### Packed 4bit + 1 offset
```
{
    "mode": "packed",
    "bin_len": 4,
    "offset": 1, 
}
```
```
0000          1          
0000 0000     2 3 
0000 0000     4 5
0000          6 
0000          7
```
### Align 8bit + 1 offset
```
{
    "mode": "align",
    "bin_len": 8,
    "offset": 1, 
}
```
```
0000          1        
0000 0000     2        
0000 0000     3        
0000          4        
0000          5        
```
### Align 4bit + 0 offset
```
{
    "mode": "align",
    "bin_len": 4,
    "offset": 0, 
}
```
```
0000          0 1    
0000 0000     2 3       
0000 0000     4 5       
0000          6 7        
0000          8 9        
```

## Komendy
W polu `COMMANDS` definiuje się komendy dostępne dla procesora. Podstawowa struktura definicji komendy wygląda następująco
```jsonc
"nop":    // Nazwa komendy, dowolna, Na nic nie wpływa
{
    "pattern":"nop", // Wzór komendy
    "command_layout": "short", // Rozkład w ROMie
    "bin":{} // Definicja mapowania argumenty -> ROM
}
```
### Pattern
Wzory komend są najważniejsze. Służy do określania w jaki sposób mają być szukane komendy
Przykładowa komenda wygląda następująco
```
mov {arg1:num}, reg[{arg2:num}]
```
Miejsca w których mogą być argumenty oznacza się nawiasami wąsatymi `{` i `}`, podając unikatową nazwę pomiędzy i typ argumentu rozdzielając je znakiem `:` na przykład argument o nazwie `argument1` i typowi liczbowemu definiuje się następująco:
```
{argument1:num}
```
Dostępne typy to:

* num - dowolna liczba, czyli na przykład `10`, `0xFF`, `0b1100` 
* label - dowolna etykieta w programie (punkt do którego można skoczyć)
* any_str - dowolny ciąg znaków (słowo)
* offset_label - adres relatywny do dowolnej etykiety w programie
* hex_num - liczba podana w systemie hexadecymalnym
* bin_num - liczba podana w systemie binarnym
* dec_num - liczba podana w systemie dziesiętym

Komenda wyżej posiada dwa argumenty: `arg1`, typu liczbowego po mov i przed przecinkiem, i `arg2` też typu liczbowego między `[` a `]`

Komenda wyżej zostanie zinterpretowana jako:
* Ciąg znaków `mov`
* Argument1
* Ciąg znaków `,`
* Ciąg znaków `reg`
* Ciąg znaków `[`
* Argument2
* Ciąg znaków `]`

Gdzie między poszczególnymi elementami może być dowolna ilość znaków białych
We wzorze znaki białe są dozwolone między dowolnymi znakami nie będącymi literami/cyframi/podłogami (czyli na przykład między `[]!@#$%^&()`)

Kilka przykładowych wzorów komend:

`xor reg[{arg1:num}], reg[{arg2:num}]` 

Przykład komendy: `xor reg[1], reg[2]`, `xor  reg [ 1 ] , reg [ 3 ]`

`je reg[{arg1:num}], reg[{arg2:num}], {arg3:label}`

Przykład komendy: `je reg[1], reg[2], LABEL`

`mov ram[reg[{arg1:num}]], reg[{arg2:num}]`

Przykład komendy: `mov ram[reg[2]], reg[3]`

`jmp {adress:label}`

Przykład komendy: `jmp my_label`

### Command Layout
`command_layout` to ciąg znaków który musi znajdować się jako klucz w polu `ARGUMENTS`/`variants` (definicji ROM'u, patrz wyżej)

Przykładowe wartości:
```jsonc
"command_layout": "short",
```

### Bin
Pole `bin` określa w jaki sposób mają być ustawione argumenty w ROM'ie. Może zawierać jedynie wartości
które występują w wybranym layoutcie ROM'u. 

Przykładowo jeżeli wybierze się layout `short`
```jsonc
"short":{ // Dostępne argumenty: "CU", "r1", "r2"
    "CU":{
        "size":4
    },
    "r2":{
        "size":2
    },
    "r1":{
        "size":2
    }
},
```
```jsonc
"command_layout": "short",
"bin":
{
    "CU":2,      // Ustawienie argumentu na wartość stałą, w tym przypadku argument CU zawsze będzie miał wartość 2
    "r1":"arg2", // Ustawienie "r1" na wartość arg2
    "r2":"arg1"  // Ustawienie "r2" na wartość arg1
}
```
Możliwe wartości:
* int  - Zostanie zinterpretowana jako stała
* str  - Zostanie ustawiona na wyrażenie podane w stringu

Wartości komendy mogą korzystać ze składni pythona w celu definiowania bardziej złożonych relacji: input->output. Na przykład:

```
"bin":
{
    "CU":0,
    "r1":"2*arg2+1", // Ustawienie "r1" na arg2*2 + 1
    "r2":"arg1%32"  // Ustawienie "r2" na modulo 32 arg1
}
```
Wyrażenia zawsze muszą zwracać int, None albo wywołać wyjątek. Inne wartości będą traktowane jako błąd w profilu.

## Przykładowa definicja komendy
### Wpis do rejestru
```jsonc
"mov imm reg":
{
    "pattern":"mov {arg1:num}, reg[{arg2:num}]",  // match'uje komendy takie jak: mov 1, reg[1] lub mov 100 , reg [ 3 ]
    "command_layout": "long", // Posiada 'długi' layout zawierający pola `CU`, `r1`, `r2`, `n1`
    "bin":
    {
        "CU":1,      // Argument `CU` jest stałą 1
        "r2":0,      // Argument `r2` jest stałą 0
        "r1":"arg2", // Argument `r1` jest kojarzony z `arg1`
        "n1":"arg1"  // Argument `r2` jest kojarzony z `arg2`
    }
}
```
### Skok warunkowy
```jsonc
"jump greater reg":{
    "pattern":"jg reg[{arg1:num}], reg[{arg2:num}], {arg3:label}", // matchuje przykładowo jg reg[1], reg[2], MY_LABEL
    "command_layout": "long",
    "bin":
    {
        "CU":11,
        "r1":"arg1",
        "r2":"arg2",
        "n1":"arg3"   // Wpisanie adresu argumentu z etykietą pod n1
    }
}
```
### Przecięcie argumentu na dwie częsci
Jeżeli chce się uzyskać efekt: `AAAAXXXXBBBB` gdzie `AAAAABBBB` to jeden, 9bitowy argument podany w dwóch miejscach należy użyć wyrażeń aby "zaznaczyć" odpowiednie bity:
```jsonc
"ARGUMENTS":{
    "variants":{
        "splited":{
            "A":{
                "size":4
            },
            "X":{
                "size":4
            },
            "B":{
                "size":5
            }
        }
    }
},
```

```jsonc
"test command":
{
    "pattern":"test {arg1:num}, {arg2:num}",
    "command_layout": "splited",
    "bin":
    {
        "A":"arg1>>5",     // Ignorowanie 4 pierwszych bitów. Nie dodano %16 ponieważ w przypadku przepełnienia 16bitów, kompilator zwróci błąd zamiast zawijać liczbę.
        "X":"arg2",
        "B":"arg1%32"           // Zaznaczanie 4 pierwszych bitów.
    }
}
```