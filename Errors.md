# Co zwraca kompilator (?)
```
(py39) PS H:\scripts\Lord's asm\Lord-s-asm-for-mc> python compile.py --save pad --run --logs
Lord's Compiler Redux is working on 'src/program.lor'
Loading  [####################################]                              // Pierwsze załadowanie pliku
Reloading  [####################################]                            // Ponowne ładowanie pliku z dodatkowymi 
Parsing  [####################################]                              // Parsowanie
Saving  [####################################]                               // Zapisywanie outputu

Output files:                                                                // Lista zapisanych plików i nazwa entrypoint'a
     CORE0 output\compiled_CORE0.txt
     CORE1 output\compiled_CORE1.txt
Evaluating  [####################################]                           // Ewaluacja informacji potrzebnych dla emulatora

Writing data to device                                                       // Wpisywanie danych do emulatora
Starting Emulation                                                           // Rozpoczęcie emulacji

 0x00: 11 ff 11 fe f1 a1 11 00 f1 a2 d1 a2 d3 a0 4b 10  ..............K.     // Wynik działania komendy #debug ram, wyświetlająca zawartość ramu
 0x10: f0 c1 12 01 38 c2 b9 1e e1 11 01 44 e2 34 d2 a0  ....8......D.4..     // Od lewej: * Adres wiersza w hex
 0x20: bc 11 11 01 d2 a2 36 f2 a2 13 0f be 0a 01 00 00  ......6.........     //           * 16 Wartości ramu od adresu 0x10 do 0x1f
 0x30: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00  ................     //           * Reprezentacja w ASCII
 0x40: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00  ................
 0x50: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00  ................
 0x60: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00  ................
 0x70: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00  ................
 0x80: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00  ................
 0x90: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00  ................
 0xa0: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00  ................
 0xb0: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00  ................
 0xc0: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00  ................
 0xd0: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00  ................
 0xe0: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00  ................
 0xf0: 4e 49 57 44 57 49 4a 44 57 4d 49 4f 45 41 42 44  NIWDWIJDWMIOEABD

0 mov 255, reg[1]                                                              // Deasemblacja instrukcji procesora i aktualny adres wskaźnika programu
2 mov 254, reg[1]
4 mov reg[1], ram[161]
6 mov 0, reg[1]
[...]                                                                          // Usunięto ~2k linii z komendami procesora
36 mov ram[162], ram[2]
38 add reg[1], reg[2]
39 mov reg[2], ram[162]
41 mov 15, reg[3]
43 cmp reg[3], reg[2]

 0xf0: 41 42 44 44 44 45 49 49 49 4a 4d 4e 4f 57 57 57  ABDDDEIIIJMNOWWW       // Wynik działania komendy #debug ram(240, 256) (wycinek ramu)

breakpoint                                                                     // Emulator pauzuje prace i czeka na reakcje

Emulation finished                                                             // Informacja o zakończeniu pracy emulatora
Took: 328.125ms                                                                // Całkowity czas pracy emulatora
Per command: 223.06μs                                                          // Średni czas poświęcony na każdy tick emulacji
Machine took: 2027 steps, estimated execution time: 614.2s                     // Ilość ticków które wykonała maszyna i oczekiwany czas wykonania
```
## Komunikaty błędu
```
**************************************************
Error in line 41:                                                              // Numer linii w pliku w której wystąpił błąd
Parsing error: Cannot parse command: 'dd reg[1], reg[0]'                       // Informacja o błędzie
```
## Najpopularniejsze błędy
* `Parsing error: Cannot parse command: '<CMD>'` - Niepoprawna instrukcja procesora.
mogą się nie zgadzać typy argumentów, nazwy, nawiasy lub etykieta nie istnieje. Należy dokładnie sprawdzić wskazaną linijkę.
* `Parsing error: Value '100' is not within bounds for argument: 'r2' in command: 'add reg reg' (argument is 2 bit long)` -
Komenda została poprawnie sprasowana, typy argumentów się zgadzają ale któryś argument posiada nieprawidłową wartość (nie mieści się w argumencie)


