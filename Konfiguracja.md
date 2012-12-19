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
Wszystkie wpisy to wskaźniki na funkcje, których rezultaty mogą być wstrzyknięte do obiektów w aplikacji.