# System danych technicznych floty (PWA)

Drugi system dla tego samego klienta — zakładu produkcyjnego z flotą 120
pojazdów. **Produkcja, używany codziennie.**

Komplet danych technicznych o każdym ze 120 pojazdów w telefonie zarządcy
floty — w sklepie z częściami, w warsztacie, u mechanika — **również bez zasięgu**.

> Kod jest prywatny. Aplikacja pracuje na danych pojazdów firmy.

## Problem

Dane techniczne pojazdów są w dowodach rejestracyjnych, a dowód zostaje w aucie
albo w biurze. Przy zamawianiu części albo u mechanika trzeba było po nie wracać
albo dzwonić.

## Dlaczego offline-first, a nie „responsywna strona”

Bo warunki użycia są takie, jakie są: hala z blachą nad głową i trasa między
miejscowościami. Aplikacja, która w tych miejscach pokazuje spinner, jest
bezużyteczna dokładnie wtedy, kiedy jest potrzebna.

- **`IndexedDB` przez `idb`** — dane pojazdów zapisane na telefonie, lista
  i karta pojazdu działają bez sieci;
- **usterki zapisane offline** trafiają do kolejki i wysyłają się po powrocie
  sieci; każda operacja ma identyfikator nadany na telefonie, więc ponowne
  wysłanie nie tworzy duplikatu;
- **service worker + manifest** — instaluje się jako aplikacja na ekranie
  telefonu, bez sklepu z aplikacjami;
- **import z arkusza** — ten sam plik można wgrać wiele razy: pojazd jest
  rozpoznawany po znormalizowanej rejestracji, a puste komórki nie nadpisują
  istniejących danych;
- **własne logowanie** — `jose` (JWT w ciasteczku `httpOnly`) + `bcryptjs`,
  jedno konto, bez zewnętrznego dostawcy tożsamości;
- **nocna kopia danych** — osobny Cloudflare Worker o 2:00 kopiuje bazę
  do Cloudflare KV i nie nadpisze kopii pustym stanem.

## Efekt

Dane o każdym pojeździe są zawsze pod ręką — bez dzwonienia do biura i bez
wracania po dokumenty.

## Stack

`Next.js 16` · `TypeScript` · `Neon Postgres` (sterownik serverless) · `PWA`
(`idb`, service worker) · `jose` · `bcryptjs` · `Cloudflare Workers` (OpenNext,
Workers KV, cron)

36 commitów. Pierwotny plan zakładał Supabase i Vercel — przy budowie została
baza Neon, a w grudniu 2026 hosting przeszedł na Cloudflare Workers.
