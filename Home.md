Restitutio manualul-radioamatorului wiki!

# Ghid rapid markdown 

https://markdown-guide.readthedocs.io/en/latest/basics.html

# Ecuații și formule

Ecuațiile și formulele vor fi în format svg. Generarea acestora se poate realiza cu ajutorul [https://www.codecogs.com/latex/eqneditor.php](https://www.codecogs.com/latex/eqneditor.php). Se salveaza în format svg și se plasează în folderul equations

## Exemple

### Sintaxa Markdown

```
[MILIAMPERUL(mA)=\frac{1}{1000}A](https://github.com/matei-tm/manualul-radioamatorului/blob/master/output/equations/equation-ch01-02-02.svg)
```

![MILIAMPERUL(mA)=\frac{1}{1000}A](https://github.com/matei-tm/manualul-radioamatorului/blob/master/output/equations/equation-ch01-02-02.svg)

### Sintaxa Markdown + HTML

```html
<p align="center">
 <img src="https://github.com/matei-tm/manualul-radioamatorului/blob/master/output/equations/equation-ch01-01.svg" alt="x=\frac{-b\pm\sqrt{b^2-4ac}}{2a}" />
</p>
```

<p align="center">
 <img src="https://github.com/matei-tm/manualul-radioamatorului/blob/master/output/equations/equation-ch01-01.svg" alt="x=\frac{-b\pm\sqrt{b^2-4ac}}{2a}" />
</p>

# Redesenare diagrame/scheme

Pentru început vom prelua imaginile în format bitmap din scanări. În final imaginile bitmap vor fi refăcute în format vectorial svg.

## Reprezentare 2D

Schemele sau diagramele vor fi în final în format vectorial svg. Un bun editor este Inkskape [https://inkscape.org/](https://inkscape.org/).

## Reprezentare 3D

Imaginile cu echipamente 3D pot fi desenate într-o aplicație CAD (Ex. Autodesk Inventor, AutoCAD etc). Se va exporta o proiecție izometrică în format svg. Sursele 3D, în cazul în care au dimensiuni peste 10MB, pot fi publicate pe [https://grabcad.com](https://grabcad.com/library/potentio-knob-1).


## Exemple

```html
<p align="center">
 <img src="https://github.com/matei-tm/manualul-radioamatorului/blob/master/src/final/capitol1_fig1.svg" alt="capitol 1 figura 1" />
</p>
```

<p align="center">
 <img src="https://github.com/matei-tm/manualul-radioamatorului/blob/master/src/final/capitol1_fig1.svg" alt="capitol 1 figura 1" />
