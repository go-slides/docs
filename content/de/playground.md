---
title: "Playground"
weight: 15
description: "Schreiben Sie einen Foliensatz im Browser und sehen Sie, wie die Folien folgen: go-slides, nach WebAssembly kompiliert, mit Vervollständigung, Hilfe und Beispielen."
tags: [playground, browser]
---

**[Playground öffnen →](https://go-slides.github.io/de/playground/)**

Der Playground ist go-slides selbst, v0.26.0, nach WebAssembly kompiliert und
in Ihrem Browser ausgeführt. Tippen Sie links einen Foliensatz; rechts
folgen die Folien. Nichts wird an einen Server gesendet: weder der Foliensatz noch ein Link zum Teilen.

Die Oberfläche des Playgrounds (Menüband, Hilfe, Meldungen) spricht die Sprache
der Seite: Öffne `/de/playground/` für Deutsch, und ebenso für die zwölf
Sprachen dieser Website. Die Sprachauswahl der Seite ändert sie, und deine Wahl
bleibt in diesem Browser gespeichert; ein Link, der eine Sprache nennt,
gewinnt immer. Die Beispielpräsentationen bleiben englisch. Ukrainisch,
Russisch, Chinesisch, Japanisch und Koreanisch werden mit einer Teilmenge von
Noto Sans (0,06 bis 2,3 MiB) dargestellt, die die Seite nur für diese Sprachen
herunterlädt.

## Was er bietet {#what-it-has}

- **Live-Vorschau** jeder Folie, außerhalb des Threads der Seite gerendert (ein Web
  Worker), sodass das Tippen nie darauf wartet. Klicken Sie auf eine Folie, um den Editor
  zu ihrer Zeile springen zu lassen; bewegen Sie den Cursor, und die Vorschau scrollt zu ihrer Folie.
- **Bildschirmpräsentation**: die Präsentation selbst, mit Tastatur,
  Bedienelementen auf dem Bildschirm und den Übergängen.
- **Referentenansicht**: **Present** (oder `p` in der Bildschirmpräsentation) öffnet sie in einem
  zweiten Fenster: die aktuelle Folie, der nächste Schritt, die Sprechernotizen (die
  `<!-- comments -->` des Foliensatzes), eine Uhr und ein Timer. Die Pfeiltasten, die Leertaste,
  Pos1 und Ende funktionieren in beiden Fenstern, und jedes folgt dem anderen, auch
  wenn Sie den Foliensatz bearbeiten. Öffnet sich das Fenster nicht, erlauben Sie Pop-ups für
  die Website. Die Übersichtsansicht (`o`) gibt es nur auf der heruntergeladenen Seite.
- **Vervollständigung** beim Tippen: Direktivenschlüssel (Spot-Direktiven mit `_` in Kommentaren),
  die Werte von `kind`, `theme`, `size`, `paginate` sowie Vorlagenfunktionen
  und Datenfelder innerhalb von `{{ }}`.
- **Hilfe** zu dem, was unter dem Cursor steht: eine Direktive, ein Kind (die Art einer Folie; was es setzt),
  eine Vorlagenfunktion. Der Hilfebereich verlinkt auch auf diese Seiten. Seit v0.16.0
  folgt die Hilfe zu den Direktiven der Sprache der Oberfläche, in 11 Sprachen.
- **Probleme** in ihrer Zeile: Fehler in Vorlagen, YAML und HCL werden im Editor hervorgehoben
  und darunter aufgelistet, und die Vorschau behält den letzten Foliensatz,
  der sich rendern ließ.
- **Beispiele**: ein Willkommens-Foliensatz, Vorlagen, die Folien erzeugen, Kinds,
  ein HCL-Front-Matter, Themes und Spot-Direktiven sowie Mathematik, Bilder und
  Hintergründe (`![bg]`, ein geteiltes `![bg left:40%]`, Filter).
- **Dateien**: Der Bereich links vom Editor ist das Projekt des Foliensatzes, so angeordnet,
  wie der [Befehl]({{< relref "cli" >}}) und die
  [VS-Code-Erweiterung]({{< relref "vscode" >}}) es lesen: `deck.md`,
  `slides.yaml`, `themes/`, `kinds/`, `media/`.
  - Klicken Sie auf eine Datei, um sie zu bearbeiten. Der Editor färbt sie nach ihrer Sprache ein
    (Markdown, YAML, HCL, JSON, CSS) und markiert ihre Probleme.
  - Rechtsklick (oder Umschalt+F10) für Neue Datei, Neuer Ordner, Umbenennen (F2),
    Löschen (fragt vorher nach) und Neues Theme / Neues Kind. Ziehen Sie eine Datei auf einen Ordner,
    um sie zu verschieben. Die Tastaturbedienung folgt dem WAI-ARIA-Tree-Muster, einschließlich
    Type-ahead.
  - **Project ▸ New theme** erzeugt `themes/my-gaia.css` (oder auf Basis von default,
    uncover): ein `@import` des eingebauten Themes und die Regeln, die Sie ergänzen. Es
    erscheint in der Theme-Liste. **New kind** und **New data file** beginnen ebenfalls mit
    Vorlagen. Jedes wird in `slides.yaml` aufgeführt, sodass `slides build deck.md`
    es findet.
  - **Project ▸ Download project (.zip)** sichert alles. Entpackt, baut
    `slides build deck.md` es. **Open project** nimmt eine `.zip`-Datei oder einen
    Ordner wieder entgegen. Ein Archiv, das seinen Ordner verlässt (`..`, absolute Pfade),
    mehr als 256 Dateien oder 8 MiB in einer Datei enthält oder sich auf mehr als das 100-Fache
    entpackt, wird abgelehnt.
  - Alles wird zusammen mit dem Entwurf in diesem Browser gespeichert. Ein Projekt fasst
    bis zu 64 MiB, und die Zeile unter den Dateien zeigt, wie viel belegt ist.
- **Medien**: Ziehen Sie ein Bild, ein Video oder einen Ton auf den Editor oder fügen Sie es ein, und es
  landet in `media/`, und der Foliensatz benennt es: `![](media/photo.png)`. Ziehen Sie
  Dateien auf einen Ordner des Bereichs, um sie dort abzulegen. Der Foliensatz bleibt klein und
  lesbar, und nichts wird hochgeladen. Die Sandbox der Vorschau lädt sie,
  ohne geöffnet zu werden (die Seite reicht ihr die Bytes). **Save as ▸ HTML
  page** legt sie in die Seite. Auch `https:`-Bilder funktionieren, aber der Browser
  holt sie von ihrem Server, der dann Ihre Adresse sieht. Die
  Vorschau sendet keinen Referrer.
- **Größenveränderbare Bereiche**: Der Dateibereich, der Editor, die Folienminiaturen, die
  Vorschau und die Hilfe sind durch Leisten getrennt, die Sie ziehen können (der Mauszeiger
  wird darüber zum Größenänderungs-Cursor). Der Bereich neben der Leiste erhält den Platz,
  die anderen behalten ihre Größe. Doppelklicken Sie auf eine Leiste oder drücken Sie die Eingabetaste darauf, um den Bereich
  zu schließen und wieder zu öffnen. Per Tastatur wechselt F6 zwischen
  den Leisten, die Pfeiltasten verschieben eine um 16 px, Pos1 und Ende bringen den davorliegenden Bereich
  auf seine kleinste und größte Größe, und Escape führt zurück in den Editor.
  Der Reiter View schaltet Bereiche weiterhin ab. Die von Ihnen eingestellten Größen werden in diesem
  Browser mit dem Entwurf gespeichert; die Standardgrößen (190, 168 und 280 px, wobei sich Editor
  und Vorschau den Rest im Verhältnis 6 zu 5 teilen) werden nie gespeichert.
- **Bereiche schließen**: Jeder Bereich hat in seiner Kopfzeile eine kleine
  ×-Schaltfläche mit Tooltip. Die anderen Bereiche teilen sich seinen Platz,
  und der Bereich kehrt mit der Breite zurück, die er hatte. Zum Wiedereinblenden
  dient sein Schalter im Reiter View (jeder Bereich hat einen). Editor und Vorschau lassen sich jeweils schließen, aber nie beide:
  Der letzte weigert sich, seine Schaltfläche ist ausgegraut, und der Tooltip
  sagt, warum. Per Tastatur erreichen Sie mit F6 und dann Tab oder
  Umschalt+Tab eine ×-Schaltfläche; mit Eingabetaste oder Leertaste schließen
  Sie den Bereich, und die Tastatur kehrt in den Editor zurück. Welche Bereiche
  offen sind, wird mit den Größen in diesem Browser gespeichert (Versions,
  GitHub und der Theme-Editor, für eine Aufgabe geöffnet, starten geschlossen).
- **Format**: Der Reiter Format bearbeitet das Markdown für Sie, und jeder Druck
  ist ein Schritt für Rückgängig.
  - **Text**: Bold, Italic, Strikethrough und Inline code wirken auf die Auswahl
    oder das Wort am Cursor und schalten um (Strg+B, Strg+I, Strg+Umschalt+X und
    Strg+E; Cmd auf dem Mac). Eine Schaltfläche erscheint gedrückt, wenn der Cursor innerhalb
    ihrer Auszeichnung steht. Markdown kennt kein Unterstreichen: Underline (Strg+U) umschließt den Text mit
    `<u>…</u>`, einem Tag, das die Standard-HTML-Allowlist von Marp beibehält, sodass es auch bei ausgeschaltetem
    rohem HTML funktioniert.
  - **Paragraph**: Heading 1 bis 3 (Strg+Alt+1..3), Aufzählung (Strg+Umschalt+8),
    Nummerierung (Strg+Umschalt+7) und ein Zitat wirken auf die ausgewählten Zeilen und schalten um.
    Die horizontale Linie ist das Tag `<hr>`: `---`, `***` und `___` würden in Marp jeweils
    eine neue Folie beginnen.
  - **Table**: Ein Raster wählt Spalten und Zeilen. Am Cursor in einer Tabelle
    fügen Sie eine Zeile oder Spalte hinzu oder entfernen sie und richten die Spalte aus (`:--`, `:-:`,
    `--:`); die Tabelle wird nach jeder Änderung ausgerichtet neu geschrieben.
  - **Slide text** links, zentriert oder rechts schreibt einen `<style scoped>`-Block in
    die aktuelle Folie. Marp kennt keine Ausrichtungssyntax, und ein `style`-Attribut
    passiert die Standard-HTML-Allowlist nicht, der Scoped-Block aber schon, sodass er bei ausgeschaltetem
    rohem HTML funktioniert und in der Vorschau, auf der HTML-Seite und im PDF erscheint.
  - **Link** (Strg+K) schreibt `[text](url)` mit markierter URL.
- **Gestalten**: Der Schalter Gestalten aktiviert den Gestaltungsmodus. Klicken
  Sie in der Vorschau auf ein Bild und ziehen Sie an seinen Griffen, um es zu
  skalieren; die Größen werden in Pixeln geschrieben (Prozent gibt es nicht), und die Vorschau
  eines Ziehens ist das Ergebnis: Hat ein Bild schon `w:` und `h:`, werden beide
  neu geschrieben. Nur ein in Markdown geschriebenes Bild lässt sich auswählen,
  per Identität: ein rohes `<img>`, ein Emoji oder ein Video nicht. Der Markdown-Text bleibt
  der einzige Zustand: Solange die Maustaste gedrückt ist, zeigt die Vorschau nur
  Griffe und einen Schatten der neuen Größe; beim Loslassen wird die Größe als
  ein einziger Rückgängig-Schritt in das Markdown des Bildes geschrieben (ein
  Schlüsselwort `w:` oder `h:` im Alt-Text). Hat sich die Präsentation seit dem
  Zeichnen der Vorschau geändert, wird nichts skaliert und eine Meldung sagt es.
  Bilder aus einer Vorlage werden gesperrt angezeigt: ändern Sie stattdessen das
  Markdown oder die Vorlage.
- **Hervorhebung** der Schlüssel des Front-Matters in beliebiger Tiefe, in YAML (auch
  in `{a: 1}`-Maps) und in HCL.
- **Theme**-Auswahl: default, gaia, uncover, die Themes des Projekts
  (`themes/*.css`) und die Themes, die der Foliensatz definiert (`/* @theme name */` in einem
  `<style>`). Sie schreibt `theme:` in das Front-Matter, YAML oder HCL, sodass ein geteilter Link es beibehält,
  und folgt dem Front-Matter, wenn Sie es bearbeiten.
- Die Vorschau **behält ihre Position** beim Tippen: Nur die Folien, die sich
  geändert haben, werden ersetzt, und ein Themenwechsel öffnet die Vorschau
  wieder an derselben Folie.
- **Link zum Teilen**: Der Foliensatz reist im Link selbst (in dessen `#`-Teil,
  komprimiert), sodass das Öffnen des Links den Foliensatz öffnet. Links fassen bis zu
  64 KiB komprimiert, und nur den Foliensatz: Enthält das Projekt mehr
  (Themes, Kinds, Medien), weist Share darauf hin und bietet die `.zip`-Datei an.
- **Save as**:
  - die HTML-Seite, dieselbe wie von `slides deck.md` geschrieben;
  - ein **PDF** (Vektor, Text auswählbar, mit Gliederung);
  - ein editierbarer **PowerPoint**- oder **OpenDocument**-Foliensatz.

  Sie entstehen in Ihrem Browser, mit demselben Code wie `slides --pdf`,
  `--pptx` und `--odp`: Das PDF des Benchmark-Foliensatzes mit 100 Folien ist
  byteidentisch mit dem des Befehls. Der erste Export lädt die Export-Engine herunter
  (etwa 5 MiB, einmalig; Ihr Browser behält sie bis zum nächsten Update),
  mit einer Fortschrittszeile, und kompiliert sie, während sie eintrifft. Danach lädt er nur die
  Schriften, die Ihre Folien zeichnen. Bei 3 MB/s ist das erste PDF des Willkommens-Foliensatzes
  in unter 3 Sekunden fertig. Der Foliensatz mit 100 Folien braucht dann etwa 3 Sekunden. Ein
  `https:`-Bild wird nur eingebunden, wenn sein Server es erlaubt (CORS); `data:`-Bilder
  immer.
- **Ihr Entwurf bleibt erhalten**:
  - Der Foliensatz wird beim Tippen in diesem Browser gespeichert (IndexedDB, nur für diese
    Website) und kommt beim Neuladen zurück. Nichts wird irgendwohin gesendet. Die
    Textdateien des Projekts (Themes, Kinds, Daten, `slides.yaml`) werden auf dieselbe Weise
    gespeichert, auch wenn Sie den Tab direkt nach dem Tippen schließen; Medien werden
    gespeichert, sobald sie abgelegt werden.
  - Ein geteilter Link öffnet seinen Foliensatz und behält Ihren Entwurf: **Draft ▸ Restore my
    draft** holt ihn zurück.
  - Ein Beispiel, **Draft ▸ Reset to the example** (fragt vorher nach) und
    ein anderer Tab löschen ihn ebenfalls nie: **Draft ▸ Restore replaced** holt ihn
    zurück.
  - **Draft ▸ Forget my drafts** löscht alles Gespeicherte.

Jeder Export rendert das Projekt, das die Vorschau zeigt: seine `slides.yaml`,
Themes, Kinds, Datendateien und Medien, die Medien im Dokument.

Bilder als Dateien (`--images` von slides) entstehen nicht im Browser: Verwenden Sie den
[Befehl]({{< relref "cli" >}}) oder die
[VS-Code-Erweiterung]({{< relref "vscode" >}}).

## Theme-Editor {#theme-editor}

**Start ▸ Design ▸ Theme-Editor** öffnet einen Bereich, der eines der Themes
des Projekts mit Reglern bearbeitet; die Vorschau folgt. Das Theme wird als
Paketordner gehalten, `theme-src/<name>/`; das Stylesheet, das die Vorschau und
die Exporte lesen, `themes/<name>.css`, wird daraus kompiliert: Was Sie sehen,
ist, was Sie exportieren. Ein Theme-Paket, das Sie importieren (**Importieren …**
im Bereich, **Medien hinzufügen …** oder per Ablegen), behält dort seine
Dateien, sodass Sie es bearbeiten können.

- **Palette**: die Farben für Hintergrund, Text, Überschriften, Akzent und
  Links. Wählen Sie eine Farbe oder tippen Sie sie ein (`#1a2b3c`, `rgb()`,
  `hsl()` oder einen Namen).
- **Typografie**: die Schriften für Text, Überschriften und Code mit ihren
  Größen und Stärken. Es gibt die generischen und gängigen Schriften sowie die,
  die Sie hinzufügen (**Schrift hinzufügen …**: `.woff2`, `.woff`, `.ttf` oder
  `.otf`).
- **Logo**: ein Bild (`.svg`, `.png`), wohin es kommt (eine Ecke oder der
  ganze Hintergrund) und seine Größe. **Seitenzahl und Fußzeile**: wohin die
  Seitenzahl kommt, dazu Größen und Ausrichtung.
- **Angaben**: was `theme.hcl` sagt: Version, Beschreibung, Autoren, Lizenz,
  Webseite, das Basis-Theme (`extends`) und die nötige go-slides-Version.
- **Kontrast (WCAG)**: für jeden Text auf seinem Hintergrund das Verhältnis
  und seine Stufe, `AA` oder `AAA`, oder „Nicht bestanden“, live.
  Überschriften zählen als großer Text (3:1 genügt für AA; normaler Text
  braucht 4,5:1).

**CSS bearbeiten** zeigt das Stylesheet des Themes im Editor. Die Regler
schreiben nur in einen Block, der von zwei `gsta:visual`-Kommentaren
eingefasst ist, und lesen ihn wieder ein, wenn Sie seine Werte von Hand ändern.
Was Sie außerhalb des Blocks schreiben, wird nie angefasst. Fügen Sie im Block
etwas hinzu, das die Regler nicht darstellen können, hören sie auf zu
schreiben und der Bereich sagt es; **Block wiederherstellen** schreibt ihn aus
den enthaltenen Werten neu und sonst nichts.

**Importieren …** öffnet ein `.gsta.xz` oder ein einzelnes `.css`. Ein Paket
wird so geprüft, wie `slides theme verify` es prüft, mit denselben Grenzen: Ein
Paket, das nicht sicher ist (ein Pfad, der es verlässt, ein Link, ein Skript in
einem SVG, eine entfernte `url()`, eine Prüfsumme, die nicht stimmt), wird mit
seinem `theme.*`-Code unter Probleme abgelehnt, und nichts ändert sich. In
einem einzelnen Stylesheet wird ein `@import "gaia";` zum Basis-Theme
(`extends`), weil ein Paket dort seine Basis nennt. Eine Schrift, die Sie
hinzufügen, hat die Lizenz `LicenseRef-unspecified`, bis Sie sie unter Angaben
nennen.

**.gsta.xz exportieren** baut das Paket in Ihrem Browser und liest es so
wieder ein, wie es `slides theme verify` tut, sodass die Datei es besteht;
**CSS exportieren** lädt das kompilierte Stylesheet herunter. Nichts wird
hochgeladen. Jede Änderung ist ein Schritt von **Rückgängig** (Änderungen
desselben Reglers hintereinander sind ein Schritt) und behält, was sie ersetzt,
als Version; **Version speichern** hält das Theme und seine Version unter
seinem Namen im Versionen-Bereich fest.

## Rückgängig, Wiederholen und Versionen {#undo-redo-and-versions}

**Undo** und **Redo** (Rückgängig und Wiederholen) stehen im Reiter Home und
auf Strg+Z, Strg+Umschalt+Z oder Strg+Y (Cmd auf dem Mac). Sie nehmen die
letzte Änderung der angezeigten Datei zurück (jede Datei hat ihren eigenen
Verlauf) und danach die letzte Operation am ganzen Projekt: ein gewähltes
Beispiel, Reset, ein geöffnetes .zip oder ein geöffneter Ordner, ein
wiederhergestellter Entwurf, eine gelöschte oder umbenannte Datei oder ein
solcher Ordner, eine wiederhergestellte Version. Redo bringt alles so zurück,
wie es war, als Undo gedrückt wurde.

**Versionen** halten das ganze Projekt in diesem Browser fest, ohne dass etwas
irgendwohin gesendet wird. Eine Version entsteht kurz nachdem Sie aufhören zu
tippen (höchstens alle 2 Minuten), vor jeder Operation am ganzen Projekt und bei
jedem Export und Teilen-Link. **Save version…** hält eine unter einem Namen
fest. **Home ▸ Versions** öffnet den Bereich Versions:

- **Preview** zeigt eine Version in der Vorschau.
- **Compare with now** zeigt die Änderungen jeder Datei Zeile für Zeile, inline
  oder nebeneinander; F7 und Umschalt+F7 springen zwischen den Änderungen.
- **Restore** stellt eine Version wieder her; Undo nimmt die Wiederherstellung
  zurück.
- **Delete** entfernt eine Version.

Was behalten wird: die 20 neuesten automatischen Versionen, dann eine pro Stunde
für einen Tag und eine pro Tag für einen Monat. Benannte Versionen bleiben, bis
Sie sie löschen (höchstens 50). Alle Versionen zusammen belegen höchstens
96 MiB, und unveränderte Dateien werden nur einmal gespeichert. Ist der
Speicher des Browsers voll, gehen die ältesten automatischen Versionen zuerst.

## GitHub {#github}

**Home ▸ History ▸ GitHub** öffnet einen Bereich, der den Ordner einer
Präsentation aus einem GitHub-Repository lädt und Ihre Änderungen als
Pull-Request zurückschlägt. Tragen Sie ein:

- **Repository (Besitzer/Name)**;
- **Branch (leer: der Standard)**;
- **Ordner (leer: die Wurzel)**: der Ordner muss eine `deck.md` enthalten.

Über diesen Feldern zeigt der Bereich den **Git-Frame**: ein kleines Panel, in
dem Sie die Forge wählen, den **Token** (maskiert) eintippen, **Auf diesem Gerät
merken** ankreuzen und **Verbinden** (oder **Mit GitLab anmelden**) bzw.
**Trennen** drücken. Der Frame ist eine Seite einer anderen Site,
`go-slides-usercontent.github.io`, eingebettet in den Playground: **Die
Playground-Seite sieht Ihren Token nie**.

Der Token ist ein feingranularer persönlicher Zugriffstoken
([einen erstellen](https://github.com/settings/personal-access-tokens/new)),
beschränkt auf die gewählten Repositories, mit den Berechtigungen Contents
Lesen/Schreiben und Pull requests Lesen/Schreiben (Metadata Lesen ist
inbegriffen). Dann:

- **Laden** ersetzt das Projekt durch den Ordner von GitHub. Undo nimmt es
  zurück, und das Projekt, wie es war, bleibt als Version „Von GitHub“
  erhalten.
- **Änderungen vorschlagen…** fragt nach einem Titel, legt einen neuen Branch
  `slides/<Titel>-<Datum-Uhrzeit>` an und öffnet einen Pull-Request. Es
  schreibt nie in einen bestehenden Branch oder in den Standard-Branch.
  **Pull-Request öffnen** führt Sie dorthin.
- **Nach Änderungen sehen** vergleicht die neuere Version auf GitHub mit Ihrer
  in der Ansicht Compare. **Ihre übernehmen** lädt sie.

Für GitHub wird kein Proxy verwendet: Der Frame spricht direkt mit GitHub.

Der Token wird im Frame eingetippt und bleibt auf dessen Site. Die
Playground-Seite kann ihn nicht lesen (der Frame hat einen anderen Origin mit
eigenem Speicher), kein Befehl, den die Seite senden kann, liefert ihn zurück,
und die Content Security Policy der Seite erlaubt ihr überhaupt keine
Verbindung zu GitHub oder GitLab. Der Frame sendet den Token nur an
`api.github.com` (oder `gitlab.com`). Er wird nie im Entwurf, in den Versionen,
in Freigabelinks oder Exporten gespeichert und erreicht weder die Vorschau der
Folien noch den Render-Worker. **Auf diesem Gerät merken** legt ihn im eigenen
localStorage des Frames ab, auf `go-slides-usercontent.github.io`, nicht im
Speicher des Playgrounds, bis Sie **Trennen** wählen (oder Forget my drafts).

**Wenn Sie eine frühere Version benutzt haben:** Ein Token, den sie im eigenen
Speicher der Playground-Seite abgelegt hatte, wird beim ersten Öffnen dieser
Version entfernt, und der Bereich teilt es Ihnen mit. Tippen Sie ihn im Frame
erneut ein (und kreuzen Sie Merken an, wenn er gespeichert bleiben soll).

**Änderungen vorschlagen…** schreibt, deshalb fragt der Frame zuerst nach: Er
zeigt den Titel, das Repository und die Anzahl der Dateien und wartet auf Ihren
Klick auf seine eigene Schaltfläche **Erlauben** (höchstens zwei Minuten, ein
Vorschlag nach dem anderen). Vor Ihrem Klick wird nichts geschrieben.

Zwei Risiken bleiben, denn sie gehören zu jeder Seite, die einen Frame
einbettet. Ein in die Playground-Seite eingeschleustes Skript kann den Nonce des
Frames lesen und die Befehle des Frames senden: den geladenen Ordner lesen oder
einen Vorschlag anfordern (den Sie im Frame trotzdem erlauben müssen). Und es
kann ein gefälschtes Bedienfeld über den Frame legen und selbst nach Ihrem Token
fragen: Wenn der Frame falsch aussieht oder nicht dort ist, wo er sein sollte,
geben Sie den Token nicht ein. Keines von beiden erlaubt es, den Token zu lesen,
den der Frame hält. Bevorzugen Sie einen Token, der auf die benötigten
Repositories beschränkt ist. Für Teams hält der selbst gehostete Servermodus (in
Vorbereitung) die Token auf dem Server.

### GitLab.com {#gitlab}

Der Bereich hat eine Liste der Forges: **GitHub** und **GitLab.com**. Für
GitLab geben Sie entweder einen persönlichen Zugriffstoken mit dem Scope `api`
an oder wählen **Mit GitLab anmelden** (OAuth-Autorisierungscode mit PKCE, ohne
Geheimnis). Die Anmeldung öffnet ein kleines Fenster der Site des
Frames und kehrt dorthin zurück; die Playground-Seite, in der Sie arbeiten,
wird nicht verlassen. Ihre Tokens bleiben nur im Speicher des Frames (nie auf
dem Gerät gemerkt, auch nicht mit **Auf diesem Gerät merken**), erneuern sich
vor dem Ablauf selbst, und **Trennen** widerruft sie bei GitLab. Eine nicht vom
Frame begonnene Anmeldung oder ein wiederverwendeter Link wird abgelehnt. Die Anmeldung steht bereit, sobald die GitLab-Anwendung der
Seite registriert ist; bis dahin nutzen Sie einen persönlichen Zugriffstoken.

Anfragen gehen nur an `api.github.com` und `gitlab.com`, und nur vom Frame: Die
Playground-Seite stellt keine und sendet keinen Referrer.

Warum `api`? Die
[Scope-Tabelle](https://docs.gitlab.com/security/tokens/access_token_scopes/)
von GitLab sagt zu `write_repository` „Does not support API authentication“:
Er gilt nur für Git über HTTP, das GitLab ohne CORS ausliefert, ein Browser kann
ihn also nicht nutzen. Vorschläge laufen über die REST-API, die `api` verlangt,
„complete read and write access to the API“. Ein gestohlener `api`-Token kann
alles, was sein Benutzer über die API tun kann, in jedem Projekt, das dieser
Benutzer erreicht. Bevorzugen Sie einen Projekt- oder Gruppen-Zugriffstoken, der
auf die Präsentations-Repositories beschränkt ist, oder ein eigenes GitLab-Konto,
das nur Mitglied der Präsentationsprojekte ist.

## Sicherheit {#security}

Der Foliensatz wird in einem iframe gezeigt, das ohne den Ursprung der Seite in einer Sandbox läuft: Er kann
weder den Playground noch dessen Speicher erreichen, kein Formular absenden und
nirgendwohin navigieren. Seine Seite trägt eine Content Security Policy, die nur ihre eigenen
Skripte ausführt. Rohes HTML im Foliensatz folgt der Allowlist von Marp, wie es `slides`
standardmäßig tut. Ein Rendern, das länger als 5 Sekunden läuft (eine Vorlage mit Endlosschleife),
wird abgebrochen.

Das Referentenfenster behält diese Sandbox. Es wird vom Playground
selbst geöffnet und zeigt den Foliensatz in einem ebenso abgeschotteten iframe. Die beiden
iframes können keinen Speicher teilen, deshalb reicht der Playground die Foliennummer
in Nachrichten zwischen ihnen weiter. Kein Frame, der den Foliensatz ausführt, erhält den
Ursprung des Playgrounds.

Die Medien des Projekts erreichen die Sandbox-Frames als Bytes in einer Nachricht, und
jeder Frame erzeugt daraus seine eigenen `blob:`-URLs, in seinem eigenen Ursprung. Eine `blob:`-URL, die vom Playground
erzeugt wurde, lädt dort nicht, und die Richtlinie der Frames
erhält lediglich `blob:` für Medien und Schriften hinzu.

Der Playground kann von Ihrem eigenen Rechner aus bereitgestellt werden, hinter
einer Anmeldung: siehe [Self-Hosting]({{< relref "self-hosting" >}}).

## Größe und Geschwindigkeit {#size-and-speed}

Das Modul umfasst 7,8 MiB (8.136.679 Byte), wie GitHub Pages es ausliefert (gzip; Pages liefert
kein Brotli aus). Es wird einmal mit Fortschrittsbalken heruntergeladen und dann vom
Browser bis zum nächsten Deploy zwischengespeichert. Auf einem Apple M4 Max mit Chrome 155, gemessen
an der Live-Seite mit dem Modul von v0.20.2 (8,8 MiB, nicht die aktuelle Größe), ist der Editor 2,1 s nach dem Öffnen der Seite bereit, davon 1,5 s
für den Download, und die ersten Folien erscheinen nach 2,4 s. Eine Änderung am
Benchmark-Foliensatz mit 100 Folien erreicht die Vorschau in etwa 30 ms: go-slides
rendert nur die Folien neu, die sich geändert haben, und nur diese werden in der
Vorschau ersetzt.

Die Mathematikschrift und die Emoji-Bilder sind nicht im Modul enthalten: Die Seite lädt jedes davon, sobald eine Präsentation es zum ersten Mal braucht. Deshalb hat das Modul 8.136.679 Byte statt etwa 10,5 MB. Die Schrift (838.508 Byte) kommt mit der ersten Formel, die Bilder (1.767.960 Byte) mit dem ersten Emoji. Eine Präsentation mit keinem von beiden lädt auch keines davon. Bis sie da sind, wird eine Formel als ihr TeX-Quelltext angezeigt und ein Emoji als geschriebener Text; danach wird die Folie neu gezeichnet.

## Offline und Updates {#offline}

Der erste Besuch lädt den Editor wie gewohnt herunter. Sobald er läuft, behält die Seite ihre Dateien im Cache des Browsers, unter dem Deployment, das sie geschrieben hat: das WebAssembly-Modul, seinen Loader, den Render-Worker, die Ladebilder und die Seite selbst, danach die Export-Engine und die Schriften bei ihrer ersten Verwendung. Der nächste Besuch startet aus diesem Cache, ohne das Netz danach zu fragen, und der Playground öffnet sich auch offline.

Jede Datei wird beim Speichern und bei jedem Lesen gegen den beim Deployment festgehaltenen SHA-256 geprüft. Eine beschädigte oder unvollständige Datei wird ignoriert: Stattdessen antwortet das Netz und der Cache wird neu geschrieben, sodass der Cache das Laden der Seite nie verhindern kann.

Die Seite fragt beim Start, wenn Sie zu ihrem Tab zurückkehren und alle zehn Minuten eine kleine Versionsdatei ab (nie im Cache). Ist eine neuere Version deployt, erscheint die Meldung „Eine neue Version ist verfügbar.“ mit **Neu laden** und **Später**. Nichts lädt von selbst neu: Neu laden speichert zuerst Ihr Projekt in diesem Browser, und die Seite stellt es wieder her. Die Dateien der vorherigen Version werden gelöscht, sobald die neue aktiv ist.

Der Cache gilt für den eigenen Pfad des Playgrounds und für nichts sonst. Er speichert weder den Git-Frame (eine andere Origin, deren Token-Speicher unberührt bleibt) noch etwas unter `/api/` (die Git-Aufrufe des Servermodus) noch eine Anfrage mit Anmeldedaten.

Der Video-Worker, der Videodateien für ihre Vorschaubilder liest, ist ein eigenes Modul: Er wird erst heruntergeladen, wenn eine Präsentation zum ersten Mal ein Video verwendet, und bleibt danach im Cache. Eine Präsentation ohne Video lädt ihn nie.

Stimmt nach einer neuen Version die Seite, die der Browser hält, nicht mehr mit dem Zwischengespeicherten überein (die Kopie im Cache fehlt oder ist beschädigt, und der Server liefert nun die neue), erscheint statt eines Fehlers kurz eine Seite „Aktualisierung…“. Sie entfernt den Service Worker und den Cache dieses Playgrounds und lädt genau einmal neu, sodass die neue Version aus dem Netz geladen wird und ihren eigenen Cache anlegt. Schlägt die Seite danach immer noch fehl, lädt sie nicht erneut, sondern zeigt eine Meldung, die dazu auffordert, die Daten dieser Website im Browser zu löschen. Währenddessen läuft nichts vom Server.

Wie der Video-Worker bleiben die Mathematikschrift und die Emoji-Bilder nach dem Laden im Offline-Cache. Das gilt nur für die englische Seite: Die Seiten in den anderen Sprachen (`/fr/playground/` und so weiter) legen sie nicht für den Offline-Betrieb im Cache ab.
