<!-- SPDX-License-Identifier: AGPL-3.0-only -->

# Runbook: Neue Hochschulgruppe aufnehmen

**Stand: Oktober 2026.**

**Ziel:** Die Gruppe soll im **Quiz** auftauchen. Das geht **nur**, wenn die Gruppe
ihr Profil (21 Fragen + 1–2 Bereiche) selbst ausfüllt — erfundene Antworten verfälschen das
Matching aller Gruppen. Deshalb gibt es zwei Wege, beide enden mit „verifizieren +
exportieren".

## Weg 1: Die Gruppe registriert sich selbst (bevorzugt)

1. Der Gruppe den Link schicken: **www.fomo-dresden.app → „Gruppe registrieren"**
   (führt auf fomo-pi.vercel.app/groups/register).
2. Die Gruppe füllt das 6-Schritte-Formular aus: Stammdaten, Kontakt, Struktur,
   **Gruppencheck (21 Fragen)**, verantwortliche Person, Einwilligung.
3. Nach dem Absenden zeigt die Seite der Gruppe **einmalig ihren Bearbeitungslink**
   (12 Monate gültig, mehrfach nutzbar, mit Hinweis „nicht öffentlich teilen"). Damit
   kann sie ihr Profil sofort selbst korrigieren — auch schon vor der Freischaltung.
   Die Gruppe landet als **inaktiv + unbestätigt** in der Admin-App.
4. Admin-App → „Gruppen" → neue Gruppe öffnen → prüfen → **aktivieren** (Status) →
   **verifizieren**.
5. Daten live schalten (Daten-Sync, siehe Runbook 01, Abschnitt „Daten live
   schalten").

**Als Duplikat erkannt** (Hinweis „mögliches Duplikat von …")? Beim Zusammenführen
wandert der Bearbeitungslink aus der Registrierung mit: Er bearbeitet danach die
bestehende Gruppe. Kommt die Einreichung nicht sicher von dieser Gruppe, vorher bei
der neuen Gruppe „Bearbeitungslink" → **„Alle zurückziehen"** oder sie löschen statt
zusammenführen.

## Weg 2: Admin legt an + lädt die Gruppe zum Gruppencheck ein

1. Admin-App → „Gruppen" → **„+ Neue Gruppe"** → Name, Kurzbeschreibung, Kategorie,
   Mail. (Das legt nur Stammdaten an — **noch kein Quiz-Profil**.)
2. Bei der Gruppe **„Bearbeitungslink" → „Link erzeugen"** → **„Mail an …"** (oder
   kopieren und selbst schicken). Der Link gilt 12 Monate und mehrfach
   ([Runbook 03](03-link-verloren.md)).
3. Die Gruppe füllt über den Link die 21 Fragen + 1–2 Bereiche aus.
4. Admin-App → prüfen → **verifizieren**.
5. Daten live schalten (siehe Runbook 01).

## Wenn es schnell nur ins Verzeichnis (nicht ins Quiz) soll

Eine neu angelegte Gruppe ohne eigenes Self-Rating erscheint als **„unbestätigt"** im
Verzeichnis (hinter dem Filter „auch unbestätigte anzeigen"), **nicht** im Quiz. Das
ist beabsichtigt. Ins Quiz kommt sie erst über Weg 1 oder 2.

## Fallen

- **Keine Quiz-Antworten erfinden**, um eine Gruppe „schnell" ins Quiz zu bekommen —
  das verzerrt das Ranking aller Gruppen. Ohne echtes Self-Rating: Verzeichnis, ja;
  Quiz, nein.
- Massen-Importe (CSV/Scraper) gibt es im Admin nicht mehr (WP-4.4) — sie haben
  bestehende Gruppen überschrieben. Neue Gruppen immer einzeln anlegen.
- Slug (URL-Name) nach dem Anlegen **nicht mehr ändern** — sonst brechen Logo-Zuordnung,
  EN-Übersetzung und geteilte Links. Der Admin fragt vor dem Speichern nach.
- Nach dem Anlegen prüfen, ob es die Gruppe nicht schon gibt (Duplikat) — die App warnt
  nur intern, blockt aber nicht.
