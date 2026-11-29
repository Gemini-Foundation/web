---
title: "microEtrans: Abholen. Bestätigen. Abgeben. Und wissen, was angekommen ist."
summary: "Fachverfahren tauschen Dateien mit Bank und Steuerverwaltung bis heute über Ordner aus. Der Ordner sagt nicht, ob etwas angekommen ist. microEtrans ersetzt ihn durch ein Gespräch aus wenigen Aufrufen: abholen, bestätigen, abgeben, mit einem Ergebnis für jeden Schritt und einem Testbetrieb, der sich verriegeln lässt."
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

Die Gemini Foundation stellt **microEtrans** vor: eine Schnittstelle zwischen einem Fachverfahren und den Diensten, die für es mit der Außenwelt sprechen, mit der Bank und mit der Steuerverwaltung. microEtrans ist eine Spezifikation, kein Dienst.

Zweck und Ablauf zeigt das Heft: [microEtrans in acht Seiten](/hefte/microetrans.html).

## Einordnung: Übergaben im Digitalen

Die Forschung der Stiftung zu digitalen Zwillingen geht davon aus, dass sich reale Prozesse digital abbilden lassen. Bei der Übergabe von Dokumenten ist das in der realen Welt ein gelöstes Problem: Wer etwas abgibt, bekommt eine Quittung. Wer etwas abholt, unterschreibt den Empfang. Beide wissen danach dasselbe.

Zwischen Programmen ist diese Selbstverständlichkeit oft verloren gegangen. Fachverfahren tauschen Dateien über Ordner aus: Das eine Programm legt etwas ab, das andere sieht irgendwann nach. Der Ordner ist ein Briefkasten ohne Quittung.

microEtrans bildet die Übergabe mit Quittung ab. Es ist das digitale Abbild des Empfangsscheins.

## Die Frage

Woher weiß ein Fachverfahren, dass seine Datei angekommen ist? Der Ordner zwischen zwei Programmen lässt drei Dinge offen.

- **Der Takt.** Niemand wird angestoßen. Ein Kontoauszug liegt da, bis der nächste Lauf kommt. Eine eilige Zahlung wartet mit.
- **Kein Ergebnis.** Wer ablegt, erfährt nicht, ob die Datei eingelesen, abgelehnt oder übersehen wurde. Fehler fallen auf, wenn jemand etwas vermisst.
- **Kein Test.** Ob eine Zahlungsdatei wirklich zur Bank geht, entscheidet, wer in den Ordner schreiben darf. Testdaten und echte Daten trennt nur die Sorgfalt.

## Das Konzept

Zwischen Fachverfahren und Außenwelt steht ein **Lieferdienst**. Er hält die Schlüssel und spricht das Protokoll der Gegenstelle, bei einer Bank zum Beispiel EBICS. Das Fachverfahren spricht mit ihm microEtrans und kennt weder das Bankprotokoll noch die Zertifikate.

Drei Grundsätze tragen den Entwurf:

- **Das Fachverfahren fragt, der Lieferdienst antwortet.** Was sofort geschehen soll, stößt das Fachverfahren selbst an.
- **Jeder Schritt hat ein Ergebnis.** Eine Datei gilt erst als übergeben, wenn das Fachverfahren es bestätigt hat, mit dem Ergebnis für genau diese Datei.
- **Nichts geht verloren, nichts doppelt.** Was nicht bestätigt ist, wird wieder angeboten. Was bestätigt ist, nie mehr.

## Die Aufrufe

Für den Eingang genügen vier Aufrufe:

1. „Frag jetzt bei der Gegenstelle nach.“ Der Lieferdienst holt ab und sichert, was er bekommt.
2. „Was liegt für mich bereit?“ Die Antwort ist eine Liste mit Name, Größe und Prüfsumme.
3. „Gib mir diese Datei.“
4. „Ich habe sie eingelesen“ oder „abgelehnt, weil …“.

Für den Ausgang einer: „Hier ist eine Datei für die Gegenstelle.“ Die Antwort ist eine von dreien: gesendet, nur geprüft oder abgelehnt, mit Grund. Der Lieferdienst prüft, bevor er einreicht, und nimmt nur an, was zu ihm gehört. Bei Zahlungen muss das Auftraggeberkonto eines seiner eigenen sein.

Dazu kommt ein Zustand, den man abfragen kann. Aus ihm liest ein Dashboard, was noch nicht im Fachverfahren angekommen und was noch nicht bei der Gegenstelle ist, ohne eine Datei zu öffnen.

## Test ist ein Zustand, keine Angabe

Der Lieferdienst hat ein Testflag, und er startet damit. Im Test fragt er beim Abruf wirklich bei der Gegenstelle nach, als Verbindungstest. Die echten Dateien hält er aber zurück und liefert stattdessen eine fachlich leere Testdatei. Zahlungen prüft er und sendet sie nicht.

Solange ein Fachverfahren auf Testdaten arbeitet, verriegelt der Betreiber das Flag in der Konfiguration des Lieferdienstes. Dann lässt es sich über die Schnittstelle nicht entfernen. Aus Testdaten wird kein echter Vorgang, auch nicht durch einen Bedienfehler.

## Zweites Protokoll: WebDAV

Nicht jedes Gegenüber hat ein eigenes Protokoll. Ein Lohnverfahren im Haus legt seine Datei einfach ab, ein Mensch lädt eine Liste hoch. Für diese Fälle hat microEtrans seit Entwurf 0.2 ein zweites Austauschprotokoll: **WebDAV**. Übergabepunkt ist ein **Data Hub**, ein WebDAV-Server mit einem Spool-Ordner je Kanal, ohne Lieferdienst dazwischen.

Jeder Kanal ist ein Spool-Ordner auf dem Data Hub: Was darin liegt, wartet, und der Unterordner zeigt, was aus einer Datei geworden ist.

- **Nur fertige Dateien.** Wer ablegt, lädt unter einem vorläufigen Namen hoch und benennt erst um, wenn die Datei vollständig ist.
- **Bestätigen heißt verschieben.** Das Fachverfahren schiebt jede Datei nach `erledigt/` oder `fehler/` und legt eine Ergebnisdatei daneben: Ergebnis, Zeit, Nutzer, Prüfsumme, Meldung.
- **Senden ohne Überschreiben.** In der Gegenrichtung legt das Fachverfahren dieselbe Datei nie zweimal ab, die andere Seite holt sie und verschiebt sie nach `abgeholt/`.
- **Test ist eine Adresse.** Ohne Lieferdienst gibt es kein Testflag. Für den Test gibt es eigene Ordner, und der Nutzer eines Fachverfahrens auf Testdaten hat auf die echten keine Rechte.

So gelten dieselben Grundsätze wie beim Lieferdienst, und der Zustand steht im Ordner selbst.

## Die Grenzen

microEtrans benennt seine Grenzen ausdrücklich:

- Es regelt die Übergabe, nicht den Inhalt. Welche Formate eine Bank oder die Steuerverwaltung verlangt, bleibt Sache des Lieferdienstes.
- Wo eine Gegenstelle ein Programm mit eigener Schnittstelle mitbringt, wie ELSTER-Transfer der Steuerverwaltung, braucht es keinen zweiten Dienst davor. Das Fachverfahren spricht diese Schnittstelle direkt an und hält die Grundsätze selbst ein.
- Der Testbetrieb schützt vor Bedienfehlern. Vor einem Angreifer mit allen Rechten schützt erst die Verriegelung.
- microEtrans ist nicht ELSTER-Transfer und kein Angebot der Steuerverwaltung.

## Stand

microEtrans ist ein Entwurf (0.2) mit einer ersten Umsetzung. Es gibt einen Lieferdienst für Kontodaten und Zahlungen über EBICS und die Seite eines kommunalen Finanzverfahrens. Gelaufen ist der Eingang gegen eine Bank, vom Abruf bis zur Bestätigung, im Testbetrieb. Der Ausgang ist bisher nur im Testbetrieb gelaufen. Das Austauschprotokoll WebDAV ist beschrieben, aber noch nicht umgesetzt. Eine Prüfung durch Dritte und Erfahrung aus dem Echtbetrieb stehen aus.

Die Spezifikation steht unter der Apache License 2.0.
