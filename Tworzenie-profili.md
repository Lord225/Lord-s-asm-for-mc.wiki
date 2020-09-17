# JSON
Budowa json'a:
```
{
   "CPU":{
        "Name": "NAZWA PROCESORA",
        "Architecture": "ARCHITEKTURA PROCESORA",
        "Author": "AUTOR",
        "emulator":"NAZWA EMULATORA (.py)",
        
        "_COMMENT_0:"Layout argumentów w procesorze",
        "ARGUMENTS":{}, 
        
        "_COMMENT_1:"Definicje dołączone przy budowaniu",
        "DEFINES":[],
        
        "_COMMENT_2:"Parametry procesora",
        "parametrs":{},
         
        "_COMMENT_3:"Definicje komend",
        "COMMANDS":{}
   }
}
```
## Name, Architecture, Author
Są to tylko nazwy procesora. Zostaną dołączone do pliku binarnego i pokazane przy pracy z programem
## emulator
Wartość `emulator` powinna zawierać dokładną nazwę emulatora z tym procesorem. (bez rozszerzenia)
Zostanie ona potem wykorzystana przy emulacji
## ARGUMENTS
`ARGUMENTS` powinien mieć następującą budowę:
```
"NAZWA_ARG1":{
   "size":4
},
"NAZWA_ARG2":{
   "size":2
},
"NAZWA_ARG3":{
   "size":2
},
"NAZWA_ARG4":{
   "size":8
}
```
Te argumenty procesora zostaną potem połączone z komendami (rom). Można im przypisywać stałe wartości (np numer operacji cu) lub łączyć je z argumentami.
Nazwy powinny być zwięzłe, a kolejność występowania argumentów musi zgadzać się z kolejnością ich występowania w procesorze. Rozmiar podawany jest w bitach.
## DEFINES
`DEFINES` powinien zawierać następującą strukturę:
```
"DEFINES":[
   "DEF_0",
   "DEF_1"
],
```
Jest to lista definicji dołączana w czasie kompilacji. (równoważne z #define) Można tego użyć aby zachować kompatybilność z innymi procesorami lub by wykorzystać jakieś specjalne sztuczki na architekturze.
## parametrs
`parametrs` powinien zawierać następującą strukturę:
```
"parametrs":{
    "clock_speed":"",
    "word len":-1,
    "num of regs":-1,

    "ram adress space":{
        "min":0,
        "max":255
    },
    "rom adress space":{
        "min":0,
        "max":255
    },
    "cores":-1,
    "arguments sizes":{
        "const":255,
        "reg":3,
        "ram":255,
        "ptr":3,
        "adress":255
    }
},
```
Podstawowe, ogólne parametry procesora:
* clock_speed - prędkość zegara - wykorzystywana przy symulacji
* word len - Długość słowa w bitach
* num of regs - ilość rejestrów
* ram adress space - Adresy ramu (minimalny i maksymalny)
* ram adress space - Adresy romu (minimalny i maksymalny)
* cores - Ilość rdzeni
* arguments sizes - Abstrakcyjne maksymalne wartości argumentów (dziesiętne) 
## COMMANDS
`COMMANDS` zawiera definicje wszystkich komend.
komendy definiuje się z nazwą
```
"COMMANDS":{
   "Komenda1":{},
   "Komenda2":{},
   "Komenda3":{}
}
```
Każda komenda zawiera następujące atybuty:
```
"Komenda1":{
    "name":"",
    "type":"",
    "subtype":"",
    "emulator":"",
    "description":"",
    "example":"",

    "args":[],
    "bin":{}
},
```
# opisy atrybutów
* name - nazwa komendy (Używana przy kompilacji, NIE MOŻE ZAWIERAĆ SPACJI, np: `mov`, `add`, `read`)
* type - typ komendy, dostępne: `mov`, `alu`, `JUMP`,`OTHER`
* subtype - podtyp komendy, dostępne: `mov`, `alu_long`, `alu_long`, `jump_uncond`, `jump_cond`, `call_uncond`, `call_cond`, `OTHER`
`type` i `subtype` używany jest do optymalizacji
* emulator - nazwa odpowiadającej komendy w emulatorze (w klasie Core), zostanie z nią linkowana.
* description - opis działania komendy
* example - przykład użycia z '{}' zamiast argumentów np `mov ${}, reg[{}]`
* args - opis argumentów
* bin - sposób interpretacji przy kompilacji
# args
args zawiera specyfikacje argumentów, struktura:
```
"args":[
    {
        "type":"",
        "name":""
    },
    {
        "type":"",
        "name":""
    }
],
```
argumenty podaje się jako listę, w której każda wartość zawiera atrybut `type` i `name`, gdzie typ zawiera się w typach argumentów (`const`,`reg`,`ram`,`ptr`,`adress` (te same argumenty co w `arguments sizes` (patrz parametrs))
* const - stała wartość ($x)
* reg   - rejestr (reg[x])
* ram   - odwołanie do ramu (ram[x])
* ptr   - wskaźnik na ram (ram[reg[x]])
* adress - znacznik, adres rom
`name` wyjątkowa dla listy argumentów nazwa. Używana potem w `bin` do nawigacji.
Przykładowa lista argumentów:
```
"args":[
    {
        "type":"reg",
        "name":"from"
    },
    {
        "type":"ptr",
        "name":"ptr"
    }
],
```
Co będzie oznaczało że komenda zawiera pierwszy argument typu reg i drugi typu ptr np:
NAZWA reg[0], ram[reg[1]]
# bin 
`bin` to sposób tłumaczenia argumentów w asemblerze na argumenty w procesorze. Odwołują się do wartości podanych w `ARGUMENTS` (patrz wyżej) można przypisywać argumentom procesora wartości stałe albo podane argumenty:
Dla przykładu gdy `ARGUMENTS` jest równe:
```
"ARGUMENTS":{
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
},
```
(argumenty z PMMINI)
i w naszej komendzie chcemy by "CU" = 1 i "r2" argumentowi pierwszemu (uznając że argument pierwszy ma przypisaną nazwę "arg1")
```
"bin":{
    "CU":1,
    "r2":"arg1"
}
```
# Przykłady komend:
Wpis stałej do rejestru:
```
"mov const reg":{
    "name":"mov",
    "type":"mov",
    "subtype":"mov",
    "emulator":"mov_const_reg",
    "description":"Write const to register",
    "example":"mov {}, reg[{}]",

    "args":[
        {
            "type":"const",
            "name":"value"
        },
        {
            "type":"reg",
            "name":"to"
        }
    ],
    "bin":{
        "CU":1,
        "r1":"to",
        "n1":"value"
    }
},
```