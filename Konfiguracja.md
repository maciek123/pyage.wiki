Konfiguracja wczytywana jest z plików Pythona (*.py). Nazwa pliku z konfiguracją powinna być przekazana jako argument linii poleceń. Dzięki zgodności ze składnią języka, pliki mogą być w prosty sposób (poprzez [zaimportowanie modułu](http://docs.python.org/2/reference/simple_stmts.html#grammar-token-import_stmt) ) wczytane i sparsowane.

Poza standardowymi właściwościami, konfiguracja obejmuje także obiekty, które następnie mogą być wykorzystane w aplikacji. Ilustruje to poniższy przykład:  
```python
#przykładowa konfiguracja dla algorytmu genetycznego

import operators

population_generator = operators.points_population_generator_factory
op = lambda: [operators.random_selection, operators.random_mutation, operators.rosenbrock_evaluation]
stop_condition = operators.RandomStopCondition

event_manager = lambda: operators.event
```
Wszystkie wpisy to wskaźniki na funkcje, których rezultaty mogą być wstrzyknięte do obiektów w aplikacji. Szczegóły zostały opisane [tutaj.](https://github.com/maciek123/pyage/wiki/Wstrzykiwanie-zale%C5%BCno%C5%9Bci) 

W powyższym przykładzie mamy do czynienia z różnymi strategiami tworzenia obiektów:
* population_generator - zgodnie z nazwą funkcja points_population_generator_factory tworzy generator populacji, zostanie ona wywołana za każdym razem, gdy jakiś obiekt będzie chciał ten generator "otrzymać". Od jej wewnętrznej implementacji zależy czy każdy otrzyma ten sam obiekt, czy może zostanie stworzonych więcej.
* op (lista operatorów) - funkcja za każdym razem zwraca listę tych samych elementów, zostanie ona wstawiona do każdego obiektu, który jej potrzebuje. Każdy z nich otrzyma tę listę.
* stop_condition - do tej właściwości został przypisany konstruktor klasy RandomStopCondition, zatem za każdym razem stworzony zostanie nowy obiekt