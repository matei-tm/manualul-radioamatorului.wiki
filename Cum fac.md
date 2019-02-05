
- [Unelte de editare](#unelte-de-editare)
  - [Editare/Formatare text](#editareformatare-text)
  - [Editare ecuații](#editare-ecua%C8%9Bii)
  - [Editare reprezentări 2D](#editare-reprezent%C4%83ri-2d)
- [Organizarea proiectului](#organizarea-proiectului)
  - [Unde e documentul final?](#unde-e-documentul-final)
  - [Capitole și subcapitole](#capitole-%C8%99i-subcapitole)
- [Indicații de editare](#indica%C8%9Bii-de-editare)
  - [Textul](#textul)
    - [Utilizarea unui serviciu OCR](#utilizarea-unui-serviciu-ocr)
    - [Formatare exponenți](#formatare-exponen%C8%9Bi)
    - [Formatare indici inferiori](#formatare-indici-inferiori)
  - [Ecuații](#ecua%C8%9Bii)
  - [Reprezentări 2D (grafice, diagrame, scheme etc.)](#reprezent%C4%83ri-2d-grafice-diagrame-scheme-etc)
  - [Reprezentări 3D (ansambluri, subansambluri, repere etc.)](#reprezent%C4%83ri-3d-ansambluri-subansambluri-repere-etc)
  - [Imagini foto sau desene cu conținut non-vectorizabil](#imagini-foto-sau-desene-cu-con%C8%9Binut-non-vectorizabil)
- [Evoluție proiect](#evolu%C8%9Bie-proiect)
  - [Redesenare diagrame/scheme](#redesenare-diagramescheme)

# Unelte de editare

## Editare/Formatare text

Recomandăm [Visual Studio Code](https://code.visualstudio.com/download) cu plugin-uri:

- Markdown All in One
- GitLens

## Editare ecuații

Pentru uniformitate recomandăm editorul https://www.codecogs.com/latex/eqneditor.php.

## Editare reprezentări 2D

Inkskape [https://inkscape.org/](https://inkscape.org/). Este un editor svg open source.

# Organizarea proiectului

## Unde e documentul final?

Documentul final e într-o stare de continuă schimbare. 
Varianta curentă se găsește în 
folderul [output/DOCUMENT.md](https://github.com/matei-tm/manualul-radioamatorului/blob/master/output/DOCUMENT.md)

## Capitole și subcapitole

Fiecare tip de conținut (text/2d/3d/foto) din parte/capitol/subcapitol se "dezvoltă" în folderul [output](https://github.com/matei-tm/manualul-radioamatorului/blob/master/output) în containerul aferent.

De exemplu

```
project
|   README.md
|   ...
|   
+-- input
+-- output
|   |   DOCUMENT.md
|   |   DOCUMENT-PARTEA_01-CAPITOLUL_01.md
|   |   DOCUMENT-PARTEA_01-CAPITOLUL_02.md
|   |   ...
|   |
|   +-- drawings
|   |   +-- partea_01
|   |       +-- capitolul_01
|   |           |   fig_0001.svg
|   |           |   ...
|   |
|   +-- equations
|   |   +-- partea_01
|   |       +-- capitolul_01
|   |           |   equation_01.svg
|   |           |   equation_02.svg
|   |           |   ...
|   |
|   +-- images
|       +-- partea_01
|           +-- capitolul_01
|               |   fig_0004.png
|               |   ...
|
|
+-- src
```

# Indicații de editare

## Textul

Textul se modifică în [output/DOCUMENT-PARTEA_xx-CAPITOLUL_yy.md] unde:

- xx - partea X
- yy - capitol YY

### Utilizarea unui serviciu OCR

Puteți utiliza un serviciu de recunoaștere optică a textului. Sunt nenumărate variante free online.
Un exemplu poate fi https://<i></i>newocr<i></i>.com. Dacă doriți să folosiți acest serviciu, am creat un scurt tutorial (68s) fără pretenții ultra academice: 

[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/Ev1yZ7sI7Ww/0.jpg)](https://www.youtube.com/watch?v=Ev1yZ7sI7Ww) 

### Formatare exponenți

Pentru inserții de text care reprezintă cazuri izolate cu exponenți, puteri, indici superiori sau alte situații asemănătoare, în care nu este necesară o ecuație distinctă, se va folosi marcatorul **```<sup>```**.

Exemplu:

Energia sistemului este E = mc<sup>2</sup>

```
Energia sistemului este E = mc<sup>2</sup>
```

### Formatare indici inferiori

Pentru inserții de text care reprezintă cazuri izolate cu indici inferiori sau alte situații asemănătoare, în care nu este necesară o ecuație distinctă, se va folosi marcatorul **```<sub>```**.

Exemplu:

Dioxidul de carbon se notează CO<sub>2</sub>

```
Dioxidul de carbon se notează CO<sub>2</sub>
```


## Ecuații

Ecuațiile vor fi definite în format svg. Pentru generarea acestora se va folosi serviciul online https://www.codecogs.com/latex/eqneditor.php. Un scurt tutorial (58s) este prezentat mai jos:

[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/YiM2-50swfs/0.jpg)](https://www.youtube.com/watch?v=YiM2-50swfs) 

La inserarea ecuațiilor formatul Markdown este următorul:

```
![MICROMPERUL(\mu A)=\frac{1}{1000000}A](equations/partea_01/capitolul_01/equation_03.svg)
```

![MICROMPERUL(\mu A)=\frac{1}{1000000}A](https://github.com/matei-tm/manualul-radioamatorului/blob/master/output/equations/partea_01/capitolul_01/equation_03.svg)

## Reprezentări 2D (grafice, diagrame, scheme etc.)

[todo]

## Reprezentări 3D (ansambluri, subansambluri, repere etc.)

[todo]

## Imagini foto sau desene cu conținut non-vectorizabil

[todo]

# Evoluție proiect

Conținutul subcapitolelor se poate dezvolta simultan.

## Redesenare diagrame/scheme

Pentru început vom prelua imaginile în format bitmap din scanări. În final imaginile bitmap vor fi refăcute în format vectorial svg.