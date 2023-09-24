# Organizacja
Profile można definiować jako standalone `.json`/`.jsonc` albo jako folder
```
nazwa_profilu 
   nazwa_profilu.jsonc
   init.lor
   emulator.py
   * inne pliki związane z profilem *
```
W przypadku folderu przy używaniu `#profile` należy podać jedynie nazwę folderu. Przy `json` należy dodać rozszerzenie.
# JSON
Pola profilu wyglądają następująco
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
        
        "FILL":"", // Komenda używana do wypełnienia luk w adresach (wartość domylśna)
        "DEFINES":[], // Definicje dodawane do programu
        "KEYWORDS": [], // Oczekiwane punkty wejściowe
        "COMMANDS": {}, // Lista Komend (patrz niżej)
        "MACROS":{} // Lista Makr (patrz niżej)
}
```
Pierwsze 3 pola to są po ciągi znaków. Mogą być równe przykładowo `LorDOS_3`, `LorDOS`, `Lord225`. Są używane jedynie do generowania komunikatów.
## Argumenty
To pole definiuje dostępne `layout`'ty argumentów w romie. 
```jonsc
"ARGUMENTS":{
    "variants":{
    // Można podać różne warianty i argumenty z ustawieniami
        "type1":{
             "Arg1":{  // Nazwa pierwszego argumentu
                 "size":8 // Rozmiar w bitach
                 // Opcjonalnie enkodowanie.
             },
             "Arg2":{  // Nazwa drugiego argumentu
                 "size":6 // Rozmiar w bitach
                 // Opcjonalnie enkodowanie.
             },
             "Arg3":{  // Nazwa trzeciego argumentu
                 "size":4 // Rozmiar w bitach
                 // Opcjonalnie enkodowanie.
             }
        }
    }
},
```
Taka definicja określa że każda komenda z która korzysta z tego `layout`'u zawira trzy argumenty: `Arg1`, `Arg2` i `Arg3`.
Każdy posiada inny rozmiar - odpowiednio - 8, 6 i 4 bity:
```
Arg1    Arg2  Arg3
AAAAAAAABBBBBBCCCC (W sumie komenda zajmie 8+6+4 = 18bitów)
```

Do każdego argumentu można dodać opcjonalne enkodowanie `"encoding":"NAME"`. Dostępne to:
* `bin` - Zwykła liczba binarna z LSB z prawej strony (Automatycznie używa U2 jeżeli liczby są ujemne)
* `binrev` - Liczba binarna z LSB z lewej strony (np `2`, na 4 bitach to: `0100`)
* `onehot` - Kod 1 z n, aktywny jest tylko n-ty bit od prawej
* `onehotrev` - Kod 1 z n, aktywny jest tylko n-ty bit od lewej
* `unsignedbin` - Kod binarny nie przyjmujący liczb ujemnych (zwraca jako błąd)
* `signmodulebin` - Moduł liczby z bitem znaku.
* `u2bin` - Liczba binarna zapisana przy użyciu u2 (Liczby dodatnie poza zakresem oznaczają błąd)


Domyślnym enkoderem jest `bin`


Przykładowo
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
        "long":{ // Wariant 'long', Długa 16-bitowa komenda zawierająca - Jeden 4 bitowy argument "CU", dwa dwubitowe "r1" i "r2" i 8 bitową wartość "n1"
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
Zdefinuje dwa `layout`'ty: `short` i `long`

`short`
```
0000 00 00
    \  \  \_ r1
     \  \___ r2
      \_____ CU
```
`long`
```
0000 00 00 00000000
    \  \  \        \_ n1 (binrev, tzn 2 będzie zapisana jako: 01000000)
     \  \  \_________ r1
      \  \___________ r2
       \_____________ CU
```


Każdy argument musi mieć zdefiniowany rozmiar. Kolejność argumentów definiuje sposób ich pojawiania się w wynikowym pliku.
## DEFINES & KEYWORDS
Definicje zostaną dołączone po załadowaniu pliku i użyte przez preprocesor. Keywordy są używane do definiowania `entry point`'ów w danym procesorze.
```jsonc
"DEFINES":[
    "__MY_DEF_1__",
    ["SP", "15"],  
],
"KEYWORDS":{
    "CORE0":{
        "offset":0, // Adres "pierwszej" komendy
        "write":0   // Offset zapisu 
    }
}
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
W polu `COMMANDS` definiuje się komendy dostępne dla procesora. Przykładowa definicja operacji:
```jsonc
"nop":    // Nazwa komendy, dowolna, Na nic nie wpływa
{
    "pattern":"nop", // Wzór komendy
    "command_layout": "short", // Rozkład w ROMie
    "bin":{} // Definicja mapowania argumenty -> ROM
}
```
### Pattern
Pole `pattern` służy do określenia schematu według którego mają być dopasowywane komendy.
Przykładowa komenda wygląda następująco
```
mov {arg1:num}, reg[{arg2:num}]
```
Miejsca w których mają znajdować się argumenty trzeba oznaczyć `{` i `}`, podając nazwę i typ argumentu rozdzielając je znakiem `:`.
```
{<NAZWA_ARGUMENTU>:<TYP>}
```
Przykładowo argument z nazwą `arg1` i typem `num`
```
{arg1:num}
```
Dostępne typy to:

* `num` - dowolna liczba, czyli na przykład `10`, `0xFF`, `0b1100` 
* `label` - dowolna etykieta w programie (punkt do którego można skoczyć)
* `token` - dowolny ciąg znaków (jeden token na przykład `Hello_World`)
* `offset_label` - adres relatywny do dowolnej etykiety w programie (Etykieta wskazująca poprzednią komendę będzie miała wartość -1 a następną 1)
* `hex_num` - liczba podana w systemie hexadecymalnym (Inne wartości oznaczają błąd)
* `bin_num` - liczba podana w systemie binarnym (Inne wartości oznaczają błąd)
* `dec_num` - liczba podana w systemie dziesiętym (Inne wartości oznaczają błąd)
* `string` - dowolny string (Pomiędzy zamknięty w `"`, na przykład `"Hello World"`)

Korzystając drugi raz z przykładu
```
mov {arg1:num}, reg[{arg2:num}]
```
Komenda wyżej posiada dwa argumenty: `arg1`, typu `num`(dowolna liczba) i `arg2` też typu liczbowego między `[` a `]`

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

Kilka przykładowych wzorów:

`xor reg[{arg1:num}], reg[{arg2:num}]` 

Przykład dopasowanych komend: `xor reg[1], reg[2]`, `xor  reg [ 1 ] , reg [ 3 ]`

`je reg[{arg1:num}], reg[{arg2:num}], {arg3:label}`

Przykład dopasowanej komendy: `je reg[1], reg[2], LABEL`

`mov ram[reg[{arg1:num}]], reg[{arg2:num}]`

Przykład dopasowanej komendy: `mov ram[reg[2]], reg[3]`

`jmp {adress:label}`

Przykład dopasowanej komendy: `jmp my_label`

### Command Layout
`command_layout` to ciąg znaków który musi znajdować się jako klucz w polu `ARGUMENTS`/`variants` (definicji ROM'u, patrz wyżej)
Służy do określenia z jakiego wariantu romu będziemy korzystać podczas przy danej operacji. 

Przykładowe wartości:
```jsonc
"command_layout": "short", // Używamy layout'u short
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
* `int` - Zostanie zinterpretowana jako stała
* `str` - Zostanie ustawiona na wyrażenie podane w stringu

Wartości komendy mogą korzystać ze składni pythona w celu definiowania bardziej złożonych relacji: input->output. Na przykład:
```jsonc
"bin":
{
    "CU":0,
    "r1":"2*arg2+1", // Ustawienie "r1" na arg2*2 + 1
    "r2":"arg1%32"   // Ustawienie "r2" na modulo 32 arg1
}
```
Wyrażenia muszą zwracać `int`, `None` lub wyrzucić wyjątek. `None` i wyjątek zawsze będą oznaczały błąd kompilacji z odpowiednim komunikatem. (chyba że wywoła się `ProfileLoadError` lub zwróci się inną wartość niż `int` lub `None` - będzie to uznane zakomunikowane jako krytyczny błąd profilu a nie kompilacji. Jeżeli wartość `int` będzie poza zakresem danego argumentu, zostanie również zwrócony błąd kompilacji z informacją który argument jest niepoprawny. Można zwrócić custom-owy błąd zwracając wyjątek z komunikatem.

W namespace'ie wyrażeń znajdują się:
* Wszystkie zdefiniowane argumenty jako liczby (można się do nich odwoływać z użyciem ich nazwy np `arg1`)
* Moduł `math`, `random` i `hashlib`

## Przykładowa definicja komendy
### Wpis do rejestru
```jsonc
"mov imm reg":
{
    "pattern":"mov {arg1:num}, reg[{arg2:num}]",  // match'uje komendy takie jak: mov 1, reg[1] lub mov 100 , reg [ 3 ]
    "command_layout": "long",                     // Posiada 'długi' layout zawierający pola `CU`, `r1`, `r2`, `n1`
    "bin":
    {
        "CU":1,      // Argument `CU` jest stałą 1
        "r2":0,      // Argument `r2` jest stałą 0
        "r1":"arg2", // Argument `r1` jest kojarzony z `arg1`
        "n1":"arg1"  // Argument `r2` jest kojarzony z `arg2`
    }
}
```
Przykładowo komenda
```
mov 254, reg[2]
```
Wygeneruje
```
CU   r2 r1  n1
0001 00 10  11111110
   \   \  \         \__ arg1 (224)
    \   \  \___________ arg2 (2)
     \   \_____________ 0 
      \________________ 1
```
### Skok warunkowy
```jsonc
"jump greater reg":{
    "pattern":"jg reg[{arg1:num}], reg[{arg2:num}], {arg3:offset_label}",
    "command_layout": "long",
    "bin":
    {
        "CU":11,
        "r1":"arg1",
        "r2":"arg2",
        "n1":"arg3"  
    }
}
```
Przykładowo komenda
```
MY_LABEL:
cmd before
jg reg[1], reg[2], MY_LABEL
```
Wygeneruje
```
CU   r2 r1  n1
1011 10 01  11111111
       \  \         \_ arg3 (-1)
        \  \__________ arg1 (1)
         \____________ arg2 (2)
```

### Przykład użycia generatywnych argumentów
Jeżeli chce się uzyskać efekt 'przecięcia' jednego 9 bitowego argumentu na dwie części na przykład w układzie `AAAAXXXXBBBB` gdzie `AAAAABBBB` to jeden, 9bitowy argument podany w dwóch miejscach a XXXX to 4 bitowy argument który musi być pomiędzy. Należy użyć wyrażeń aby "zaznaczyć" odpowiednie bity.
```jsonc
"ARGUMENTS":{
    "variants":{
        "splited":{
            "A":{
                "size":4 // 4 starsze bity pierwszego argumentu (9-cio bitowego)
            },
            "X":{
                "size":4 // 4 bity argumentu drugiego (X)
            },
            "B":{
                "size":5 // 5 młodszych bitów pierwszego argumentu (9-cio bitowego)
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
        "B":"arg1%32"      // Zaznaczanie 4 pierwszych bitów.
    }
}
```
Przykładowo komenda:
```
test 341, 1 // 341 1010'10101
```
Wygeneruje
```
1010 0001 10101
    \    \     \_ B (341%32 = 21)
     \    \______ X (1)
      \__________ A (341>>5 = 10)
```
## Makra
Opcjonalne makra pozwalają na definiowanie makr wyglądających jak komendy.
```jsonc
"MACROS":{
    "jne macro":{
        "pattern": "",  // Pattern (taki sam jak przy komendach) 
        "process":{},   // Generowanie argumentów
        "expansion":[]  // rozwinięcie makra
     }
}
```
Każde makro składa się z 3 pól
* pattern - Patternmatching dla danego makra
* process - Ewentualna definicja nowych argumentów z użyciem `pythona`
* expansion - Lista nowych linijek do sformatowania i wstawienia zamiast makra

### pattern
Przy makrach można używać argumentów w postaci `token`. Nie jest to warunek ale ułatwia pracę. Dodatkowo użycie innych typów argumentów zamieni wartość
na int'a a to nie zawsze może działać po ekspansji.  
```jsonc
"pattern": "jne reg[{src:token}], reg[{dst:token}], {jmp:token}",
```
Wygenerowane argumenty (W tym przypadku **src**, **dst** i **jmp** mogą być wykorzystane w `process` i `expansion`

### expansion
Expansion to lista linijek które mają zostać podstawione pod marko. Do formatowania używa się składni pythona więc symboli `{` i `}`
```jsonc
"expansion":[
    "cmp reg[{src}], reg[{dst}]",
    "jz {jmp}"
]
```
### process
Process pozwala korzystać z pythona do generowania nowych argumentów. Na przykład
```jsonc
"process":{
    "src_plus_1":"src+1",  // Oblicz src + 1 
    "buf":"list(set(range(15))-{int(dst), int(src), 0, 14, 15})[0]" // Znajdź dowolną wartość różną od dst, src 0, 14 i 15
}
```
Można się potem do nich odwoływać w `expansion`. Należy pamiętać że typ `token` to str więc trzeba go zamienić na int.

### rekurencja
Możesz definiować makra rekurencyjnie budując w `process` całe komendy. Przykładowo
```jsonc
"rec rsh":{
    "pattern": "rsh reg[{target:token}], {offset:token}",
    "process":{
        "offset_next":"int(offset)-1 if int(offset) >= 1 else 0",
        "command": "f'rsh reg[{target}], ' + str(int(offset)-1 if int(offset) >= 1 else 0) if (int(offset)-1 if int(offset) >= 1 else 0) != 0 else '' "
    },
    "expansion":[
        "rsh reg[{target}]",
        "{command}"
    ]
}
```
Rekurencyjnie definiuje operacje `rsh reg[{target}], {times} korzystając z przesunięcia o 1 w prawo. I na przykład
```
rsh reg[1], 3
```
zostanie rozwinięte do
```
rsh reg[1]
rsh reg[1]
rsh reg[1]
```
Maro działa według wzoru:
```
rsh reg[1], 1 -> rsh reg[1]

rsh reg[1], N -> rsh reg[1]
                 rsh reg[1], N-1
```
Cała magia dzieje się w linijce procesu w której druga komenda jest warunkowo wstawiana lub ignorowana, w zależności od wartości offsetu.
Dla offset > 1 wstawiana jest komenda `rsh reg[{target}], {offset-1}` a dla innych pusta linijka (która jest ignorowana)
```py
{
    "process": {
        "offset_next":"int(offset)-1 if int(offset) > 1 else None",
        "command": "f'rsh reg[{target}], {offset_next}' if offset_next is not None else '' "
    }
}
```
która po wyjustowaniu wygląda tak:
```py
offset_next = int(offset)-1 if int(offset) > 1 else None
if offset_next is not None:
    return f'rsh reg[{target}], {offset_next}'
else:
    return ''
```

### Gotowce
Przykładowe, gotowe makra
```jsonc
"MACROS":{
    "jne macro":{
        "pattern": "jne reg[{r1:token}], reg[{r2:token}], {jmp:token}",
        "process":{},
        "expansion":[
            "cmp reg[{r1}], reg[{r2}]",
            "jz {jmp}"
        ]
    },
    "disp mov macro":{
        "pattern": "mov reg[{dst:token}], ram[reg[{ptr:token}] + {offset:token}",
        "process":{
             "buf":"list(set(range(15))-{int(dst), int(ptr), 0, 14, 15})[0]" // Dowolny rejestr różny od ptr, dst 0, 14 i 15.
        },
        "expansion":[
            "push reg[{buf}]",
            "add reg[{buf}], reg[{ptr}], {offset}",
            "mov reg[{dst}], ram[reg[{buf}]]",
            "pop reg[{buf}]"
        ]
    },
    "rec rsh":{
        "pattern": "rsh reg[{target:token}], {offset:token}",
        "process":{
            "offset_next":"int(offset)-1 if int(offset) > 1 else None",
            "command": "f'rsh reg[{target}], {offset_next}' if offset_next is not None else ''"
        },
        "expansion":[
            "shr reg[{target}], reg[{target}], 1",
            "{command}"
        ]
    }
}
```
Te makra mogą rozwinąć komendy:
```
jne reg[1], reg[2], JUMP
mov reg[1], ram[reg[2] + 2]
rsh reg[2], 5
```
do
```
// jne reg[1], reg[2], JUMP
cmp reg[1], reg[2] // Wykonało podstawienie
jz JUMP

// mov reg[1], ram[reg[2] + 2]
push reg[3]    // Wybrało rejestr 3 bo to pierwsza wartość różna od 0, 1, 2, 14 i 15
add reg[3], reg[2], 2
mov reg[1], ram[reg[3]]
pop reg[3]

// rsh reg[2], 5
rsh reg[2]
rsh reg[2]
rsh reg[2]
rsh reg[2]
rsh reg[2]
```
## Fill
Pole fill to string który powinien zawierać domyślną wartość jednego adresu. Musi to być komenda/makro na przykład
```jsonc
"FILL":"nop",
```
Należy pamiętać by podana komenda posiadała długość dokładnie jednej adresowalnej komórki.
## Emulator
Pole `emulator`przyjmuje `null` jeżeli emulator nie jest dostępny
```jsonc
"emulator": null,
```
Nazwę emulatora w folderze `profiles` w postaci `str`, bez rozszerzenia.
```jsonc
"emulator": "example_emulator", // Link do profiles/example_emulator.py
```
Lub zdefiniować niestandardowy emulator w postaci pliku `exe`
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
