# JSON
Budowa json'a:
```json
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
Te argumenty procesora zostaną potem połączone z komendami. Można im przypisywać stałe wartości (np numer operacji cu) lub łączyć je z argumentami.
Nazwy powinny być zwięzłe, a kolejność występowania argumentów powinna zgadzać się z kolejnością w procesorze.


