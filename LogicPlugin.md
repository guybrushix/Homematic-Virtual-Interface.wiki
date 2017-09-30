Es gibt ein jetzt LogicPlugin, mit welchem man zb. vorhandene virtuelle Geräte mit richtigen HM Geräten koppeln kann.
Das geht vom Prinzip einfacher, als in der CCU mit einem Programm zu reagieren. Nutzbar zb für die Harmony.

Die Harmony erzeugt ja virtuelle Geräte, welche durch die Fernbedienung geschalten werden. Das LogicPlugin kann jetzt auf deren Änderung reagieren und einen passenden HM Aktor schalten. Das ganze wird in einer Script Zeile verknüpft.

Config des Logic Plugins:

`{
      "type": "LogicPlugin",
      "name": "Logic"
}`

Es gibt noch einen Parameter "dependencies". Dieser wird ggf benötigt wenn das Plugin beim Start auf den Start anderer Plugins warten muss. Zb weil Hue Lampen in Scripts eingebunden sind, aber die Lampen beim Start des Logic Plugins noch nicht von der Bridge geladen wurden. Der Parameter erwartet dann sowas wie ["pluginname 1","pluginname 2"]

Das Logic Plugin sucht dann im Konfigverzeichnis (.hm_virtual_interface) ein Unterverzeichnis scripts und lädt dort alle .js Dateien.

Ein einfaches Script zum Verbinden von zwei Aktoren schaut so aus :

`link('BidCos-RF.BidCoS-RF:2.PRESS_SHORT', 'BidCos-RF.JEQ01234567:1.STATE');`

Es wird auf den Event des ersten Parameters von link ... gewartet und dessen Status dann an den Datenpunkt des 2. Parameters gesendet. Wenn also jemand wie im Beispiel den Virtuellen Knopf 2 der CCU drückt wird der Aktor JEQ01234567 eingeschalten.

Nehmen wir jetzt das Harmony Beispiel:

Im Harmony Plugin wurde ein Switch angelegt. Dieser hat die Adresse Harmony_1234_50.
Um diesen jetzt mit dem CCU Aktor JEQ1234567 zu verbinden muss einfach diese Zeile in eine .js Datei

`link('HMVirtual.Harmony_1234_50:1.STATE', 'BidCos-RF.JEQ1234567:1.STATE');`

Wenn jetzt auf der Harmony die Taste für diesen virtuelle Aktor gedrückt wird, löst das Script aus und setzt den Zustand von JEQ1234567 auf den gleichen Wert: Das Licht geht an.

Die Script Engine kann noch mehr, wie zb Werte von Datenpunkten lesen/schreiben, CCU Variablen lesen/Schreiben , es gibt eine Zeitsteuerung und anderen Kram ..

Hue Beispiel zum dimmen https://homematic-forum.de/forum/viewtopic.php?f=44&t=33848&start=420