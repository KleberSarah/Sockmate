# SockMate

SockMate ist eine statische, responsive Website für Sockenklammern, die zwei zusammengehörige Socken beim Waschen und Trocknen zusammenhalten. Pro Verkauf sind 5 % des Preises als Spende an eine gemeinnützige Organisation vorgesehen. Die Website entstand im Studiengang Wirtschaftsinformatik an der DHBW.

## Starten

`index.html` über einen lokalen Server öffnen. Es sind keine Installation, kein Build und keine Abhängigkeiten nötig.

## Zielgruppe

- Frauen und Männer von etwa 25 bis 65 Jahren
- Familien, Paare, Mehrpersonenhaushalte und Einzelpersonen, auch ältere Personen
- Wichtig bei der Kaufentscheidung: Komfort, Zeitersparnis, einfache Bedienung, Preis-Leistung und sozialer Mehrwert

Daraus folgen die Gestaltungsentscheidungen: helles, übersichtliches Layout, klare Kontraste, große Schrift, flache Navigation, Du-Ansprache. Das Spendenkonzept ist schon auf der Startseite sichtbar. Die Seite wurde zuerst für Desktop und Laptop entworfen und anschließend responsiv für Tablet und Smartphone erweitert.

## Projektstruktur

```text

sockmate/
├── index.html
├── about.html
├── contact.html
├── impressum.html
├── product-details.html
├── product.html
├── shopping-cart.html
├── donations.html
├── css/
│   └── styles.css
└── materials/
    └── Logo und Produktbilder
```

## Seiten

| Seite | Inhalt |
|---|---|
| Startseite | Produktidee, Vorteile, Hinweis auf das Spendenkonzept |
| Produkte | Einzel-, Family- und 4er-Set mit Filter nach Farbe und Set |
| Produktdetails | Farbauswahl mit Bildwechsel, Preis, Link zum Warenkorb |
| Warenkorb | Produkttabelle, Mengen, Zusammenfassung, Versand- und Rückgabehinweise |
| Spenden | Drei Projektkarten mit externen Links, Link zum Projektvorschlag |
| Über uns | Vorstellung von Marke und Team |
| Kontakt | Formular und E-Mail-Adresse |
| Impressum | Pflichtangaben |

## Technische Grundlagen und Entscheidungen

- **Nur HTML5 und CSS.** Es gibt kein JavaScript und keine externe Bibliothek, damit die Seite schnell lädt und überall ohne Zusatzabhängigkeiten läuft.
- **Semantische Struktur.** Verwendet werden `header`, `nav`, `main`, `section`, `article`, `aside`, `footer`, `address`, `fieldset` mit `legend`, `table` mit `caption` und `scope` sowie `details` mit `summary`.
- **Zentrales Stylesheet.** Farben, Abstände und Radien stehen als CSS Custom Properties in `:root`, zum Beispiel `--color-primary`, `--color-accent`, `--color-focus` und `--space-*`.
- **Layout.** Flexbox und Grid, zentrierter Container mit maximal 1200 px Breite.
- **Responsive Design (320 bis 1920 px).** Breakpoints bei 768 px und 1024 px. Unter 768 px stapeln sich Grids einspaltig und das Menü klappt auf. Ab 1024 px zeigt der Warenkorb zwei Spalten.
- **Produktfilter ohne JavaScript.** Die Checkboxen blenden über `:has(:checked)` passende Produktkarten ein.
- **Farbauswahl ohne JavaScript.** Radio-Buttons tauschen per `:checked` das Produktbild. Der Wechsel zwischen den Sets läuft über `:target`.
- **Hell- und Dunkelmodus.** Automatisch über `prefers-color-scheme` und `color-scheme: light dark`.
- **Barrierefreiheit (WCAG AA angestrebt).** Sichtbarer Fokus mit `:focus-visible`, `alt`-Texte, `lang="de"`, beschriftete Formularfelder, ARIA-Labels, visuell versteckte Labels, `prefers-reduced-motion`.
- **Ladegeschwindigkeit.** `loading="lazy"` und `decoding="async"` bei Bildern, ein einziges Stylesheet, Layout über CSS statt über Bilder.

## Besonderheiten im Quellcode

- Filter und Farbauswahl sind rein CSS-basiert. Dasselbe Selektorschema wiederholt sich für jede Farb- und Set-Kombination.
- Die Animationen (`snapLeft`, `snapRight`, `sparkPop`, `fadeInUp`) werden bei reduzierter Bewegung abgeschaltet.
- Externe Links auf der Spendenseite nutzen `target="_blank"` mit `rel="noopener noreferrer"`.
- Das Kontaktformular nutzt die native Browser-Validierung (`required`, `type="email"`).
- Der Warenkorb ist eine statische Demo. Die Zahlen sind fest im HTML hinterlegt.

## Produkte

| Set | Preis |
|---|---|
| Einzel-Set | 2,99 € |
| 4er-Set | 9,99 € |
| Family-Set (6 Clips) | 12,99 € |

Farben: Schwarz, Weiß, Blau, Gelb, Grün, Pink, Bunt (je nach Set).

## Testhinweise

- Getestet in [Browser und Version] über einen lokalen Server.
- Viewports: 320, 375, 768, 1024 und 1920 px.
- Hell- und Dunkelmodus über die Systemeinstellung.
- Tastaturbedienung: Tab-Reihenfolge, sichtbarer Fokus, mobiles Menü.
- Netzwerk gedrosselt (Slow 4G) in den DevTools.
- W3C-Validator: [Ergebnis]. Lighthouse oder WAVE: [Ergebnis].

## Bekannte Einschränkungen

- Warenkorb und Kasse sind eine Demo: Summen werden nicht neu berechnet, Gutscheine nicht geprüft.
- Das Kontaktformular verschickt keine Daten, weil ein Ziel auf dem Server fehlt.
- Die Filter nutzen `:has()` und brauchen einen aktuellen Browser.

## Ausblick

- Benutzerkonto
- Newsletter-Anmeldung
- Online-Bezahlung mit Auswahl der Spendenorganisation
- Weitere Filter, zum Beispiel nach Größe
- Spendenarchiv mit Diagrammen

## Team

[Hannah Eberl]
[Sarah Kleber]
[Timea Libotean]
[Jolina Quis]