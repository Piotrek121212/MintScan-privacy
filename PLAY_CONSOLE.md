# MintScan: publikacja stron i przygotowanie Google Play

## Pliki

- `index.html` â€” strona gĹ‚Ăłwna dokumentĂłw.
- `privacy.html` â€” polityka prywatnoĹ›ci PL/EN.
- `account-deletion.html` â€” instrukcja zgĹ‚oszenia usuniÄ™cia konta PL/EN.

## Przed publikacjÄ…

1. W `privacy.html` i `account-deletion.html` zastÄ…p wszystkie teksty w nawiasach kwadratowych:
   - peĹ‚nÄ… nazwÄ… administratora (osoba lub firma) i adresem;
   - dziaĹ‚ajÄ…cym, publicznym adresem kontaktowym, ktĂłry bÄ™dzie regularnie obsĹ‚ugiwany;
   - adresem do wnioskĂłw o usuniÄ™cie danych (moĹĽe byÄ‡ ten sam kontakt).
2. SprawdĹş tekst z aktualnÄ… wersjÄ… aplikacji, konfiguracjÄ… Firebase i wszystkimi bibliotekami doĹ‚Ä…czonymi do wydania. Nie publikuj, dopĂłki procedura opisana na stronie usuwania konta nie dziaĹ‚a w praktyce.
3. Opublikuj folder `docs` w repozytorium GitHub, a nastÄ™pnie w ustawieniach repozytorium wybierz **Settings â†’ Pages â†’ Deploy from a branch â†’ main â†’ /docs** (nazwy opcji mogÄ… siÄ™ zmieniÄ‡).
4. Po udostÄ™pnieniu strony sprawdĹş w przeglÄ…darce adresy:
   - `https://<login-github>.github.io/<repozytorium>/`
   - `https://<login-github>.github.io/<repozytorium>/privacy.html`
   - `https://<login-github>.github.io/<repozytorium>/account-deletion.html`
5. W Play Console wklej peĹ‚ny, publicznie dostÄ™pny adres `privacy.html` do pola polityki prywatnoĹ›ci, a `account-deletion.html` do pola adresu usuwania konta. Nie uĹĽywaj lokalnego adresu pliku ani adresu prywatnego repozytorium.

## WaĹĽne: zgodnoĹ›Ä‡ funkcji usuwania

MintScan pozwala zalogowaÄ‡ siÄ™ przez Google i synchronizowaÄ‡ kolekcjÄ™. Sama strona z adresem e-mail nie dodaje Ĺ›cieĹĽki usuniÄ™cia konta wewnÄ…trz aplikacji. W aktualnie sprawdzonym kodzie nie znaleziono takiej funkcji. Google Play wymaga Ĺ›cieĹĽki w aplikacji oraz dziaĹ‚ajÄ…cego zasobu internetowego do ĹĽÄ…dania usuniÄ™cia konta i zwiÄ…zanych danych. Przed deklaracjÄ… w Play Console trzeba wdroĹĽyÄ‡ i sprawdziÄ‡ usuwanie konta z poziomu aplikacji, a proĹ›by e-mailowe faktycznie obsĹ‚ugiwaÄ‡.

RÄ™czna obsĹ‚uga proĹ›by wymaga weryfikacji wĹ‚aĹ›ciciela, usuniÄ™cia uĹĽytkownika z Firebase Authentication oraz wszystkich dokumentĂłw w `users/{uid}`: `cards` wraz z podkolekcjami `priceHistory` i `portfolioHistory`. Samo usuniÄ™cie konta Firebase Authentication nie usuwa dokumentĂłw Firestore. Nie obiecuj czasu realizacji, dopĂłki nie ustalisz i nie zapewnisz takiego procesu.

## WstÄ™pne notatki do deklaracji Data safety

To notatki z przeglÄ…du kodu, nie gotowa ani zatwierdzona deklaracja. Przed wypeĹ‚nieniem sprawdĹş definicje pĂłl w aktualnej Play Console, polityki Google/Firebase/Gemini oraz dane zbierane przez dokĹ‚adnie te wersje SDK, ktĂłre trafiÄ… do wydania.

- **Odbiorcy:** aplikacja dla kolekcjonerĂłw ogĂłlnie, nie jest kierowana do dzieci (potwierdzone przez wĹ‚aĹ›ciciela aplikacji).
- **Reklamy:** w kodzie aplikacji nie znaleziono integracji reklamowej.
- **Konto:** Google Sign-In/Firebase Authentication. MoĹĽliwe dane konta udostÄ™pniane przez Google to identyfikator, adres e-mail, nazwa i zdjÄ™cie profilu.
- **Kolekcja:** po zalogowaniu Firestore przechowuje identyfikatory i dane kart, notatki, miniatury, ceny zakupu i wyceny oraz historiÄ™ cen i portfela. W trybie goĹ›cia dane sÄ… lokalne; Android moĹĽe obejmowaÄ‡ plik kolekcji i ustawienia kopiÄ… zapasowÄ….
- **Obrazy:** skaner wysyĹ‚a zmniejszony obraz karty do Google Gemini w celu rozpoznania; przy zapisie karty miniatura moĹĽe pozostaÄ‡ w kolekcji.
- **Zakupy:** subskrypcje obsĹ‚uguje Google Play Billing. Aplikacja nie dostaje numeru karty pĹ‚atniczej.
- **Dostawcy:** Firebase/Google, Gemini i zewnÄ™trzne bazy kart oraz kursĂłw walut. Zapytania mogÄ… zawieraÄ‡ nazwÄ™, numer lub kod zestawu karty.
- **Niepotwierdzone bez audytu SDK:** czy klasyfikowaÄ‡ konkretne dane jako zbierane/udostÄ™pniane, wymagane/opcjonalne i usuwane, a takĹĽe automatyczne identyfikatory diagnostyczne lub dane techniczne wysyĹ‚ane przez SDK.
- **Usuwanie konta:** nie deklaruj go jako dostÄ™pnego, dopĂłki Ĺ›cieĹĽka w aplikacji i publiczna procedura internetowa nie sÄ… wdroĹĽone, dziaĹ‚ajÄ…ce i sprawdzone.

Polityka prywatnoĹ›ci powinna odpowiadaÄ‡ rzeczywistemu zachowaniu aplikacji. To techniczny szkic do weryfikacji, nie porada prawna.

