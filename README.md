# Website WVDE

Website der Genossenschaft Wasserversorgung Dorf Entlebuch (WVDE). Die Seite ist statisch und besteht nur aus HTML und CSS. Sie braucht keinen Build-Schritt, kein Framework und kein JavaScript.

## Seiten

| Datei | Inhalt |
| --- | --- |
| `index.html` | Startseite mit Eintritts-Button |
| `start.html` | Allgemeine Informationen: Wasserqualität, Reservoirs, Dokumente |
| `gesuche.html` | Anschlussgesuche und Formulare |
| `kontakt.html` | Störungsdienst, Vorstand, Brunnenmeister |

## Struktur

```
├── index.html
├── start.html
├── gesuche.html
├── kontakt.html
├── css/
│   └── style.css      # alle Styles
├── img/
│   └── hero-drop.jpg  # Bild auf Startseite und Seitenköpfen
└── content/           # PDFs und Formulare, nicht im Repo
```

## Ordner `content/`

Der Ordner `content/` steht in der `.gitignore` und ist deshalb nicht im Repository. Er enthält die Dokumente, auf die die Seiten verlinken:

- `Wasserproben2026.pdf`
- `Infoblatt2026.pdf`
- `statuten2021.pdf`
- `reglement2021.pdf`
- `tarifordnung2021.pdf`
- `Anschlussbewilligung-Formular-2024.docx`
- `Formular-Mitgliedschaft-WVDE-2024.docx`

Beim Deployen müssen diese Dateien separat auf den Webserver geladen werden. Sonst funktionieren die Download-Links nicht.

## Lokal ansehen

Du kannst `index.html` direkt im Browser öffnen oder einen lokalen Server starten:

```sh
python3 -m http.server 8000
```

Danach ist die Seite unter <http://localhost:8000> erreichbar.

## Dokumente aktualisieren

1. Die neue Datei in `content/` ablegen.
2. Den Link in der passenden HTML-Datei anpassen, falls sich der Dateiname ändert (z.B. `Infoblatt2027.pdf` in `start.html`).
3. Die Datei auf den Webserver hochladen.

## Credits

Design & Code: Fabian Hofstetter
