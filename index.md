# Datenschutzerklärung – Hullám (de.tibi.radio)

Stand: 10. Dezember 2026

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
Daten an die Tila-Solutions GmbH oder an Dritte. Es gibt kein
Benutzerkonto, keine Analyse- oder Tracking-Dienste und keine Werbung.

## Lokal gespeicherte Daten

Senderliste, Favoriten, Podcast-Abos mit Wiedergabepositionen,
heruntergeladene Podcast-Folgen, Spotify-Favoriten, ausgewählte
YouTube-Kanäle, die je Sender gelernte Lautstärkeanpassung, per
IP-Adresse hinzugefügte Lautsprecher, das gewählte Spotify-Speicherziel,
die Liste der gespeicherten Songs und Einstellungen werden ausschließlich lokal auf dem Gerät gespeichert.
Die Zugangsschlüssel (Tokens) für die Spotify-Verbindung werden
verschlüsselt gespeichert (Schlüssel im Android Keystore) und sind von
Backups und Geräteübertragungen ausgenommen. Sie werden beim Deinstallieren der App oder
beim Löschen der App-Daten vollständig entfernt.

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
  unten).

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
Ablaufdatum ab (beim Verbindungstest und beim Öffnen der Einstellungen;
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

## Android Auto

Bei Nutzung im Fahrzeug werden Senderliste und Wiedergabestatus an
Android Auto auf dem Gerät übergeben. Dabei werden keine Daten an die
Tila-Solutions GmbH oder an Dritte übermittelt.

## Ihre Rechte

Da wir keine personenbezogenen Daten verarbeiten, liegen bei uns keine
Daten zu Ihrer Person vor. Für Fragen zum Datenschutz erreichen Sie uns
unter support@tila-tech.de. Sie haben zudem das Recht auf Beschwerde
bei einer Datenschutz-Aufsichtsbehörde.
