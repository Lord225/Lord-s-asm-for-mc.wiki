# PRZYKŁADY SKOKÓW NA ARCHITEKTURZE ZCore
## Skoki Bezwarunkowe
Schemat komend skoku/wywołania bezwarunkowego w architekturze ZCore:
```
jmp ZNACZNIK  //Skocz do ZNACZNIK
call ZNACZNIK //Wywołaj ZNACZNIK 
ret           //Powróć z wywołania
```
Znaczniki definiuje się w nowej linijce, zaczynając od ':'
```
:TO_JEST_ZNACZNIK
:0000TO_TEŻ1111
:TO NIE JEST ZNACZNIK (ZAWIERA SPACJE)
```
W czasie kompilacji zostaną one zastąpione odpowiednimi adresami w romie

Aby skoczyć do jakiegoś adresu należy podać go w argumencie:
```cpp
:CORE0 //entry point dla rdzenia 0
  mov $0, reg[1] //Reg[1] = 0
:JUMP_HERE
  inc reg[1]     //Reg[1] = Reg[1] + 1
  jmp JUMP_HERE  //Skocz do JUMP_HERE
```
## Skoki Warunowe
```cpp
TYP_SKOKU arg1, arg2, ZNACZNIK
```
Gdzie typem skoku mogą być:
* je  - jump equal - skok jeżeli równe (arg1 i arg2)
* jne - jump not equal - skok jeżeli nierówne
* jl  - jump less - skok jeżeli mniejsze
* jle - jump less equal - skok jeżeli mniejsze lub równe
* jg  - jump greater - skok jeżeli większe
* jge - jump greater equal - skok jeżeli większe lub równe
* jo  - jump overflow - skok jeżeli flaga overflow == true
* jeo - jump equal overflow - skok jeżeli równe lub flaga overflow == true
ect.
```
Zcore posiada też inne operacje warunkowe (kombinacje z `ret` i `int`)
Przykład skoku warunkowego:
```cpp
:CORE0
 mov $0, reg[1] //reg[1] = 0
:SKOCZ_TU
 inc reg[1] //Zwiększ reg[1] o 1
 jne $255, reg[1], SKOCZ_TU //Skocz jeżeli reg[1] != 255
```
 