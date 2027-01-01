V-TAPER ASCENSION — PAKIET PWA

Zawartość:
- index.html: aplikacja
- manifest.webmanifest: dane instalacji
- sw.js: cache offline
- icons/: ikony 192 i 512 px

Publikacja:
1. Wgraj CAŁĄ zawartość tego folderu do hostingu statycznego obsługującego HTTPS.
2. Upewnij się, że index.html znajduje się w katalogu głównym opublikowanej strony.
3. Otwórz otrzymany adres HTTPS w Chrome na Androidzie.
4. W menu Chrome wybierz „Zainstaluj aplikację” lub „Dodaj do ekranu głównego”.

WAŻNE — DANE:
Aplikacja używa localStorage. Dane zapisane w lokalnym pliku content:// nie przenoszą się automatycznie na nową domenę HTTPS.
Przed przejściem wykonaj w starej aplikacji: Instrukcja / kopia danych / Eksportuj kopię JSON.
Po otwarciu PWA zaimportuj tę kopię przez „Importuj kopię JSON”.
Nie usuwaj starej aplikacji ani kopii, dopóki nie potwierdzisz, że treningi, pomiary i rekordy są widoczne w PWA.

PWA wymaga HTTPS. Pakiet nie jest jeszcze opublikowany w internecie.
