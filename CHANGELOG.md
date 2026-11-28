# Changelog

- Direkt importierte Filmarchive und Projekte erhalten unabhängig vom Datei- oder Exportnamen den neutralen Standardnamen `Import TT.MM.JJJJ`. Weitere Importe am selben Tag werden eindeutig als `(2)`, `(3)` usw. ergänzt; spezialisierte Playlist- und Google-Importe behalten ihre eigenen Benennungsregeln.

- Das Aktionsmenü des festen Filmarchivs bietet anstelle der deaktivierten Löschfunktion nun „Leeren“. Die Aktion verwendet dieselbe Gedrückt-halten-Sicherung und Fortschrittsdarstellung wie das Löschen eines Projekts, entfernt aber ausschließlich die Filme aus dem Filmarchiv und lässt den geschützten Systemordner bestehen.

- Nur noch das lokal angelegte Filmarchiv mit der festen System-ID `projekt-filmarchiv` ist geschützt. Alte importierte Projekte wie „Filmarchiv (Import)“, die noch ein historisches `systemProject: "film-archive"` tragen, werden beim Start automatisch entsperrt und lassen sich anschließend umbenennen, verschieben, zusammenführen oder löschen; ihre Filme und übrigen Projektdaten bleiben unverändert.

- Projektdateien transportieren keine internen System- oder Wartungskennzeichen mehr. Beim Import werden solche reservierten Felder zusätzlich aus älteren Exporten entfernt – auch aus Projekten, die Bestandteil einer Playlist-Datei sind. Eine exportierte und erneut importierte Kopie des automatischen Filmarchivs ist damit ein normales, verschiebbares und löschbares Projekt und kann in das echte lokale Filmarchiv zusammengeführt werden; Filme, Fassungen und reguläre Projektmetadaten bleiben vollständig erhalten.

- Der mobile Start von Neon V ist jetzt gegen iPad-/iPhone-Speicherabbrüche abgesichert. Große kuratierte Kataloge und vorbereitete Essays blockieren die App-Shell nicht mehr, sondern werden nur bei fehlendem oder veraltetem Bestand einzeln im sichtbaren Leerlauf nachgeladen und anschließend aus dem temporären Globalspeicher entfernt. Ein unvollständiger Start aktiviert beim nächsten Versuch automatisch einen reiz- und ressourcenarmen Schonmodus. Touchgeräte rendern zunächst kleinere Film- und Suchergebnispakete; Suchindex und globaler Dublettenabgleich liegen außerhalb des kritischen Startpfads. Eine versionierte, network-first aktualisierte Service-Worker-App-Shell hält Kernressourcen auch bei instabiler Verbindung verfügbar, ohne persönliche Archivdaten oder veraltetes HTML festzuschreiben.

- Playlist-Filmcontainer reagieren nun auf die tatsächlich verfügbare Breite ihrer Lese-, Vorschau- oder geteilten Ansicht, behalten dabei aber ihre kompakte, vom Poster bestimmte Höhe. Unter 620 Pixeln verdichten sich Poster und Abstände kontrolliert; lange Titel bleiben einzeilig und enden mit einer Ellipse. Rating und Fassungsstatus verbleiben in der kompakten Zeile. Unter 500 Pixeln wird das externe Watchlist-Symbol ausgeblendet und die Filmzeile nutzt die gesamte frei werdende Breite; sehr schmale Narrationslisten skalieren separat, und ein Viewport-Fallback deckt Browser ohne Container Queries ab.

- Alle serifenlosen UI-Rollen verwenden nun normales Roboto in voller Breite statt Source Sans. Die Schriftmetrik ist gegenüber der bisherigen Darstellung um einen klassischen Schriftgrad auf 93,75 Prozent reduziert, da Roboto bei nominell gleicher Größe optisch größer erscheint. Gewichte und Hierarchien bleiben erhalten; Garamond bleibt ausschließlich an den bewusst redaktionellen und essayistischen Stellen. Normales Roboto und die kondensierte Hauptüberschrift stammen aus derselben lokal eingebundenen variablen Google-Fonts-Datei und bilden dadurch ein harmonischeres Schriftbild ohne externe Laufzeitanfrage.

- Ausschließlich die Hauptüberschrift der aktuellen Auswahlansicht verwendet nun die lokal eingebundene variable Roboto Condensed aus dem offiziellen Google-Fonts-Bestand. Der 75-Prozent-Breitenschnitt mit Gewicht 700, enger Laufweite und Majuskeln erzeugt geräteübergreifend den gewünschten Kinotafelcharakter. Die OFL-Lizenz liegt beim Font im Projekt; Kapitelüberschriften, Filmtitel, Tabellen, Dialoge und Fließtexte bleiben unverändert.

- Die Suchzeile in der Kopfzeile ist nun in dunkler Videothek und heller Arthouse-Darstellung eine einzige, sauber geschlossene Oberfläche. Der innere Eingabebereich zeichnet keine zweite Füllfläche oder abgeschnittene Endkappe mehr. Präzisere Kontur, Suchsymbol, Abstände und Textkontraste sowie ruhige Hover- und türkisfarbene Fokuszustände sorgen auch auf kleinen Bildschirmen für eine elegante, eindeutig bedienbare Einheit.

- Das Neon-V in der Kopfzeile steht nun frei: sichtbare Buttonfläche, Rahmen, Rundung und Kastenschatten wurden entfernt. Die großzügige Klickfläche und der Tastaturfokus bleiben erhalten; Hover und Fokus verstärken ausschließlich das Leuchten des Logos.

- Die unbeleuchtete, gläserne Neonröhre ist beim Start sofort sichtbar. Nach einer Sekunde zündet das Licht darüber in zeitlich enger werdenden Kontakten nach dem Rhythmus einer auf festen Boden fallenden Stahlkugel. Beide Zustände verwenden pixelgenau dasselbe Logo, sodass die Röhre beim Aufflackern vollkommen ruhig bleibt. Anschließend geht sie in ein stabiles, sanft atmendes Leuchten über. Der Startbildschirm wartet zuverlässig auf das Ende der Sequenz; bei reduzierter Bewegung schaltet sich das Logo nach derselben Ruhephase ohne Flackern ein.

- Der Anwendungsstart isoliert Wartungs-, Migrations-, Übersetzungs- und Nebenfunktionsschritte jetzt voneinander. Ein einzelner fehlerhafter oder mit einem großen Bestand überforderter Schritt kann den gesamten Initialisierungs-Promise nicht mehr verwerfen; Neon V öffnet die Bibliothek weiter und protokolliert den betroffenen Schritt präzise als wiederherstellbare Warnung.

- Das Watchlist-Lesezeichen sitzt in Playlist-Essays und Narrationsvorschauen nun als eigene Aktion rechts außerhalb der Filmkarte. Das Icon ist exakt in seiner vollständig unsichtbaren Bedienfläche zentriert; Buttonfläche, Rahmen, Rundung und Schatten entfallen. Analog zu den Bewertungssternen wirkt das dunkle Symbol im Ruhezustand leicht vertieft und wird erst beim Hover über Filmzeile oder Lesezeichen sowie beim Tastaturfokus deutlich hervorgehoben. Es nutzt dieselbe Watchlist und Synchronisationslogik wie die Auswahlansicht, bleibt vom Sterne-Rating räumlich getrennt und erhält auf kleinen Bildschirmen ein vergrößertes Touchziel.

- Wertige Filme erhalten in der Narrationsansicht nun einen eigenständigen fünf Pixel breiten Qualitätsstreifen unmittelbar rechts neben dem Poster. Er schließt als einfache, eckige Farbkante oben und unten bündig mit dem Container ab. Gold, Lila und Blau folgen weiterhin den bekannten Fassungsstufen; der Glow bleibt auf den Streifen begrenzt. Die für Tabellenposter bestimmten Leuchtrahmen werden in dieser kompakten Ansicht nicht mehr abgeschnitten dargestellt. Markierte und unmarkierte Filmzeilen reservieren denselben Abstand zwischen Poster und Text, während Tastaturfokus und Qualitätsinformation auch ohne Farbwahrnehmung eindeutig bleiben.

- Die dunkle Videotheks-Darstellung wurde nach einer gemeinsamen UX-, Ästhetik- und Technikprüfung verfeinert, ohne ihre Neon-V-Identität oder Struktur zu verändern. Filmkarten sind auf Mobilgeräten lesbarer, Titel dürfen zweizeilig werden, und Dialoge, Essays, Fassungsbuttons, Benachrichtigungen sowie Fokuszustände folgen einer klareren visuellen Hierarchie. Die ausgeprägten doppelten Sammlerrahmen und ihr farbiger Schein bis zur Schrift bleiben bewusst als sichtbares Videothek-Merkmal erhalten; ebenso die vereinbarte goldene Kennzeichnung vollständig gesehener Listen. Entdecken-Menü und Tabs wurden zugleich für Tastatur und Screenreader vervollständigt; reduzierte Bewegung wird durchgängig respektiert.

- Die helle Arthouse-Darstellung besitzt nun eine eigene abschließende Theme-Schicht, bleibt strukturell aber vollständig Neon V. Eine ruhige Papierpalette, klar getrennte Akzentrollen, kontraststarke Texte und Fokusmarkierungen, helle Formulare sowie zurückhaltende Karten, Tabellen, Dialoge und Essayfortschritte schaffen eine konsistente, reizärmere Tagesansicht. Die dunkle Darstellung bleibt davon unberührt.

- Das Auswahlmenü besitzt nun für den jeweils geöffneten Bereich eine eigene vertikale Scrollfläche. Dadurch lässt sich insbesondere die lange Genreliste zuverlässig mit Mausrad, Trackpad und Touch bedienen, während Kopf und Bereichsnavigation sichtbar bleiben.

- „Biography“ wird in deutschen Metadaten als „Biografie“ und in englischen Metadaten als „Biography“ geführt. „Sport“ wird sprachübergreifend einheitlich großgeschrieben; vorhandene abweichende Schreibweisen werden automatisch bereinigt.

- Die Genreliste wird jetzt ausschließlich aus dem Genre-Feld der aktuell angezeigten Sprachfassung aufgebaut; auch die Filterung verwendet dieselbe Quelle. „Short“ gilt als Formatangabe statt Inhaltsgenre und wird bei Synchronisierung, Bearbeitung sowie der Bestandsmigration vollständig entfernt.

- TMDB-Genres werden sprachabhängig in die Neon-V-Kategorien überführt: „Sci-Fi & Fantasy“ wird zu „Science Fiction“ und „Fantasy“, „Action & Adventure“ zu „Action“ und „Abenteuer“ beziehungsweise „Adventure“, und „Musical“ wird unter „Musik“ geführt. Die Bereinigung gilt für neue Synchronisierungen und bereits vorhandene Bestände; doppelte Kategorien werden dabei vermieden.

- Playlist-Narrationen erkennen jetzt normale Markdown-Links im Format `[Beschriftung](https://…)`, auch mit Leerraum vor der URL, Klammern im URL-Pfad und kursiver oder fetter Auszeichnung in der Beschriftung. Externe Links werden sicher in einem neuen Tab geöffnet und in Essay sowie Editorvorschau lesbar hervorgehoben.

- Der manuelle Synchronisieren-Button steht im Archiv wieder für jede aktive Liste zur Verfügung – auch für selbst angelegte und importierte Playlisten. Persönliche, vorbereitete und kuratierte Listen verwenden nun dieselbe Ermittlung unvollständiger Einträge und denselben mehrstufigen TMDB-/Wikidata-Abgleich.

- Die globale Migration älterer Kino-Serials erkennt jetzt auch gemischte Altbestände aus einer Gesamtfassung und mindestens einer bereits als Folge erfassten Fassung. Solche Einträge werden dauerhaft als Serial klassifiziert; ihre allgemeinen Fassungen bleiben verlustfrei gespeichert, erscheinen in der Abspielansicht aber nicht mehr neben den korrekt zugeordneten Folgen.

- Jede Markdown-Überschrift der Ebene `##` eröffnet in einer Playlist-Narration wieder zuverlässig einen Raum – unabhängig davon, ob ihr Titel mit einer arabischen oder römischen Ordnungszahl, mit „Raum“ oder unmittelbar mit einem Namen beginnt. Damit erscheint die Raumnavigation auch bei frei benannten Kapiteln wie „Raum 1: Die Herren hinter der Maske“.

- Playlist- und Sammlungsköpfe reagieren jetzt auf die tatsächlich verfügbare Inhaltsbreite: Titel und Beschreibung behalten eine lesbare Breite, während die vollständige Aktionsgruppe bei Platzmangel geschlossen in eine eigene Zeile wechselt.

- Der Narrationseditor bewahrt beim Einfügen eines Films per Klick oder Drag-and-drop jetzt seine sichtbare Textposition. Der Markdown-Text springt nach dem Einfügen nicht mehr ans Ende; Cursor und Einfügestelle bleiben erhalten.

- Film, Serie und Kino-Serial besitzen jetzt einen dauerhaft gespeicherten TMDB-Namensraum. Eine ausdrücklich gewählte Serial-Klassifikation gewinnt bereits beim Speichern, Importieren und Zusammenführen globaler Werke und kann nicht mehr von einem älteren Serienwert verdrängt werden. Die manuelle Gesamtsynchronisierung prüft ältere TV-Einträge ohne Namensraum anhand ihrer IMDb-Verknüpfung erneut und korrigiert eindeutige TMDB-Filmzuordnungen global zu Serials.

- Filmreferenzen in Playlist-Narrationen benötigen keinen sichtbaren Typzusatz mehr: `{{TMDB-ID}}` folgt dem bereits mit der Playlist verknüpften globalen Werkeintrag. Die optionalen Präfixe bleiben strikt: `{{tv:TMDB-ID}}` verweist ausschließlich auf Serien oder Serials, `{{film:TMDB-ID}}` ausschließlich auf Filme.

- Die globale Werkssynchronisierung behandelt die Klassifikation „Serial“ jetzt als verbindlich. Bei älteren Beständen erkennt eine Migration die überholte Serial-Struktur daran, dass sämtliche Hauptfassungen bereits denselben Internet-Archive-Einträgen wie einzelne Folgen zugeordnet sind; dabei gelten Detail-, Download- und direkte Dateilinks desselben Archive-Objekts als identische Quelle. Sie stellt die verlorene Klassifikation wieder her, die anschließend weder durch einen älteren Serien- noch durch einen Film-Datensatz überschrieben werden kann. Dadurch zeigt die Abspielansicht von Kino-Serials ausschließlich Staffeln und Folgen; allgemeine Filmfassungen bleiben ohne Datenverlust gespeichert, aber verborgen.

- Die kuratierte Bibliotheksplaylist „Film Noir“ wurde einschließlich ihrer Narration durch die neue Fassung vom 9. Oktober 2026 ersetzt. Die 50 Referenzeinträge werden aktualisiert; eingebettete Projekte, Fassungen und lokale Film-IDs bleiben weiterhin ausgeschlossen.

- Die Filmliste des Narrationseditors kennzeichnet Serien und Kino-Serials jetzt zuverlässig mit `{{tv:TMDB-ID}}`, selbst wenn ein verknüpfter Archiveintrag noch als Film klassifiziert ist. Klick und Drag & Drop übernehmen denselben sichtbaren Token ins Markdown.

- Kapitelüberschriften und Filmtitel der narrativen Playlistansicht werden jetzt dauerhaft serifenlos dargestellt; der sichtbare Wechsel zur spät geladenen Garamond-Schrift entfällt. Der eigentliche Essay-Fließtext bleibt serif gesetzt.

- Die Titelzeile kompakter Playlistkarten bietet jetzt ausreichend vertikalen Raum für Unterlängen, sodass Buchstaben wie g, p, q und y nicht mehr abgeschnitten werden.

- Die vorbereitete Bibliotheksplaylist „Film Noir“ enthält jetzt die vollständig kuratierte Narration. Reihenfolge und Metadaten der 50 Titel werden aktualisiert; exportierte Projekte, Filmfassungen und lokale Film-IDs werden nicht in die Bibliotheksvorlage übernommen.

- Ratings aus der narrativen Auswahlansicht werden nun auf alle Instanzen desselben Films übertragen und unmittelbar im lokalen Snapshot sowie in IndexedDB gesichert. Dadurch bleiben sie nach einem Reload erhalten.

- Gefüllte Bewertungssterne erhalten einen dezenten goldenen Neon-Schimmer, der bei Mouseover leicht intensiver wird; die dunklen Sternplätze bleiben dabei zurückhaltend.

- Halbe Bewertungen werden jetzt pro Sternplatz gerendert. Dadurch bleibt jede 0,5-Stufe sauber innerhalb des zugehörigen dunklen Sternfelds und verschiebt oder verbreitert benachbarte Sterne nicht mehr.

- Unbewertete Sterne erscheinen in der narrativen Playlistansicht jetzt als dunkle, eingelassene Flächen statt als helle Konturen. Goldene Bewertungssterne füllen diese Plätze bei Vorschau und Auswahl.

- Die kompakte Filmansicht narrativer Playlists zeigt das persönliche Ranking jetzt als eigenständige Fünf-Sterne-Steuerung am rechten Kartenrand. Beim Überfahren erscheint ohne Verzögerung eine Vorschau in 0,5-Schritten, die mit einem Klick übernommen wird. Die Tastatur verändert das Rating ebenfalls in 0,5-Schritten. Ungesehene beziehungsweise unbewertete Titel behalten ein vollständig leeres Sternefeld.

- Der Narrationseditor dokumentiert und rendert jetzt kursive und fette Markdown-Auszeichnung mit Sternchen oder Unterstrichen sowie Fußnoten im Format `[^quelle]` / `[^quelle]: Text`. Ihre sichtbaren Nummern entstehen automatisch anhand der ersten Erwähnung im Text.

- Die Bibliothek enthält jetzt die vorbereitete Playlist „Film Noir“ mit 50 chronologisch geordneten Klassikern von 1940 bis 1959. TMDB-, IMDb- und Wikidata-Kennungen sowie vorhandene Cover werden für automatische Zuordnung und Synchronisierung übernommen.

- Die Essay-Typografie verwendet jetzt eine ruhige Lesebreite von höchstens 68 Zeichen, eine responsive Schriftgröße und einen großzügigeren vertikalen Rhythmus zwischen Kapitelüberschrift, Fließtext und Filmkarten. Auf kleinen Bildschirmen werden Schrift und Abstände proportional verdichtet.

- Die Filmkarten der narrativen Playlist-Ansicht sind auf zwei Drittel ihrer bisherigen Höhe verdichtet. Ihre erste Metazeile zeigt jetzt Herkunftsland und Erscheinungsjahr statt Listenposition und Medientyp.

- Playlisten lassen sich jetzt in der Auswahlansicht als filmische Essays erleben: Wird dort eine Playlist gewählt, gliedern Narration und Filmkarten die Liste in Kapitel. Das Archiv bewahrt dagegen seine bisherige reine Filmliste als Verwaltungsansicht. Über „Narration bearbeiten“ steht dort ein Markdown-Editor mit Suche, Vorschau und einer per Drag & Drop oder Klick bedienbaren Filmleiste bereit. Beim Ziehen markiert ein pinker Einfügecursor die exakte Zielposition. Filme werden als `{{TMDB-ID}}`, Serien als `{{tv:TMDB-ID}}` referenziert; unbekannte IDs erscheinen als Platzhalterkarte. Sammlungen bleiben bewusst in ihrer tabellarischen Kanonansicht.

- Das Schließen, Zurücknavigieren oder Ersetzen der Abspielansicht beendet jetzt zuverlässig sämtliche lokale Video- und Audiowiedergabe, entfernt YouTube-Einbettungen und beendet eine laufende Cast-Sitzung. Dadurch kann der Filmton nicht mehr aus einem geschlossenen oder bereits ersetzten Player weiterlaufen.

- Serien-Einträge verwenden jetzt dieselbe Qualitätswertung wie Filme: Hervorragend ergibt Gold, Sehr gut Lila und Gut Blau. Nur physische Serienausgaben werden ohne Qualitätsangabe automatisch Gold markiert; unbewertete digitale Käufe und andere Quellen bleiben ohne Farbmarkierung.

- Das Sammlungsregister im linken Entdecken-Menü zeigt nur noch die Sammlungen, die zuvor in der Bibliothek ausgewählt wurden. Wird eine gerade aktive Bibliotheksliste abgewählt, fällt die Katalogansicht automatisch auf „Alle Filme“ zurück.

- Die abschließende Film-Farbwertung bewahrt jetzt die ermittelte höchste Fassungsstufe. Eine fehlerhafte Operatorrangfolge hatte zuvor jede vorhandene Stufe – einschließlich Gold und Lila – wieder in Blau umgewandelt.

- Die Farbwertung unterscheidet wieder präzise zwischen physischen und digitalen Fassungen: Eine fehlende Qualitätsangabe wird ausschließlich bei physischen Medien wie DVD oder Blu-ray als hervorragend und damit Gold angenommen. Digitale Fassungen ohne Qualitätsangabe erhalten keine Qualitätsfarbe. Eine ausdrücklich als „Hervorragend“ bewertete Fassung wird zuverlässig Gold, „Sehr gut“ Lila und „Gut“ Blau; Blau durch Streaming setzt eine tatsächliche Streaming-Zuordnung voraus.

- Die Bibliothek bietet jetzt zusätzlich die vorbereiteten Playlists „Cyberpunk“ mit 110 Titeln und „Studio Ghibli“ mit 24 Titeln an. Reihenfolge, vorhandene Sammlungsnummern sowie TMDB-, IMDb- und Wikidata-Kennungen aus den bereitgestellten Playlist-Exporten bleiben erhalten; beide Listen nutzen die bestehende Synchronisierungsfunktion.

- Der linke Entdecken-Schalter wird in der Archivansicht ausgeblendet, da die zugehörige Katalognavigation dort nicht benötigt wird.

- Der Bibliothekszugang unter „Listen“ verwendet jetzt das gewünschte filigrane Bookshelf-Icon von IconMind.

- Playlisten werden jetzt im linken Entdecken-Menü neben Genres, Sammlungen und Franchises ausgewählt; das bisherige Playlist-Feld im rechten Filtermenü entfällt. Beim Öffnen einer Playlist oder Sammlung erscheinen sämtliche zugehörigen Filme in der Listenansicht – einschließlich noch nicht verfügbarer Platzhalter und unabhängig von der aktuellen Projektauswahl.

- Der Streamingdienst-Filter ist vorerst ausgeblendet und seine Wirkung auf Katalogverfügbarkeit und Farbmarkierung deaktiviert. Einzelne Filme können ihre Streamingangebote weiterhin im Streaming-Tab abrufen und lokal speichern; die Datenstruktur bleibt für eine spätere zentral gepflegte Großbibliothek erhalten.

- Vorbereitete Bibliotheks-Playlists verwenden jetzt denselben Synchronisieren-Button und Fortschrittsablauf wie kuratierte Sammlungen. Die Synchronisierung gleicht zuerst vorhandene TMDB-IDs ab, ergänzt fehlende Metadaten und Cover und bewahrt dabei Reihenfolge, Positionsnummer und Phasenangaben der Vorlage.

- Die Bibliothek enthält als erste vorbereitete Playlist „Marvel Cinematic Universe“ mit 38 Kinofilmen in Veröffentlichungsreihenfolge. Laufende Nummer, MCU-Phase, Jahr und TMDB-ID sind je Eintrag hinterlegt; die Playlist ist wie andere Bibliothekslisten schreibgeschützt und wird nach dem Laden des gespeicherten Datenbestands zuverlässig im Playlist-Tab installiert.

- Oberhalb der Listenbereiche öffnet das eigenständige Feld „Bibliothek“ eine gegliederte Auswahl mit den Tabs „Sammlungen“ und „Playlisten“. Ausgewählte Sammlungen erscheinen wieder im eigenen, nach Kanons, Regionen, Preisen, Filmerbe und Filmgeschichte strukturierten Sammlungscontainer; eigene und vorbereitete Playlists bleiben davon getrennt. „Playlist hinzufügen“ heißt nun „Neue Playlist“.

- Die gesamte Filter-Sidebar verwendet jetzt eine gemeinsame Formsprache: Projekte, Streaming, Playlist, Anordnung, Sprachen und Untertitel erscheinen als einheitliche aufklappbare Karten mit sichtbarer Auswahl-Zusammenfassung. Abstände, Jahresfilter, Schalter und Touch-Ziele wurden harmonisiert; Tastaturfokus bleibt in der geöffneten Sidebar, Escape schließt sie und die Bereichs-Tabs lassen sich mit Pfeiltasten bedienen.

- Der Filterbereich führt Projekte jetzt platzsparend als aufklappbare Mehrfachauswahl. Das neue Streaming-Dropdown speichert die abonnierten Dienste; Filme mit einem passenden TMDB-Abo-Angebot gelten zusätzlich als verfügbar und werden blau markiert.

- Sind mehrere Fassungen eines Films vorhanden, bestimmt jetzt immer die beste verfügbare Qualität seine Farbmarkierung: hervorragend schlägt sehr gut, sehr gut schlägt gut. Eine schlechtere oder nicht verfügbare Fassung kann die bessere Markierung nicht mehr verdrängen. Bei eigenen Fassungen ohne Qualitätsangabe wird hervorragende Qualität angenommen.

- Der Info-Bereich erklärt das Color-Coded-Loot-System für Filmzugänge: Gold, Lila, Blau, Grün, Rot und Grau werden mit Rang und Bedeutung als feste Legende ausgewiesen.

- Die Abspiel- und Detailansicht zeigt „Meine Fassungen“ und „Streaming“ als unmittelbar umschaltbare Tabs. Der Streaming-Tab lädt die für Deutschland gemeldeten Abo-, Gratis-, Werbe-, Leih- und Kaufangebote von JustWatch via TMDB, speichert einen datierten Snapshot und hält diese Angaben vollständig von den eigenen Fassungen getrennt.

- Exportierte Videothek-Playlisten werden anhand ihres Dateiformats wieder als Playlist oder Sammlung importiert. Enthaltene Filme, Fassungen, Platzhalter, Sammlungsnummern und Zuordnungen bleiben dabei erhalten.

- „Meine Fassungen“ kennzeichnet nun alle drei Prüfzustände: geprüft/verfügbar grün, zu prüfen gelb und nicht verfügbar rot. Die Links erhalten zusätzlich eine passende barrierearme Beschriftung.

- Große JSON-Projekte werden beim Import direkt und atomar in IndexedDB gespeichert. Eine gültige Datei kann dadurch nicht mehr wegen eines nachgelagerten `localStorage`-Fehlers als ungültig gemeldet werden; Validierungs-, Speicher- und Metadatenfehler werden getrennt behandelt und fehlgeschlagene Erstimporte sauber zurückgenommen.

- Automatisch erzeugte Fassungen und importierte Links erhalten ausschließlich den Status „prüfen“. „Verfügbar/geprüft“ wird weder durch Importe, neue Fassungen, öffentliche Exporte noch durch Werkzeuge automatisch vergeben und bleibt einer ausdrücklichen manuellen Auswahl vorbehalten.

- Große Projektordner werden nun atomar in IndexedDB zusammengeführt, ohne den vollständigen Bestand in `localStorage` zu serialisieren. Der Quellordner wird erst mit erfolgreichem Transaktionsabschluss entfernt; bei Fehlern stellt die App beide Projekte wieder her. Der doppelte ältere Drop-Handler wurde entfernt.

- Nicht eindeutige Titel-/Jahr-Suchen verwenden nun Wikidata als zweiten Abgleich. Bezeichnungen und mehrsprachige Alternativtitel werden mit dem Erscheinungsjahr geprüft; anschließend führen hinterlegte IMDb- oder TMDB-IDs zurück zum eindeutigen Filmdatensatz.

- Die IMDb-/OMDb-Suche priorisiert nun exakte Kombinationen aus Titel und Jahr, berücksichtigt Originaltitel sowie vertauschte „… and …“-Titelvarianten und zeigt bis zu zwölf Treffer. Auch die automatische TMDB-Zuordnung bewertet Jahresgleichheit und sprachlich abweichende Titelvarianten robuster.

- Die Cover-Synchronisierung speichert aktualisierte Filme nun einzeln in IndexedDB. Dadurch lösen große Projektordner weder nach jedem Film eine vollständige Archivspeicherung noch einen pauschalen Synchronisierungsabbruch wegen begrenztem Browser-Speicher aus.

- Große Projektordner wechseln nun ohne vollständige Neuspeicherung des Archivs. Die Filmtabelle wird in Portionen aufgebaut und Cover werden erst bei Bedarf geladen, sodass Projekte mit mehreren hundert oder tausend Einträgen deutlich schneller reagieren.

- Der Projektbestand nutzt nun die gesamte verfügbare Breite bis zum rechten Fensterrand. „Film hinzufügen“ bleibt als priorisierte, nicht umbrechende Aktion sichtbar; daneben gleicht „Synchronisieren“ gezielt Filme ohne Cover erneut mit TMDB ab und zeigt den Fortschritt direkt im Button an. TMDB-Anfragen werden global gedrosselt, in kleinen Portionen verarbeitet und bei einer 429-Antwort kontrolliert wiederholt.

## 0.17.0 – 2026-09-13
- Wikidata-Abgleich ergänzt IMDb, TMDB, EIDR, ISAN, Letterboxd und Rotten Tomatoes automatisch.
- Letterboxd- und Rotten-Tomatoes-IDs im kompakten ID-Block ergänzt.

## 0.16.0 – 2026-09-13

- Identifikationsbereich auf eine einzige Überschrift und kompakte Aktionszeile verdichtet.
- Jede Kennung wird nun in einer einzigen, platzsparenden Zeile mit halbbreitem Eingabefeld dargestellt.
- Die separate TMDB-Suche im Kopf des Bereichs entfällt; sie sitzt nun direkt hinter der TMDB-ID-Zeile.
- Filminformationen um TMDB-, IMDb-, Wikidata-, TVDB-, EIDR- und ISAN-ID erweitert.
- Kennungen werden untereinander mit grünem Vorhanden-Haken angezeigt und können manuell gepflegt werden.
- Über „IDs automatisch ergänzen“ werden die bei TMDB verfügbaren externen Kennungen gesammelt übernommen.

## 0.15.0 – 2026-09-13

- Jede eigene Fassung kann als „Frei zugänglich“ oder „Privates Archiv · erworben“ gekennzeichnet werden.
- Bestehende und neu angelegte Fassungen beginnen aus Datenschutzgründen als privat.
- Der Projektexport fragt zwischen vollständigem und öffentlichem Export ab und zeigt vorab die Zahl der teilbaren Filme und Fassungen.
- Öffentliche Exporte entfernen private Fassungen, ihre Links sowie Filme ohne mindestens eine frei zugängliche Fassung vollständig.
- Zusätzlich steht für jede Fassung der Zugriffstyp „Zugänglich mit Passwort“ mit einem darunterliegenden Passwortfeld zur Verfügung.
- Passwortgeschützte Fassungen werden wie private Fassungen behandelt und nie in den öffentlichen Export übernommen.
- Beim Öffnen eines passwortgeschützten Filmlinks wird das hinterlegte Passwort automatisch in die Zwischenablage kopiert.

## 0.14.1 – 2026-09-13

- Projekt, Playlist, Anordnung, Originaltitel, Sprachen, Genre und Suchtext der Hauptseite werden dauerhaft lokal gespeichert.
- Hauptseite und Archiv verwenden voneinander getrennte Suchzustände.
- Beim Öffnen des Archivs werden zunächst alle Filme des links gewählten Projekts angezeigt; die vorherige Hauptseitenansicht bleibt unangetastet.
- Beim Zurückkehren zur Hauptseite und nach einem Neuladen wird der zuvor gewählte Filterzustand vollständig wiederhergestellt.

## 0.14.0 – 2026-09-13

- Umschaltbares Neon-Theme im Stil einer prototypischen amerikanischen Videothek ergänzt.
- Reduzierter Regenbogen-Schalter oben rechts; die Auswahl bleibt lokal gespeichert.
- Im Neonmodus erscheinen eine neu aufgebaute Kopfzeile mit zentriertem Leuchtschriftzug sowie eigenständige Oberflächen für Entdecken, Archive, Menüs und Dialoge.
- Eigene Neon-Cursor für Navigation, Interaktion, Texteingabe und Filmverschiebung sowie passende Textauswahl und Scrollleisten ergänzt.
- Die Designprinzipien beider Themes liegen als wiederverwendbare Vorlagen im Ordner `design-templates`.
- Das bisherige helle Arthouse-Theme bleibt vollständig erhalten.
- Den zentralen Schriftzug als großen, klassischen Script-Neonschriftzug mit Cyan-Unterstrich gestaltet und die harte Kopfzeilengrenze in einen Lichtverlauf aufgelöst.
- Die Suche im Neonmodus mittig unter dem Schriftzug angeordnet; Navigation und Werkzeuge flankieren sie ohne Überlagerung.
- Den simulierten CSS-Schriftzug durch ein fotografisches Neonschild mit realen Röhren, Halterungen und Lichtspill ersetzt.
- Das Neonschild vom oberen Fensterrand gelöst und den Cyan-Lichtschein an seiner Unterkante weich in die Kopfzeile ausgeblendet.
- Den Bildausschnitt des Neonschilds erhöht, damit der vollständige Schriftzug statt einer leeren dunklen Fläche sichtbar bleibt.
- Das Schildfoto bis an den oberen Fensterrand gezogen; der zuvor sichtbare separate schwarze Streifen entfällt.
- Die verbleibende dunkle Fotozone oberhalb der Röhren mit violett-pinkem Lichtspill an den Fensterhintergrund angeglichen.
- Genres im Neonmodus als vertikale Navigation links neben das Filmraster verschoben.
- Komödie, Science Fiction, Thriller, Abenteuer, Fantasy, Action, Horror und Romantik bleiben immer sichtbar; weitere Genres lassen sich aufdecken.
- Der Filter „Romantik“ umfasst auch Liebesfilm und Erotik.
- Die redundante Überschrift „Alle Filme“ über dem Filmraster wird im Neonmodus ausgeblendet.
- Das Genreregal bleibt beim Scrollen des Filmrasters im Neonmodus sichtbar und kann bei Bedarf unabhängig scrollen.
- Die acht Hauptgenres erhalten im Neonmodus eigene subtile Raumakzente – von Schleim und Kratzspuren bis zu Laser, Portallicht und Konfetti.
- Genreakzente bleiben hinter dem Katalog, respektieren reduzierte Bewegung sowie erzwungene Kontraste und verändern keine funktionalen UI-Farben.
- Genreknöpfe weisen ihren Auswahlzustand nun zusätzlich semantisch über `aria-pressed` aus.

## 0.13.3 – 2026-09-12

- „Originaltitel anzeigen“ ersetzt nun den fett gesetzten Kartentitel, statt eine zusätzliche Titelzeile einzublenden.

## 0.13.2 – 2026-09-12

- Checkbox „Originaltitel anzeigen“ unter „Auswahl & Anordnung“ ergänzt.
- Aktivierte Originaltitel erscheinen auf den Filmkarten; identische Titel werden nicht doppelt dargestellt.

## 0.13.1 – 2026-09-12

- Das Feld „Titel“ unter „Meine Fassungen“ heißt nun „Quelle“; Daten und Verhalten bleiben unverändert.

## 0.13.0 – 2026-09-12

- Filme lassen sich in der Archivansicht am Cover oder Titel greifen und auf ein anderes Projekt ziehen.
- Gültige Zielprojekte werden beim Ziehen dezent hervorgehoben; nach dem Ablegen wird der vollständige Filmeintrag verschoben.

## 0.12.3 – 2026-09-12

- Den unnötigen vertikalen Abstand zwischen Filmtitel und verlinkter Regiezeile wieder entfernt.

## 0.12.2 – 2026-09-12

- Regienamen unter den Filmcovern sind anklickbar und filtern die Entdecken-Ansicht nach der vollständigen Regie.
- Zu lange Regienamen werden automatisch auf das letzte Namenswort verkürzt, bevor ein Zeilenumbruch entsteht.

## 0.12.1 – 2026-09-12

- Die Suche bleibt nun in der Archivansicht und filtert dort die Filmtabelle des aktiven Projekts.
- Für eine leere Trefferliste erscheint eine eigene Rückmeldung.

## 0.12.0 – 2026-09-12

- Sprachfilter als Checkboxliste im Seitenmenü „Auswahl & Anordnung“ ergänzt.
- Verfügbare Sprachen werden aus den eigenen Filmfassungen ermittelt und nach Häufigkeit sortiert.
- Mehrere ausgewählte Sprachen filtern gemeinsam nach Filmen, die mindestens eine davon enthalten.

## 0.11.6 – 2026-09-12

- Maximale Länge der Playlistbeschreibung von 400 auf 800 Zeichen verdoppelt.

## 0.11.5 – 2026-09-12

- Sammlungsnummer unter den Filmcovern typografisch an die graue Metazeile angepasst.

## 0.11.4 – 2026-09-12

- Anordnung nach Sammlungsnummer ergänzt.
- Bei dieser Anordnung wird die verwendete Sammlungsnummer zusätzlich unter dem Filmcover angezeigt.

## 0.11.3 – 2026-09-12

- Schlagwörter vollständig aus Filmbearbeitung, Detailansicht, TMDB-Übernahme und Filmsuche entfernt.
- Bereits gespeicherte alte Schlagwörter werden nicht mehr für Suchergebnisse berücksichtigt.

## 0.11.2 – 2026-09-12

- Sammlungsnummernfeld in der Playlist-Checkliste in dieselbe Zeile wie die Sammlung gesetzt.
- Nummernfeld bleibt unabhängig vom Haken editierbar und akzeptiert maximal sechs Buchstaben oder Ziffern.

## 0.11.1 – 2026-09-12

- Playlist-Zuordnungen um eine manuelle Sammlungsnummer mit maximal sechs Buchstaben oder Ziffern erweitert.
- Bestehende Zuordnungen bleiben kompatibel und erhalten zunächst eine leere Sammlungsnummer.

## 0.11.0 – 2026-09-12

- Dritten Bearbeitungstab „Playlisten“ ergänzt.
- Filme lassen sich per Checkliste mehreren Playlists hinzufügen oder daraus entfernen.
- Playlistzuordnungen werden gemeinsam mit dem Filmeintrag gespeichert und beim Löschen bereinigt.

## 0.10.2 – 2026-09-12

- Zufällige Filmanordnung ergänzt; die Mischung bleibt während der Sitzung stabil und wird beim Neuladen neu erzeugt.

## 0.10.1 – 2026-09-12

- Unter den Filmcovern wird neben dem Jahr nun die Regie statt des Genres angezeigt.

## 0.10.0 – 2026-09-12

- Animiertes Seitenmenü für Auswahl und Anordnung in der Entdecken-Ansicht ergänzt.
- Projektauswahl aus der Filmfläche in das neue Seitenmenü verschoben.
- Playlistfilter und Sortierung nach Alphabet, Jahr oder Genre ergänzt.

## 0.9.1 – 2026-09-12

- Originaltitel und Produktionsländer als eigene Filminformationen ergänzt und über TMDB befüllt.
- Detailansicht zeigt den Originaltitel als Haupttitel sowie die Länder an.
- Jede eigene Fassung besitzt einen frei änderbaren Titel; Fassungstitel sind über die globale Filmsuche auffindbar.

## 0.9.0 – 2026-09-12

- Filmbearbeitung in die Tabs „Filminformationen“ und „Meine Fassungen“ aufgeteilt.
- Pro Film können mehrere eigene Fassungen mit Bezeichnung, Link, Sprachen, Auflösung, Qualität und Status gespeichert werden.
- Bestehende einzelne Film-Links werden automatisch als erste Fassung weiterverwendet.
- Detailansicht bietet jede verfügbare Fassung mit ihren technischen Angaben separat zum Öffnen an.

## 0.8.2 – 2026-09-12

- Zeichenbegrenzung des Beschreibungsfelds entfernt, damit vollständige TMDB-Beschreibungen übernommen werden können.

## 0.8.1 – 2026-09-12

- Schauspieler als eigene Filminformation ergänzt und in die Filmsuche aufgenommen.
- TMDB übernimmt die wichtigsten Darsteller aus den Credits.
- Schlagwörter werden bei einer TMDB-Zuweisung ausschließlich aus den TMDB-Keywords befüllt.

## 0.8.0 – 2026-09-12

- TMDB-Suche direkt in den Dialog zum Anlegen und Bearbeiten von Filmen integriert.
- Ausgewählte Treffer übernehmen Titel, Jahr, Laufzeit, Regie, Genres, Beschreibung, Cover, FSK und verfügbare YouTube-Trailer.
- Bereits hinterlegte Film-Speicherlinks bleiben bei der Metadatenübernahme erhalten.
- TMDB-Verknüpfung wird am Film gespeichert; der API Read Access Token bleibt ausschließlich lokal.
- Vorhandener TMDB-Token aus Time Map wird nach Möglichkeit automatisch übernommen.

## 0.7.0 – 2026-09-12

- Programmordner in `atlas/videothek` umbenannt.
- JavaScript-, Stylesheet-, Import-, Manifest- und Favicon-Dateien technisch auf „Videothek“ umgestellt.
- Interne Namensräume, Speicherkennungen, Exportformat und Werkzeugnamen entsprechend umbenannt.
- Bestehende lokale Daten und ältere Projektexporte werden automatisch übernommen.

## 0.6.7 – 2026-09-12

- App-Bezeichnung durchgängig in „Videothek“ geändert.
- Bezeichnung in der App, der Atlas-Übersicht und allen sichtbaren Hinweisen aktualisiert.
- Bestehende Speicher- und Importdaten bleiben aus Kompatibilitätsgründen lesbar.

## 0.6.6 – 2026-09-12

- Suchfeld in der Kopfzeile größer und visuell präsenter gestaltet.
- Eigenes dezentes Suchsymbol, fein abgestufte Fläche und Schatten ergänzt.
- Ruhigen Akzentzustand bei Tastatur- und Mauseingabe beibehalten.

## 0.6.5 – 2026-09-12

- Zahnrad-/Eigenschaftsknopf oben rechts entfernt.
- Archive bleiben über die gleichnamige Hauptnavigation erreichbar.

## 0.6.4 – 2026-09-12

- Mehr Abstand zwischen Kopfzeile und Genrebereich geschaffen.
- Dezenten Schalter zum Ein- und Ausblenden der vollständigen Genreliste ergänzt.
- Beim Ausblenden wird ein aktiver Genrefilter neutral zurückgesetzt.

## 0.6.3 – 2026-09-12

- Vogel-Icon in der Kopfzeile auf die appübergreifende Atlas-Größe von 48 × 48 Pixeln gebracht.
- Auf schmalen Ansichten wird das Icon wie in den anderen Apps auf 44 × 44 Pixel verkleinert.

## 0.6.2 – 2026-09-12

- Genre-Chips verkleinert und mit automatischem Zeilenumbruch versehen.
- Genrebereich im geschlossenen Zustand auf drei Zeilen begrenzt.
- Zusätzliche Genres lassen sich nach unten aus- und wieder einklappen.

## 0.6.1 – 2026-09-12

- Projektauswahl und Titelanzahl dynamisch an der rechten Kante des letzten Covers der ersten Reihe ausgerichtet.
- Ausrichtung reagiert auf Fenstergröße, Suche, Filter und Projektwechsel.

## 0.6.0 – 2026-09-12

- Verwaltungsmodus von „Maschinenraum“ in „Archive“ umbenannt.
- Projekte und Playlisten als gleichwertige Archivbereiche angelegt.
- Playlisten können erstellt, ausgewählt und gelöscht werden.

## 0.5.7 – 2026-09-12

- Titelanzahl über der Projektauswahl angeordnet.
- Titelanzahl und Auswahlmenü an einer gemeinsamen rechten Kante ausgerichtet.

## 0.5.6 – 2026-09-11

- Projektauswahl aus dem dominanten Kopfbereich entfernt.
- Projektauswahl kompakt rechts neben der Titelanzahl angeordnet.

## 0.5.5 – 2026-09-11

- Automatische Trailer-Wiedergabe im Cover wieder entfernt.
- Fokusdarstellung der Suchleiste auf eine einzelne, ruhige Kontur reduziert.
- Rechts überlagerndes Suchsymbol und Rechtschreibmarkierung in der Filmsuche entfernt.

## 0.5.4 – 2026-09-11

- Trailer-Vorschau auf Filmcovern ergänzt.
- Trailer starten nach dem Puffern beim Mouseover stumm und stoppen beim Verlassen des Covers.
- Direkte Videolinks sowie YouTube- und Vimeo-Links werden unterstützt.
- YouTube-Vorschau mit Player-Steuerung und expliziter Herkunftskennung stabilisiert.
- Fehlerseiten des Videoplayers werden nicht mehr über dem Filmcover eingeblendet.

## 0.5.3 – 2026-09-11

- Trailer-Link als eigene Filmeigenschaft ergänzt.
- Trailer direkt aus der Filmdetailansicht aufrufbar.
- Trailer-Feld bleibt in exportierten und importierten Projekten erhalten.

## 0.5.2 – 2026-09-11

- Kompakte Covergröße der Suchergebnisse einheitlich auf den gesamten Entdecken-Katalog übertragen.
- Dynamische Größenänderung zwischen Hauptanzeige und Suche entfernt.

## 0.5.1 – 2026-09-11

- Großen Projekttitel im Entdecken-Modus entfernt und Projektauswahl verdichtet.
- Gestaltung vollständig auf eine klare serifenlose Typografie umgestellt.
- Filmcover mit einem dezenteren, wertigen Schatten versehen.
- Kompakte Covergrößen werden nur während einer aktiven Suche verwendet; der normale Katalog bleibt großzügiger.
- Farbflächen und Oberflächen weiter beruhigt und neutralisiert.

## 0.5.0 – 2026-09-11

- Videothek als helle, wohnliche Arthouse-Edition neu gestaltet.
- Farbwelt auf Elfenbein, Tinte, Burgunder und dezentes Messing umgestellt.
- Filmkarten, Navigation, Maschinenraum, Tabellen, Menüs und Dialoge in ein gemeinsames redaktionelles System überführt.
- Fokuszustände, Touchgrößen und reduzierte Bewegung verbessert.

## 0.4.8 – 2026-09-11

- Einstellige Stundenangaben wie `1:42:30` werden ohne Validierungsfehler akzeptiert.
- Führende Nullen bei der Stundenanzeige sind optional und werden beim Speichern entfernt.

## 0.4.7 – 2026-09-11

- Laufzeiteingabe von Minuten auf das Raster `hh:mm:ss` umgestellt.
- Bestehende numerische Minutenwerte werden beim Bearbeiten automatisch umgerechnet.

## 0.4.6 – 2026-09-11

- Projektspalte und Projektbestand im Maschinenraum unabhängig scrollbar gemacht.
- Auf schmalen, gestapelten Ansichten bleibt der natürliche Seitenscroll erhalten.

## 0.4.5 – 2026-09-11

- Standardprojekt „Filmarchiv“ geleert.
- Die vier ursprünglichen Demofilme werden bei unverändertem Altbestand einmalig entfernt; eigene Einträge bleiben erhalten.

## 0.4.4 – 2026-09-11

- Projektauswahl im Entdecken-Modus um „Alle Projekte“ ergänzt und als Standard festgelegt.
- Suche, Genre-Filter und Filmdetails arbeiten nun projektübergreifend.

## 0.4.3 – 2026-09-11

- Große Bühne für den ersten Film aus dem Entdecken-Modus entfernt.
- Der Katalog beginnt nun unmittelbar mit Projektwahl, Filtern und Filmkarten.

## 0.4.2 – 2026-09-11

- Redundante Titelbeschriftung innerhalb der Cover im Entdecken-Modus entfernt.

## 0.4.1 – 2026-09-11

- Jede Projektzeile besitzt nun ein eigenes Drei-Punkte-Menü mit „Löschen“.
- Vor dem Löschen werden Projektname und Filmzahl bestätigt; das letzte verbleibende Projekt ist geschützt.

## 0.4.0 – 2026-09-11

- Projektspalte verbreitert und Projektbestand kompakter begrenzt.
- Projektaktionen in ein Drei-Punkte-Menü neben der Überschrift verschoben.
- „Projekt hinzufügen“ als ausgeschriebene Schaltfläche unter der Projektliste ergänzt.
- Für Copy-Paste-Titel ohne übertragene URL wird ein deutlich gekennzeichneter YouTube-Suchlink erzeugt.

## 0.3.0 – 2026-09-11

- Copy-Paste-Import für vollständig kopierte Google-/YouTube-Bibliotheksseiten ergänzt.
- Bereinigung typischer Navigations- und Statuszeilen sowie Dublettenerkennung umgesetzt.
- Kontrollierbare Vorschau mit Auswahl einzelner erkannter Titel vor dem Import ergänzt.

## 0.2.0 – 2026-09-11

- Stapelimport für Google-TV-/YouTube-Bibliotheken als CSV oder JSON ergänzt.
- Flexible Feldzuordnung für deutsche und englische Exportspalten umgesetzt.
- Dublettenerkennung und Importbericht ergänzt.
- Jeder Bibliotheksimport erzeugt ein eigenes Videothek-Projekt mit Herkunftsangaben.

## 0.1.0 – 2026-09-11

- Erste Videothek-Version mit Streaming-Ansicht und Maschinenraum.
- Lokale Projekt- und Filmverwaltung ergänzt.
- JSON-Import und -Export für einzelne Projekte umgesetzt.
- Bearbeitbare Film-, Cover- und Speicherlinks ergänzt.

