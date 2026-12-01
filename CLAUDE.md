# pathwise

Rust-Crate: generische Bausteine für Search-, Optimization- und
Constraint-Algorithmen hinter einer einheitlichen, Trait-basierten API.
Auf crates.io als `pathwise` veröffentlicht. Konzept & Herkunft: `README.md`.
Umsetzungsplan: `plan/` (gitignored).

## Positionierung (siehe `plan/01-concept.md` für Details)

Kein Konkurrent zu `TheAlgorithms/Rust` (Lern-/Enzyklopädie-Sammlung) oder
`EbTech/rust-algorithms` (Competitive-Programming-Cookbook). Auch kein
Ersatz für `petgraph` — eher perspektivisch dessen Ergänzung/Integration
für Graph-Primitive.

Stattdessen: eine kleine, streng kuratierte Menge an Search-/
Optimization-/Constraint-Algorithmen mit einer gemeinsamen generischen
API (`Problem`-Trait), Tests, Benchmarks und dokumentierten Trade-offs.
Nichts implementieren, was `std` oder ein etabliertes Crate bereits gut
löst.

`pathwise` bleibt die unterste, generische Schicht des Stapels
`pathwise → unifier → schedulr → Anwendungen`. CSP-spezifische Solver und
Scheduling-Domänenmodelle gehören in die darüberliegenden Crates; siehe
`plan/DECISIONS.md`.

## Arbeitsweise

- Aktueller Stand & nächster Schritt: `plan/00-STATUS.md`.
- Konzept & Scope-Entscheidungen: `plan/01-concept.md`.
- Getroffene Entscheidungen: `plan/DECISIONS.md` — dort nachschlagen,
  bevor offene Fragen neu aufgerollt werden.

## Feste Regeln

- Lizenz: **MIT**.
- Kein `unsafe` ohne expliziten Grund und Kommentar.
- Jede veröffentlichte Funktion dokumentiert Komplexität, Voraussetzungen
  (z. B. zulässige Heuristik bei A*) und Referenz (Originalpaper/CLRS),
  nicht nur eine Kurzbeschreibung.
