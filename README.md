# board-meeting

[Agent Skill](https://agentskills.io), który prowadzi posiedzenie zarządu doradców małej polskiej spółki
z o.o. Role dobrane do tematu niezależnie analizują jedną decyzję, krytyk szuka słabych punktów, a zarząd
dostaje syntezę z opcjami i zapis w `decyzje/`. Działa w każdym agencie zgodnym z formatem Agent Skills.

**Role pracują w izolacji, spór zostaje nazwany, a decyduje zarząd.** Skill nie wybiera opcji i nie
oznacza decyzji jako zatwierdzonej.

To jeden z dwunastu skilli rodziny doradców zarządu. Powstał z prywatnego skilla używanego w 2026 r.
w jednej spółce i został uogólniony. Wersja uogólniona nie była jeszcze używana w innej spółce. Rejestr
decyzji jest w [`references/provenance.md`](references/provenance.md).

## Install

```bash
npx @sowa-sh/cli add sowa-sh/board-meeting
```

Ten sam skill zainstalujesz przez [skills.sh](https://www.skills.sh):

```bash
npx skills add sowa-sh/board-meeting
```

Ręcznie wystarczy sklonować repozytorium do folderu skilli agenta, na przykład dla Claude Code:

```bash
git clone https://github.com/sowa-sh/board-meeting.git ~/.claude/skills/board-meeting
```

Skill nie ma jeszcze wydanej wersji. Zmiany opisuje [CHANGELOG.md](CHANGELOG.md).

## Activation

Skill włącza się przy decyzjach przekrojowych: „zbierz doradców”, „co na to wszyscy”, „posiedzenie
w sprawie…”. Możesz wywołać go wprost: `/board-meeting` w Claude Code, `$board-meeting` w Codex CLI albo
z listy `/skills` w Gemini CLI. Uruchom agenta w repozytorium zarządczym spółki. Przy pierwszym użyciu
wywołaj skill wprost, bo każdy agent dopasowuje opisy po swojemu.

## What's inside

| Plik | Zawartość |
|---|---|
| `SKILL.md` | Wejście: kiedy posiedzenie, dziewięć twardych reguł, sześć kroków, dobór ról, prompt dla roli, krytyk, synteza, źródła |
| `references/szablon-decyzji.md` | Szablon pliku `decyzje/RRRR-MM-DD_temat.md` |
| `references/protokol.md` | Wspólny protokół rodziny: role, układ repozytorium, tagi, format odpowiedzi i Stanowiska, konsultacje |
| `references/provenance.md` | Rejestr decyzji: co przeniesiono z wersji prywatnej, a co dodano |
| `evals/prompts.md` | Trzy prompty z oczekiwaną odpowiedzią |
| `README.md` | Ten plik |
| `CHANGELOG.md` | Historia zmian |
| `CLAUDE.md` | Zasady edycji dla agenta, który zmienia to repozytorium |
| `LICENSE` | MIT |

## The nine non-negotiables

Te same reguły, w tej samej kolejności, są w sekcji `Hard rules` pliku `SKILL.md`:

1. **Najpierw `company-context.md`, protokół i zatwierdzone decyzje.** `propozycja` nie jest ustaleniem.
2. **Agenda i potwierdzenie przed uruchomieniem ról.**
3. **Każda rola pracuje w izolacji i nie widzi stanowisk pozostałych.**
4. **Rola bez zainstalowanego skilla jest brakiem, a nie stanowiskiem do napisania.**
5. **Krytyk jest adwersarzem, a nie syntetykiem.**
6. **Synteza nie uśrednia i nie ukrywa zdania mniejszości.**
7. **Skill nie wybiera opcji za zarząd i nie oznacza decyzji jako zatwierdzonej.**
8. **Zmiany w `company-context.md`, rejestrach i zadaniach dopiero po pokazaniu i zgodzie.**
9. **Role nie modyfikują plików i nie wysyłają treści dokumentów na zewnątrz.**

## Requirements

- Dowolny agent zgodny z Agent Skills. Subagenci są zalecani, bo dają izolację ról. Bez nich skill
  prowadzi role kolejno.
- Skille ról, które mają zabrać głos, na przykład `cfo-advisor` i `legal-advisor`. Rola bez
  zainstalowanego skilla jest zgłaszana jako brak.
- Repozytorium zarządcze spółki z plikiem `company-context.md` i folderem `decyzje/`. Domyślny układ
  opisuje `references/protokol.md`. Bez repozytorium skill pyta o dane i oznacza fakty jako
  niezweryfikowane.
- Repozytorium spółki zawiera dane poufne. Trzymaj je jako prywatne.

## Not this

| Nie to | Użyj zamiast tego |
|---|---|
| Pytanie z jednej domeny | Skill tej roli, na przykład [`cfo-advisor`](https://github.com/sowa-sh/cfo-advisor) |
| Cotygodniowy status działów | [`board-weekly-report`](https://github.com/sowa-sh/board-weekly-report) |
| Rozliczanie zadań po decyzji | [`board-secretary`](https://github.com/sowa-sh/board-secretary) |
| Uchwała zarządu albo wspólników | Zarząd z prawnikiem |
| Wybór opcji | Zarząd |

## Contributing

Zgłoszenia i pull requesty są mile widziane. Procedura pochodzi z praktyki jednej spółki: jeśli
proponujesz inną kolejność faz albo inny dobór ról, napisz, skąd to masz, i dodaj wpis
w `references/provenance.md`. Zasady edycji są w `CLAUDE.md`.

## Author

Napisał i utrzymuje [Mateusz Sowa](https://github.com/sowa-sh), w ramach katalogu [sowa.sh](https://sowa.sh).

## License

MIT. Zobacz [LICENSE](LICENSE).
