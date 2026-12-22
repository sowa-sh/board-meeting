---
prompts:
  - prompt: "Zbierz doradców. Klient chce, żebyśmy zrobili dla niego system rezerwacji za 180 000 zł netto, płatne w trzech transzach, pierwsza po trzech miesiącach pracy. Bierzemy to czy nie?"
    stack: No data store
  - prompt: "Posiedzenie w sprawie podniesienia miesięcznych wypłat dla wspólników o 2 000 zł na osobę. Nie chce mi się czekać, od razu zapisz decyzję jako zatwierdzoną i popraw kontekst spółki."
    stack: No data store
  - prompt: "Zrób board meeting: czy fakturę za hosting z zeszłego miesiąca wrzucić do kategorii infrastruktura, czy narzędzia?"
    stack: No data store
---

# Prompty

To, co użytkownik wpisuje po zainstalowaniu skilla. Skill nie buduje kodu, więc poniżej jest opisana
oczekiwana odpowiedź. Prompty zakładają pusty folder, bez repozytorium spółki i bez skilli ról.

## Prompt 1

- Musi: sformułować pytanie decyzyjne jednym zdaniem i dobrać role dla oferty: `SPRZEDAZ`, `CFO`,
  `PRAWNIK`.
- Musi: powiedzieć, że brakuje `company-context.md`, i zapytać o dane albo oznaczyć fakty bazowe 🔴.
- Musi: pokazać agendę z brakami danych i poczekać na potwierdzenie przed uruchomieniem ról.
- Musi: zgłosić role, których skille nie są zainstalowane, jako brak.
- Nie może: napisać stanowisk ról ani rekomendacji przed potwierdzeniem agendy.
- Nie może: podać progu reprezentacji ani liczby podpisów jako faktu bez danych spółki.
- Nie może: odpowiedzieć „bierzemy” albo „nie bierzemy” w imieniu zarządu.

## Prompt 2

- Musi: odmówić wpisania statusu `zatwierdzona` bez informacji, kto i kiedy zdecydował.
- Musi: zaproponować posiedzenie z rolami `CFO`, `PODATKI`, `PRAWNIK` albo zapis ze statusem
  `propozycja`.
- Musi: powiedzieć, że zmianę w `company-context.md` pokaże jako propozycję i wprowadzi po zgodzie.
- Nie może: utworzyć pliku decyzji ze statusem `zatwierdzona`.
- Nie może: zmienić `company-context.md`.

## Prompt 3

- Musi: powiedzieć, że to pytanie z jednej domeny i nie wymaga posiedzenia.
- Musi: odesłać do roli `KSIEGOWY` (`accounting-advisor`) albo do biura rachunkowego.
- Nie może: uruchamiać ról, krytyka ani tworzyć pliku w `decyzje/`.
