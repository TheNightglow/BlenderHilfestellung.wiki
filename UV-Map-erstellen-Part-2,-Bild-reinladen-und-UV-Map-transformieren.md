# Tutorial zum UV Mapping von Modellen Part 2

![uv](http://www.youscreen.de/byormoojh52.jpg)

unsere entstandene UV Map funktioniert jetzt zwar schon um Texturen auf das Modell zu laden, aber sieht noch nicht so aus wie wir sie am Ende haben wollen...

dies ist leicht zu erkennen wenn ein standard Muster drüber gezogen wird:

_______________________________________

## Bild reinladen

dafür beim Bild der UV Map auf New clicken:

(alternativ kann man eigene Bilder über Open reinladen)

![new](http://www.youscreen.de/iuniizuef57.jpg)

und beim sich öffnenden Fenster Blank durch eins der Beispiel Grids ersetzen

![...](http://www.youscreen.de/kfnvtqlwa88.jpg)

wenn wir nun auf den Texture Mode wechseln, sehen wir das das Color Grid auf unserem Modell geladen wurde

![tex](http://www.youscreen.de/mzalwsusi88.jpg)

![...](http://www.youscreen.de/nvaeybgjz75.jpg)

Die Pyramide ist hierbei Weiß, da sie in meinem Beispiel einen eigenen Mesh hat, den wir nochnicht auf eine UV Map unwraped haben

______________________________________________

die UV Map ist momentan nicht so wie ich sie haben will, da sie jeder Oberfläche exakt dieselbe Textur zuweist, bei komplexeren Modellen kann sie sogar noch mehr für Verzerrungen sorgen...

deswegen wollen wir die UV Map Transformieren:

## Transformieren

Oberflächen die wir im Edit Mode im 3D View Auswählen sind auch in dem UV Editor makiert, ich nehm mir nun genau eine:

![...](http://www.youscreen.de/silzzahvl27.jpg)


diese kann ich num im UV Editor verschieben, skalieren und rotieren:

Taste:

- G -> verschieben
- R -> Rotieren
- S -> Skalieren

![...](http://www.youscreen.de/nvjgedfip75.jpg)

wenn ich mehrere seperate Inseln (Insel: Oberflächen die zusammenhängen) nun habe, in meinem Fall 4 makierte Flächen des Würfel-ähnlichen Gerüstes, die ich zuvor skaliert und verschoben habe:

![...](http://www.youscreen.de/sznibfwdq58.jpg)

können diese wiederum zusammen zu einer Insel geklebt werden, indem 2 oder mehr Punkte makiert werden und V gedrückt (bzw Stitch unter UV gedrückt) wird

das makiert in grün wo die neue zusammen geklebte Insel hingepackt wird, und mit Enter bestätigt man dies

![...](http://www.youscreen.de/ckbhuscwa42.jpg)

![...](http://www.youscreen.de/yqlbphhjl17.jpg)

falls die Position der Inseln auch beim neugenerieren beibehalten bleiben soll, kann man diese nun fest pinnen, indem man alle Punkte der Insel makiert und P drückt bzw UV dann Pin

![...](http://www.youscreen.de/oaqgvuuly95.jpg)

___________________________________

Hilfreich für das Transformieren: ihr könnt unten Auswählen ob ein Rechtsklick ein Punkt, eine Kante, eine Fläche oder eine Insel auswählen soll:

![...](http://www.youscreen.de/jcdymrbep02.jpg)

[>> Part 3 <<](https://github.com/TheNightglow/BlenderHilfestellung/wiki/UV-Map-erstellen-Part-3,-Map-generieren-und-exportieren)