# Co zwraca kompilator (?)
```
(base) C:\Users\Lord225\Desktop\scripts\Lord's asm\Lord-s-asm-for-mc>python compile.py --save bin --run --logs      <---- Uruchomienie
Loading Settings:                                                                      <----- Inicjowanie ustawień (default)
CPU Assembly tools for minecraft by M. Złotorowicz aka Lord225. 2021                                              

Loading Program.lor, with consts: []                                                   <----- Pierwsza faza wczytywania, ładowanie programu bez definicji
Loading profile for: 'PM-Mini' by Gwiezdny Kartofel                                    <----- Ładowanie profilu (Bazując też na danych z programu)
WARNING: Expected 'bin' key in 'COMMANDS'->'mov ptr reg'                               <----- Ostrzeżenia o błędach w profilu.
WARNING: Expected 'bin' key in 'COMMANDS'->'mov ram reg'
WARNING: Expected 'bin' key in 'COMMANDS'->'mov reg ptr'
WARNING: Expected 'bin' key in 'COMMANDS'->'mov reg ram'
Profile Loaded                                                                         <----- Informacja że profil został załadowany poprawnie
Loading Settings:                                                                      <----- Ponowne wczytywanie ustawień
Loading 'settings.ini'                                                                 <----- Ładowanie pliku konfiguracyjnego                                                       
Parsing arguments                                                                      <----- Parsowanie ustawień z commandline'a
Reloading Program.lor, with consts: None                                               <----- Ponowne ładowanie programu z nowymi stałymi i definicjami
Total load time: 46.875ms                                                              <----- Czas ładowania w milisekundach
==================================================
built 35 commands                                                                      <----- Ilość zbudowanych komend
Total build time: 0.0000ms, 0.000 ms per command                                       <----- Czas budowy (Całkowity i średni dla każdej komendy)

 0x000:   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0 ................  <----- Wynik działania #ram
 0x010:   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0 ................
 0x020:   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0 ................
 0x030:   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0 ................
 0x040:   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0 ................
 0x050:   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0 ................
 0x060:   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0 ................
 0x070:   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0 ................
 0x080:   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0 ................
 0x090:   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0 ................
 0x0a0:   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0 ................
 0x0b0:   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0 ................
 0x0c0:   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0 ................
 0x0d0:   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0 ................
 0x0e0:   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0 ................
 0x0f0:  66  68  67  69  70  65  66  67  68  69  70  71  67  65  70   0 BDCEFABCDEFGCAF.   <----- Dane wpisane przez #data

mov 255, reg[1]                                   <----- logi procesora (pojedyncze komendy)
write reg[1], 160
mov 254, reg[1]
write reg[1], 161
mov 0, reg[1]

[...]                                            <----- Większość komend wycięta (+1800)

AFTER SWAP = [242   1  67 255]                   <----- Działanie #log AFTER SWAP = {Regs} 
read 160, reg[2]
jg reg[3], reg[0], JUMP
read reg[0], reg[1]
mov 15, reg[3]
ON END = [241   1  15  15]                       <----- Działanie #log ON END = {Regs} 
jg reg[3], reg[2], JUMP

 0x000:   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0 ................
 0x010:   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0 ................
 0x020:   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0 ................
 0x030:   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0 ................
 0x040:   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0 ................
 0x050:   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0 ................
 0x060:   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0 ................
 0x070:   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0 ................
 0x080:   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0 ................
 0x090:   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0 ................
 0x0a0: 255 254  15   0   0   0   0   0   0   0   0   0   0   0   0   0 ................
 0x0b0:   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0 ................
 0x0c0:   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0 ................
 0x0d0:   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0 ................
 0x0e0:   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0   0 ................
 0x0f0:   0  65  65  66  66  67  67  67  68  68  69  69  70  70  70  71 .AABBCCCDDEEFFFG

CPU hit breakpoint                                           <---- Działanie #break (czeka na klawisz z klawiatury)

==================================================
Core 0 finished work (1812 ticks, apr. 544.144s on device)   <---- Ilość wykonanych ticków zegara + przybliżony czas na maszynie
Total execution time: 0.078s, 0.043 ms per command           <---- Rzeczywisty czas emulacji (całkowity i na komendę)
All cores did their duty.                                    <---- Informacja że emulacja zakończyła się powodzeniem
```


# Błędy Kompilatora
Podano tutaj kilka popularnych błędów kompilatora.
## Load Error
* `Error: Load Error: Please parse profile for cpu.` - Nie podano profilu procesora/błędnie podany
* `Error: [Errno 2] No such file or directory: 'profiles/pmini_profile.json'` - Nie można znaleść pliku `profiles/pmini_profile.json`
* `Error: Load Error: '#deine DATA_START 0xF0' is in undefined sector` (valid sectors: ['CORE0', 'CORE1']) - nierozpoznana definicja może być interpretowana jako zła nazwa sektora. 
* `Error: Load Error: Jump identifier 'INNER' has appear multiple times.` - Zdefiniowano identyfikator skoku wielokrotnie
* `Error: Load Error: Expected #endif expression` - Nie zamknięto struktury `#ifdef #else #endif` (sprawdź czy dopisałeś `#endif`)
* `Error: Load Error: #endif expression without #ifdef or #ifndef` - Sprawdź czy nie napisałeś nadmiarowego `#endif`
* `Error: list index out of range` - inny błąd z powielonymi definicjami
* `Error: Load Error: String hasn't been close or open` - nie zamknięto stringa w `#data`
* `Error: Load Error: Error while parsing data to device: index 4095 is out of bounds for axis 0 with size 256` - któryś z adresów użytych w `#data` wychodzi poza zakres. (Niekoniecznie pierwszy)

## Undefine Command
* `Error in line 14 ('mo 0xFF, reg[1]'): Error: Undefine command: mo 0xFF, reg[1]` - nie znaleziono nazwy komendy `mo` (pewnie literówka, lub komenda nie istnieje)
* `Error in line 23 ('sub 1, reg[3]'): Error: Undefine command: Can't match command: 'sub' with arguments: ['const', 'reg']` - Nazwa podanej komendy istnieje, ale nie można dopasować typów argumentów. Być może dany procesor nie obsługuje podanej składni.
* `Error: This is currently unsupported: You broke emulator. Congratulations...  'index 4 is out of bounds for axis 0 with size 4'` - Oznacza że doszło do jakiegoś błędu w emulatorze, niepasujące indeksy, wewnętrzny błąd emulatora lub cokolwiek innego
* `Error in line 29 ('mov ram[reg[0]] reg[3]'): Error: Undefine command: Can't match command: 'mov' with arguments: ['ptr']` - Coś jest nie tak z argumentami. W tym przypadku brakuje przecinka.
z
## Invalid Value
* `Error in line 29 ('mov ram[reg[0]], reg[a1]'): Error: Invalid value: a1` - Podana wartość jest nieprawidłowa. W tym przypadku 'a1' nie ma sensu w systemie dziesiętnym.
* `Error in line 29 ('mov ram[reg[0]], reg[0xFO]'): Error: invalid literal for int() with base 16: 'fo'` - Ten sam błąd dla hex'a

## Syntax Error
* `Error in line 29 ('mov ram[reg[0]], reg[1'): Error: Synax error: Expected ']' in argument` - zapomniałeś dodać `]` przy argumencie.
* `Error in line 34 ('jg reg[2], reg[1], SKIP_SWAPP'): Error: Synax error: Cannot interpretate value: skip_swapp` - label dla skoku nie istnieje.
