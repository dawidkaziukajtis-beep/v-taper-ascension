V-TAPER ASCENSION — PAKIET PWA

Zawartość:
- index.html: aplikacja
- manifest.webmanifest: dane instalacji
- sw.js: cache offline
- icons/: ikony 192 i 512 px

Adres aplikacji (GitHub Pages, HTTPS):
https://dawidkaziukajtis-beep.github.io/v-taper-ascension/

Repozytorium:
https://github.com/dawidkaziukajtis-beep/v-taper-ascension

Publikacja:
1. Wgraj CAŁĄ zawartość tego folderu do hostingu statycznego obsługującego HTTPS.
2. Upewnij się, że index.html znajduje się w katalogu głównym opublikowanej strony.
3. Otwórz adres HTTPS w Chrome na Androidzie.
4. W menu Chrome wybierz „Zainstaluj aplikację” lub „Dodaj do ekranu głównego”.
5. Uruchom aplikację z ikony na ekranie głównym — działa w trybie standalone i offline po pierwszym poprawnym załadowaniu.

WAŻNE — DANE:
Aplikacja używa localStorage pod kluczem vTaperTrackerV1. Dane zapisane w lokalnym pliku content:// nie przenoszą się automatycznie na nową domenę HTTPS.
Przed przejściem wykonaj w starej aplikacji: Instrukcja / kopia danych / Eksportuj kopię JSON.
Po otwarciu PWA zaimportuj tę kopię przez „Importuj kopię JSON” w zakładce Postępy → Kopia zapasowa (sekcja „Import / eksport”).
Nie usuwaj starej aplikacji ani kopii, dopóki nie potwierdzisz, że treningi, pomiary i rekordy są widoczne w PWA (zakładki Postępy i Historia).
PWA wymaga HTTPS. GitHub Pages zapewnia HTTPS.
