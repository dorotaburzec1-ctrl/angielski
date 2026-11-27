# Strona do nauki czasów angielskich

Jedna samodzielna strona: `index.html` (HTML + CSS + JS w jednym pliku, bez budowania). Hosting: Netlify z gałęzi `main` — każdy push publikuje stronę.

## Dane
Wszystkie treści są w tablicy `T` na początku `<script>`. Każdy czas ma:
- `uses`, `form`, `kw`, `kwNote`, `tricks`, `errors` — teoria,
- `mc` — quiz z wyborem: `[zdanie z ___, [poprawna, błędna, błędna], wyjaśnienie, temat]` (poprawna zawsze pierwsza, kolejność losuje strona),
- `ty` — quiz do wpisania: `[zdanie z ___ (czasownik), [akceptowane odpowiedzi], podpowiedź, temat]`. Skróty (don't, won't, 'm, 's, 'll) są rozwijane automatycznie — podawaj pełne formy.

`temat` to klucz z obiektu `TOPICS`. Nowy temat = nowy klucz w `TOPICS`.

## Zasady przy dopisywaniu ćwiczeń
- Nowe ćwiczenia dopisuj **wyłącznie na końcu** list `mc` / `ty` — indeksy są zapisane w przeglądarce jako historia błędów.
- Raport postępów (przycisk na stronie) podaje słabe tematy jako `[klucz]` — dopisuj ćwiczenia z tymi kluczami.
- Moduł bez osi czasu (np. pytania z czasownikami modalnymi): `kind:'aux'`, `zone:null`, `shape:null`, opcjonalnie `words` (słowo, tłumaczenie, zdanie, pytanie, odpowiedź) i `usesTitle`.
- Nowy czas: dodaj obiekt do `T` (z `zone`: always/now/past/future, `shape`: dots/wave/x-past/x-future) i usuń go z `SOON`.
- Treści po polsku, przykłady po angielsku. Po zmianie sprawdź składnię skryptu (`node --check`).
