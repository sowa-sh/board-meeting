# Szablon zapisu decyzji

Plik zapisz jako `decyzje/RRRR-MM-DD_temat.md`. Temat w nazwie: małe litery, ASCII, myślniki, na
przykład `2026-01-15_oferta-dla-klienta.md`. Format Stanowiska jest w [protokol.md](protokol.md).

```markdown
# <Pytanie decyzyjne>

- **Data posiedzenia:** RRRR-MM-DD
- **Status:** propozycja | zatwierdzona | odrzucona | odroczona
- **Decyzja zarządu:** <wybrana opcja> — <kto, data> (wypełnia się po decyzji)
- **Role:** CFO, PRAWNIK, …
- **Role bez stanowiska:** <rola i powód, na przykład brak skilla> albo „brak”
- **Kwota / zakres:** … (podpisy: 1 / 2 członków zarządu)

## Fakty bazowe
- … — 🟢/🟡/🔴 — `ścieżka/pliku`

## Stanowiska
### CFO
<Stanowisko w formacie z protokołu>
### …

## Krytyk
- …

## Synteza
**Bottom Line:** …
**Zgoda:** …
**Spór:** …
**Opcje:**
1. … — konsekwencje — rekomendowana?
2. …
**Warunki:** …

## Zadania po decyzji
| Zadanie | Kto | Termin | Id |
|---|---|---|---|

## Proponowane zmiany w kontekście
- `company-context.md`: …
- rejestry: …
```

`Id` to numer `Z-RRRR-NNN` z `sekretariat/zadania.csv`. Nadaje się go po zatwierdzeniu decyzji.

Liczbę podpisów w polu „Kwota / zakres” podaj według zasad reprezentacji z `company-context.md`. Jeśli
ich tam nie ma, zostaw pole z tagiem 🔴 i pytaniem do roli `PRAWNIK`.

Status `zatwierdzona`, `odrzucona` albo `odroczona` oraz pole „Decyzja zarządu” wypełnij dopiero wtedy,
gdy użytkownik poda, kto i kiedy zdecydował.
