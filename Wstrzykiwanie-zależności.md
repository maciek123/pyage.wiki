Wstrzykiwania zależności dokonuje się poprzez dekorator @Inject, zalecane jest jego stosowanie wyłącznie w odniesieniu do konstruktorów. Jako argumenty przyjmuje nazwy atrybutów, które mają być ustawione w obiekcie po jego skonstruowaniu. Nazwy powinny pokrywać się z odpowiadającymi wpisami w konfiguracji (więcej o konfiguracji [tutaj](https://github.com/maciek123/pyage/wiki/Konfiguracja)).

Przykład - prosty algorytm genetyczny:
```python
from pyage.inject import Inject

class Computation:
    @Inject("population_generator", "stop_condition", "op")
    def __init__(self):
        pass

    def run(self):
        population = self.population_generator()
        while True:
            for operator in self.op:
                operator(population)
            if  self.stop_condition.should_stop(population):
                break
```
Do obiektu zostaną dodane trzy pola: population_generator, stop_condition oraz op (lista operatorów). Wartościami będą obiekty zwrócone przez funkcje zdefiniowane w konfiguracji pod odpowiadającymi nazwami.

Warto zauważyć, że np. population_generator to funkcja, zatem mamy tutaj do czynienia z dodaniem fragmentu kodu do obiektu. 