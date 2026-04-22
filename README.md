# anti-gravity-api

Beschreibung
Dieses Projekt ist eine minimalistische REST‑API, die mit Python und Flask erstellt wurde.
Sie dient als Einstieg in API‑Entwicklung, HTTP‑Methoden und API‑Testing mit Postman.

Voraussetzungen
- Python 3.x
- Flask (wird über pip install flask installiert)
- Postman (zum Testen der API)

Im Projektordner ausführen: anti-gravity-api
bash: python api.py
Wenn alles korrekt läuft, erscheint: * Running on http://127.0.0.1:5000

API‑Endpunkte
GET /
Gibt eine einfache Textantwort zurück.
Beispiel‑Antwort: Hello World!

Test mit Postman
- Postman öffnen
- „Open Lightweight API Client“ auswählen
- Methode: GET
- URL eingeben: http://127.0.0.1:5000/
- Send drücken
- Antwort erscheint im Response‑Fenster: Hello World!

Projektstruktur
anti-gravity-api/
│
├── api.py
└── README.md

