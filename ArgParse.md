# ArgParser
Plik `main.py` przyjmuje następujące argumenty:
## -f --file
Nazwa pliku z programem, 
Domyślnie Program.lor
## -a --action
Tryb pracy programu:
* build       - zbuduj i emuluj program
* compile-dec - zbuduj i zapisz program w systemie dziesiętnym
* compile-csv - zbuduj i zapisz program jako csv
* compile-bin - zbuduj i zapisz program w systemie binarnym
* compile-py  - zbuduj i zapisz program jako Pythona lista (TODO update do ogórasów)
* refactor    - zbuduj i zapisz plik używając **ludzkiego** języka
* interprate  - interpretuj i emuluj program linijka po linijce (wolne)
* everything  - zbuduj, zapisz jako plik binarny i emuluj program
Domyślnie: build
## -p --profile
Podaj nazwę profilu procesora (pliku json) zawierającego definicje komend, link do emulatora i parametry procesora
Domyślnie "None" (Trzeba zawsze podać)
## -o --outfile
Nazwa pliku wynikowego
Domyślnie: Binary.txt
## -i --info
Poziom ostrzeżeń emulatora (przepełnienia, nielegalne ruchy, błędy ect)
* warnings - tylko ostrzeżenia
* errors - tylko błędy
* both - błędy i ostrzeżenia
* None - nic
Domyślnie: None
## -e --onerror
Akcja przy napotkaniu błędu
* interupt - Wyświetli ładny błąd i będzie czekać na input z klawiatury
* abort    - Wyświetli ładny błąd i zakończy skrypt
* None     - Wyrzuci brzydki pythonowy błąd
Domyślnie: abort
## -o --offset
Ustawienia ważne przy budowaniu, kompilator przesunie adresy programu o daną wartość, dzięki temu program nie musi zaczynać się od linijki 0
Dla przykładu
Program.lor:
```
   []
   :CORE0
0.    KOMENDA
1.    :skocz_tu
2.    KOMENDA
3.    jmp skocz_tu
4.    KOMENDA
```
Compiled.txt po `main.py -file Program.lor -action refactor -offset 0
```
   :CORE0
0.    KOMENDA
1.    KOMENDA
2.    jmp 1
3.    KOMENDA
```
Compiled.txt po `main.py -file Program.lor -action refactor -offset 10
```
   :CORE0
10.    KOMENDA
11.    KOMENDA
12.    jmp 11
13.    KOMENDA
```
## -l --logmode
Tryb wyświetlania komend podczas emulacji
* short - Proste, krótkie powiadomienia
* long  - Pełne, ładne komendy
* None  - Nie wyświetlaj nic
Domyślnie: None
## -s --speed
Ogranicz prędkość emulacji (podawana w hz), podanie -1 oznacza maksymalną możliwą prędkość
Domyślnie: -1
## --const NAZWA
Zdefiniuj stałą, zostanie ona dodana do stałych i uwzględniona przy budowaniu

