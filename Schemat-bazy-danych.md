## Wszystkie tabele powinny mieć:

- id (`Long`)
- value-object z polami dat:

  - datę utworzenia (niemodyfikowalne, `Instant`, `@PrePersist`)
  - datę modyfikacji (po każdej zmianie, `Instant`, `@PostUpdate`)

## Autor

- imię (`String`)
- nazwisko (`String`)
- narodowość (`Enum`)
- data urodzenia (`Instant`)
- biografia (`byte[]`, `@Lob`)
- `List` < `Książka` > (opcjonalnie)

## Książka

- ISBN (`String`, `@ISBN`)
- tytuł (`String`)
- autor (`Autor`) `@ManyToOne`
- liczba stron (`Integer`)
- data wydania (`Instant`)
- kategoria (`Enum`)
- wydawnictwo (`Wydawnictwo`) `@ManyToOne`
- `List` < `Recenzja` > `@OneToMany`

## Użytkownik

- nazwa użytkownika (`String`)
- hasło (`String`)
- mail (`String`, `@Email`)
- awatar URL (`String`)

+ pola z `UserDetails` (w tym dwie role `USER` i `ADMIN` jako `Enum`)

## Recenzja

- ocena 1-10 (`Integer`)
- nagłówek (`String`)
- treść (`byte[]`, `@Lob`)
- recenzent (`Użytkownik`)

## Wydawnictwo (słownik)

- nazwa (`String`)

![GoBooks](https://user-images.githubusercontent.com/29817358/112817993-553b5780-9083-11eb-9af2-4404591212b4.png)