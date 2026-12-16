# Datenschutzerklärung – Hullám (de.tibi.radio)

Stand: 16. Dezember 2026

## Verantwortlicher

Tila-Solutions GmbH  
Aletsberger Str. 67  
94469 Deggendorf  
Deutschland  
E-Mail: support@tila-tech.de  
Website: https://tila-tech.de/  

## Zweck der App

Die App dient dem Abspielen von Internetradio-Streams und Podcasts sowie
dem Starten von Inhalten in der Spotify-, YouTube- und YouTube-Music-App.

## Keine Erhebung personenbezogener Daten

Die App erhebt, speichert und übermittelt keine personenbezogenen
Daten an die Tila-Solutions GmbH und nur auf ausdrücklichen Wunsch des
Nutzers an Dritte (Songerkennung, In Spotify speichern, siehe unten). Es gibt kein
Benutzerkonto, keine Analyse- oder Tracking-Dienste und keine Werbung.

## Lokal gespeicherte Daten

Senderliste, Favoriten, Podcast-Abos mit Wiedergabepositionen,
heruntergeladene Podcast-Folgen, Spotify-Favoriten, ausgewählte
YouTube-Kanäle, die je Sender gelernte Lautstärkeanpassung, per
IP-Adresse hinzugefügte Lautsprecher, das gewählte Spotify-Speicherziel,
die Liste der gespeicherten Songs, die Weckzeiten des Radioweckers, die
aus den Senderlogos berechneten Farben und Einstellungen werden ausschließlich lokal auf dem Gerät gespeichert.
Die Zugangsschlüssel (Tokens) für die Spotify-Verbindung werden
verschlüsselt gespeichert (Schlüssel im Android Keystore) und sind von
Backups und Geräteübertragungen ausgenommen. Sie werden beim Deinstallieren der App oder
beim Löschen der App-Daten vollständig entfernt.

## Sicherung und Export der Einstellungen

Die App nutzt die automatische Sicherung von Android (Auto Backup). Ist
sie auf dem Gerät eingeschaltet, sichert Android die Einstellungen, die
Senderliste, die Podcast-Abos, die ausgewählten YouTube-Kanäle und die
Liste der gespeicherten Songs im Google-Konto des Nutzers und stellt sie
bei einer Neuinstallation oder auf einem neuen Gerät wieder her. Die
Sicherung verwaltet Android bzw. Google; die Tila-Solutions GmbH hat
darauf keinen Zugriff. Ausgenommen sind die Zugangsschlüssel der
Erkennungsdienste, die Spotify-Anmeldung, zwischengespeicherte Bilder und
heruntergeladene Podcast-Folgen; nach einer Wiederherstellung weist die
App darauf hin, wenn Schlüssel oder die Spotify-Anmeldung neu eingegeben
werden müssen. Die automatische Sicherung lässt sich in den
Android-Einstellungen ausschalten.

Zusätzlich kann der Nutzer seine Einstellungen manuell in eine
JSON-Datei exportieren und wieder importieren. Den Speicherort (z. B. das
Gerät oder Google Drive) wählt er selbst über die Dateiauswahl von
Android; die App selbst lädt nichts hoch. Die Datei enthält Sender,
Podcast-Abos, YouTube-Quellen, Spotify-Favoriten (Links) und
Einstellungen, darunter den gewählten AudD-Modus. Zugangsschlüssel,
Tokens, die Spotify-Anmeldung und gekoppelte Bluetooth-Geräte sind in der
Datei nicht enthalten.

## Netzwerkverbindungen

Die App verbindet sich nur mit:

- den Streaming-Servern der vom Nutzer gewählten Radiosender,
- der öffentlichen Radio-Browser-API (radio-browser.info), wenn nach
  Sendern gesucht oder ein fehlendes Senderlogo ergänzt wird,
- den Websites der Radiosender, um deren Logo zu laden,
- den RSS-Feeds der vom Nutzer hinzugefügten Podcasts und den Servern,
  auf denen deren Audiodateien und Coverbilder liegen,
- der iTunes Search API von Apple (itunes.apple.com), wenn nach Podcasts
  gesucht wird,
- den öffentlichen Kanal-Feeds von YouTube (youtube.com), um die neuesten
  Videos ausgewählter Kanäle anzuzeigen,
- der öffentlichen oEmbed-Schnittstelle von Spotify (open.spotify.com), um
  Titel und Cover eines hinzugefügten Spotify-Links abzurufen,
- der Spotify Web API (accounts.spotify.com, api.spotify.com), wenn der
  Nutzer „In Spotify speichern“ verwendet (siehe unten),
- dem vom Nutzer gewählten Dienst zur Songerkennung – AudioTag
  (audiotag.info), AudD (audd.io; Standard-API oder Agent-API mit
  Prepaid-Guthaben) oder ACRCloud (acrcloud.com) –, wenn
  ein Titel ohne Songtitel des Senders gespeichert werden soll (siehe
  unten),
- GitHub Pages (sztibor20.github.io, Anbieter GitHub, Inc.), höchstens
  einmal täglich, um die Datei whatsnew.json mit gegebenenfalls
  korrigierten Texten der „Neuigkeiten“ abzurufen. Dabei sendet die App
  nichts außer der gewöhnlichen HTTPS-Anfrage; personenbezogene Daten
  werden nicht übertragen, der Server erhält nur technisch bedingt die
  IP-Adresse. Ohne Verbindung zeigt die App die eingebauten Texte.

Die Spotify-Funktion steuert die auf dem Gerät installierte Spotify-App
über das Spotify App Remote SDK; die Wiedergabe erfolgt in der
Spotify-App. Die App selbst erhält dabei keine Spotify-Kontodaten.
YouTube-Videos werden in der YouTube- bzw. YouTube-Music-App geöffnet; die
App spielt YouTube-Inhalte nicht selbst ab.

Dabei erhält der jeweilige Server technisch bedingt die IP-Adresse des
Geräts. Für deren Verarbeitung ist der jeweilige Anbieter
verantwortlich; es gelten dessen Datenschutzbestimmungen.

## In Spotify speichern

Verbindet der Nutzer in den Einstellungen sein Spotify-Konto („In Spotify
speichern“), meldet er sich auf der Seite von Spotify an und erteilt der
App dort die Berechtigung, seine Playlists zu lesen und zu ändern sowie
Titel in seiner Bibliothek („Lieblingssongs“) zu speichern
(Autorisierungsverfahren OAuth mit PKCE). Die App erhält dabei kein
Spotify-Passwort, sondern nur zeitlich begrenzte Zugangsschlüssel, die
ausschließlich auf dem Gerät gespeichert werden.

Mit dieser Berechtigung ruft die App bei Spotify den Anzeigenamen des
Kontos und die Liste der eigenen Playlists ab, sucht Titel und speichert
sie in der gewählten Playlist oder in den Lieblingssongs. Dabei werden
Suchbegriffe (Interpret und Titel bzw. der ISRC-Code der erkannten
Aufnahme) und die zu speichernden Titel an
Spotify übermittelt. Für diese Verarbeitung ist Spotify verantwortlich;
es gelten die Datenschutzbestimmungen von Spotify. Die Verbindung lässt
sich jederzeit in den Einstellungen trennen; die App löscht dann ihre
Zugangsschlüssel. Zusätzlich kann die Berechtigung im Spotify-Konto
unter „Apps verwalten“ widerrufen werden.

## Songerkennung

Sendet ein Radiosender keinen verwertbaren Songtitel, kann die App den
gerade laufenden Titel erkennen lassen. Dazu wählt der Nutzer in den
Einstellungen einen Erkennungsdienst (AudioTag, AudD oder ACRCloud) und
hinterlegt seinen eigenen Zugangsschlüssel dieses Dienstes; die App
enthält keine eigenen Schlüssel. Nur wenn der Nutzer die Taste
„In Spotify speichern“ drückt, sendet die App eine kurze Audioprobe
(etwa 12 bis 15 Sekunden der gerade gespielten Wiedergabe, aus dem
Player selbst, ohne Mikrofon) an diesen Dienst und erhält Interpret und
Titel zurück (bei AudD und ACRCloud zusätzlich den ISRC-Code der
Aufnahme). Die Audioprobe wird nur für diese Anfrage im Arbeitsspeicher
gebildet und von der App weder gespeichert noch protokolliert; vom
laufenden Programm hält der Player nur die letzten rund 20 Sekunden im
Arbeitsspeicher, beim Senderwechsel werden sie verworfen. Ist in den Einstellungen die Option „Wenn nicht erkannt,
den nächsten Dienst versuchen“ eingeschaltet (standardmäßig aus), kann
die Probe nacheinander auch an die weiteren eingerichteten Dienste gehen.

AudD kann auf zwei Wegen genutzt werden: mit dem API-Token eines
AudD-Kontos (api.audd.io) oder mit einem eigenen Schlüssel der
AudD-Agent-API mit Prepaid-Guthaben (Schlüssel beginnt mit „agt_“;
Erkennung über api.audd.io/agent/recognize). Beim Prepaid-Weg fragt die
App außerdem bei dashboard-api.audd.io den Stand des Guthabens und dessen
Ablaufdatum ab (beim Verbindungstest und beim Öffnen der Einstellungen,
dort höchstens einmal pro Minute;
dabei wird keine Audioprobe gesendet) und zeigt beides in den
Einstellungen an. Die App verkauft kein Guthaben und enthält keine
Kauf- oder Bezahlfunktion; ein Guthaben erwirbt der Nutzer
gegebenenfalls außerhalb der App direkt bei AudD.

Die Audioprobe enthält nur das Radioprogramm, keine Aufnahmen aus der
Umgebung. Für die Verarbeitung ist der jeweilige Dienst verantwortlich;
es gelten dessen Datenschutzbestimmungen. Die Zugangsschlüssel werden
verschlüsselt auf dem Gerät gespeichert (Schlüssel im Android Keystore),
nicht angezeigt (zur Unterscheidung höchstens die letzten vier Zeichen),
nicht protokolliert und weder exportiert noch in
Backups übernommen. Die Liste „Gespeicherte Songs“ (Zeit, Sender,
Interpret und Titel, Quelle, Spotify-Link) liegt nur lokal auf dem Gerät
und umfasst höchstens 500 Einträge.

## Lautsprecher im lokalen Netzwerk

Mit „An Lautsprecher senden“ sucht die App im lokalen Netzwerk nach
Lautsprechern und Streaming-Geräten (UPnP/DLNA, z. B. Bose SoundTouch,
sowie Google Cast) und steuert das ausgewählte Gerät. Dabei werden nur
die Adresse des Streams bzw. der Podcast-Folge, Titel und Sendername sowie
Steuerbefehle (Wiedergabe, Pause, Lautstärke, Position) an das Gerät im
eigenen Netzwerk übertragen; das Gerät ruft den Stream anschließend selbst
beim Radiosender bzw. Podcast-Anbieter ab. Die Suche (SSDP) und die
Steuerung finden ausschließlich im lokalen Netzwerk statt; dabei werden
keine Daten über das Internet an die Tila-Solutions GmbH oder an Dritte
übermittelt. Für Google Cast nutzt die App die Google-Play-Dienste auf dem
Gerät; für deren Verarbeitung gelten die Datenschutzbestimmungen von
Google.

Ist „Beim Heimkommen an Lautsprecher übergeben“ eingeschaltet (standardmäßig
aus), prüft die App während der Wiedergabe, sobald sich das Gerät mit
einem WLAN verbindet, mit derselben lokalen Suche, ob der gewählte
Lautsprecher dort antwortet, und bietet die Übergabe per Benachrichtigung
an oder übergibt automatisch. Dafür wird weder der Standort noch der
Name des WLANs ermittelt; die App erfährt von Android nur, dass eine
WLAN-Verbindung besteht. Suche, Ergebnis und Entscheidung werden nur im
lokalen Protokoll der App auf dem Gerät vermerkt.

## Radiowecker

Für den Radiowecker speichert die App die eingestellten Weckzeiten,
Wochentage, Sender und Lautstärke nur lokal und plant sie über den
Wecker-Dienst von Android (Berechtigung „Wecker und Erinnerungen“, die
erst beim Einschalten eines Weckers angefragt wird). Beim Wecken spielt
die App den gewählten Sender wie bei einer normalen Wiedergabe; ist er
nicht erreichbar, ertönt ein Weckton des Geräts. Dabei werden keine Daten
an die Tila-Solutions GmbH oder an Dritte übermittelt.

## Datenverbrauch

Die App zählt die von ihr selbst übertragene Datenmenge, getrennt nach
mobilen Daten und WLAN sowie nach Sender, Podcast-Downloads,
Songerkennung und Sonstigem, um sie in den Einstellungen anzuzeigen und
optional vor einem selbst gesetzten Monatslimit zu warnen. Gezählt werden
nur Byte-Mengen und Wiedergabezeiten je Tag, keine Inhalte und keine
Adressen. Die Zahlen werden ausschließlich lokal auf dem Gerät
gespeichert (tageweise mindestens 13 Monate, danach zu Monatswerten
zusammengefasst), nicht übertragen und lassen sich in der App jederzeit
zurücksetzen.

## Automatischer Start mit Bluetooth-Geräten

Wählt der Nutzer in den Einstellungen Bluetooth-Geräte aus (z. B.
Kopfhörer, Autoradio oder Lautsprecher), verknüpft Android diese Geräte
über den Companion Device Manager mit der App. Die App speichert dazu
lokal den Gerätenamen, die Bluetooth-Adresse und die Kennung der
Verknüpfung und erfährt von Android, wann ein verknüpftes Gerät in
Reichweite kommt, um dann den zuletzt gehörten Sender zu starten. Diese
Angaben verlassen das Gerät nicht und werden nicht an die
Tila-Solutions GmbH oder an Dritte übermittelt. Die Berechtigung
„Geräte in der Nähe“ (Bluetooth-Verbindung) wird erst beim Einschalten
der Funktion angefragt. Eine Verknüpfung kann jederzeit in der App
gelöscht werden.

## Android Auto

Bei Nutzung im Fahrzeug werden Senderliste und Wiedergabestatus an
Android Auto auf dem Gerät übergeben. Dabei werden keine Daten an die
Tila-Solutions GmbH oder an Dritte übermittelt.

## Ihre Rechte

Da wir keine personenbezogenen Daten verarbeiten, liegen bei uns keine
Daten zu Ihrer Person vor. Für Fragen zum Datenschutz erreichen Sie uns
unter support@tila-tech.de. Sie haben zudem das Recht auf Beschwerde
bei einer Datenschutz-Aufsichtsbehörde.
