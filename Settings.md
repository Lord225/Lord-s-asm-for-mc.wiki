# Arg Parser
Aby uruchomić plik z argParserem należy uruchomić przez pythona.
```
python compile.py --arg1 --arg2       Działa.
compile.py --arg1 arg2                Nie działa.
```
`compile.py` przyjmuje następujące parametry:
## -h --help
Pokaże szybką ściągę

## -i --input
Plik wejściowy (źródło)


Domyślnie `src/program.lor`


## -o --output
Nazwa pliku wyjściowego

Domyślnie `output/compiled_{CORE_NAME}.txt` lub `output/compiled_{CORE_NAME}.schem`

## -s --save
Sposób zapisu
* `dec` - Zapisz w pliku tekstowym, koduj dziesiętnie
* `pad` - Zapisz w pliku tekstowym, koduj jako liczby dwójkowe wyrównane do bajtu (`00000000`)
* `bin` - Zapisz w pliku tekstowym, koduj jako liczby dwójkowe wyrównane do argumentu
* `py`  - Zapisz w pliku tekstowym, jako json (z metadanymi)
* `raw` - Zapisz w pliku tekstowym, koduj hexadecymalnie, wyrównaj do bajta (`ff ff ff ff`)
* `schem` - Zapisz w pliku `.schem`, używając specjalnego parsera.

Domyślnie: None (Nie wykona zapisu), Polecane: `pad`, `raw`, `schem`
## -c --comments
Jeżeli plik ma zostać zapisany, czy na końcu każdej linijki mają być załączone komentarze z komendami assemblera.
Na przykład:
```0000 0000 0000 0000 | mov 0, reg[0]```

Uwaga, jeżeli użyto sposobu zapisu `schem`, komentarze zostaną zignorowane (narazie)

Domyślnie: `false`
## -r --run
Czy skompilowany program ma zostać przekazany do emulatora
## --logs
Czy emulator ma pokazywać w konsoli wszystkie komendy i skoki.

# default.ini
W pliku `default.ini` znajdują się wszystkie ustawienia programu, w tym wartości domyślne i parametry ArgParsera. Można ustawić inne domyślnie ustawienia aby nie zmieniać go za każdym razem z użyciem argumentów. 

# Ustawienia w pliku
Do pliku źródłowego można dołączyć ustawienia komendą
`#init`. Więcej informacji w zakładce przy opisie składni

## --why
Kompilator bardziej się postara przy wyświetlaniu komunikatu błędu parsowania.

Jeżeli kompilator nie był wstanie określić komendy która została użyta w programie, użyje on wolniejszego algorytmu w celu oszacowania o którą komendę chodziło, wyświetlając sugestie o którą komendę mogło chodzić. 

Przykładowo popełnienie literówki w pliku wejściowym bez `--why` Wyświetli taki komunikat:
```
(base) [..]\Lord-s-asm-for-mc>python compile.py --save pad
Lord's Compiler Redux is working on 'src/program.lor'
**************************************************
Error in line 17:
Parsing error: Cannot parse command: 'mv reg[1], ram[0xA1]', Use --why to use fuzzy search to get more info
```
Z flagą `--why` wyświetli więcej informacji
```
(base) [..]\Lord-s-asm-for-mc>python compile.py --save pad --why
Lord's Compiler Redux is working on 'src/program.lor'
**************************************************
Error in line 17:
Parsing error: Cannot parse command: 'mv reg[1], ram[0xA1]', Maybe you meant: 'mov reg [ arg1 ] , ram [ arg2 ]'
Command differs with:
 *  'mov' != 'mv'
```
Nie należy bezgranicznie ufać tej fladze. Nie gwarantuje poprawnej podpowiedzi.