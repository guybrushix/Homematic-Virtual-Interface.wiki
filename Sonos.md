Jedes Sonos Device hat 3 neue Eigenschaften : 
COORDINATOR - kann true oder false sein. Ist true wenn dieser Lautsprecher der ZoneCoordinator ist. Das heisst er verwaltet die Gruppe. Wenn man Lautsprecher zu dieser Gruppe hinzufügen möchte, dann ist das der Name für das addto Kommando. Ist diese Eigenschaft false bringt es nix Geräte zu diesem Player hinzuzufügen.

ZONEGROUPID - Name des Lautsprechers der der Coordinator der Gruppe ist. Wenn ich neue Lautprecher hinzufügen möchte, dann ist das der Name für das addto Kommando.



COMMAND - Kommando für die Gruppen etc

Kommandos können aktuell sein:

playlist = spielt eine Playlist ab (| getrennt der Name) !!!!! Aktuell werden nur Spotify Playlists unterstützt. Dort ist das Argument die Spotify URL Beispiel : playlist|spotify:user:spotify_germany:playlist:03l3m570mmicmtilPvSqTt

say|text = Sagt den Text an (google Translate wird als Text2Speech benutzt

autovolume = setzt die Lautstärke Zeitabhängig (siehe unten)

Es können auch beliebige OnlineRadios (MP3 Streams) abgespielt werden. Dazu folgendes Kommando playlist|radio://blabla.m3u Das http:// (https://) der URL bitte durch radio:// ersetzen. Dadurch wird erkannt, das es sich um ein OnLine Radio handelt.

Die Werte können über ein Homematic Script oder Programm ausgewertet bzw. beschrieben werden.
Auch das Logic Plugin kann diese Werte setzen.


Es gibt zusätzlich zu den Playern ein SONOS_Coordinator Device. 
Dieses ist zuständig um Lautsprecher zu gruppieren.
Dieses hat auf Kanal 4 ein Command Feld.

Folgende Kommandos sind aktuell möglich

standalone|Playername = entfernt den Player aus der aktuellen Gruppe
createmesh|Playername_1,Playername_n = erzeugt eine Gruppe aus den Player 1- n wobei der erste der ZoneCoordinator wird
toggle|Playername = Schaltet den Player aus wenn er spielt, oder ein wenn er pausiert. Dabei wird der Player wenn irgendwo ein Gerät gefunden wird, welches schon spielt mit diesem in eine Gruppe genommen. Wenn nicht dann spielt er Standalone los. Es gibt einen Konfig Eintrag 'default_playlist' diese kann eine Spotify URL enthalten und diese Playliste wird dann im Falle des Standalone Betriebes abgespielt. Wenn eine Autovolume Konfiguration besteht wird auf die Autovolume Lautstärke gefadet
switchoff|Playername = Schaltet den Player aus wenn er spielt und entfernt ihn aus der aktuellen Gruppe. Die restlichen Player der Gruppe spielen weiter
switchon|Playername = Schaltet den Player ein wenn er im Stop oder Pause Modus ist. Das funktioniert nach dem gleichen Muster wie bei toggle (Zur Gruppe hinzufügen etc)


AutoVolume -> Es gibt einen Konfig Eintrag für AutoVolume (volume_table). Dieses sind 24 Komma getrennte Werte.
Für jede Stunde des Tages einer (0-100). Wenn eine solche Tabelle vorliegt, dann setzt die autovolume bzw toggle Funktion die zur aktuellen Uhrzeit vorgegebene Lautstärke. (Es wird max_volume beachtet)

Damit wird nachts um 3 nicht ein evtl. per toggle eingeschalteter Player auf die letzt bekannte Lautstärke gesetzt sondern ggf leise Musik gespielt. Man will ja niemanden nerven ... gibt ja nur Ärger  :mrgreen:

Beispiel in einem HM Script:

Player SONOS_Bad ausschalten (wird auch aus der aktuellen Gruppe entfernt)

`dom.GetObject("HVL.SONOS_Coordinator:4.COMMAND").State("switchoff|SONOS_Bad")`