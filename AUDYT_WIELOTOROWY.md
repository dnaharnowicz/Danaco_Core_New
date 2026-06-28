# DANACO Core CRS — Raport audytu wielotorowego

**Data:** 2026-06-28
**Metoda:** 12 niezależnych agentów audytowych, równolegle (multi-track)
**Zakres:** `DANACO_V16.html` (Brand Book / MMSB v3.0 — 13 241 linii) + specyfikacja architektury „Danaco Core CRS — drzewo repozytorium" (v7 / kanon v1.4 / 4075 linii)
**Charakter:** audyt read-only — niczego nie modyfikowano w artefaktach źródłowych

---

## 1. Podsumowanie zarządcze

Audyt objął oba deliverables marki Danaco Core CRS dwunastoma równoległymi torami. Zebrano łącznie **131 ustaleń**.

| Poziom | Liczba |
|---|---|
| 🔴 KRYTYCZNY | 18 |
| 🟠 WYSOKI | 31 |
| 🟡 ŚREDNI | 39 |
| ⚪ NISKI | 43 |
| **Razem** | **131** |

### Ocena ogólna

Oba artefakty są **dojrzałe koncepcyjnie**, ale projekt **nie jest produkcyjny mimo deklaracji „wersja produkcyjna"**. Brand book to ukończony, merytorycznie bogaty dokument wizualny; specyfikacja to spójna koncepcyjnie architektura agentowa. Jednak:

- repozytorium fizycznie zawiera **2 pliki** (HTML + 7-bajtowy `README.md` o treści `dfdfdf`), podczas gdy spec opisuje **setki plików, z których nie istnieje ani jeden** — 0% implementacji;
- spec sam przyznaje **3 krytyczne luki blokujące** (JSON Schema vault, spec API narzędzi, testy akceptacyjne) + nieujętą w ewidencji regułę „przesiania";
- architektura ma **3 sprzeczności wykonywalnej logiki** wymagające decyzji właściciela przed produkcją.

---

## 2. Pięć motywów przekrojowych (potwierdzonych przez ≥2 tory niezależnie)

### M1 — „Deklaratywnie tak, realnie nie" (governance: rób jak mówię, nie jak robię)
Brand book ustanawia normy, których **sam nie spełnia**. Najsilniejszy, wielokrotnie potwierdzony motyw:
- **Dostępność** (TOR 4): deklaruje WCAG 2.2 AA jako „minimum blokujące release", a nie ma `<h1>`, `<main>`, żadnej reguły `:focus`/`:focus-visible`, ani realnego skip-linku.
- **Prywatność/RODO** (TOR 6): rozdz. „Consent UX — zasady bezwzględne" mówi „niezgodność blokuje publikację", a plik ładuje Google Fonts bezwarunkowo przed zgodą (transfer IP do USA).
- **Kontrast** (TOR 2+4): dokument opisuje korekty kolorów dla web (#96762A→#7A6020, #3D8B66→#2D6A4F), ale we własnym kodzie używa nieskorygowanych, niedostępnych wartości.

### M2 — Rozjazd specyfikacja ↔ implementacja + chaos wersji
(TOR 11, TOR 12) Spec „produkcyjny" vs repo z 2 plików. Trzy niespójne schematy wersji bez mapy łączącej: nazwa pliku **V16** vs treść **v3.0 / March 2026** vs spec **v7 / kanon v1.4 / v3**. Brak `CHANGELOG.md` i `LICENSE` (wymienione w spec, nieistniejące). `README.md` = placeholder.

### M3 — Naruszenia „single source of truth"
Ta sama informacja utrzymywana w wielu miejscach, już rozjechana:
- **Tabela bramek 0–9** w 2–3 miejscach (TOR 10) — te same błędy pokrycia powielone w obu istniejących tabelach.
- **5 równoległych systemów nazewnictwa tokenów fontów** definiujących te same 2-3 rodziny (TOR 2).
- **Masowy hardcoding kolorów** — 2304 literały hex zamiast tokenów (TOR 2).

### M4 — Sprzeczności arytmetyczne w „liczbach kanonicznych"
Trzy niezależne tory wykryły rozjazdy zliczeń:
- **37 komponentów** vs formuła „34+2=36" vs 35 z realnym slugiem (TOR 9).
- **47 narzędzi** vs faktyczne wyliczenie ~55 (TOR 8, 9, 11).
- **32 moduły** vs 29 (rdzeń) vs 35 (z warunkowymi) (TOR 8, 11).

### M5 — Niezdomknięta logika wykonywalna (blokery produkcji)
(TOR 8, TOR 11) Sprzeczna definicja takeover (chirurgiczny vs całościowy), 4 vs 5 trybów delty (WYCOFANIE poza schematami), dwa niespójne zestawy kryteriów FAIL w PETL; plus 3 krytyczne TBD tworzące **łańcuch sekwencyjny** TBD-07 → TBD-06 → TBD-08 (nie da się zrównoleglić).

---

## 3. Lista wszystkich ustaleń KRYTYCZNYCH (18)

### Brand book (HTML)
1. **[TOR 2]** `var(--text)` użyty bez definicji (linie 2970, 2988) — realny defekt renderowania koloru.
2. **[TOR 2]** Konflikt wartości koloru marki „Gold": `--gold:#96762A` (l. 29, 510×) vs swatch i eksport CSS `#C9A84C` (l. 6949, 9490) — deweloper dostaje inny gold niż w samej księdze.
3. **[TOR 4]** Brak `<h1>` — hierarchia zaczyna się od H2 (WCAG 1.3.1/2.4.6).
4. **[TOR 4]** Brak landmarka `<main>` — unieważnia skip-to-content.
5. **[TOR 4]** Zero reguł `:focus`/`:focus-visible` mimo całej podsekcji o focus ring (WCAG 2.4.7).
6. **[TOR 4]** Demo „poprawnego" bannera consent: navy tekst na navy tle = kontrast 1.00:1 (l. 10879–10880).
7. **[TOR 5]** Systemowy błąd cudzysłowów: 97× otwarcie „ + zamknięcie prostym `"` zamiast " (vs 12 poprawnych par).
8. **[TOR 6]** Google Fonts ładowane bezwarunkowo przed zgodą (l. 9–11) — transfer IP do USA, naruszenie RODO i własnych „zasad bezwzględnych".

### Architektura (spec)
9. **[TOR 8]** Sprzeczna definicja takeover: `takeover.md` (chirurgiczny, per moduł) vs `agent.md`+glossary (całościowy, cały etap).
10. **[TOR 8]** Liczba trybów delty: 4 wszędzie vs 5 w `zasada-delta.md` (WYCOFANIE) — tryb martwy, brak pola w schemacie vault i logu.
11. **[TOR 8]** Dwa niespójne zestawy kryteriów FAIL w PETL — reużycie liter (a)–(d) dla koniunkcji siły ciosu i (a)–(c) dla dysjunkcji skutku.
12. **[TOR 9]** Sprzeczność arytmetyczna sumy 37 komponentów (37 wierszy vs „34+2=36" vs 35 z realnym slugiem).
13–16. **[TOR 11]** Cztery blokery produkcji: **TBD-06** (brak JSON Schema vault), **TBD-07** (brak spec API 8 narzędzi blokujących), **TBD-08** (brak testów akceptacyjnych), **reguła „przesiania"** agent-vault→artefakt (LUKA BLOKUJĄCA, nieujęta w `tbd/`).

### Zgodność / repo
17. **[TOR 12]** Repo (2 pliki) vs spec (całe drzewo produkcyjne) — 0% implementacji deklarowanej architektury.
18. **[TOR 12]** `README.md` = 7 bajtów `dfdfdf` — brak punktu wejścia, choć spec wymaga pełnej dokumentacji głównej.

---

## 4. Wyniki per tor

| Tor | Obszar | 🔴 | 🟠 | 🟡 | ⚪ | Σ |
|---|---|---|---|---|---|---|
| 1 | Kompletność i spójność treści (HTML) | 0 | 2 | 3 | 4 | 9 |
| 2 | Design tokeny i spójność wizualna | 2 | 4 | 3 | 4 | 13 |
| 3 | Jakość i higiena kodu HTML/CSS/JS | 0 | 2 | 5 | 4 | 11 |
| 4 | Dostępność i inclusive design (WCAG) | 4 | 3 | 3 | 3 | 13 |
| 5 | Język, redakcja, terminologia | 1 | 3 | 3 | 4 | 11 |
| 6 | Prywatność, consent, bezpieczeństwo | 1 | 2 | 2 | 4 | 9 |
| 7 | Responsywność i gotowość wdrożeniowa | 0 | 1 | 2 | 3 | 6 |
| 8 | Spójność architektury agentowej | 3 | 4 | 6 | 4 | 17 |
| 9 | Kanon nazewnictwa i mapa komponentów | 1 | 1 | 3 | 4 | 9 |
| 10 | System bramek DanacoGate 0–9 | 0 | 3 | 4 | 4 | 11 |
| 11 | TBD, luki i gotowość produkcyjna | 4 | 2 | 3 | 4 | 13 |
| 12 | Zgodność spec↔impl., wersjonowanie | 2 | 4 | 2 | 1 | 9 |
| | **Razem** | **18** | **31** | **39** | **43** | **131** |

### Najważniejsze ustalenia per tor (skrót)

**TOR 1 — Kompletność (HTML).** 10/10 rozdziałów obecnych i wypełnionych; 70 sekcji z realną treścią. 1 zerwana kotwica (`#sub-2-1`), niespójne anchorowanie rozdz. 6/7 (brak openera `sec-6`/`sec-7`), mylący wpis changelogu („placeholdery wszystkich sekcji" — nieprawda).

**TOR 2 — Design tokeny.** 5 równoległych systemów tokenów fontów; 3 z 6 ładowanych rodzin Google Fonts nieużywane (Plus Jakarta Sans, Playfair Display, DM Serif Display); masowy hardcoding (#C9A84C 319×, #52B788 243×); konflikt „Gold".

**TOR 3 — Jakość kodu.** Struktura poprawna (0 błędów parsera, **wszystkie 548 `id` unikalne**, brak base64). Słabości: 568× `!important`, 5069 inline `style=`, monolit 1 MB bez minifikacji, `console.log` debug (l. 12943), brak `try/catch`/null-check na starcie IIFE.

**TOR 4 — Dostępność.** Najsilniejszy motyw „deklaratywnie tak, realnie nie". Liczne kontrasty < 4.5:1 (gold #96762A/cream = 4.02:1 przy 10–11px; muted/whisper/ghost 2.37–1.51:1). Pozytywy: konsekwentne `aria-hidden`, `role="img"`+`aria-label`, `prefers-reduced-motion`.

**TOR 5 — Język.** Sprawna polszczyzna, brak błędów masowych. Systemowy błąd cudzysłowów (HTML). W spec: „kontrak**a**tami" (l. 461), „kanonalny" vs „kanoniczny", „funament" (l. 1599), PETL vs PĘTL.

**TOR 6 — Prywatność.** Google Fonts przed zgodą (KRYTYCZNY); brak CSP, brak `referrer-policy`, brak SRI. Rozwiązanie jednego problemu (self-hosting fontów) zamyka większość ustaleń.

**TOR 7 — Responsywność.** Solidny poziom: poprawny viewport, komplet breakpointów, **arkusz `@media print`**, `prefers-reduced-motion`. Uwagi: martwy kod animacji `goldShimmer` (sprzeczny z komentarzem „No shimmer"), `backdrop-filter` bez `-webkit-`, dominacja `px`.

**TOR 8 — Architektura.** Rdzeń spójny (3 ścieżki, 7 kontraktów, pętla strategia⇄sad, izolacja sad). 3 KRYTYCZNE sprzeczności logiki + rozjazdy proza↔schematy (werdykt sad 2-stan vs 3-stan; władztwo zapisu av-sad; martwa „zależność miękka"; nieudokumentowany `av-watpliwosc`).

**TOR 9 — Nazewnictwo.** Migracja v3 `danaco-contract-*` kompletna; kolizje case/ratio rozwiązane poprawnie. Problemy: sprzeczność sumy 37; **niezgłoszona kolizja slugu `danaco-orchestrator`** (komponent = skill = właściciel kontraktu).

**TOR 10 — Bramki.** Tabela kompletna (10/10), logika PASS/FAIL/POMINIĘTA spójna. Rozjazd kolumny „Stosowana w" z opisami modułów (bramki 0/1/2/7 w ratio M0/M1/M2, akta M4/M6 pominięte); konflikt „FAIL→retry ×3" vs waga BLOKUJĄCA „nie ma retry".

**TOR 11 — TBD/produkcja.** Ścieżka krytyczna do produkcji: **TBD-07 → TBD-06 → TBD-08** (łańcuch sekwencyjny) + reguła przesiania + ukryte warunki wstępne (TBD-01, TBD-04). Ewidencja `tbd/` niekompletna; błędy priorytetyzacji (TBD-04 ŚREDNI faktycznie blokujący, TBD-05 NISKI faktycznie warunek wstępny KRYTYCZNEGO TBD-08).

**TOR 12 — Zgodność.** Werdykt: **wczesna faza dokumentacji koncepcyjnej, nie produkcja**. Dwa rozjechane dokumenty połączone wyłącznie nazwą; kolizja semantyczna „zasada czystości brandowej" (techniczna w spec vs wizualna w brand booku); brak warstwy łączącej (glossary/meta).

---

## 5. Rekomendowana sekwencja działań

### Priorytet 0 — przed jakąkolwiek deklaracją „produkcyjny"
1. Przeklasyfikować spec z „wersja produkcyjna" na „specyfikacja / pre-implementacja"; napisać prawdziwy `README.md`, dodać `CHANGELOG.md` + `LICENSE`.
2. Rozstrzygnąć 3 sprzeczności logiki wykonywalnej (TOR 8 #9–11) — decyzja właściciela.
3. Domknąć łańcuch krytyczny TBD-07 → TBD-06 → TBD-08 + reguła przesiania (TOR 11).

### Priorytet 1 — brand book do zgodności z własnymi normami
4. Dostępność: dodać `<h1>`, `<main>`, `:focus-visible`, skip-link; poprawić kontrasty (gold→#7A6020, link→#2D6A4F); naprawić demo consent (navy/cream).
5. Prywatność: self-hosting fontów (zamyka KRYTYCZNY RODO + SRI + część kontrastu transferu); dodać CSP i `referrer-policy`.
6. Tokeny: skonsolidować 5 systemów fontów → 1; rozstrzygnąć „Gold"; naprawić `var(--text)`; usunąć 3 nieużywane rodziny fontów.

### Priorytet 2 — higiena i spójność
7. Single source of truth: jedna tabela bramek, jeden licznik komponentów/narzędzi/modułów z jawnym przelicznikiem.
8. Język: globalna normalizacja cudzysłowów; ujednolicić „kanoniczny"; poprawić literówki spec.
9. Kod: usunąć `console.log`/kod tymczasowy/martwy `goldShimmer`; dodać `-webkit-backdrop-filter`; rozważyć wydzielenie CSS/JS + minifikację.

---

## 6. Metodyka

12 agentów uruchomiono równolegle, każdy na rozłącznym torze, w trybie read-only. Każdy agent klasyfikował ustalenia w skali KRYTYCZNY/WYSOKI/ŚREDNI/NISKI z lokalizacją (plik:linia lub sekcja), opisem i rekomendacją. Tory 1–7 dotyczyły głównie `DANACO_V16.html`, tory 8–11 — specyfikacji architektury, tor 12 — zgodności między artefaktami. Wartością dodaną wielotorowości jest **krzyżowe potwierdzenie**: konflikt „Gold" wykryły niezależnie tory 2 i 4, motyw „deklaratywnie tak, realnie nie" — tory 4, 6, 7, a sprzeczności zliczeń — tory 8, 9, 11.
