##  Opis metod Listy dwukierunkowej.

Atomic_Blist jest to kontener który pozwala na stałoczasowy dostęp do danych. Pozwala na dodawanie i usuwanie elementów z początku i końca listy. Szybki dostęp do danych wewnątrz listy nie jest obsługiwany. Iterator pozwalana dwukierunkową iteracje elementów. Lista ogranicza dostęp do swoich danych poprzez semafory. Dzięki czemu co wiele wątków może z niej korzystać jednocześnie bez potrzeby implementacji zabezpieczeń przed wyścigami, nadpisywaniem danych przez wątki etc. Lista jest zgodna z typem Container.

## Przegląd metod listy dwukierunkowej

Atomic_Blist<T>() - Konstruktor Listy dwukierunkowej przyjmuje typ danych T. 

T pop_front()  - Metoda usuwająca z początku listy obiekt typu T i zwraca go. 

T pop_back() -  Metoda usuwająca z końca listy obiekt typu T i zwraca go.

void push_back(T new_class) - Metoda dodająca obiekt typu T na koniec listy.

void push_front(T new_class)- Metoda dodająca obiekt typu T na początek listy.

iterator begin() - Metoda zwraca iterator wskazujący na pierwszy element listy.

iterator end()- Metoda zwraca iterator wskazujący na ostatni element listy.

void clear() - Metoda czyści listę.
