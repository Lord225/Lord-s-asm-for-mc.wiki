# PRZYKŁADY SKŁADNI NA KOMENDACH Z ARCHITEKTURY ZCore
KOMENDY DOSTĘPU DO PAMIĘCI NA TEJ ARCHITEKTURZE
mov from, to    //Operacje na rejestrach/pamięci
write from, to  //Wpis do pamięci (from - skąd odczytać, to do której komórki pamięci wpisać)
read from, to   //Odczyt z pamięci (from - z której komórki pamięci odczytać, gdzie wpisać)

PRZYKŁADY:
Każdy przykład jest interpretowany w taki sam sposób (inny zapis)

### Wpis liczby 1 do rejestru 8
```
mov $1, 8
mov $1, reg[8]
```
### Kopiowanie rejestru 2 do rejestru 3
```
mov reg[2], reg[3]
mov 2, 3
```
### Wpis do komórki ram 7 wartości 2
```
mov $2, ram[0b111]
write $2, $0b111
```
### Wpis do komórki ram 3 wartości z rejestru 9
```
mov 9, ram[3]
write $9, $3
```
### Wpis przez wskaźnik z rejestru 15 liczby 0
```
mov $0, ram[reg[15]]
write $0, reg[0]
write $0, 0 
```
### Wpisz przez wskaźnik z rejestru 12 liczbę z rejestru 1
```
mov 1, ram[reg[12]]
mov reg[1], ram[reg[12]]
write reg[1], reg[12]
write 1, 12
```
### Wpisz do rejestru 1 liczbę z komórki ram 2
```
mov ram[2], reg[1]
mov ram[2], 1
read $2, reg[1]
read $2, 1
```
### Wpisz do rejestru 1 liczbę ze wskaźnika w rejestrze 3
```
mov ram[reg[3]], reg[1]
mov ram[reg[3]], 1
read reg[3], reg[1]
read 3, 1
```
