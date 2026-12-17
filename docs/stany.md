# Stany
Trudno jest zdefiniować stany bez określenia obiektów, które te stany posiadają. Tu definiuję dwie kluczowe encje: "Zgłoszenie" oraz "Incydent". Żaden z nich nie podlega edycji - każda zmiana skutkuje utworzeniem nowego rekordu, który zostaje zapisany w historii.

Nie jest to kompletna lista pól, które będą miały te encje (pominięto na przykład pola primary key). Są to pola niezbędne do uwzględnienia wszystkich możliwych scenariuszy przebiegu akcji ratunkowej.

## Zgłoszenie
W encji "Zgłoszenie" będą przechowywane wszystkie informacje pochodzące ze wszystkich źródeł. Gdy pojawiają się nowe dane dotyczące tego samego pomieszczenia lub tej samej osoby, dotychczasowy wpis nie jest nadpisywany – zamiast tego tworzony jest nowy, który zostaje dodany do historii.

| Pole            | Typ    | Dopuszczalne wartości | Krótkie wyjaśnienie |
|-----------------|--------|-----------------------|---------------------|
| Czas zgłoszenia | Time   | | Czas kiedy zgłoszenie było wysłane z urządzenia |
| Czas odbioru    | Time   | | Czas kiedy zgłoszenie zostało odebrane przez serwer. Nie musi koniecznie pokrywać się z czasem wysłania |
| Źródło          | Enum   | 'Operator', 'Ochroniarz', 'Formularz', 'Przycisk', 'Czujnik' | Typ źródła obserwacji |
| Autor           | String | Może być puste | Imię osoby, która stworzyła zgłoszenie. To może być operator, ochroniarz lub osoba, która zgłosiła potrzebę pomocy. Pozostawić puste, jeśli zgłoszenie zostało stworzone przez czujnik |
| Obserwacja      | Enum   | 'Wykryto osobę', 'Sala jest pusta', 'Osoba zgłosiła potrzebę pomocy', 'Naciśnięto przycisk pomocy', 'Osobę ewakuowano', 'Urządzenie offline', 'Urządzenie online' |  |
| Osoba           | String | Może być puste (jeśli pole "Sala" **NIE** jest puste) | Imię osoby, potrzebującej pomocy. Jeśli jako źródło ustawiono 'Formularz', to imię danej osoby jest pobrane z przesłanego przez nią formularza. Pozostawić puste, jeśli osoba jest nieznana |
| Sala            |       | Może być puste (jeśli pole "Osoba" **NIE** jest puste) | Sala, której dotyczy zgłoszenie. Jeśli źródłem jest 'Przycisk' lub 'Czujnik', to tu pisze się ich lokalizacja. Jeśli źródłem jest 'Operator', 'Ochroniarz' lub 'Formularz', to nazwa sali bierze się z wypełnionego formularza. Pozostawić puste, jeśli obserwacja nie dotyczy sali |
| Urządzenie      |       | Może być puste | ID urządzenia, którego dotyczy zgłoszenie. Na przykład: czujnik obecności, który wykrył obecność w sali; przycisk pomocy, który został naciśnięty; czujnik, który przestał nadawać informacje i przeszedł w tryb offline |

### Wyjaśnienie wartości enum'ów
| Typ        | Wartość          | Wyjaśnienie |
|------------|------------------|-------------|
| Źródło     | Operator         | Operator wniósł korektę w razie konfliktu |
| Źródło     | Ochroniarz       | Operator wniósł informacje, które dostał od pracownika ochrony
| Źródło     | Formularz        | Dane wysłanę przez osobę, która znajduje się w budynku i potrzebuje pomocy |
| Źródło     | Przycisk         | Dane wysłanę przez ESP32, które ma przycisk pomocy |
| Źródło     | Czujnik          | Dane wysłanę przez czujnik obecności |
| Obserwacja | Wykryto osobę    | Czujnik obecności wysłał dane; osoba zgłosiła swoją lokalizację w formularzu; ochroniarz znalazł osobę |
| Obserwacja | Sala jest pusta  | Czujnik obecności wysłał dane; ochroniarz powiedział operatorowi, że w pomieszczeniu nikogo nie ma.
| Obserwacja | Osoba zgłosiła potrzebę pomocy | Osoba, znajdująca się w budynku wypełniła formularz i wysłała go |
| Obserwacja | Naciśnięto przycisk pomocy | Ktoś nacisnął na przycisk pomocy, Źródło='Przycisk' |
| Obserwacja | Osobę ewakuowano | Ochroniarz zgłosił, że osoba została ewakuowana |
| Obserwacja | Urządzenie offline | Urządzenie (wskazane w polu "Urządzenie") przestało wysyłać heartbeat'y |
| Obserwacja | Urządzenie online | Urządzenie (wskazane w polu "Urządzenie") znowu zaczęło wysyłać heartbeat'y |


## Incydent
W encji "Incydent" przechowywane będą poszczególne etapy incydentu, od jego początku aż do zakończenia. Istniejące już wpisy dotyczące konkretnego incydentu będą dostępne wyłącznie do odczytu. Aby zmienić szczegóły incydentu lub oznaczyć go jako rozwiązany, należy utworzyć nowy wpis. Dzięki temu będziemy mogli śledzić historię incydentów oraz mierzyć szybkość reakcji na nich.

Incydent uważa się za nieaktywny, jeśli ostatni wpis z ID tego incydentu ma stan 'Rozwiązany' lub 'Skasowany'.

| Pole       | Typ    | Dopuszczalne wartości | Krótkie wyjaśnienie |
|------------|--------|----------------------|---------------------|
| ID         | Int    |  | Każdemu incydentowi przypisany jest unikalny identyfikator. Wpisy, które mają taki sam ID dotyczą tego samego incydentu |
| Czas       | Time   |  | Czas stworzenia lub edycji incydentu |
| Stan       | Enum   | 'Czeka na akceptację', 'Przydzielono ochroniarza', 'Aktywny', 'Rozwiązany', 'Skasowany' | |
| Autor      | String |  | Osoba, wprowadzająca zmiany lub tworząca incydent. To może być operator lub osoba, która zgłosiła potrzebę pomocy. W żadnym wypadku **NIE** może być puste |
| Powód      | String |  | **NIE** może być puste |
| Osoba      | String | Może być puste | Imię osoby, potrzebującej pomocy. Pozostawić puste, jeśli osoba jest nieznana |
| Ochroniarz | String | Może być puste | Imię ochroniarza, przydzielonego do incydentu. Może być puste tylko jeśli Stan='Czeka na akceptację' |

### Wyjaśnienie wartości enum'ów
| Typ  | Wartość                | Wyjaśnienie |
|------|------------------------|-------------|
| Stan | Czeka na akceptację    | Incydent został właśnie utworzony i czeka na decyzję operatora |
| Stan | Przydielono ochroniarza | Operator przydzielił ochroniarza do incydentu. Gdy tylko ten wpis znajdzie się w historii, wiemy, że ktoś już zajmuje się danym incydentem, więc nie ma potrzeby wysyłania kolejnej osoby |
| Stan | Aktywny                | Ochroniarz wszedł do budynku |
| Stan | Rozwiązany             | Osoby, potrzebujące pomocy zostały ewakuowane |
| Stan | Skasowany              | Z jakiegoś powodu nikogo nie udało się ewakuować. Na przykład pomieszczenie, w którym wciśnięto przycisk alarmowy, było puste; albo ochroniarz nie jest już w stanie nikomu pomóc |

## ODBIÓR

- **Zniknięcie tagu nie oznacza ewakuacji**. Osobą zostaje uznana jako ewakuowana, kiedy operator tworzy odpowiedni wpis w tabelach "Incydent" ('Rozwiązany') i Zgłoszenie ('Osobę ewakuowano'). Zniknięcie tagu jest osobną obserwacją ('Urządzenie offline') i nie wpływa na przebieg incydentu.

- **Potwierdzenie alarmu nie zamyka zgłoszenia**. Incydent ma osobne stany, 'Przydzielono ochroniarza', 'Aktywny' i "Rozwiązany'. Żeby potwierdzić alarm, operator zmienia stan incydentu na 'Przydzielono ochroniarza', a żeby zamknąć zgłoszenie - na 'Rozwiązany'.

- **Każda zmiana operatora ma autora i powód**: Pola "Autor" i "Powód" w tabeli "Incydent"

## Zdefiniować nieznany, nieaktualny, konflikt oraz źródło i czas obserwacji

- **Nieznany**. Pola "Osoba" oraz "Sala" mogą pozostać puste, co oznacza, że ​​dane te nie są znane.
- **Nieaktualny**. Ponieważ czas obserwacji jest zapisywany, możemy ustalić, które z nich są nadal aktualne, porównując ich czasy.
- **Konflikt** pojawia się, gdy dwa różne źródła przesyłają odmienne informacje, które nie mogą być jednocześnie prawdziwe. Ponieważ żadne dane nie są usuwane, obie informacje pozostają widoczne w historii. Operator może wprowadzić korektę (oznaczając źródło zgłoszenia jako "Operator"), która rozstrzygnie konflikt (nie usuwając go jednak z historii).
- **Źródło**. Źródło każdego zgłoszenia jest zapisywane.
- **Czas obserwacji**. Każde zgłoszenie ma czas utworzenia i czas odbioru przez serwer.