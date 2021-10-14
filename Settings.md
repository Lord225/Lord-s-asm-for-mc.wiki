# Arg Parser
Aby uruchomić plik z argParserem należy uruchomić przez pythona.
```
python compile.py --arg1 --arg2       Działa.
compile.py --arg1 arg2                Nie działa.
```
`compile.py` przyjmuje następujące parametry:
## -h --help
Pokaże szybką ściągę

## -f --file
Nazwa pliku z programem

Domyślnie src/program.lor
## -o --outfile
Nazwa pliku wynikowego. Jeżeli ma zostać zapisane w wielu plikach, na końcu zostanie dołączona informacja z którego rdzenia jest to kod na przykład `compiled_CORE0.txt` zamiast `compiled.txt`


Domyślnie: compiled/compiled.txt
## -s --save
format z jakim ma zostać zapisana binarka.
* dec - argumenty zarówno w systemie dziesiętnym jak i dwójkowym
* raw - argumenty w systemie binarnym, wyrównane do co czwartego bitu tzn `0000 0000 0000`
* bin - argumenty w systemie binarnym, wyrównane do argumentów
* py  - surowy zapis pythona


Domyślnie: None (Nie wykona zapisu)
## -c --comments
Jeżeli plik ma zostać zapisany, czy na końcu każdej linijki mają być załączone komentarze z komendami assemblera.
Na przykład:
```0000 0000 0000 0000 | mov 0, reg[0]```


Domyślnie: false
## -r --run
Czy program ma zostać zemulowany
## --logs
Czy emulator ma pokazywać w konsoli wszystkie komendy i skoki.

# default.ini
W pliku `default.ini` znajdują się wszystkie ustawienia programu, w tym wartości domyślne i parametry ArgParsera. Można ustawić inne domyślnie ustawienia aby nie zmieniać go za każdym razem z użyciem argumentów. 

# Ustawienia w pliku
Do pliku źródłowego można dołączyć ustawienia komendą
`#init`. Więcej informacji w zakładce przy opisie składni
