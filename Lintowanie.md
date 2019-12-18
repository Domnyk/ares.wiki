Aby w PRach nie pojawiały się modyfikacje wynikające z dodania spacji, znaku nowej linii etc. proponuję skorzystać z TSLinta i githooków.

To co należy zrobić:
1. Zmienić nazwę pliku `ares/.git/hooks/pre-commit.sample` na `ares/.git/hooks/pre-commit`
2. Podmienić zawartość tego pliku na [taką](https://gist.github.com/Domnyk/44d83f8ee14fd9cb461591c5138e104a).

Od teraz przed zacommitowanien plików sprawdzane będą reguły lintowania zdefiniowane w `tslint.json`. 

Błędy w lintowaniu można automatycznie naprawiać wpisując w konsoli `tslint --project . --fix` z poziomu katalogu głównego projektu.
