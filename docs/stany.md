# Encje

Encje wraz z ich odpowiednimi stanami oraz pewnymi innymi polami, które są przechowywane na serwerze.

## Osoba
- Potrzeba pomocy przy przemieszczaniu się: (`Tak`, `Nie`, `Nie wiadomo`)
- Status: (`W budynku`, `Ewuakowana`, `Nieobecna`, `Nie wiadomo`)
- Ostatni czas aktualizowania informacji

**Wyjaśnienie:** Na serwerze będzie przechowywana lista osób znajdujących się w budynku. Ewakuacji nie można zakończyć, dopóki każda osoba nie zostanie oznaczona jako `Ewakuowana` albo `Nieobecna`.  
Przy wejściu do budynku lub wyjścia z budynku, osoba aktualizuje swój status (`W budynku`/`Nieobecna`), i czas aktualizowania tych informacji zostaje zapisany. Jeśli dana osoba nie zaktualizowała swojego statusu przez określony czas (na przykład przez jeden dzień), jej status zostaje zresetowany do `Nie wiadomo`.

## Sala
- Status czujnika obecności: (`Online`, `Offline`, `Nieobecny`)
- Obecność: (`Tak`, `Nie`)
- Czas ostatniego aktualizowania obecności

**Wyjaśnienie:** Dane o sali. Sala może być **nie** wyposażona w czujnik obecności (`Nieobecny`). Sala może nie być wyposażona w czujnik obecności - w takim przypadku jego status ustawiany jest na `Nieobecny`. Jeśli czyjnik jest obecny, ale nie wysyłał informacji przez długi czas, to jego status zmienia się na `Offline`.
Pole "Obecność" przechowuje ostatnią zarejestrowaną informację (albo jej brak), a pole "Czas ostatniego aktualizowania obecności" przechowuje czas, w którym po raz ostatni otrzymano informację z czujnika.

## Incydent
- Status (`Zaakceptowany`, `Przydzielono ochronnikarza`, `Osobę znaleziono`, `Osobę ewuakowano`)
- Sala
- Czas zgłoszenia
- Czas odbioru

**Wyjaśnienie:**
- `Zaakceptowany`: incydent zarejestrowano, ale jeszcze nie przydzielono ochronnikarza do pomocy
- `Przydzielono ochronnikarza`: ochronnikarz zaakceptował incydent, i zaczął poszuk osoby poszukującej pomocy
- `Osobę znaleziono`: ochroniarz odnalazł tę osobę i zaczął prowadzić ją w bezpieczne miejsce
- `Osobę ewuakowano`: osoba została ewakuowana, a incydent został zakończony

"Czas zgłoszenia" to czas nacisnięcia przycisku. Ten czas samo urządzenie wysyła do serwera.  
"Czas odbioru" to czas, kiedy zgłoszenie o incydencie dotarło do serwera. Ten czas serwer zapisuje kiedy otrzymuje zgłoszenie. Te czasy mogą się różnić, jeśli tymczasowo znikało Wi-Fi.

## Wykrycie obecności
- Źródło (`Czujnik obecności`, `Zgłoszenie przez osobę`, `Korekta przez operatora`)
- Czas wykrycia
- Czas odbioru
- Sala
- Osoba (albo `null` jeśli nie wiadomo)

**Wyjaśnienie:** Jeśli czujnik obecności wykryje obecność, to nie wiadomo, która konkretnie osoba znajduje się w danej sali. W takim przypadku pole "Osoba" powinno przyjąć wartość null.  

# Tabeli przejść

## Incydent

| Status | Warunki | Nowy status | Side effect'y |
|--------|---------|-------------|---------------|
| Zaakceptowany | Operator przypisuje ochronnikarza do incydentu | Przydzielono ochronnikarza | |
| Przydzielono ochronnikarza | Ochronnikarz napotkał osobę, która oświadczyła, że ​​potrzebuje pomocy, i przekazał tę informację operatorowi. Operator zmienił stan incydentu| Osobę znaleziono | Operator aktualizuje lokalizację osób w danej sali |
| Osobę znaleziono | Ochronnikarz pomógł tej osobie wydostać się z budynku | Osobę ewuakowano | Operator zmienia status osoby, która się ewakuwała na `Ewakuowana` |

## Status czujnika obecności w sali

| Status | Warunki | Nowy status | Side effect'y |
|--------|---------|-------------|---------------|
| Online/Offline | Odebrano dane z czujnika obecności | Online | Wykrycie obecności jest rejestrowane wraz z czasem, w którym do niego doszło |
| Online | Obecność nie jest wykrywana przez określony czas | Offline | |

## Status obecności w sali

| Obecność | Warunki | Nowa obecność |
|----------|---------|---------------|
| *dowolna* | Wykryto obecność | Tak |
| *dowolna* | Wykryto brak obecności | Nie |

## Status osoby

| Status | Warunki | Nowy status | Side effect'y |
|--------|---------|-------------|---------------|
| *dowolny* | Osoba oświadcza, że weszła do budynku | W budynku | |
| *dowolny* | Osoba oświadcza, że ​​wyszła z budynku w sytuacji innej niż awaryjna | Nieobecna | |
| *dowolny* | Osoba oświadcza, że ​​wyszła z budynku podczas ewakuacji | Ewakuowana | Jeśli dana osoba już wcześniej zgłosiła incydent, ten incydent zostaje zaznaczony jako `Osobę ewakuowano`, a operator oraz pracownik ochrony przypisany do tego incydentu otrzymują stosowny komunikat |
| Ewakuowana | Operator ogłasza zakończenie sytuacji awaryjnej | Nieobecna | |