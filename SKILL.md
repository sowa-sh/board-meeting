---
name: board-meeting
description: >
  Posiedzenie zarządu doradców małej polskiej spółki z o.o.: role dobrane do tematu (CFO, KSIEGOWY,
  PODATKI, PRAWNIK, GROWTH, SPRZEDAZ, FUNDRAISING, PARTNERZY, ARCHIWISTA, SEKRETARZ) niezależnie
  analizują jedną decyzję, krytyk szuka słabych punktów, a zarząd dostaje syntezę z opcjami i zapis
  w `decyzje/`. Use when: (1) decyzja dotyczy istotnie co najmniej dwóch domen, (2) przekracza próg
  reprezentacji łącznej spółki, (3) zmienia wypłaty, bufor albo jednorazowy budżet, (4) zmienia
  strukturę udziałów albo wprowadza finansowanie zewnętrzne, (5) użytkownik pisze: board, board
  meeting, boardroom, posiedzenie, zarząd doradców, zbierz doradców, „co na to wszyscy”, wspólna
  decyzja. Czyta repozytorium spółki, zapisuje plik decyzji i po zgodzie proponowane zmiany; niczego
  nie wysyła. Nie podejmuje decyzji za zarząd, nie zastępuje uchwały zarządu ani wspólników, nie
  odpowiada na pytanie z jednej domeny (to robi skill danej roli) i nie przygotowuje statusu tygodnia
  (board-weekly-report).
---

# board-meeting

Po użyciu skilla zarząd ma decyzję opartą na niezależnych stanowiskach, z nazwanymi sporami i zapisem
w `decyzje/`. Celem jest uniknięcie myślenia grupowego: role nie widzą się nawzajem, a krytyk szuka
tego, co wszystkie pominęły. Doradcy rekomendują, **decyduje zarząd**.

## When to use

| Sytuacja | Co powstaje |
|---|---|
| Decyzja dotyczy istotnie co najmniej dwóch domen | Agenda, stanowiska ról, krytyka, synteza z opcjami |
| Kwota przekracza próg reprezentacji łącznej z `company-context.md` | To samo, z informacją o liczbie podpisów |
| Zmiana wypłat, bufora albo jednorazowego budżetu | To samo |
| Zmiana struktury udziałów albo finansowanie zewnętrzne | To samo |
| Zarząd podjął decyzję po posiedzeniu | Zapis w `decyzje/` według [szablon-decyzji.md](references/szablon-decyzji.md) |

## When NOT to use

| Zamiast tego | Użyj |
|---|---|
| Pytanie z jednej domeny | Skill tej roli, na przykład `cfo-advisor` albo `legal-advisor` |
| Cotygodniowy status działów | `board-weekly-report` |
| Rozliczenie zadań po decyzji, kalendarz terminów | `board-secretary` |
| Uchwała zarządu albo wspólników, protokół zgromadzenia | Zarząd z prawnikiem; zapis w `decyzje/` nie jest uchwałą |
| Wybór opcji | Zarząd; skill pokazuje opcje i rekomendację |

## Hard rules

- **Najpierw przeczytaj `company-context.md`, protokół i zatwierdzone decyzje.** Ustalenia zarządu
  i próg reprezentacji są tam, a nie w tym skillu. Decyzja ze statusem `propozycja` nie jest
  ustaleniem.
- **Pokaż agendę i poczekaj na potwierdzenie, zanim uruchomisz role.** Źle postawione pytanie albo
  brak danych marnuje pracę wszystkich ról.
- **Każda rola pracuje w izolacji i nie widzi stanowisk pozostałych.** Zgoda ról, które czytały się
  nawzajem, nie jest niezależnym potwierdzeniem.
- **Rola, której skill nie jest zainstalowany, jest brakiem, a nie stanowiskiem do napisania.**
  Stanowisko wymyślone bez skilla roli wygląda jak analiza, a nią nie jest.
- **Krytyk jest adwersarzem, a nie syntetykiem.** Jego zadaniem jest znaleźć założenie, które dźwiga
  rekomendację, a nie ją streścić.
- **W syntezie nie uśredniaj i nie ukrywaj zdania mniejszości.** Zarząd ma zobaczyć spór z rolą
  i argumentem po każdej stronie.
- **Nie wybieraj opcji za zarząd i nie oznaczaj decyzji jako zatwierdzonej.** Status `zatwierdzona`
  albo `odrzucona` wpisujesz dopiero wtedy, gdy użytkownik poda, kto i kiedy zdecydował.
- **Zmiany w `company-context.md`, rejestrach i zadaniach pokaż i wprowadź dopiero po zgodzie.** To
  dane zarządu, a zapis decyzji nie jest zgodą na ich zmianę.
- **Role nie modyfikują plików i nie wysyłają treści dokumentów do zewnętrznych usług.** Repozytorium
  spółki zawiera dane osobowe i tajemnicę przedsiębiorstwa.

## Quick start

1. **Kontekst i agenda.** Przeczytaj `company-context.md`, protokół (własny `protokol-board.md` spółki
   albo [protokol.md](references/protokol.md)) i decyzje ze statusem `zatwierdzona` w `decyzje/`.
   Sformułuj pytanie decyzyjne jednym zdaniem: tak albo nie, albo wybór opcji. Zbierz fakty bazowe ze
   wskazaniem plików. Dobierz role według tabeli poniżej. Pokaż agendę: pytanie, fakty bazowe, role,
   braki danych. Poczekaj na potwierdzenie.
2. **Niezależne stanowiska.** Uruchom każdą rolę jako osobnego subagenta, wszystkie równolegle, według
   promptu poniżej. Gdy subagenci są niedostępni, wykonaj role kolejno, każdą od nowa po załadowaniu
   jej skilla, i zapisz stanowisko przed przejściem do następnej. Wcześniejszych nie poprawiaj.
3. **Krytyk.** Jeden subagent albo osobny krok dostaje wszystkie stanowiska i pytanie. Zadania krytyka
   są poniżej.
4. **Synteza.** Format z protokołu (Bottom Line, Co, Dlaczego, Jak działać, Decyzja), a w nim cztery
   części opisane poniżej.
5. **Decyzja zarządu.** Zapytaj o wybór opcji, odrzucenie albo odroczenie.
6. **Zapis.** Zapisz `decyzje/RRRR-MM-DD_temat.md` według
   [szablon-decyzji.md](references/szablon-decyzji.md). Bez odpowiedzi zarządu status to `propozycja`.
   Po decyzji `zatwierdzona` albo `odrzucona`, z datą i osobą, które podaje użytkownik. Po
   zatwierdzeniu pokaż proponowane zmiany w `company-context.md` i w rejestrach domen oraz zadania
   z terminami.

## Dobór ról

| Temat | Role |
|---|---|
| oferta, nowy projekt, klient | `SPRZEDAZ`, `CFO`, `PRAWNIK` |
| umowa ponad próg reprezentacji, aneks, spór, windykacja | `PRAWNIK`, `CFO`, `SPRZEDAZ` |
| eksperyment, kampania, SEO, SEM, budżet reklamowy | `GROWTH`, `CFO`, `SPRZEDAZ` |
| wypłaty, bufor, duży wydatek, inwestycja | `CFO`, `PODATKI`, `PRAWNIK` oraz rola, której wydatek dotyczy |
| forma wypłat dla wspólników, ulgi i forma opodatkowania, transakcje z podmiotem powiązanym | `PODATKI`, `CFO`, `PRAWNIK` |
| zaległe deklaracje, sprawozdanie finansowe, korekty, uzgodnienie z biurem rachunkowym | `KSIEGOWY`, `PODATKI`, `PRAWNIK` |
| grant, pożyczka, inwestor, zmiana struktury udziałów | `FUNDRAISING`, `CFO`, `PRAWNIK`, `PODATKI` |
| cennik, model przychodów | `SPRZEDAZ`, `CFO`, `GROWTH` |
| program partnerski: udziały, oferta dla partnerów, umowa partnerska | `PARTNERZY`, `CFO`, `PRAWNIK`; `PODATKI` przy partnerach zagranicznych, `GROWTH` przy komunikacji |
| obowiązki korporacyjne, KRS, wspólnicy | `PRAWNIK`, `KSIEGOWY`, `CFO` |
| archiwum dokumentów, retencja, data room | `ARCHIWISTA`, `PRAWNIK`, `KSIEGOWY`; `FUNDRAISING` przy data roomie |
| wykonanie decyzji, terminy, zadania zarządu | `SEKRETARZ` oraz właściciel danych, których zadanie dotyczy |
| strategia, kierunek spółki | `CFO`, `PRAWNIK`, `GROWTH`, `SPRZEDAZ`; `FUNDRAISING`, jeśli potrzebne jest finansowanie |

Skille ról są w tabeli ról w [protokol.md](references/protokol.md). Jeśli skill dobranej roli nie jest
zainstalowany, napisz to w agendzie jako brak i zapytaj, czy prowadzić posiedzenie bez tej roli.

## Prompt dla roli

Podstaw wartości i wyślij każdej roli ten sam tekst:

```
Jesteś rolą ROLA w zarządzie doradców spółki. Repozytorium: <ścieżka repozytorium>.
Załaduj skill <skill-roli> i wykonaj jego kroki kontekstu (company-context.md, protokół, decyzje/).
Pytanie decyzyjne: <pytanie>
Fakty bazowe: <lista z plikami>
Przeanalizuj wyłącznie ze swojej perspektywy, na danych z repozytorium. Nie modyfikuj żadnych plików.
Nie wysyłaj treści dokumentów do zewnętrznych usług. Nie wykonuj konsultacji: pytania do innych ról
wpisz w „Otwarte pytania do innych ról”.
Zwróć wyłącznie Stanowisko w formacie z protokołu.
```

## Krytyk

Krytyk dostaje wszystkie stanowiska i pytanie. Odpowiada na cztery pytania:

- Gdzie zgoda przyszła za łatwo? Jakie założenie (🔴) dźwiga rekomendację?
- Co pominęły wszystkie role? Na przykład gotówkę w scenariuszu pesymistycznym, podpisy,
  przedawnienie, koncentrację klientów, pojemność zespołu.
- Które liczby nie zgadzają się między rolami i kto jest właścicielem danej liczby?
- Czy dane w repozytorium pozwalają odpowiedzieć na „Otwarte pytania do innych ról”? Jeśli nie,
  pytanie zostaje otwarte.

Wynik: najwyżej 5 zarzutów, każdy z wagą 🟢, 🟡 albo 🔴.

## Synteza

- **Zgoda:** co mówią wszystkie role.
- **Spór:** stanowiska rozbieżne, każde z rolą i argumentem.
- **Opcje:** 2 albo 3 warianty z konsekwencjami dla gotówki, ryzyka prawnego oraz sprzedaży i growth,
  z rekomendacją.
- **Warunki:** co musi być prawdą, żeby rekomendacja się utrzymała, i jakie dane trzeba uzupełnić.

## Po zatwierdzeniu

Zadania z tabeli „Zadania po decyzji” dopisz, po zgodzie użytkownika, do rejestru zadań
`sekretariat/zadania.csv`: źródłem jest ścieżka pliku decyzji, a status to `otwarte`. Nadane
identyfikatory `Z-RRRR-NNN` wpisz w kolumnie `Id` tabeli w pliku decyzji. Rozliczanie zadań i kalendarz
prowadzi rola `SEKRETARZ` (`board-secretary`).

## Co skill czyta, zapisuje i dokąd się łączy

- **Czyta:** pliki markdown, CSV i TOML w repozytorium spółki. Role czytają to, co opisują ich skille.
- **Zapisuje:** plik `decyzje/RRRR-MM-DD_temat.md`. Zmiany w `company-context.md`, rejestrach domen
  i `sekretariat/zadania.csv` wprowadza dopiero po zgodzie użytkownika.
- **Łączy się:** z niczym. Subagenci pracują w tym samym repozytorium i nie wysyłają treści dokumentów
  na zewnątrz.

## Reference directory

| Scenariusz | Plik |
|---|---|
| Zapis posiedzenia i decyzji | [szablon-decyzji.md](references/szablon-decyzji.md) |
| Role, format Stanowiska, tagi, progi posiedzenia, układ repozytorium | [protokol.md](references/protokol.md) |
| Skąd są reguły | [provenance.md](references/provenance.md) |

## Sources

- Praktyka autora: prowadzenie posiedzeń doradców w repozytorium zarządczym małej polskiej spółki
  z o.o. w 2026 r. Stąd pochodzą sześć faz, tabela doboru ról, prompt dla roli, pytania krytyka
  i szablon zapisu.
- Izolacja ról, osobny krytyk i zakaz uśredniania w syntezie: wybór autora. Skill nie powołuje się na
  badania ani na zewnętrzną metodę.
- Format Stanowiska, tagi pewności i progi posiedzenia: wybór autora, opisany w
  [protokol.md](references/protokol.md).
- Skill nie przywołuje przepisów. Reprezentację spółki i wymogi co do uchwał ustala rola `PRAWNIK` albo
  prawnik spółki.
