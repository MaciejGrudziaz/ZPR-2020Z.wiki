# ZPR Projekt
## Atomowa Lista jedno i dwukierunkowa.
Projekt zawiera szablon listy jedno i dwukierunkowe. Razem z implementacją i testami funkcjonalności.
Lista zapewnia dostęp do danych w sposób standardowy - iteratory oraz standardowe metody charakterystyczne dla innych kontenerów są obecne.
Dane jednak mogą być dodawane i usuwane przez wiele wątków jednocześnie - lista dba o dostęp do swoich elementów i niedopuszcza do wyścigów, które mogą spowodować zaburzenie ciągłości listy i utratę danych lub czytanie pustej pamięci.