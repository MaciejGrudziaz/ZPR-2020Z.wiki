# atomic::forward_list
### atomowa lista jednokierunkowa

###### zdefiniowana w: `atomic/src/forward_list.h`
###### implementacja: `atomic/src/forward_list.hpp`
```c++
template<
    class T, 
    class lock_policy
> class forward_list;
```
#### Parametry szablonu:
**`T`** - typ danych przechowywany w liście

**`lock_policy`** - polityka blokowania wątków (domyślnie `atomic::exception_policy`); dostępne polityki blokowanie znajdują się w pliku `atomic/src/thread_policy.h`
***
Atomowa lista jednokierunkowa jest kontenerem wspierającym wewnętrznie wielowątkowość oraz udostępniającym jedynie iterator jednokierunkowy. Ponieważ jej głównym zadaniem jest bezpieczna implementacja operacji wielowątkowych, nie należy jej używać do prostych zadań jednowątkowych, posiada ona duży narzut pamięciowy oraz czasowy ze względu na obsługę blokad.

### Sektory
Cechą charakterystyczną implementacji tej listy jest jej wewnętrzny podział na sektory. Można korzystać z listy bez wykorzystania możliwości jej sektorów, używając jedynie prostych iteratorów. Aby jednak w pełni wykorzystać możliwości listy, należy poznać możliwości sektorów.

Wewnętrzna implementacja listy opiera się, jak wspomniano powyżej, na sekotrach. Sektor jest jednostką agregującą pojedyncze wartości przechowywane w liście. W ten sposób sama lista jednokierunkowa jest listą jednokierunkową sektorów, które zawierają listę jednokierunkową wartości właściwych.

Implementacja ta umożliwia wykorzystywanie listy przez wiele wątków jednocześnie, gdzie każdy wątek operuje na pojedynczym sektorze. W ten sposób równolegle jeden wątek może przetwrzać dane w jednym sektorze, a inny może tworzyć nowe dane i dołączać je do początka listy (o ile sektor zawierający początek i sektor przetwarzany są rozłączne).

Blokowanie na liście odbywa się tylko na poziomie sektorów. W tym wypadku jeśli jeden wątek uzyskał dostęp do sektora (poprzez pobranie iteratora), ma on bezpośredni dostęp do wartości przechowywanych w całym sektorze, bez narzutu związengo z blokowaniem.

W przypadku wielokrotnej próby dostępu do tego samego sektora, lista może zablokować wątek, zwrócić wyjątek bądź przejść bezpośrednio do sektora bez sprawdzania możliwości dostępu (w tym wypadku uzytkownik rezygnuje z bezpiecznej obsługi wielowątkowości).

### Typy
typ              | definicja
-----------------|-----------
`value_type`     | `T`
`lock_policy`    | polityka blokowania dostępu do listy
`sector`         | sektor
`sector_iterator`| iterator dla sektorów
`iterator`       | iterator jednokierunkowy
`const_iterator` | stały itertor jednokierunkowy

### Metody
`constructor(sector_size = 10)` konstruktor domyślny

`constructor(std::initializer_list<T>, sector_size = 10)` konstruktor z listą inicjalizacyjną

`constructor(T val, count, sector_size = 10)` konstruktora inizjalizujący listę `count` wartościami `val`
___
`clear()` usuwa wszystkie elementy z listy

`size()` zwraca długość listy

`empty()` sprawdza czy lista jest pusta
___
`push_front(const T&)` wstawia wartość do listy

`push_front(T&&)` wstawia wartość do listy (r-value)

`pop_front()` usuwa wartość z listy

`begin()` zwraca iterator na początek listy (blokujący)

`begin() const` zwraca stały itearator na początek listy (nieblokujący)

`cbegin()` zwraca stały itearator na początek listy (nieblokujący)

`end()` zwraca iterator na jeden element za końcem listy
`end() const` zwraca stały iterator na jeden element za końcem listy
`cend()` zwraca stały iterator na jeden element za końcem listy
