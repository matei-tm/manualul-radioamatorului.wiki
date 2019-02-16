Restitutio manualul-radioamatorului wiki!

- [Introducere](#introducere)
- [Input](#input)
- [Output](#output)
  - [Cuprinsul](#cuprinsul)
    - [Notarea elementelor care sunt singulare](#notarea-elementelor-care-sunt-singulare)
  - [Conținutul tehnic](#con%C8%9Binutul-tehnic)
    - [Textul](#textul)
      - [Exemplu](#exemplu)
    - [Tabele](#tabele)
      - [Exemplu](#exemplu-1)
    - [Expresii matematice](#expresii-matematice)
      - [Exemple](#exemple)
        - [Sintaxa Markdown](#sintaxa-markdown)
        - [Sintaxa Markdown + HTML](#sintaxa-markdown--html)
    - [Reprezentări 2D](#reprezent%C4%83ri-2d)
      - [Exemple](#exemple-1)
    - [Reprezentări 3D](#reprezent%C4%83ri-3d)
      - [Exemple](#exemple-2)
    - [Imagini foto sau desene cu conținut non-vectorizabil](#imagini-foto-sau-desene-cu-con%C8%9Binut-non-vectorizabil)
      - [Exemple](#exemple-3)
- [Cerințe preliminare](#cerin%C8%9Be-preliminare)

# Introducere

Proiectul își propune reconstrucția (cu un pic de imaginație putem citi "construcția generică") unui manual tehnic. Toate uneltele de lucru, pe care le propunem, sunt exclusiv open source și pot fi utilizate fără restricții în contextul acestui proiect care este, de asemenea, open source.  
Din punct de vedere structural, un manual tehnic este un ansamblu compus din următoarele elemente:

1. Cuprins
2. Text formatat în paragrafe cu diferite stiluri
3. Ecuații (formule)
4. Reprezentări 2D (grafice, diagrame, scheme etc.)
5. Reprezentări 3D (ansambluri, subansambluri, repere etc.)
6. Imagini foto sau desene cu conținut non-vectorizabil

# Input

Pentru input se vor accepta unul sau mai multe documente în format electronic non-vectorizat (scanare primară). În acest fel avem garanția că există niște copii de referință pentru revizuire modificări. E posibil ca un singur document să nu conțină toată informația (cauze: erori scanare, eroare umana, erori generare document post-scanare).

# Output

Pentru simplitate, outputul proiectului va fi text în format Markdown (GitHub Flavored Markdown). 
Pentru mai multe detalii referitoare la sintaxa Markdown vezi [Sintaxa-Markdown](1.a-Ce-este-Markdown). 

## Cuprinsul

Cuprinsul, într-o abordare top-to-bottom va fi primul element care va fi generat. Într-o formulă general aplicabilă, vom considera conținutul unui document tehnic ca fiind format din următoarele elemente: 

- introducere
- parte
- capitol
- subcapitol
- secțiune

Ierarhic, elementele de mai sus, pot fi reprezentate în felul următor:

```
cuprins
|
+-- introducere
|
+-- partea P{NN} [întâi, a doua, a treia ...]
|   |
|   +-- capitol C{XX} [Capitolul I, II, III, IV ...]
|       |
|       +-- subcapitol S{AA} [A, B, C, D ...]
|           |
|           +-- secțiune T{nn} [1, 2, 3 ...]
|
+-- 
```

### Notarea elementelor care sunt singulare

În cazul în care un element, la același nivel ierarhic, nu are alte elemente de același rang, notația acestuia se va face cu ```<!-- X. -->```, unde **X** este indexul elementului, conform exemplului de mai jos:

```Markdown
## Capitolul V

### <!-- A. -->Aparate electroacustice

#### 1. Aparate pentru transformarea undelor sonore în curenți de audiofrecvență
#### 2. Aparate pentru convertirea curenților de audiofrecvență în unde sonore

## Capitolul VI
```

## Conținutul tehnic

Conținutul oricărui manual tehnic este compus din:

- text simplu
- tabele
- expresii matematice (ecuații și formule)
- elemente grafice 2D (grafice, scheme, desene)
- elemente grafice 3D
- imagini foto sau capturi raster (bitmap)

### Textul

Formatarea **Markdown** este suficient de *flexibilă* pentru a satisface cerințele de tehnoredactare primară.

----

Permite redactarea rapidă a listelor:

- simple
- numerotate
  1. unu
  2. doi

#### Exemplu

```markdown
Formatarea **Markdown** este suficient de *flexibilă* pentru a satisface cerințele de tehnoredactare primară.

----

Permite redactarea rapidă a listelor:

- simple
- numerotate
  1. unu
  2. doi 

#### Exemplu   
```

### Tabele

Formatarea **Markdown** permite editarea rapidă a unui tabel. 

> Vezi și [https://help.github.com/articles/organizing-information-with-tables/](https://help.github.com/articles/organizing-information-with-tables/)

#### Exemplu

Sintaxa
 
```markdown
|Denumirea materialului| Constanta dielectrică (ɛ)  |
|---|---:|
|Hârtie bachelizată | 5,5  |
| Bachelită presată | 5,5  | 
| Cuarț topit | 4,2  | 
```

Afișare

|Denumirea materialului| Constanta dielectrică (ɛ)  |
|---|---:|
|Hârtie bachelizată | 5,5  |
| Bachelită presată | 5,5  | 
| Cuarț topit | 4,2  |  


### Expresii matematice

Pentru ecuații, formule, expresii matematice în general, vom utiliza limbajul LaTeX. Nu în mod direct, deoarece GitHub nu are (încă) suport direct pentru sintaxa LaTeX. Ecuațiile și formulele vor fi în format svg. Generarea acestora se va realiza cu ajutorul [https://www.codecogs.com/latex/eqneditor.php](https://www.codecogs.com/latex/eqneditor.php). Se salveaza în format svg și se plasează în folderul equations

> Pentru mai multe detalii referitoare la sintaxa LaTeX vezi [1.b Ce este LaTeX](1.b-Ce-este-LaTeX). 

#### Exemple

##### Sintaxa Markdown

```Markdown
[MILIAMPERUL(mA)=\frac{1}{1000}A](https://github.com/matei-tm/manualul-radioamatorului/blob/master/output/equations/partea_01/capitolul_01/equ_6c0c896837fa4f2bb4e69acc0e427c22.svg)
```

![MILIAMPERUL(mA)=\frac{1}{1000}A](https://github.com/matei-tm/manualul-radioamatorului/blob/master/output/equations/partea_01/capitolul_01/equ_6c0c896837fa4f2bb4e69acc0e427c22.svg)

##### Sintaxa Markdown + HTML

```html
<p align="center">
 <img src="https://github.com/matei-tm/manualul-radioamatorului/blob/master/output/equations/partea_01/capitolul_01/equ_2a4b775f09a3415289fb5a1acf511126.svg" alt="Z=\sqrt{R^{2}+\left ( L_{\omega}-\frac{1}{C_{\omega}} \right )^{2}}" />
</p>
```

<p align="center">
 <img src="https://github.com/matei-tm/manualul-radioamatorului/blob/master/output/equations/partea_01/capitolul_01/equ_2a4b775f09a3415289fb5a1acf511126.svg" alt="Z=\sqrt{R^{2}+\left ( L_{\omega}-\frac{1}{C_{\omega}} \right )^{2}}" />
</p>

> Vezi și [3.-Cum-fac#expresii-matematice](3.-Cum-fac#expresii-matematice)

### Reprezentări 2D

Schemele sau diagramele vor fi, în final, în format vectorial svg. În funcție de tipul elementelor grafice, se pot folosi:

- Inkskape - desenare generală [https://inkscape.org/](https://inkscape.org/).
- Fritzing - prototipuri electronice [http://fritzing.org/home/](http://fritzing.org/home/)
- LibreCAD - desen tehnic 2D [https://librecad.org/](https://librecad.org/)

> Vezi și [https://github.com/matei-tm/manualul-radioamatorului/wiki/3.-Cum-fac#reprezent%C4%83ri-2d-grafice-diagrame-scheme-etc](https://github.com/matei-tm/manualul-radioamatorului/wiki/3.-Cum-fac#reprezent%C4%83ri-2d-grafice-diagrame-scheme-etc)

#### Exemple

```html
<p align="center">
 <img src="https://github.com/matei-tm/manualul-radioamatorului/blob/master/output/drawings/partea_01/capitolul_01/fig_0001.svg" alt="capitol 1 figura 1" />
</p>
<p align="center">
 <i>Fig. 1</i>
</p>
```

<p align="center">
 <img src="https://github.com/matei-tm/manualul-radioamatorului/blob/master/output/drawings/partea_01/capitolul_01/fig_0001.svg" alt="capitol 1 figura 1" />
</p>
<p align="center">
 <i>Fig. 1</i>
</p>

### Reprezentări 3D

Imaginile cu echipamente 3D vor fi desenate în FreeCAD, o aplicație CAD open source ([https://www.freecadweb.org/](https://www.freecadweb.org/)). Se va exporta o proiecție izometrică în format svg. Sursele 3D, în cazul în care au dimensiuni peste 10MB, pot fi publicate pe [https://grabcad.com](https://grabcad.com/library/nano-shield-expansion-board-for-arduino-nano-1).

> Vezi și [https://github.com/matei-tm/manualul-radioamatorului/wiki/3.-Cum-fac#reprezent%C4%83ri-3d-ansambluri-subansambluri-repere-etc](https://github.com/matei-tm/manualul-radioamatorului/wiki/3.-Cum-fac#reprezent%C4%83ri-3d-ansambluri-subansambluri-repere-etc)

#### Exemple

```html
<p align="center">
 <img src="https://github.com/matei-tm/manualul-radioamatorului/blob/master/output/drawings/partea_01/capitolul_01/fig_0004.svg" alt="capitol 1 figura 4" />
</p>
<p align="center">
 <i>Fig. 4</i>
</p>
```

<p align="center">
 <img src="https://github.com/matei-tm/manualul-radioamatorului/blob/master/output/drawings/partea_01/capitolul_01/fig_0004.svg" alt="capitol 1 figura 4" />
</p>
<p align="center">
 <i>Fig. 4</i>
</p>

### Imagini foto sau desene cu conținut non-vectorizabil

Toate imaginile non-vectorizabile vor fi în format png. Acestea vor fi referite logic cu tag img, iar plasarea fizică va fi în folderul output/images

> Vezi și [https://github.com/matei-tm/manualul-radioamatorului/wiki/3.-Cum-fac#imagini-foto-sau-desene-cu-con%C8%9Binut-non-vectorizabil](https://github.com/matei-tm/manualul-radioamatorului/wiki/3.-Cum-fac#imagini-foto-sau-desene-cu-con%C8%9Binut-non-vectorizabil)

#### Exemple

```html
<p align="center">
 <img src="https://github.com/matei-tm/manualul-radioamatorului/blob/master/output/images/partea_01/capitolul_01/fig_0004.png" alt="capitol 1 figura 1" />
</p>
<p align="center">
 <i>Fig. 4</i>
</p>
```

<p align="center">
 <img src="https://github.com/matei-tm/manualul-radioamatorului/blob/master/output/images/partea_01/capitolul_01/fig_0004.png" alt="capitol 1 figura 1" />
</p>
<p align="center">
 <i>Fig. 4</i>
</p>

# Cerințe preliminare

Dacă vrei să ne ajuți, vezi mai departe

- [1.a-Ce-este-Markdown](1.a-Ce-este-Markdown)
- [1.b-Ce-este-LaTeX](1.b-Ce-este-LaTeX)
- [1.c-Ce-unelte-folosesc](1.c-Ce-unelte-folosesc)
