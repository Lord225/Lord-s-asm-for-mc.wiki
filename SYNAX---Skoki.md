# PRZYKŁADY SKOKÓW NA ARCHITEKTURZE ZCore
Schemat komend skoku/wywołania bezwarunkowego w architekturze ZCore:
```
jmp ZNACZNIK  //Skocz do ZNACZNIK
call ZNACZNIK //Wywołaj ZNACZNIK 
ret           //powróć z wywołania
```
Znaczniki definiuje się w nowej linijce, zaczynając od ':':
```
:TO_JEST_ZNACZNIK
:0000TO_TEŻ1111
:TO NIE JEST ZNACZNIK (ZAWIERA SPACJE)
```
Na przykład:
```cpp
:CORE0
 mov $0, reg[1] //Reg[1] = 0
:JUMP_HERE
 inc reg[1]     //Reg[1] = Reg[1] + 1
 jmp JUMP_HERE  //Skocz do JUMP_HERE
```


