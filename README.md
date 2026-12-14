# NocTaco
 
Wielostronicowa strona fikcyjnej restauracji **NocTaco** z Krakowa. Lokal gotuje taco wieczorem i w nocy, a zamówienia dowozi własnymi kurierami po całym mieście, także na obrzeża. Projekt indywidualny na zajęcia z przedmiotu Techniki WWW (HTML, CSS, Bootstrap).

**Autor:** Franciszek14

## Strony
 
| Plik | Zawartość |
| --- | --- |
| `index.html` | Strona główna: baner, najpopularniejsze dania, jak to działa, strefy dostawy, opinie |
| `menu.html` | Karta: taco, zestawy, salsy ze skalą ostrości, przekąski i napoje |
| `zamow.html` | Formularz zamówienia: wybór dania, salsy, dodatków i dane do dostawy |
| `dostawa.html` | Strefy dowozu (gratis, 4 zł, 8 zł), godziny i najczęstsze pytania |
| `opinie.html` | Najnowsze opinie i formularz dodawania opinii |
| `dziekujemy.html` | Potwierdzenie złożenia zamówienia |
 
## Zastosowane technologie
 
- **HTML5**: semantyczne znaczniki (`header`, `nav`, `main`, `section`, `article`, `aside`, `footer`, `figure`, `fieldset`, `table`, `details`), hierarchia nagłówków `h1`–`h3`, formularze z etykietami, obrazki z opisami `alt`.
- **CSS3**: Flexbox i Grid, dziedziczenie stylów, selektory potomka, grupowe i atrybutowe, pseudoklasy `:hover` i `:focus` z `transition`, pseudoelementy `::before` i `::after`, media queries (punkty przełączenia 900 px i 600 px), różna stylizacja tekstu (czcionki, wagi, rozmiary).
- **Bootstrap 5.3.9**: siatka (kontener, wiersze i kolumny), nawigacja, przyciski, karty, formularze, listy wyboru, tabele i znaczniki `badge`.
 
## Zastosowane rozwiązania
 
- spójna paleta kolorów na całej stronie,
- układ responsywny dla telefonu, tabletu i komputera,
- dostępność: link "Przejdź do treści", widoczny fokus, etykiety pól formularzy, atrybuty ARIA i opisy `alt`,
- wspólny nagłówek, nawigacja i stopka na każdej stronie.
 
## Plik style.css
 
Własne style są w jednym pliku `css/style.css`, ładowanym po Bootstrapie, więc nadpisują jego domyślny wygląd. Plik jest podzielony na ponumerowane sekcje z krótkimi komentarzami:
 
1. Podstawy (czcionki, kolory, nagłówki, widoczny fokus, link "Przejdź do treści")
2. Przyciski
3. Nagłówek i nawigacja
4. Baner na górze strony głównej
5. Pasek z informacjami
6. Sekcje stron
7. Karty dań
8. Kroki "jak to działa"
9. Dzielnice
10. Opinie
11. Tabele, listy cen i pytania
12. Formularze
13. Stopka
14. Responsywność (media queries)
 
Kolory zapisane są nazwami CSS, a rozmiary w pikselach.
 
## Struktura projektu
 
```
Techniki-www-NocTaco/
  LICENSE
  README.md
  index.html
  menu.html
  zamow.html
  dostawa.html
  opinie.html
  dziekujemy.html
  css/
    bootstrap.min.css
    style.css
  images/
    hero.png
    guacamole.png
    taco-pastor.png
    taco-carnitas.png
    taco-ryba.png
    taco-fasola.png
    taco-krewetki.png
    taco-grzyby.png
  mockups/
    ...
```
 
## Uruchomienie
 
Wystarczy otworzyć plik `index.html` w przeglądarce. Nie trzeba niczego instalować.
 
## Uwagi
 
- Projekt jest statyczny. Formularze zamówienia i opinii nie wysyłają danych na serwer, więc zamówienia nie są nigdzie zapisywane.
- Restauracja, adres, telefon, adres e-mail i opinie są fikcyjne.
- Grafiki dań (pliki PNG w folderze `images/`) zostały wygenerowane z pomocą narzędzia AI na potrzeby projektu.
 
## Licencje
 
- Kod i treść projektu NocTaco: licencja MIT (plik `LICENSE`).
- Bootstrap 5.3.9: licencja MIT. Informacja o licencji znajduje się w nagłówku pliku `css/bootstrap.min.css`.
 
