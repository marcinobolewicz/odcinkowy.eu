# odcinkowy.eu

Strona aplikacji Odcinkowy: wizytówka z odznakami sklepów, polityka prywatności, warunki korzystania i wsparcie. Adresy dokumentów są w aplikacji (ekran „O aplikacji”) i w formularzach App Store i Google Play, więc ich nie zmieniamy:

- https://odcinkowy.eu/prywatnosc/
- https://odcinkowy.eu/warunki/
- https://odcinkowy.eu/wsparcie/

Zwykły HTML i CSS, bez builda, skryptów, ciasteczek i analityki, na hostingu OVH. Wygląd według plansz „Strona www” na kanwie makiet: tokeny kolorów jak w apce, jasny albo ciemny motyw według ustawienia systemu. Kod aplikacji jest w repozytorium `odcinkowy` (zadanie #131).

## Pliki

| Plik | Co to |
| --- | --- |
| `index.html` | Wizytówka: hero z telefonami, „Co potrafi”, „Pobierz”, stopka |
| `prywatnosc/`, `warunki/`, `wsparcie/` | Dokumenty |
| `styles.css` | Tokeny (jasne w `:root`, ciemne w `prefers-color-scheme: dark`) i układ: od 1024 px dwie kolumny w hero |
| `fonts/` | Barlow i Barlow Condensed (OFL, `fonts/OFL.txt`), hostowane razem ze stroną, żeby nie łączyć się z Google Fonts |
| `favicon.svg`, `apple-touch-icon.png` | Ikona apki (wariant E, `docs/icon/odcinkowy-ikona.svg` w repozytorium `odcinkowy`) |
| `og.png` | Podgląd linku (1200 × 630): hero w ciemnym motywie |
| `badges/` | Oficjalne odznaki sklepów po polsku, bez przerabiania: `app-store.svg` z Apple Marketing Tools i `google-play.png` ze strony odznak Google Play. PNG Google ma przezroczysty margines, który `styles.css` zjada ujemnym marginesem, żeby obie odznaki miały tę samą widoczną wysokość (`--badge-height`: 48 px, od 1024 px 56 px) |
| `.htaccess` | Przekierowanie HTTP na HTTPS i nagłówki bezpieczeństwa, patrz „Nagłówki” |

Ikony funkcji pochodzą z Lucide (licencja ISC).

## Sklepy

Odznaki w hero i w „Pobierz” prowadzą do kart apki:

- App Store: https://apps.apple.com/pl/app/odcinkowy/id6826824938 (apka jest tylko w polskim sklepie, więc link ma `/pl/`);
- Google Play: https://play.google.com/store/apps/details?id=pl.shredmate.odcinkowy. Dopóki karta nie jest publiczna, w obu miejscach stoi zaślepka `<span class="badge badge-soon">` „Wkrótce w Google Play”. Gdy karta zacznie działać, zamień ją na `<a class="badge badge-play" href="https://play.google.com/store/apps/details?id=pl.shredmate.odcinkowy"><img src="/badges/google-play.png" alt="Pobierz z Google Play" width="162" height="63"></a>`, a potem usuń z `styles.css` style `.badge-soon` i token `--badge-border`.

Gdy telefony w hero zastąpią prawdziwe zrzuty z apki, wstaw je jako `<picture>` z wersją ciemną w `media="(prefers-color-scheme: dark)"` i odśwież `og.png` (zrzut hero 1440 × 756 w ciemnym motywie, zmniejszony do 1200 × 630).

## Nagłówki

`.htaccess` przekierowuje HTTP na HTTPS i dodaje do każdej odpowiedzi sześć nagłówków, które ocenia [securityheaders.com](https://securityheaders.com/?q=odcinkowy.eu&followRedirects=on): `Strict-Transport-Security`, `Content-Security-Policy`, `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy` i `Permissions-Policy`.

- Polityka CSP pozwala tylko na własny CSS, obrazki i fonty. Skrypt, atrybut `style` w HTML albo zasób z innej domeny przeglądarka zablokuje, więc po takiej zmianie strony dopisz źródło do polityki.
- Pliki SVG mają własną politykę, bo odznaka App Store trzyma kolory w atrybutach `style`.
- HSTS każe przeglądarce przez rok łączyć się tylko po HTTPS, więc certyfikat na hostingu musi być stale włączony.

Po wgraniu `.htaccess` sprawdź:

```sh
curl -sI http://odcinkowy.eu/ | grep -iE "^HTTP|^location"   # 301 i https://odcinkowy.eu/
curl -sI https://odcinkowy.eu/ | grep -iE "^HTTP|strict-transport|content-security|x-content-type|x-frame|referrer-policy|permissions-policy"   # 200 i sześć nagłówków
```

Gdy strona zwraca błąd 500 albo przekierowuje w kółko, usuń `.htaccess` z serwera: strona działa wtedy jak przed zmianą.

## Publikacja

Strona stoi na hostingu OVH domeny (cluster129, HTTPS od OVH). Po zmianie w `main` wgraj przez FTP (`ftp.cluster129.hosting.ovh.net`) do katalogu `www` pliki strony: `.htaccess` (klient FTP musi pokazywać ukryte pliki), `index.html`, `styles.css`, `favicon.svg`, `apple-touch-icon.png`, `og.png` i katalogi `badges/`, `fonts/`, `prywatnosc/`, `warunki/`, `wsparcie/`. Plików repo (`README.md`, `.git`) nie wgrywaj.

Poczta: w panelu OVH przekierowanie `kontakt@odcinkowy.eu` na swoją skrzynkę.
