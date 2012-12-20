Lista problemów do rozwiązania:
* Konstruowany obiekt nie wie, czy zależności mu wstrzykiwane są odpowiednie. Może dojść do sytuacji, w której wstrzyknięty zostanie np. zwykły string w pole, w którym obiekt spodziewa się funkcji. Wyjątek zostanie zgłoszony dopiero przy pierwszej próbie wywołania.
* Wstrzyknięty obiekt nie ma dostępu do zewnętrznego obiektu. M.in. dlatego można wstawić funkcję, a nie metodę (problem ze wskaźnikiem _self_).
