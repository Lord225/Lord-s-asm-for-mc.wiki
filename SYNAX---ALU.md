# PRZYKŁADY SKŁADNI NA KOMENDACH Z ARCHITEKTURY ZCore
ZCore umożliwia wykonywanie obliczeń na dowolnych rejestrach i zapisanie wyniku do dowolnego rejestru:
```
OPERACJA from_a, from_b, to
```
Przykład:
```cpp
//Dodaj rejestr 1 do rejestru 2, zapisz w rejestrze 3.
add reg[1], reg[2], reg[3]
```

Niektóre komendy posiadają skróconą składnie:
```cpp
//Dodaj jeden do rejestru 1
inc reg[1]
//równoważne:
add $1, reg[1], reg[1]
```
Inne dostępne komendy:
```
or, and, xor, rsh, lsh, add, sub, rsub, inc, dec, just, not, max
```
