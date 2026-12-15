# All-in Systems: strona-wizytówka

Strona marki **All-in Systems** (Mariusz Wiszowaty, Białystok): strony internetowe, wizytówki Google i automatyzacje dla małych i średnich firm.

Bez serwera: otwierasz `index.html` w przeglądarce i działa.

## Pliki

- `index.html`: strona główna
- `polityka-prywatnosci.html`: polityka prywatności
- `strona-dla-*.html`: 9 podstron branżowych (salony beauty, gabinety, warsztaty, gastronomia, budowlanka, sklepy lokalne, trenerzy, akademie sportowe, biura usługowe). Na każdej kafelki z rodzajami działalności przewijają do szczegółów niżej na tej samej stronie
- `branze.css`: wspólny styl podstron branżowych (strona główna ma własne style)
- `podglad-strony.html`: ankieta do bezpłatnego podglądu strony (kolory, co pokazać). Adres usługi formularzy wpisuje się w ustawieniach na dole pliku, tak jak w `index.html`
- `sitemap.xml`, `robots.txt`: mapa strony dla Google

## Do uzupełnienia

- [ ] E-mail, telefon i WhatsApp: w `index.html`, w bloku `USTAWIENIA KONTAKTU` (na dole pliku)
- [ ] Podłączenie formularza (np. Formspree albo Web3Forms): adres w tym samym bloku, pole `formularz`
- [ ] E-mail i nazwa usługi formularza w `polityka-prywatnosci.html`
- [ ] Zdjęcie w sekcji „O mnie”
- [ ] Sekcja **Realizacje**: usunąć `hidden` przy `id="realizacje"` i wpisać prawdziwe projekty
- [ ] Sekcja **Opinie**: usunąć `hidden` przy `id="opinie"` i wpisać prawdziwe opinie (za zgodą klientów)
- [ ] Polityka prywatności: przegląd przez osobę znającą RODO

## Styl

Czarny `#0B0B0B`, biały `#F2F2F2`, czerwony `#FF2D2D`. Czcionki: Archivo Black i JetBrains Mono (Google Fonts).
