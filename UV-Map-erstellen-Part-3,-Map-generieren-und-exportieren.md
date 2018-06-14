# Tutorial zum UV Mapping von Modellen Part 3

Natürlich ist das zuvor beschriebene Transformieren von der ersten einfachen UV Map normalerweise zu viel Aufwand

deswegen gibt Blender Algorithmen um sich eine Map selbst zu generieren:

hierbei wird angeboten:
- Smart UV (Monogames Algorithmus, der rät wo eingeschnitten wird, sehr einfach, gibt aber meißtens nicht das gewollte Resultat)
- unwrap mit marked Seams (man selbst bestimmt wo eingeschnitten werden soll)

Die Schnittstellen sind die Kanten in der UV Map, wo die Insel endet...

Wenn solche Kanten an Prominenten Stellen sind, ist es häufig schwer merkwürde Spuren im Modell zu vermeiden, da Texturen schwer ineinander über gehen werden...

dieses Problem kann bei Smart UV passieren

______________________________________________

## Smart UV

alle Punkte des Meshes makieren, U Taste drücken, Smart UV Project

![...](http://www.youscreen.de/tpzrgffuj11.jpg)

![...](http://www.youscreen.de/vjboolfut82.jpg)

_________________________________________

## Seams selbst makieren

Die Seams sind die Einschnittstellen, ihr solltet diese Möglichst an Stellen legen wo harte Kanten sind oder wo der Spieler selten hinsehen wird, denn an Schnittstellen ist es schwer Übergangsspuren der Texturen zu vermeiden

- Mark Seams -> makiert wo eingeschnitten wird
- Clear Seam -> entfernt Makierung

um eine Kante zu makieren, wählt sie im 3D View Editor aus, geht auf Mesh/ Edges/ Mark Seam

![...](http://www.youscreen.de/orcwqmcde88.jpg)

die gemarkte Kante wird im Vergleich zu den anderen leicht rot leuchten:

![...](http://www.youscreen.de/ulhyghiyc17.jpg)

diese Kommandos sollten wahrscheinlich auf Shortcuts gelegt werden, um einen Shortcut selbst anzulegen:

Rechtklick auf das Kommando zb Rechtklick auf Mesh/Edges/Mark Seam und dann Add Shortcut

(ACHTUNG niemals Maustasten als Shortcuts nehmen, die bekommt ihr nichtmehr raus!!!)

um die Seams zu makieren bietet es sich an in den Wire Mode zu gehen, damit alle Kanten sichtbar sind:

![...](http://www.youscreen.de/sfeulpmky58.jpg)

Flächen die vollständig von Seams umrandet sind werden eigene Inseln auf der UV Map, sonst wird an Seams einfach nur aufgeklappt/ halt eingeschnitten

wenn alle Seams die ihr makieren wollt makiert sind, dann alles makieren U clicken und unwrap auswählen

hier am Beispiel des Würfels:

![...](http://www.youscreen.de/jwgclpwij55.jpg)

![...](http://www.youscreen.de/qslnfcwup12.jpg)

___________________________________________

wenn nun alle Inseln fertig generiert wurden sollte jetzt die UV Map nochmal Transformiert werden, um den Platz der Texture besser auszunutzen

hier können ruhig Objekte die eine nicht so gute Texturqualität haben sollen verkleinert werden, und prominente Oberflächen so groß wie möglich gemacht werden

![...](http://www.youscreen.de/fbbwlmbzw91.jpg)

![...](http://www.youscreen.de/sklwdcluh51.jpg)

____________________________________________

## Exportieren

nun wo die Map fertig ist, kann sie exportiert werden, dadurch erhaltet ihr eine Bild Datei die bearbeitet werden kann:

![...](http://www.youscreen.de/wzcmtgohq22.jpg)

![...](http://www.youscreen.de/oqxnamlfj12.jpg)