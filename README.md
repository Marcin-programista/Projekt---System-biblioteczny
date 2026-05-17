# Projekt---System-biblioteczny
## Opis projektu

Projekt przedstawia prosty system biblioteczny napisany w języku C#. Program umożliwia dodawanie materiałów bibliotecznych, takich jak książki i e-booki, wyświetlanie ich oraz wypożyczanie.

Celem projektu jest pokazanie zastosowania elementów programowania obiektowego.

## Zastosowane elementy

W projekcie wykorzystano:

- **klasy** — `Biblioteka`, `Ksiazka`, `Ebook`, `Repositorium<T>`,
- **konstruktory** — inicjalizacja obiektów,
- **właściwości** — np. `Tytul`, `Autor`, `CzyWypozyczony`,
- **indeksatory** — dostęp do elementów repozytorium jak do tablicy,
- **składowe statyczne** — licznik wypożyczeń w klasie `StatystykiBiblioteki`,
- **dziedziczenie** — `Ksiazka` i `Ebook` dziedziczą po `MaterialBiblioteczny`,
- **polimorfizm** — metoda `Opis()` działa inaczej dla książki i e-booka,
- **interfejs** — `IWypozyczalny`,
- **klasę abstrakcyjną** — `MaterialBiblioteczny`.

## Elementy dodatkowe

W programie zastosowano również:

- **typy ogólne i kolekcje** — `Repositorium<T>` oraz `List<T>`,
- **delegacje i zdarzenia** — informacja o wypożyczeniu materiału,
- **przeciążanie operatorów** — operator `+` dla klasy `Ksiazka`,
- **programowanie asynchroniczne** — metoda `SymulujZapisDoBazyAsync()`,
- **refleksję** — odczyt właściwości klasy `Ksiazka`.

## Uruchomienie

Aby uruchomić projekt:

```bash
dotnet run
