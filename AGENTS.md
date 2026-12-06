# AGENTS.md – kyubi-contract

Vertrag und i18n.

## Zweck und Inhalt
`@kramero/kyubi-contract` (generierte API-Typen, `messages.en.json`) und `@kramero/kyubi-i18n`. `openapi/`, `src/generated/`, `src/messages.en.json` werden aus KyubiETL synchronisiert (`uv run python -m kyubi_server.contract --update`) und nie von Hand geändert. Neue deutsche Meldung braucht englischen Zwilling in `i18n/src/en.ts`.

## Agent
Claude-Agent `kyubi-contract-dev` (Definition: `../.claude/agents/kyubi-contract-dev.md`). Architektur- und repo-übergreifende Fragen: `kyubi-architekt`. Übergeordnete Regeln: `../AGENTS.md`; Repo-Details: `README.md`, `CLAUDE.md` (falls vorhanden).

## Regeln
- Clean Room: nie Material von Drittprodukten (insb. Ab Initio) als Quelle.
- Keine Geheimnisse im Repo.
- Nie direkt auf `main`/`develop`; Feature-Branch + PR. Deutsch, Commit-Zeile ≤ 72 Zeichen.
- Nur melden, was wirklich gelaufen und grün war.

## Qualitätsregeln
- **YAGNI/KISS:** nur bauen, was der Auftrag verlangt; einfachste funktionierende Lösung; keine spekulativen Abstraktionen, Optionen oder Features. Bei Unklarheit nachfragen oder die Annahme nennen, nicht still ausbauen.
- **Surgical Changes:** nur ändern, was zum Auftrag gehört; kein Umformatieren oder Aufräumen fremden Codes im selben Commit.
- **DRY mit Maß:** Wiederholung erst abstrahieren, wenn sie real ist (gemeinsamer Code gehört nach contract/shared-ui, nicht in die App).
- **Clean Code:** sprechende Namen; Funktionen < 50 Zeilen, Dateien < 400 (max. 800) Zeilen; frühe Returns statt Verschachtelung > 4 Ebenen; keine Magic Numbers; keine Debug-Ausgaben im Commit.
- **Unveränderlichkeit:** neue Objekte erzeugen statt vorhandene zu mutieren (Zustand in React, Modelle in Python).
- **Fehlerbehandlung:** an Systemgrenzen validieren, Fehler explizit behandeln, nie still schlucken; Fehlerzustände nie als leere oder erfolgreiche Daten darstellen.
- **Tests zuerst:** neues Verhalten und Bugfixes mit Test (rot → grün → aufräumen); Ziel 80 % Abdeckung, wo Tests existieren. Gibt es im Repo keine Tests, das melden statt es als grün auszugeben.
- **Review:** nach Codeänderungen Selbstreview des Diffs; bei Auth, Schlüsseln, Dateizugriff oder Nutzereingaben zusätzlich Security-Prüfung vorschlagen.
- **Grenzen:** Push, Tag, Release, Deployment und Löschen nur nach ausdrücklicher Freigabe des Nutzers; Ergebnisse ehrlich berichten (was lief, was nicht, was ungeprüft blieb).
