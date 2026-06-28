# Danaco Core CRS — Audyt Wtórny (Wersja _7 / Dekompozycja v7 + Kanon v1.4)

**Data audytu:** 28.06.2026  
**Dokument analizowany:** `_7` — Drzewo Projektowe Repozytorium Produkcyjnego (4115 linii)  
**Podstawa dokumentu:** Dekompozycja Etapów v7 · Kanon nazewnictwa v1.4 · Wewnętrzna wersja repozytoryjna: v4.3  
**Punkt odniesienia:** Wyniki audytu pierwotnego (20 agentów, 50 znalezisk) + weryfikacja vs. v4.2 + analiza v4.3

---

## 1. WYNIKI ZBIORCZE

### Status 4 krytycznych mechanizmów POZIOM 1 (otwartych po v4.3)

| Mechanizm | Oczekiwano | Status w v7 | Uwaga |
|---|---|---|---|
| R-ZALEZNOSC-GRAF-JAWNY | propagacja skażenia między etapami z jawnym grafem | ❌ BRAK | Istnieje `propagacja-porazki.md` z TWARDA/MIĘKKA, ale bez jawnego grafu skażenia i śledzenia per-etap |
| R-GATE-POMINIETA-TWARDA | twarda blokada eksportu gdy bramka KRYTYCZNA = POMINIĘTA | ❌ BRAK | POMINIĘTA × KRYTYCZNA = tylko FLAG dla operatora, nie automatyczna blokada |
| R-PETL-PROFIL-RYZYKA | strefa ostrzeżenia 50–79% przed PETL | ❌ BRAK | Próg binarny: ≥80% FAIL / <80% PASS — bez strefy pośredniej |
| R-PETL-3FAIL-ASEKURACJA | obstawa + memorandum ryzyka przy 3×FAIL PRZEPUŚĆ | ❌ BRAK | WARIANT B zawiera checkpoint operatora, brak automatycznej obstawy i memorandum |

### Status DEADLINE-GATE

| Komponent | Status |
|---|---|
| Prekluzja normy (czy termin już minął) | ✓ WDROŻONY (R-WALIDACJA-PROCESOWA + DEADLINE-GATE w ratio M0) |
| Time-budget (ile czasu pozostało do terminu) | ❌ BRAK |
| Priority mode (konkurencja terminów) | ❌ BRAK |
| Wersja terminochronna (generowanie pisma z buforem) | ❌ BRAK |

DEADLINE-GATE OCENA: **CZĘŚCIOWY** — zaimplementowano sprawdzenie prekluzji normy, nie zaimplementowano zarządzania budżetem czasowym i priorytetyzacji terminów.

---

## 2. NOWE MECHANIZMY ZAIMPLEMENTOWANE W _7 (vs. v4.3)

### R-SERIE (wyraźnie oznaczone w dokumencie)

| Oznaczenie | Mechanizm | Lokalizacja w dokumencie |
|---|---|---|
| R6 | TWARDY-WARUNEK-v2 + FILTR-RELACYJNY | `stages/delta/twardy-warunek-akt.md` + kontrakt każdego etapu delta |
| R7 | RANKING-SILY-KONTEKSTOWY | `danaco-contract-ratio.md` M2, ratio M2, glossary |
| R8 | PRZESIANIE-DWUTOROWE + DZIENNIK | `danaco-contract-orchestrator.md` SEKCJA 5 |
| R9 | WALIDACJA-PROCESOWA + DEADLINE-GATE | `danaco-contract-ratio.md` M0 |
| R10 | ARMATA-SALWA | `danaco-contract-orchestrator.md` SEKCJA 3 + kontrakt strategia M2 |

Wszystkie R1–R10 potwierdzone w stopce dokumentu i w treści.

### Nowe mechanizmy bez oznaczenia R-

| Mechanizm | Opis | Lokalizacja |
|---|---|---|
| STOP KONSULTACYJNY aktywny przy PASS | Orchestrator może wstrzymać pipeline nawet gdy PETL = PASS, jeśli widzi lepszy koncept | SEKCJA 3 orchestratora |
| PORTFEL CIOSÓW w armacie | Główny cios (jeden punkt nośny) + rezerwowy cios (inne ogniwo) — rozwijane równolegle | kontrakt strategia M2 |
| ŚCIEŻKA 2 ARMATY | Armata przez hipotezę obalającą wiarygodność (z akta M4) — priorytetowa gdy siła >60% | kontrakt strategia M2 |
| KONTRAKT MASTER ORCHESTRATORA | Singleton 6-sekcyjny (`danaco-contract-orchestrator.md`) zastępuje root.contract + delta.kontrakt | contracts/ |
| KANON NAZEWNICTWA v1.4 | System aliasów: skill/agent/contract/tool/mod; zmiana `danaco-kontrakt-*` → `danaco-contract-*` | sekcja 1 + meta/ |
| WYCOFANIE (5. tryb delta) | EV<0 + 3×FAIL bez linii zapasowej + res iudicata zarządzalna → cofnięcie pozwu; eskalacja obligatoryjna | kontrakt delta + glossary |
| BLOK B silnik hipotezy obalającej | 4-krokowy (korelacja-krzyżowa → wzorzec → falsyfikowalna hipoteza → dowodzenie) z warunkiem obalenia | kontrakt akta M4 |
| MACIERZ REŻIM × PODSTAWA ZASKARŻENIA | Pełna macierz KPC/KPK/PPSA per reżim (art. 368/438/174) | kontrakt redakcja M3 |
| PARY ADWERSARYJNE v7 | 6-wymiarowa dekompozycja z parami (co eksponuje / co przemilcza) per każdy wymiar | kontrakt akta M4 BLOK A |
| R-PINPOINT-ADWERSARYJNY | Format verbatim przypisania cytatu podmiotowi z pinpointem | kontrakt akta M4 + redakcja M3+M5 |
| OCENA STRATEGICZNA case M4 | M4 korelacje = ocena (nie inwentaryzacja): które korelacje wzmacniają / osłabiają linię | kontrakt case M4 |
| TWARDY-WARUNEK trójstanowy + G1/G2/G3 | FALSE/UNCERTAIN/TRUE z domniemaniem FALSE; gradacja głębokości: G1 (nagłówkowy) / G2 (selektywny) / G3 (pełna analiza); klasa C zawsze G3 | twardy-warunek-akt.md |

### Nowe TBD (krytyczne blokery produkcji)

| # | Element | Priorytet |
|---|---|---|
| TBD-06 | JSON Schema formalne per vault-schema (wymagane przed parserem Hub) | **KRYTYCZNY** |
| TBD-07 | Spec API narzędzi danaco-tool-* (47 narzędzi, params/types/errors) | **KRYTYCZNY** |
| TBD-08 | Testy akceptacyjne per kontrakt/delegatura (12 zestawów zachowań) | **KRYTYCZNY** |

---

## 3. LUKI BLOKUJĄCE ZIDENTYFIKOWANE W _7

### Luki wymagające decyzji właściciela (jawnie oznaczone)

| Luka | Opis | Konsekwencja |
|---|---|---|
| Reguła "przesiania" (OT-6) | Brak kryterium: co orchestrator przyjmuje/odrzuca z agent-vault. Propozycja domyślna R-PRZESIANIE-DWUTOROWE istnieje, ale nie zatwierdzona | Orchestrator nie może poprawnie budować artefaktów bez tej reguły |
| Próg wyzwalacza pakietu-3 | Po której bramce/akcepcie aktywuje się preset analiza_pelna? | Niejasne kiedy generować Kartę+Mapę+Analizę łącznie |
| Relacja Memorandum ↔ pakiet-3 | Czy memorandum cytuje / streszcza / syntetyzuje pakiet-3? | Brak spójności między artefaktami |
| Dwa memoranda (OT-1) | studio_artefakt (10-sekcji) vs. studio_memorandum_rozprawa — który z przycisku? | Preset dossier odpala OBE jednocześnie |
| Branding draftu (OT-5) | Właściciel: Danaco Core; RECON: szablony operatora | Sprzeczność w generowaniu pisma |

### Luki techniczne (błędy implementacyjne)

| Luka | Opis | Lokalizacja |
|---|---|---|
| W-8 | `skills/redakcja/SKILL.md:48-49` — wiszące odesłanie do `danaco-studio` (martwe, w `_USUNIETE_CUTOVER`); celować w 7 drzwi | stages/redakcja |
| Rozjazd kontrakt↔styl.py | `styl.py` nie stosuje `{WSKAZUJE_NORMĘ, POPIERA_AUTORYTETEM}` jako obowiązkowych jednostek wywołania | tools/styl + kontrakt redakcja M2 |
| danaco-tool-korelacje NOWY (P1) | Narzędzie oznaczone jako NOWE, spec API: TBD-07 | tools/specjalistyczne |

---

## 4. ANALIZA LUKI R-GATE-POMINIETA-TWARDA (szczegółowa)

W v7 mechanizm POMINIĘTA działa następująco:

```
ZASADA STOSOWANIA:
  POMINIĘTA: bramka bez danych NIE symuluje PASS —
             zwraca status POMINIĘTA z jawną przyczyną (obligatoryjna adnotacja)
  POMINIĘTA nie blokuje pipeline (ale widoczna w finałowym raporcie)
  POMINIĘTA × bramki KRYTYCZNE = flag dla operatora (nie blokada automatyczna)
```

Brakuje mechanizmu, który przy: `POMINIĘTA × bramka KRYTYCZNA × brak możliwości uzupełnienia` → `STOP eksportu`. Obecny mechanizm pozostawia decyzję operatorowi, co jest błędem architektonicznym (operatorowi może brakować kontekstu do oceny ryzyka).

---

## 5. ANALIZA LUKI R-PETL-PROFIL-RYZYKA (szczegółowa)

W v7 próg PETL:

```
OCENA BINARNA:
  ≥ 80% przekonania orchestratora → FAIL
  < 80% → PASS
  WAŻNA: 80% = KONIUNKCJA kryteriów (a)–(d), NIE ich średnia.
```

Brak strefy pośredniej. Scenariusz, w którym orchestrator ma 65% przekonania o przegranej (istotne ryzyko), nie generuje żadnego ostrzeżenia — linia przechodzi jako PASS. Profil ryzyka ogona (R4) istnieje w prognozie strategia M4, ale nie jest sprzężony z wynikiem PETL.

---

## 6. PORÓWNANIE WERSJI — PODSUMOWANIE IMPLEMENTACJI

| Warstwa | v4.2 | v4.3 | _7 (v4.3+v7) | Zmiana _7 vs v4.3 |
|---|---|---|---|---|
| P1–P9 (TOP POPRAWKI v4.2) | — | ✓ | ✓ | Bez zmian, potwierdzone |
| R1 SENTINEL-TEMPORALNY | — | ✓ | ✓ | Potwierdzony |
| R2 TAKEOVER-CHIRURGICZNY | — | ✓ | ✓ | Rozbudowany (bramki 3+8 = KRYTYCZNE w trybie takeover) |
| R3 PINPOINT-ADWERSARYJNY | — | ✓ | ✓ | Rozszerzony na redakcja M3+M5 |
| R4 RYZYKO-OGONA | — | ✓ | ✓ | Zintegrowany z WYCOFANIE |
| R5 WYCOFANIE (5. tryb) | — | ✓ | ✓ | Rozbudowane warunki kumulatywne |
| R6 TWARDY-WARUNEK-v2+FILTR | — | — | ✓ | **NOWY w _7**: trójstan + G1/G2/G3 |
| R7 RANKING-SILY-KONTEKSTOWY | — | — | ✓ | **NOWY w _7**: per reżim (5 reżimów) |
| R8 PRZESIANIE-DWUTOROWE+DZIENNIK | — | — | ✓ | **NOWY w _7**: TOR1+TOR2+log przesiania |
| R9 WALIDACJA-PROCESOWA+DEADLINE | — | — | ✓ | **NOWY w _7**: sprzężony z DEADLINE-GATE |
| R10 ARMATA-SALWA | — | — | ✓ | **NOWY w _7**: blokada PETL przed weryfikacją |
| R-ZALEZNOSC-GRAF-JAWNY | — | — | ❌ | Nadal brak |
| R-GATE-POMINIETA-TWARDA | — | — | ❌ | Nadal brak |
| R-PETL-PROFIL-RYZYKA | — | — | ❌ | Nadal brak |
| R-PETL-3FAIL-ASEKURACJA | — | — | ❌ | Nadal brak |
| DEADLINE-GATE (pełny) | — | — | ⚠ | Częściowy — tylko prekluzja normy |
| KONTRAKT MASTER ORCHESTRATORA | — | — | ✓ | **NOWY w _7** |
| KANON NAZEWNICTWA v1.4 | — | — | ✓ | **NOWY w _7** |
| PORTFEL CIOSÓW | — | — | ✓ | **NOWY w _7** |
| ŚCIEŻKA 2 ARMATY | — | — | ✓ | **NOWY w _7** |
| MACIERZ REŻIM×PODSTAWA | — | — | ✓ | **NOWY w _7** |
| STOP KONSULTACYJNY przy PASS | — | — | ✓ | **NOWY w _7** |
| TBD-06/07/08 (blokery prod.) | — | — | ⚠ | **NOWE w _7**: jawnie zidentyfikowane |

---

## 7. HIERARCHIA OTWARTYCH KWESTII — PRIORYTETY

### BLOKUJĄCE PRODUKCJĘ (bez tych nie uruchomisz systemu)

```
[KRYTYCZNY-1] TBD-06: JSON Schema formalne per vault
  → blokuje: parser Hub (KANAŁ 2), walidację po stronie serwera
  → zależy od: zamknięcia TBD-01 i TBD-04

[KRYTYCZNY-2] TBD-07: Spec API narzędzi (47 narzędzi)
  → blokuje: implementację MCP tools (deweloper nie może działać bez kontraktów I/O)
  → pilne: 8 narzędzi BLOKUJĄCYCH (sprawa-init, zapisz, projekcja, gate-audyt, lex-szukaj, lex-wiernosc, hub-outbox, orch-log)

[KRYTYCZNY-3] TBD-08: Testy akceptacyjne (12 zestawów zachowań)
  → blokuje: weryfikację poprawności kontraktów przed produkcją

[KRYTYCZNY-4] Reguła "przesiania" (OT-6)
  → właściciel musi zatwierdzić R-PRZESIANIE-DWUTOROWE lub podać własne kryterium
  → blokuje: produkcję kompletnych artefaktów przez orchestratora
```

### ARCHITEKTURY (wymagają decyzji i implementacji)

```
[WYSOKI-1] R-ZALEZNOSC-GRAF-JAWNY
  → jawny graf zależności między etapami z propagacją skażenia
  → bez tego: operator nie widzi jakie etapy są zagrożone przy FAIL w środku pipeline

[WYSOKI-2] R-GATE-POMINIETA-TWARDA
  → automatyczna blokada eksportu gdy bramka KRYTYCZNA = POMINIĘTA (nie FLAG)
  → bez tego: system może eksportować z brakującymi krytycznymi bramkami

[WYSOKI-3] DEADLINE-GATE (pełny)
  → time-budget comparison + priority mode + wersja terminochronna
  → bez tego: system nie zarządza aktywnie presją czasową (tylko sprawdza prekluzję)

[WYSOKI-4] R-PETL-PROFIL-RYZYKA
  → strefa ostrzeżenia 50–79% — PASS z adnotacją ryzyka
  → bez tego: 65% ryzyko przegranej przechodzi identycznie jak 10%

[WYSOKI-5] R-PETL-3FAIL-ASEKURACJA
  → obstawa procesowa + memorandum ryzyka przy 3×FAIL PRZEPUŚĆ
  → bez tego: operator otrzymuje PRZEPUŚĆ bez formalnej ochrony decyzyjnej
```

### TECHNICZNE (rozwiązalne w implementacji)

```
[ŚREDNI-1] W-8 fix: skills/redakcja/SKILL.md:48-49 → odesłanie do danaco-studio → 7 drzwi
[ŚREDNI-2] Rozjazd kontrakt↔styl.py: {WSKAZUJE_NORMĘ, POPIERA_AUTORYTETEM} jako obowiązkowe
[ŚREDNI-3] OT-1: dwa memoranda → które z przycisku?
[ŚREDNI-4] OT-3/4/5: pakiet-3 trigger, spięcie → draft, branding draftu
[NISKI-1] TBD-01: danaco-streszczenia narzędzie per-dokument
[NISKI-2] TBD-02: portfolio-indeks dla danaco-korelacje (cross-case)
[NISKI-3] TBD-03/04/05: opcjonalne optymalizacje
```

---

## 8. NOWE ZNALEZISKA WTÓRNE (nieobecne w audycie pierwotnym)

Poniższe kwestie nie były widoczne w v_3 i nie pojawiły się jako znaleziska w audycie pierwotnym — ujawniło je szczegółowe wdrożenie w _7:

### ZN-W-01: Dwa memoranda — preset dossier odpala OBE

Preset `dossier` w `skrzynka.py:231` uruchamia jednocześnie `studio_artefakt` (dossier 10-sekcji) i `studio_memorandum_rozprawa` (pakiet na salę). Brak rozróżnienia "z przycisku" — jeden przycisk odpala oba tory.

**Ryzyko procesowe:** operator otrzymuje dwa różne memoranda bez klarownego przypisania do kontekstu (przed rozprawą vs. strategiczne). Może użyć nieodpowiedniego.

### ZN-W-02: SEKCJA 5 — brak kryterium przesiania = orchestrator blind

Orchestrator "przyjmuje PRZESIANĄ" treść agenta, ale kryterium przesiania nie jest zdefiniowane (propozycja domyślna czeka na zatwierdzenie). W praktyce: orchestrator buduje artefakt bez formalnych reguł filtrowania. 

**Ryzyko procesowe:** sekcja z FAIL agenta może trafić do pisma jeśli orchestrator nie ma reguły odrzucenia.

### ZN-W-03: PETL — STOP KONSULTACYJNY może prowadzić do nieskończonej pętli

STOP KONSULTACYJNY aktywuje się gdy orchestrator widzi "realnie lepszy koncept", nawet przy PASS. Nie ma limitu aktywacji tego mechanizmu per sesja. Jeśli orchestrator wielokrotnie identyfikuje "lepszy koncept" → sekwencja STOP → operator decyduje → rerun → orchestrator znów STOP.

**Ryzyko:** STOP KONSULTACYJNY bez ograniczenia liczby aktywacji per sesja.

### ZN-W-04: R-PRZESIANIE-DWUTOROWE — TOR 2 bez definicji "ryzyka prawnego"

TOR 2 (ocena orchestratora) pozwala odrzucić sekcję przy PASS bramek IF "orchestrator identyfikuje ryzyko prawne niewidoczne przez bramki". "Ryzyko prawne niewidoczne" nie jest zdefiniowane — może prowadzić do subiektywnych odrzuceń.

**Ryzyko:** nadmierne odrzucenia (overcautious orchestrator) lub niedostateczne (permissive).

### ZN-W-05: danaco-tool-korelacje — nowe narzędzie bez spec API (TBD-07)

`danaco-tool-korelacje` jest oznaczony jako `⚠ NOWY (P1)` i używany w `akta M4 BLOK B` jako silnik 4-krokowy hipotezy obalającej. Jest to krytyczna ścieżka bez formalnej specyfikacji API.

---

## 9. VERDICT KOŃCOWY

### Co _7 osiągnął

_7 to **znacząca konsolidacja architektoniczna** — nie tylko dodanie mechanizmów, ale reorganizacja struktury:
- Unified master contract orchestratora (6 sekcji)
- Kanon nazewnictwa z aliasami (eliminacja niejednoznaczności)
- 5 nowych R-mechanizmów (R6–R10) — wszystkie wysokiej wartości
- Jawna identyfikacja blokerów produkcji (TBD-06, TBD-07, TBD-08)
- Rozbudowanie WYCOFANIE do pełnego trybu z warunkami kumulatywnymi
- Twardy warunek powrotu do akt → trójstan z gradacją G1/G2/G3

### Co nadal otwarte

Cztery mechanizmy POZIOM 1 z audytu pierwotnego pozostają **niezaimplementowane** w v7. Nie są to braki przypadkowe — są to mechanizmy, które wymagają decyzji architektonicznej (jak prowadzić propagację skażenia) lub właściciela systemu (czy POMINIĘTA na bramce KRYTYCZNEJ blokuje automatycznie).

### Rekomendacja priorytetu

```
SPRINT 1 (przed wdrożeniem produkcyjnym — brak tych = brak systemu):
  TBD-06 → JSON Schema vault
  TBD-07 → spec API 8 narzędzi blokujących
  TBD-08 → testy akceptacyjne kontraktów PETL + case + redakcja
  OT-6   → reguła przesiania zatwierdzona przez właściciela

SPRINT 2 (bezpieczeństwo prawne — brak tych = ryzyko malpraktyki):
  R-GATE-POMINIETA-TWARDA → twardze blokowanie eksportu
  R-ZALEZNOSC-GRAF-JAWNY  → jawny graf skażenia
  DEADLINE-GATE (pełny)   → time-budget + priority mode
  R-PETL-3FAIL-ASEKURACJA → memorandum ryzyka przy PRZEPUŚĆ

SPRINT 3 (dojrzałość operacyjna):
  R-PETL-PROFIL-RYZYKA    → strefa 50–79% ostrzeżenia
  Fix W-8, rozjazd styl.py
  OT-1/3/4/5              → decyzje brandingowe i artefaktowe
```

---

*Audyt wtórny przeprowadzony przez: Claude Code (Opus 4.8)*  
*Metoda: czytanie dokumentu _7 (4115 linii) + weryfikacja per mechanizm + porównanie z wynikami audytu pierwotnego i weryfikacji v4.2*  
*Wersja dokumentu analizowanego: Dekompozycja Etapów v7 · Kanon nazewnictwa v1.4 · data 28.06*
