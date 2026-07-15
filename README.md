# Korzystanie z relacyjnej bazy danych w ekosystemie Spring (czerwiec 2015)

Celem tego projektu jest zbadanie i porównanie różnych architektur dostępu do danych w aplikacji napisanej w języku Java, opartej na ekosystemie **Spring**, a w szczególności na **Spring JDBC** i **Spring JPA**, zastosowanych w relacyjnej bazie danych.

Odpowiednie materiały teoretyczne i dydaktyczne są dostępne tutaj:  
👉 https://stahe.github.io/pl-spring-database-juin-2015/

---

## Cele projektu

- Zapoznanie się z **warstwową architekturą aplikacji**
- Porównanie dwóch podejść do dostępu do danych:
  - „klasyczne” JDBC
  - JPA (Java Persistence API)
- Pomiar i porównanie **wydajności** obu rozwiązań
- Analiza wyzwań związanych z **przenoszalnością między systemami DBMS**

---

## Ogólna architektura

Aplikacja opiera się na architekturze warstwowej, w której przepływ wykonania przebiega od lewej do prawej:

![](https://stahe.github.io/spring-database-juin-2015/images/10000000000007080000017A09403716.png)


### Rola warstw

#### Warstwa interfejsu użytkownika (UI)
- Punkt dostępu do aplikacji
- Odbiera działania użytkownika
- Wyświetla wyniki

#### Warstwa biznesowa
- Realizuje **reguły biznesowe**
- Przetwarza dane pochodzące z:
  - bazy danych (za pośrednictwem DAO)
  - użytkownika (za pośrednictwem interfejsu użytkownika)
- Może zwracać lub zapisywać wyniki

#### Warstwa DAO (Data Access Object)
- Zapewnia **interfejs dostępu do danych biznesowych**
- Ukrywa techniczne szczegóły dotyczące dostępu do bazy danych
- Jest zależna od zastosowanej technologii (JDBC lub JPA)

#### Warstwa JDBC
- Standardowy interfejs dostępu do relacyjnych baz danych
- Niezależny od systemu DBMS (za pośrednictwem sterowników JDBC)
- Zapewnia dobrą wydajność, ale w praktyce ma ograniczoną przenośność

---

## Przejście na JPA

Od połowy lat 2000 architektura może ewoluować w następujący sposób:

![](https://stahe.github.io/spring-database-juin-2015/images/10000000000006FE000001774C207100.png)

### Cechy charakterystyczne JPA

- Warstwa **JPA** generuje zapytania SQL
- Warstwa DAO:
  - nie zawiera już kodu SQL
  - pracuje z obiektami trwałymi
- Zalety:
  - lepsza przenośność między systemami DBMS
  - abstrakcja od zastrzeżonego kodu SQL
- Wada:
  - wydajność jest generalnie niższa niż w przypadku JDBC

JPA formalizuje koncepcje, które wcześniej zostały wprowadzone przez frameworki takie jak **Hibernate**.

---

## Porównanie JDBC i JPA

Projekt implementuje **dwie odrębne implementacje DAO**:

![](https://stahe.github.io/spring-database-juin-2015/images/10000000000006FE000001774C207100.png)

![](https://stahe.github.io/spring-database-juin-2015/images/10000000000006E10000016947159BE8.png)


### Wspólne ograniczenia

- `DAO1` i `DAO2` implementują **ten sam interfejs `IDAO`**
- Testy jednostkowe są **identyczne** dla obu implementacji
- Cel: porównanie **pod względem funkcjonalności** i **wydajności**

---

## Testy i wydajność

- Testy są przeprowadzane przy użyciu **JUnit**
- Wykorzystywana jest jedna klasa testowa (`JUnitTestsDao`)
- Na podstawie wyników można:
  - sprawdzić zgodność funkcjonalną;
  - porównać czasy wykonania JDBC i JPA;

---

## Przenośność systemów DBMS

Chociaż JDBC dąży do maksymalnej przenośności:
- zastrzeżony język SQL;
- strategie generowania kluczy głównych;
- specyficzne słowa zastrzeżone;

w praktyce ograniczają one tę przenośność.

W ramach tego projektu architektury JDBC i JPA zostały przeniesione na **sześć różnych systemów DBMS**, co wymagało zastosowania specyficznych konfiguracji dla każdego z nich.

---

## Wnioski

Projekt ten ilustruje:
- kompromisy między **wydajnością** a **abstrakcją**
- wybory architektoniczne dotyczące dostępu do danych;
- wkład Springa w strukturyzację i testowalność aplikacji;

Stanowi to narzędzie edukacyjne pozwalające na konkretne zrozumienie JDBC, JPA i ich porównawczych zastosowań w architekturze Springa.

---
