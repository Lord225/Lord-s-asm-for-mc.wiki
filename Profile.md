# JSON
Struktura profilu wygląda następująco
```jsonc
"CPU":
{
        "Name": "",   // Nazwa profilu
        "Arch": "", // Nazwa archutektury
        "Author": "", // Autor
        "emulator":"", // Plik z emulatorem (bez rozszerzenia)
        
        "ARGUMENTS":{"variants":{}}, // Budowa romu z jego wariantami (patrz niżej)
        "ADRESSING":{}, // Metoda mapowania pamięci

        "DEFINES":[], // Definicje dodawane do programu
        "KEYWORDS": [], // Oczekiwane punkty wejściowe
        "COMMANDS": {} // Lista Komend (patrz niżej)
}
```
Pierwsze 4 pola to są po prostu ciągi znaków. Mogą być równe przykładowo `LorDOS_3`, `LorDOS`, `Lord225`, `lord_emulator`

## Argumenty
Argumenty definiują w jaki sposób ma być reprezentowany ROM w pamięci i jakie N-bitowe argumenty on posiada.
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
    "emulator":"nop", // Nazwa komendy w emulatorze
    "command_cost":1, // Jak droga komenda jest w wykonaniu (używane do estymacji czasu pracy)
    "command_layout": "short", // Rozkład w ROMie
    "args":{}, // Definicja typów argumentów komendy
    "bin":{} // Definicja mapowania argumenty -> ROM
}
```
### Pattern
Wzory komend są najważniejsze. Służy do określania w jaki sposób mają być szukane komendy
Przykładowa komenda wygląda następująco
```
mov {arg1}, reg[{arg2}]
```
Miejsca w których mogą być argumenty oznacza się nawiasami wąsatymi `{` i `}`, podając unikatową nazwę pomiędzy.
Komenda wyżej posiada dwa argumenty: `arg1` po mov i przed przecinkiem, i `arg2` między `[` a `]`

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

`xor reg[{arg1}], reg[{arg2}]` 

Przykład komendy: `xor reg[1], reg[2]`, `xor  reg [ 1 ] , reg [ 3 ]`

`je reg[{arg1}], reg[{arg2}], {arg3}`

Przykład komendy: `je reg[1], reg[2], LABEL`

`mov ram[reg[{arg1}]], reg[{arg2}]`

Przykład komendy: `mov ram[reg[2]], reg[3]`

`jmp {adress}`

Przykład komendy: `jmp my_label`

Typy argumentów definiuje się w polu `args`. Przy dopasowywaniu niezgodność typów sprawia że komenda zostanie odrzucona. 

### Emulator
Pole `emulator` to ciąg znaków określający pod jaką nazwą należy szukać funkcji emulatora.

### Args
Pole `args` określa typy każdego z argumentów podanego w `pattern`. Przy parsowaniu typy argumentów będą sprawdzane.
Przykładowo dla wzoru `jg reg[{arg1}], reg[{arg2}], {arg3}` definiującego trzy argumenty: `arg1`, `arg2`, `arg3` powinno się określić ich typy w polu `args`:

```jsonc
"args":
{
    "arg1":"num",
    "arg2":"num",
    "arg3":"label"
}
```

Dostępne typy to:

* num - dowolna liczba, czyli na przykład `10`, `0xFF`, `0b1100` 
* label - dowolna etykieta w programie (punkt do którego można skoczyć)
* any_str - dowolny ciąg znaków (słowo)

### Command Layout & Command Cost
`command_cost` może być dowolną liczbą, która określa ile czasu zajmie dana komenda. Pole opcjonalne
`command_layout` to ciąg znaków który musi znajdować się jako klucz w polu `ARGUMENTS`/`variants` (definicji ROM'u, patrz wyżej)

Przykładowe wartości:
```jsonc
"command_cost":1,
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
    "r1":"arg2", // Ustawienie "r1" na wartość argumentu arg2
    "r2":"arg1"  // Ustawienie "r2" na wartość argumentu arg1
}
```
Możliwe wartości:
* int  - Zostanie zinterpretowana jako stała
* str  - Zostanie ustawione na wartość argumentu podanego w ciągu znaków
* dict - Inne specjalistyczne funkcje do przetrwania argumentów. 

## Przykładowa definicja komendy
### Wpis do rejestru
```jsonc
"mov imm reg":
{
    "pattern":"mov {arg1}, reg[{arg2}]",  // match'uje komendy takie jak: mov 1, reg[1] lub mov 100 , reg [ 3 ]
    "emulator":"mov_imm_reg", // Określa że ta komenda w emulatorze nazywa się `mov_imm_reg`
    "command_cost":2,   // Jest to długa komenda trwająca 2 ticki
    "command_layout": "long", // Posiada 'długi' layout zawierający pola `CU`, `r1`, `r2`, `n1`
    "args":
    {
        "arg1":"num", // arg1 jest liczbą
        "arg2":"num"  // arg2 jest liczbą
    },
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
    "pattern":"jg reg[{arg1}], reg[{arg2}], {arg3}", // matchuje przykładowo jg reg[1], reg[2], MY_LABEL
    "emulator":"jg_reg_reg",
    "command_cost":2,
    "command_layout": "long",
    "args":
    {
        "arg1":"num",
        "arg2":"num",
        "arg3":"label"    // arg3 to etykieta a nie liczba.
    },
    "bin":
    {
        "CU":11,
        "r1":"arg1",
        "r2":"arg2",
        "n1":"arg3"   // Wpisanie adresu argumentu z etykietą pod n1
    }
}
```