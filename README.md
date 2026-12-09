# Kunden-Webseiten

Jeder Kunde hat einen eigenen Ordner unter `kunden/<name>/`. Die Seiten entstehen automatisch aus Kundenmails an **paulauer000@gmail.com**. Eine geplante Aufgabe sucht täglich gegen 17 Uhr im Posteingang nach Webseiten-Anfragen. Änderungswünsche einfach an sich selbst weiterleiten.

- **Vorschau (gratis, GitHub Pages):** `https://hiasnpaul.github.io/webseite/kunden/<name>/`
- **Mit eigener Domain (gratis, Cloudflare Pages):** Anleitung unten

Achtung: Dieses Repo ist öffentlich. Hier liegt nur, was auch auf den Webseiten steht.

## Gmail-Labels

| Label | Bedeutung | Wer setzt es |
|---|---|---|
| `Webseite/erstellt` | Seite ist gebaut, Vorschau online | Claude |
| `Webseite/unklar` | Mail war keine brauchbare Anfrage | Claude |
| `Webseite/online` | Domain ist verbunden, fertig | **du** |

Die Nachricht um 17 Uhr listet alles mit `Webseite/erstellt`, das noch kein `Webseite/online` hat.

## Domain verbinden (pro Kunde ca. 5 Minuten)

**Einmalig:** Gratis-Konto auf cloudflare.com anlegen.

1. Im Cloudflare-Dashboard auf **Workers & Pages** gehen und eine neue **Pages**-Anwendung anlegen: **Mit Git verbinden** bzw. **Vorhandenes Git-Repository importieren**. Beim ersten Mal fragt GitHub, ob die Cloudflare-App auf das Repo `webseite` zugreifen darf. Das erlauben.
2. Das Repo **webseite** auswählen. Als Projektname den Kundennamen eintragen, zum Beispiel `baeckerei-huber`.
3. Bei den Build-Einstellungen:
   - Framework-Preset: **None**
   - Build-Befehl: **leer lassen**
   - Build-Ausgabeverzeichnis: leer lassen (falls es ein Pflichtfeld ist: `/`)
   - **Root-Verzeichnis (erweitert):** `kunden/<name>`, zum Beispiel `kunden/baeckerei-huber`
4. **Speichern und bereitstellen.** Die Seite läuft danach unter `<projektname>.pages.dev`.
5. **Wichtig:** Unter Einstellungen → Builds → **Build-Watch-Pfade** bei „Einschließen“ `kunden/<name>/*` eintragen. Sonst baut jede Änderung an irgendeinem Kunden alle Projekte neu, und die 500 Gratis-Builds pro Monat sind schnell aufgebraucht.
6. Im Projekt unter **Benutzerdefinierte Domains** auf **Domain einrichten** klicken, die Domain eintragen und den Anweisungen folgen:
   - Hauptdomain (z. B. `kunde.at`): Die Domain muss bei Cloudflare verwaltet werden. Dazu beim Domain-Anbieter die Nameserver auf die von Cloudflare umstellen. Das kostet nichts.
   - Nur Subdomain (z. B. `www.kunde.at`): Ein CNAME-Eintrag beim Domain-Anbieter reicht.
7. Ist die Seite unter der Domain erreichbar, in Gmail bei der Kundenmail das Label **Webseite/online** setzen.

Das Dashboard von Cloudflare ändert sich manchmal. Wenn ein Feld anders heißt, ist meist ein ähnlich benanntes gemeint.

## Hinweis zu Impressum und Datenschutz

Jede Seite bekommt ein Impressum und einen Datenschutzhinweis. Was in der Kundenmail fehlt, wird auf der Seite als **[fehlt: …]** markiert und in der 17-Uhr-Nachricht gemeldet. Bitte vor dem Verbinden der Domain mit dem Kunden prüfen. Das ist keine Rechtsberatung.
