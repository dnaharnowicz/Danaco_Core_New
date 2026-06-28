# Weryfikacja znalezisk recenzji adwersaryjnej wobec wersji v4.2

**Data:** 2026-06-28
**Źródło prawdy:** Danaco Core CRS — architektura repozytorium, wersja **v4.2** (`_4`)
**Metoda:** 50 znalezisk z recenzji adwersaryjnej (20 agentów: 10 rozpoznania + 10 oceny, na wersji `_3`) skonfrontowanych przez 10 niezależnych agentów-prawników z faktyczną treścią v4.2 — status per znalezisko, weryfikowany w tekście (nie po nazwie poprawki).

---

## Werdykt nadrzędny

> **v4.2 nie zamyka w pełni ANI JEDNEGO z 50 znalezisk.**

| Status wobec v4.2 | Liczba | W tym KRYTYCZNE | W tym WYSOKIE |
|---|---|---|---|
| **ROZWIĄZANE** | **0** | — | — |
| **CZĘŚCIOWO** | **13** | 0 | 11 (+2 średnie) |
| **OTWARTE** | **37** | 16 | 21 |

**Co to znaczy:** dziewięć poprawek v4.2 (P1–P9) dotknęło *sąsiednich* obszarów, ale żadna nie usunęła konkretnej szkody wskazanej przez agentów. W jednym przypadku poprawka **pogłębia** problem: **P7** (PETL: 80% jako koniunkcja a–d) podnosi próg wyzwolenia FAIL, przez co **poszerza cichą strefę PASS** dla linii wysokiego ryzyka (A8). **P8** (formuła S = 0.4·min + 0.6·EV) oceniono jako kosmetyczną parametryzację wag — nie zmienia domeny wejścia modelu siły (A8). Wcześniejszy werdykt „0 obalonych" potwierdza się: każda diagnoza była realna, a v4.2 ich nie rozbroiła.

**Co realnie „odpadło":** nic w całości. v4.2 *częściowo* trafił tylko w trzy punkty: zarys reguły przesiania (OT-6, nadal bez śladu audytu odrzuceń — A10), semantyka realności ciosu w PETL (P7, ale z efektem ubocznym wyżej), oraz silnik falsyfikowalnej hipotezy obalającej (P1) — który jednak **nie** domyka braków struktury ciosu/izolacji sad.

---

## 1. NADAL OTWARTE — KRYTYCZNE (16)

Pogrupowane w klastry. To są problemy, które po v4.2 wciąż mogą realnie przegrać sprawę.

### K1 · Kolizja pełnego re-runu z terminem zawitym (brak DEADLINE-GATE / TERMIN-GUARD)
- **R-DELTA-RERUN (A6):** przy zapalniku aktywującym termin zawity (zażalenie 7 dni — art. 394 §2 KPC; apelacja 14 dni — art. 369 KPC; sprzeciw; prekluzja art. 205¹² KPC) architektura wymusza pełny re-run 6 etapów + PETL×3 — strukturalnie niezdolna dostarczyć produkt w oknie reakcji. Brak pre-gate liczącego termin z vault vs. szacowany czas re-runu i trybu priorytetowego ze scope-lockiem przy zachowanych bramkach krytycznych.
- **R-WALIDACJA (A1):** walidacja potwierdza tylko integralność bitową (hash), nie aktualność/kompletność procesową; przeterminowany lecz nienaruszony vault produkuje „procesowo martwe" pismo. Brak gate-aktualności i sondy terminów na wejściu.

### K2 · Routing ślepy na stan procesowy
- **R-ROUTING-DET (A1):** (a) `etap: redakcja` pod presją czasu omija bramki krytyczne 0/1; (b) zaginiony/uszkodzony vault sprawy w toku traktowany jako **nowa sprawa** → kasacja dorobku i wiedzy o terminach; (c) router nie zna **fazy procesu** (przedsądowa/I inst./apelacja/kasacja/zabezpieczenie/egzekucja), więc nie dobiera deterministycznie konfiguracji bramek, katalogu środków i terminów zawitych. Brak stanu RECOVERY. Żadna z P1–P9 nie dotyka routingu.

### K3 · Propagacja „skażenia" przy zależności miękkiej
- **R-ZALEZNOSC-MIEKKA (A1):** brak typowania krawędzi (case→ratio→strategia→sad i ratio→redakcja jako TWARDE) i dziedziczenia znacznika skażenia. Gdy ratio padnie w STAN 3, strategia/redakcja budują na pustce normatywnej → produkt pozornie kompletny, merytorycznie wydrążony. Brak twardego STOP finału dla pisma opartego na skażonym ratio.

### K4 · PETL: wypuszczanie przegrywającej osi bez asekuracji (WARIANT B)
- **R-PETL-3FAIL / WARIANT B (A2, A3, A4, A5):** oś, która 3× przegrała w próbnym sądzie (≥80% prognozy przegranej), idzie do czystego PDF z usuniętym śladem ryzyka, bez obstawy (petitum/zarzut/wniosek dowodowy ewentualny — art. 187 §1 KPC) i bez sprzężonego **memorandum ryzyka** dla operatora/klienta. Ekspozycja: koszty (art. 98 KPC), zarzut nienależytej staranności, art. 191¹ KPC. Ślad ryzyka żyje tylko w `danaco-log`.

### K5 · Próbny sąd ślepy na atak krzyżowy i cios formalny
- **R-SAD-IZOLACJA (A4, A5) + R-SAD-PUNKT-NOSNY (A5):** sad testuje wyłącznie oś, nie wykrywa: sprzeczności linia wiodąca ↔ petitum ewentualne (autodenuncjacja, art. 229/230 KPC; sprzeczność żądań art. 187 §1 KPC), najtańszego ciosu formalnego (legitymacja, droga, przedawnienie, prekluzja). Pismo dostaje fałszywe „BRONI SIĘ", a realny sąd przewraca je na flance, której model nie testował.

### K6 · Bramki krytyczne dają się obejść / dotyczą złego materiału
- **R-GATE-POMINIETA (A3):** pismo z niezweryfikowaną bramką KRYTYCZNĄ (0 dopuszczalność, 1 przedawnienie, 2 pokrycie dowodowe) przechodzi pipeline z samą „flagą dla operatora"; presja gotowego PDF skłania do akceptacji. Brak twardej blokady eksportu + logowanej decyzji OVERRIDE-RYZYKO.
- **R-SAD-PUNKT-NOSNY + ARMATA (A8):** najsilniejszy element ofensywny wchodzi do PETL **bez** bramek prowenancji (3), wierności (8) i pokrycia FAKTY (2) — armata może opierać się na orzeczeniu „z pamięci" wbrew R-PROWENANCJA.

### K7 · Model siły linii psuje wejście do całej pętli
- **R-MODEL-SILY (A8):** model karze linie o redundantnych podstawach, nie odróżnia ogniwa dowodzonego przez nas od rozkładanego na przeciwnika / branego przez sąd z urzędu (iura novit curia), nie filtruje po critical path. Siła podawana do sad/PETL nie koreluje z odpornością procesową — psuje pętlę u źródła. P8 to tylko zmiana wag.

### K8 · Powrót do akt zatruty własnym streszczeniem
- **R-TWARDY-WARUNEK-AKT (A6, A7):** błąd pierwotnego streszczenia → fragment „formalnie przeanalizowany" w vault → warunek IF zwraca FALSE → powrót nie nastąpi, mimo że tam może leżeć dowód obalający (ryzyko prekluzji art. 381, 162, 368 §1 pkt 4 KPC). Brak rozróżnienia pokrycia „ze streszczenia" vs „zweryfikowanego wobec surowego OCR" i flagi prowenancji per-fragment (bezpieczny default FALSE do czasu TBD-06).

### K9 · Takeover buduje prawo bez świeżej prowenancji
- **R-3STRIKE / takeover (A10):** orchestrator (z definicji nie-wykonawca treści) buduje podstawy prawne z dossier 3 nieudanych prób — najwyższe ryzyko halucynacji orzeczenia — a STAN 2 przepuszcza je przez **te same** bramki, bez świeżego wywołania LEX i bez zaostrzenia bramki wierności. Konieczne: chirurgiczne przejęcie ogniska + obligatoryjna świeża prowenancja + bramki 3/8 jako KRYTYCZNE STOP dla treści takeover.

### K10 · Ratio: pułapka intertemporalna
- **M0 Sentinel + M1 metryki temporalne (A9):** sentinel daje GO dla normy istniejącej, lecz czasowo niewłaściwej (subsumpcja pod brzmienie aktualne zamiast z chwili zdarzenia — *tempus regit actum*, art. XXVI–XXVII Przep. wprow. KC). Błąd propaguje do KEYSTONE bez twardego STOP (metryki temporalne to pomiar, nie bramka FAIL).

---

## 2. NADAL OTWARTE — WYSOKIE (21, skrót klastrowy)

- **Termin zawity vs twarda zależność (A1 R-ZALEZNOSC-TWARDA):** po 3×FAIL+takeover z terminem w oknie krytycznym system zatrzymuje cały bieg i nie dostarcza nic — brak „wersji terminochronnej" (zaskarżenie + wniosek + zastrzeżenie rozszerzenia).
- **Delegatura delta dziedziczy tempo root (A2 R-DUAL):** brak twardego pola `deadline_proceduralny` (data + podstawa) w KROK 0 i priorytetu osi nad kompletnością przy klasie C.
- **Re-run grozi autosprzecznością pism (A2 R-DELTA-RERUN):** nowa linia wiodąca sprzeczna z pismem już w aktach (atak art. 233 §1 KPC) — brak „kotwicy spójności"/checkpointu zmiany stanowiska.
- **Sad bez pamięci adwersarza (A2, A8 R-SAD-IZOLACJA):** PETL×3 degeneruje w trzy płytkie strzały zamiast eskalacji w to samo pęknięcie; brak `iteracja_krzyzowa_N`.
- **Cios czysto destrukcyjny (A4, A5 R-SAD-CIOS):** brak warstwy „nawet gdyby" (atak alternatywny/kumulatywny sądu) i sygnału NAPRAWIALNOŚĆ=NIE (marnowane iteracje na ogniwo nienaprawialne, np. prekluzja).
- **Waka-mole w werdykcie (A4 R-PETL-WERDYKT):** wzmocnienie ogniwa A osłabia B bez wykrycia; brak globalnej regresji spójności (P8 daje formułę, nie zastosowano).
- **EV uśrednia ryzyko ruiny (A8 EV/PROGNOZA):** pojedyncza EV zawyża wartość przeciw niewypłacalnemu, gubi scenariusz uchylenia — zachęta do procesów wysokiego ryzyka.
- **Brak inicjatywy ofensywnej (A6 R-ZAPALNIK-OTWARTY):** silnik tylko reaguje, nie inicjuje (zabezpieczenie art. 730 KPC, przypozwanie art. 84, wniosek art. 248, skarga na przewlekłość).
- **Brak cięcia strat w delcie (A6 R-DELTA-WYNIK):** tylko KORYGUJ; brak trybu wycofania/ograniczenia (art. 203 §2–3 KPC, res iudicata art. 366) i statusu ARCHIWALNY-WYCOFANY.
- **Pinpoint adwersaryjny (A3 R-PINPOINT/PROWENANCJA):** twierdzenia przeciwnika/sądu w armacie i zarzutach apelacyjnych bez twardej prowenancji z OCR akt — na rozprawie „tego nie twierdziłem/nie ustaliłem" rozsadza zarzut.
- **Bramka 3 jako globalny wyłącznik (A3 R-GATE-WAGI, A9 R-PROWENANCJA):** jeden defekt prowenancji jednego cytatu zabija cały PDF (self-DoS pod terminem); odcięcie TSUE/ETPC/Portal Orzeczeń. Brak granularności per-cytat (retry/ekwiwalent/eskalacja tylko cytatu nośnego).
- **Kotwica subsumpcji bez ciężaru dowodu (A9):** PRÓG bez przypisania ciężaru (art. 6 KC / 471 KC / lex specialis), SKUTEK oderwany od petitum.
- **Monokultura oceny orchestratora (A10 R-ORK-AUTOR):** autor = oceniający = zapisujący werdykt; brak bramki spójności konstrukcji przed zapisem syntezy.
- **Brak decision-log na apelację (A10 R-PLIKI-PRAWDY):** rozumowanie rozproszone między vault-sad i log utrudnia obronę wyborów strategicznych przed II instancją.

---

## 3. CZĘŚCIOWO zaadresowane (13) — co v4.2 ruszył i czego brakuje

- **R-PETL-80 (A2, A4, A5, A8, A9 — klaster 5×):** P7 poprawił bramkę FAIL, ale **nie zamknął strefy martwej 50–79%**: linia o ~30% szans wygranej dostaje czyste PASS bez śladu ryzyka i bez zasilenia briefu redakcji/checkpointu wartością liczbową. A8: P7 **poszerza** cichą strefę PASS. Brak „strefy WZMOCNIENIA".
- **R-GATE-STOSOWANIE (A3):** brak shift-left — FAIL bramek 3/8 na cytatach **osiowych** nie blokuje przejścia ratio→sad; pełny re-audyt dopiero w finale po M5, więc PETL×3 mógł biec na niezweryfikowanym fundamencie.
- **R-DELTA-KLASY (A6):** różnicowanie narzędzi dla klas C/E istnieje, ale brak mapowania klasa→termin-krytyczny→DEADLINE-GATE i klasa→waga etapów; klasy A/B bez konsekwencji operacyjnej.
- **R-SAD-ADWERSARZ (A7):** brak inwentaryzacji ustaleń korzystnych niezaskarżonych (art. 378 §1 KPC), kontroli granic zaskarżenia i wykrycia art. 386 §4 KPC (ścieżka kasatoryjna).
- **R-ZAPALNIK-OTWARTY (A1):** brak kontroli spójności międzypismowej i flagi „ryzyko autosprzeczności".
- **R-TWARDY-WARUNEK-AKT (A7):** korelacja krzyżowa niewpięta w KROK 0; brak gradacji głębokości filtrowania wg ciężaru dokumentu.
- **M2 ranking orzecznictwa (A9):** brak twardego przełącznika reżimu (w sprawie sądowoadministracyjnej system nadal stawia „SN > NSA"); brak osi jednolitości linii.
- **R-PRZESIANIE / OT-6 (A10):** dodano zarys reguły, ale **brak audytowalnego rejestru odrzuceń** (art. 368 §1 pkt 2–3 KPC, prekluzja art. 205¹²) i wentyla dla odważnej, nietypowej linii (kotwica_otwarta).
- **R-CZYSTOSC-BRANDOWA + WARIANT B (A10):** brak roboczego egzemplarza z warstwą ryzyka (status PETL, flaga 3×FAIL, REZERWA_ZASKARZENIA) — po checkpoincie PDF krąży bez kontekstu.

---

## 4. Rekomendowana kolejność „zabetonowania" (przed fazą dewelopmentu)

Klastry uszeregowane wg liczby i wagi niezamkniętych znalezisk:

1. **DEADLINE-GATE / triaż terminowy** (K1, A1-twarda, A2, A6, A7) — najszerszy klaster krytyczny; jeden mechanizm gasi wiele znalezisk: pre-gate liczący termin z vault, tryb priorytetowy ze scope-lockiem przy zachowanych bramkach krytycznych, „wersja terminochronna" przy FAIL.
2. **PETL: strefa ryzyka PASS + obstawa WARIANT B** (K4, klaster R-PETL-80 5×) — zachowanie wartości liczbowej siły, strefa ostrzegawcza 50–79% propagowana do briefu, obligatoryjne petitum/zarzut ewentualny + memorandum ryzyka jako sprzężony artefakt.
3. **Próbny sąd: drugi front** (K5, R-SAD-IZOLACJA/CIOS/PUNKT-NOSNY) — read-only mapa spójności linia↔petitum, test ciosu formalnego, pamięć adwersarza, warstwa „nawet gdyby".
4. **Routing stanu procesowego + RECOVERY** (K2) — enum FAZA jako parametr stanu, blokada single-etap bez ważnego gate-0/1, RECOVERY przy vault=null wobec niepustego index/log.
5. **Propagacja skażenia** (K3) — typowanie krawędzi + dziedziczenie znacznika + twardy STOP finału.
6. **Prowenancja: granularność per-cytat + pinpoint adwersaryjny + takeover/intertemporalność** (K6, K9, K10, bramka 3) — retry/ekwiwalent zamiast globalnego wyłącznika; pinpoint dla twierdzeń przeciwnika/sądu; świeża prowenancja w takeover; *tempus regit actum* jako bramka FAIL.
7. **Model siły, EV ogona, cięcie strat, inicjatywa ofensywna, decision-log, audyt przesiania** — pozostałe znaleziska wysokiej wagi.

---

## Zastrzeżenie metodyczne

Analiza pierwotna (50 znalezisk) powstała na wersji `_3`; konfrontacja przeprowadzona przeciw `_4` = v4.2 jako jedynemu źródłu prawdy. Status każdego znaleziska weryfikowano w treści v4.2 (cytaty linii i wyniki `grep` w uzasadnieniach agentów — dostępne w surowym wyniku weryfikacji). Brak znalezisk OBALONYCH na etapie oceny adwersaryjnej i brak znalezisk ROZWIĄZANYCH na etapie weryfikacji oznacza, że pula problemów jest realna i niemal w całości przed produkcją wciąż otwarta.
