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
