# Concrete Example: 50 Bugs in 6 Scripts → 6 Layers

Aus einer Session mit David (28.05.2026): Codex-Review fand 50 Issues in
6 Python-Skripten eines Cron-basierten Memory-Systems.

## Dependency-Analyse vor Fix-Beginn

Statt alle 50 Bugs der Reihe nach zu fixen, wurde eine Abhängigkeitskette gebaut:

```
SCHICHT 1 — Foundation (alles andere crasht ohne das)
├─ WAL-Mode + Busy-Timeout         [alle 6 Skripte]
└─ DB-Existenz-Check               [tracker, health, feedback]

SCHICHT 2 — Datenintegrität (alle Zahlen falsch ohne das)
├─ Transactions (BEGIN/COMMIT)     [extractor]
├─ rowcount statt total_changes    [tracker]
└─ Bare except → except Exception  [extractor]

SCHICHT 3 — Logik (falsche Ergebnisse ohne das)
├─ FTS5-Escaping                   [extractor]
├─ Feedback-Scope (Session-Filter) [feedback]
├─ Tracker-Boost nur aktuell       [tracker]
└─ Trust-Decay 0.05→0.007/Tag      [consolidator]

SCHICHT 4 — Algorithmen (nachdem Logik stimmt)
├─ Dedup zweiphasig                [consolidator]
├─ Contradiction-Tag nicht-permanent [consolidator]
├─ row_factory explizit            [consolidator]
└─ Merge-Tags unbegrenzt→Spalte    [consolidator]

SCHICHT 5 — Extern (unabhängig)
└─ Qdrant-Sync komplett neu        [qdrant_sync]

SCHICHT 6 — Querschnitt (Kosmetik)
├─ Structured Logging              [alle]
├─ Health-Score-Bounds             [health]
└─ N+1-Query fix                   [health]
```

## Ergebnis

- 24 Fixes in 18 Schritten, 6 getestete Schichten
- Keine Regression, kein Fix musste rückgängig gemacht werden
- Gesamtdauer: ~2h (vs. geschätzte 6-8h ohne Layer-Planung)

## Key Takeaway

**Die Reihenfolge der Schichten ist nicht verhandelbar.** Foundation (WAL-Mode)
vor Integrität (Transactions) vor Logik (Escaping/Decay) vor Algorithmen (Dedup)
vor Cross-Cutting (Logging). Ein Fix in Schicht 4 der Schicht 2 repariert hätte
bedeutet: doppelte Arbeit, weil der gleiche Code in Schicht 2 nochmal angefasst
werden muss.
