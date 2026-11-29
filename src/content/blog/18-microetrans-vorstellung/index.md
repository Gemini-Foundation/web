---
title: "microEtrans: Abholen. Bestätigen. Abgeben. Und wissen, was angekommen ist."
summary: "microEtrans regelt den Dateiaustausch zwischen Fachverfahren und ihren Gegenstellen, ob Bank, Steuerverwaltung oder Programm im Haus: drei Anbindungen (REST mit Lieferdienst, eigene Schnittstelle, WebDAV mit Data Hub), ein Ergebnis je Datei, Test als Zustand."
date: "2026-11-28"
draft: false
heftUrl: "/hefte/microetrans.html"
repoUrl: "https://codeberg.org/Gemini-Foundation/microetrans"
tags:
  - Forschung
  - Digitale Zwillinge
  - Schnittstellen
  - Verwaltung
  - Zahlungsverkehr
  - microEtrans
---

Die Gemini Foundation stellt **microEtrans** vor: den Dateiaustausch zwischen einem Fachverfahren und seinen Gegenstellen, ob Bank, Steuerverwaltung oder ein Programm im Haus, mit einem Ergebnis für jede Datei. microEtrans ist eine Spezifikation, kein Dienst.

Zweck und Ablauf zeigt das Heft: [microEtrans in acht Seiten](/hefte/microetrans.html).

## Einordnung: Übergaben im Digitalen

Die Forschung der Stiftung zu digitalen Zwillingen geht davon aus, dass sich reale Prozesse digital abbilden lassen. Bei der Übergabe von Dokumenten ist das in der realen Welt ein gelöstes Problem: Wer etwas abgibt, bekommt eine Quittung. Wer etwas abholt, unterschreibt den Empfang. Beide wissen danach dasselbe.

Zwischen Programmen ist diese Selbstverständlichkeit oft verloren gegangen. Fachverfahren tauschen Dateien über Ordner aus: Das eine Programm legt etwas ab, das andere sieht irgendwann nach. Der Ordner ist ein Briefkasten ohne Quittung.

microEtrans bildet die Übergabe mit Quittung ab. Es ist das digitale Abbild des Empfangsscheins.

## Das Problem

Ein Ordner zwischen zwei Programmen lässt drei Dinge offen:

- **Takt.** Eine Datei liegt, bis der nächste Lauf kommt.
- **Kein Ergebnis.** Wer ablegt, erfährt nicht, ob eingelesen, abgelehnt oder übersehen.
- **Kein Test.** Ob etwas echt hinausgeht, entscheidet allein das Schreibrecht.

## Die Begriffe

- **Fachverfahren**: verarbeitet die Dateien. Es fragt immer selbst, niemand ruft es auf.
- **Gegenstelle**: liefert Dateien oder nimmt sie an. Bank, Steuerverwaltung, ein Programm im Haus.
- **Kanal**: eine Sorte Dateien in einer Richtung, etwa Kontoauszug, Zahlung, Messbescheid, Lohn.
- **Anbindung**: der Weg zur Gegenstelle. Es gibt drei, siehe unten.
- **Ergebnis je Datei**: jede Übergabe endet mit einem festen Wort. Eingang: eingelesen oder fehler. Ausgang: gesendet, geprüft oder abgelehnt; beim Data Hub abgelegt und abgeholt.
- **Prüfsumme**: kennzeichnet eine Datei. Daran erkennen beide Seiten, was schon übergeben ist.
- **Testbetrieb**: ein Zustand der Anbindung, keine Angabe im Aufruf. Verriegelbar, solange das Fachverfahren auf Testdaten arbeitet.
- **Zustand**: abfragbar ohne Dateiinhalte. Was wartet, was abgelehnt ist, was noch nicht draußen ist.
- **Sofort-Start**: das Fachverfahren startet eine benannte, gespeicherte Aufgabe sofort statt im Takt. Parameter und Zugangsdaten gehen nicht durch den Aufruf.

## Drei Anbindungen, ein Vertrag

| Anbindung | wofür | Beispiel |
|---|---|---|
| REST mit Lieferdienst | Gegenstelle mit Fachprotokoll. Der Lieferdienst hält Zugangsdaten und Schlüssel und bietet microEtrans an. | Kontoauszüge und Zahlungen über EBICS |
| Dienst mit eigener Schnittstelle | Die Gegenstelle bringt ein Programm mit HTTP-Schnittstelle mit. Das Fachverfahren spricht es direkt an und hält die Grundsätze selbst ein. | Bescheide über ELSTER-Transfer |
| WebDAV mit Data Hub | Programme im Haus und Menschen ohne eigenes Protokoll. Je Kanal ein Spool-Ordner, der Unterordner ist das Ergebnis. | Lohndaten |

## Grundsätze

1. **Das Fachverfahren fragt.** Keine Anbindung ruft es auf.
2. **Jeder Schritt hat ein Ergebnis**, für genau eine Datei.
3. **Nichts verloren, nichts doppelt.** Unbestätigtes kommt wieder, Bestätigtes nie.
4. **Zugangsdaten bleiben bei dem, der mit der Gegenstelle spricht.**
5. **Test ist ein Zustand**, kein Parameter. Aus Testdaten wird kein echter Vorgang.

## REST mit Lieferdienst

Eingang, vier Aufrufe: Abruf anstoßen, Liste (Name, Größe, Prüfsumme), Datei, Ergebnis (`eingelesen` oder `fehler` mit Meldung). Der Lieferdienst sichert, was er von der Gegenstelle bekommt, bevor er antwortet.

Ausgang, ein Aufruf: die Datei. Ergebnis `gesendet`, `geprueft` (Test) oder `abgelehnt` mit Grund. Der Lieferdienst prüft vor dem Einreichen und nimmt nur Dateien seines eigenen Absenders an, bei Zahlungen nur eigene Auftraggeberkonten.

Test: ein Testflag im Lieferdienst, gesetzt ab dem Start. Der Abruf fragt echt nach, die echten Dateien hält er zurück und liefert eine fachlich leere Testdatei. Ausgang wird nur geprüft. Der Betreiber verriegelt das Flag, solange das Fachverfahren auf Testdaten arbeitet.

## Dienst mit eigener Schnittstelle

Bringt die Gegenstelle ein Programm mit HTTP-Schnittstelle mit, etwa ELSTER-Transfer, entfällt der Lieferdienst. Das Fachverfahren legt dort Aufträge an, wartet auf deren Abschluss, holt die Dateien unter ihrem Namen, prüft gegen bereits Verarbeitetes und meldet das Ergebnis je Datei selbst. Test ist eine eigene Instanz des Dienstes ohne Verbindung zur Gegenstelle.

## WebDAV mit Data Hub

Seit Entwurf 0.2. Übergabepunkt ist ein Data Hub, ein WebDAV-Server mit einem Spool-Ordner je Kanal. Der Unterordner ist das Ergebnis.

- **Fertig ist, was unter seinem endgültigen Namen liegt.** Hochgeladen wird unter `.{name}.part`, dann umbenannt.
- **Bestätigen heißt verschieben**: nach `erledigt/` oder `fehler/`, nie überschreiben, daneben `{name}.ergebnis.json` mit Ergebnis, Zeit, Nutzer, Prüfsumme, Meldung.
- **Senden**: hochladen als `.part`, Größe prüfen, umbenennen. Die Gegenseite holt und verschiebt nach `abgeholt/`.
- **Test ist eine Adresse**: eigene Testordner, der Nutzer eines Fachverfahrens auf Testdaten hat auf die echten keine Rechte.
- **Zustand**: steht in den Ordnern und Ergebnisdateien.

## Grenzen

- microEtrans regelt die Übergabe, nicht den Inhalt. Formate bleiben Sache von Gegenstelle und Fachverfahren.
- Der Testbetrieb schützt vor Bedienfehlern. Vor einem Angreifer mit allen Rechten schützt erst die Verriegelung.
- microEtrans ist nicht ELSTER-Transfer und kein Angebot der Steuerverwaltung.

## Stand

Entwurf 0.2. REST mit Lieferdienst ist für EBICS umgesetzt; der Eingang ist gegen eine Bank gelaufen, der Ausgang im Testbetrieb. Gegen eine Testinstanz von ELSTER-Transfer ist die Abholung gelaufen. WebDAV mit Data Hub ist beschrieben, noch nicht umgesetzt. Die Seite des Fachverfahrens ist für ein kommunales Finanzverfahren umgesetzt. Offen sind eine Prüfung durch Dritte und der Echtbetrieb.

Die Spezifikation steht unter der Apache License 2.0.
