# Private – Zusatz-Apps

Hier liegen die Zusatz-Apps zu **Private** zum Herunterladen. Private selbst kommt aus dem Play Store (zurzeit nur
für eingeladene Tester). Die Zusatz-Apps sind freiwillig – Private läuft auch ohne sie.

| Zusatz-App | Wozu | Download |
|---|---|---|
| Private KI | KI-Funktionen direkt an einen KI-Anbieter deiner Wahl (eigener Schlüssel). Die einzige App mit Internet. Ab Werk aus. | [addon-ki.apk](../../releases/download/addon-ki/addon-ki.apk) |
| Private Teilen | Listen mit einem gekoppelten Handy im selben WLAN abgleichen – ohne Server, Ende-zu-Ende verschlüsselt. | [addon-teilen.apk](../../releases/download/addon-teilen/addon-teilen.apk) |
| Gadgetbridge Private | Gesundheitswerte einer Uhr oder eines Armbands an Private geben – ohne Cloud. | [addon-gadgetbridge.apk](../../releases/download/addon-gadgetbridge/addon-gadgetbridge.apk) |

## Installieren (Android)

Zuerst **Private** aus Google Play installieren (zurzeit über den Einladungslink). Die Zusatz-Apps gibt es nicht bei
Google Play.

### Direkter Download

Auf dem Handy den Download-Link in der Tabelle oben antippen. Der Browser lädt die Datei (`.apk`); in der Benachrichtigung
oder unter Downloads antippen → **Installieren**. Updates genauso: neue Datei installieren – Android ersetzt die alte,
Einstellungen bleiben.

### Was die Meldungen beim Installieren bedeuten

Android schützt vor Apps aus unbekannten Quellen. Bei Apps außerhalb von Google Play erscheinen darum Meldungen. Was sie
bedeuten – ob und wie man fortfährt, entscheidet jede und jeder selbst:

- **„Aus dieser Quelle installieren?“** – Android fragt, ob die App, über die installiert wird (meist der Browser),
  Apps installieren darf. Die Erlaubnis gilt nur für diese App und lässt sich unter Einstellungen → Apps → (App) →
  **Unbekannte Apps installieren** jederzeit wieder entziehen; beim Browser nach dem Installieren empfehlenswert.
- **Google Play Protect** – kennt Google eine App nicht, meldet Play Protect sie als unbekannte App; die Meldung bietet
  unter ihren Details an, trotzdem zu installieren. Play Protect bleibt dabei eingeschaltet und prüft weiter alle Apps.
  **Meldet Play Protect eine schädliche App oder blockiert sie, nicht installieren** und uns melden (Kontakt unten).
- **Samsung „Automatische Sperre“** (One UI 6 und neuer, Einstellungen → Sicherheit und Datenschutz) – lässt nur Apps aus
  den Stores zu. Solange sie an ist, lässt sich keine Datei installieren. Wer sie dafür ausschaltet, sollte sie direkt
  nach dem Installieren wieder einschalten; bei jedem Update ist das wieder nötig.
- **„Eingeschränkte Einstellung“** (nur Gadgetbridge Private, Android 13 und neuer) – Android sperrt für Apps aus
  Dateien zunächst heikle Rechte wie den Zugriff auf Benachrichtigungen (Gadgetbridge Private braucht ihn, um
  Benachrichtigungen an die Uhr zu geben). Freigeben nur für diese App: Einstellungen → Apps → Gadgetbridge Private →
  ⋮ (oben rechts) → **Eingeschränkte Einstellungen zulassen**. Der Menüpunkt erscheint erst, nachdem man den Zugriff
  einmal einschalten wollte und Android ihn gesperrt hat. Ohne diese Freigabe laufen die übrigen Funktionen.

### Gleiche Signatur

Private und die Zusatz-Apps prüfen gegenseitig ihre Signatur: Eine Zusatz-App arbeitet nur mit Private aus Google
Play zusammen, und Private nimmt nur Zusatz-Apps mit demselben Signaturschlüssel an. Eine geänderte oder fremde Datei
lässt sich darum nicht verwenden – Zusatz-Apps und Updates nur von hier. Eine schon installierte Zusatz-App lässt sich nur mit einer Datei derselben Signatur
aktualisieren (Android lehnt andere ab).

## Private KI

Download: Tabelle oben · Installieren: [Installieren (Android)](#installieren-android)

1. App öffnen → Anbieter wählen (Google Gemini, Anthropic Claude, OpenAI, Mistral oder eine eigene Adresse, z. B. Ollama
   im eigenen WLAN).
2. Beim Anbieter einen Schlüssel erstellen, einfügen → **Schlüssel speichern** → **… und Modelle laden** → Modell wählen.
3. **Anfragen von Private erlauben** einschalten.
4. In Private: Zahnrad → Spracheingabe & KI → **KI-Funktionen anzeigen** → **Direkt an KI senden**.

Was an die KI geht, entscheidet Private; heikle Bereiche (Gesundheit, Tresor-Inhalte usw.) lassen sich hart sperren.
Kosten entstehen beim gewählten Anbieter.

## Private Teilen

Download: Tabelle oben · Installieren: [Installieren (Android)](#installieren-android)

1. Auf **beiden** Handys installieren und öffnen → **Abgleich über WLAN erlauben**.
2. In Private: Zahnrad → Teilen → **Kopplung beginnen** und den Schritten folgen.
3. Zum Abgleich beide Handys ins selbe WLAN, auf beiden innerhalb von 2 Minuten **Über WLAN** tippen.

## Gadgetbridge Private

Download: Tabelle oben · Installieren: [Installieren (Android)](#installieren-android)

**Basiert auf [Gadgetbridge](https://codeberg.org/Freeyourgadget/Gadgetbridge) – kein offizielles Gadgetbridge.**
Diese Fassung wird nicht vom Gadgetbridge-Projekt herausgegeben; Fehler bitte nicht dort melden.

Gadgetbridge verbindet Uhren und Armbänder vieler Hersteller (u. a. Garmin, Amazfit, Xiaomi, Fossil, Pebble) ohne die
App und die Cloud des Herstellers. Diese Fassung hat eine kleine Ergänzung: Private kann die Werte (Schlaf, Puls,
Schritte, Stress, SpO2 …) direkt lesen. Keine Internet-Berechtigung.

1. Bei Garmin und anderen Herstellern: die Uhr zuerst aus der Hersteller-App entfernen (eine Uhr hält nur eine
   Verbindung).
2. Gadgetbridge Private installieren und öffnen → **+** → Uhr suchen und koppeln (Anleitung je Gerät:
   <https://gadgetbridge.org/basics/pairing/>).
3. In Private: Zahnrad → Uhr → **Über Gadgetbridge Private** → **Jetzt holen**.

Hinweise: Nicht jede Uhr liefert jeden Wert. Was die Uhr berechnet (z. B. Schlaf, Stress), sind Schätzungen des
Herstellers bzw. von Gadgetbridge. Ein schon installiertes Gadgetbridge darf bleiben, aber die Uhr kann nur mit einem
von beiden verbunden sein.

**Lizenz:** Gadgetbridge steht unter der GNU Affero General Public License 3.0 (AGPL-3.0); diese Fassung ebenfalls.
Jedes Release enthält den vollständigen Quelltext (`gadgetbridge-quelltext.tar.gz`) und alle Änderungen gegenüber
Gadgetbridge (`gadgetbridge-aenderungen.patch`).

## Kontakt

privateworks.dev@gmail.com
