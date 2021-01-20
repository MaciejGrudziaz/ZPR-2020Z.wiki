# Projekt ZPR 2020Z
### Atomowa lista jedno i dwukierunkowa
Celem projektu było stworzenie biblioteki szablonowej list atomowych, jedno oraz dwukierunkowej. Podstawowym zadaniem tych list jest poprawna obsługa wielowątkowości. Wszystkie zadania z tym związane są ukryte wewnątrz implementacji klas, dlatego użytkonwik końcowy może bezpiecznie korzystać z publicznego interfejsu API biblioteki. Trwałość danych jest zapewniona bezpośrednio w implementacji.

Dzięki implementacji iteratorów listy mogą być obsługiwane przez algorytmy `stl` z biblioteki standardowej.


### Przykład użycia
```c++
atomic::forward_list<int> l;

std::thread th1([&](){
    l.push_front(generateValue());    // lists automatically blocks sectors on push and pop operations
                                      // more about the sectors in the 'lista jednokierunkowa' chapter
});

std::thread th2([&](){
    processValue(l.begin());          // when the non-const iterator is fetched, the list also blocks 
                                      // it's the sector
    l.pop_front();                    // blocks on pop
});
                                      // data durability is preserved in both threads
```

