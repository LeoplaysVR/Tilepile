# Tilepile für Android

Ein ruhiges Legespiel mit Zügen, für Android-Handys und -Tablets.

## Herunterladen

Die fertige App liegt rechts unter **Releases**. Dort beim neuesten Eintrag auf **Tilepile.apk** tippen.

Direkter Link zur jeweils neuesten Version (DEINNAME und REPO durch deine Angaben ersetzen):

`https://github.com/DEINNAME/REPO/releases/latest/download/Tilepile.apk`

Beim ersten Installieren fragt Android, ob Apps aus dieser Quelle installiert werden dürfen. Einmal erlauben, fertig.

## Bedienung mit dem Finger

- **Tippen** auf ein freies Feld zeigt das Plättchen dort an, **nochmal tippen** legt es.
- **Gedrückt halten** auf einem freien Feld dreht das Plättchen dort in jede passende Lage. Loslassen, nochmal tippen, liegt.
- **Gedrückt halten** auf der Vorschau rechts unten dreht es auch.
- Mit zwei Fingern zoomen, mit einem Finger verschieben.
- Die Zurück-Taste schließt Fenster und öffnet im Spiel das Menü.

Das Spiel läuft ohne Internet. Nur „Online spielen“ braucht eine Verbindung zu deinem Tilepile-Server.

## Wie die APK entsteht

Bei jeder Änderung an diesem Repository baut GitHub die App von selbst (Reiter **Actions**) und legt sie als neues Release ab.
Für eine neue Spielversion reicht es, die Datei `app/src/main/assets/index.html` zu ersetzen.

Die Datei `app/tilepile.keystore` ist der Schlüssel, mit dem jede APK unterschrieben wird. Er muss immer gleich bleiben,
sonst lassen sich neue Versionen nicht über alte installieren. Er schützt nichts Geheimes und dient nur dafür.
