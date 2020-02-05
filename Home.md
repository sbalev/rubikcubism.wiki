# Rubikcubisme

## Introduction

J'ai vu passer [ici](https://www.afp.com/fr/infos/3732/la-joconde-en-rubiks-cube-de-lartiste-invader-mise-aux-encheres-doc-1oh18v2) et [là](https://www.connaissancedesarts.com/art-contemporain/la-joconde-version-street-art-dinvader-en-vente-a-paris-11132126/) la news que la « Rubik Mona Lisa » de l'artiste [Invader](https://fr.wikipedia.org/wiki/Invader_(artiste)) sera mise en enchère le 23 février à Paris. J'adore l'idée du Rubikcubisme mais ce n'est pas dans mes moyens (prix estimé 120-150 K€). Je pourrais donc peut-être le copier ? Mais avant d'investir 4K€ en Rubik's cubes (ce qui n'est pas dans mes moyens non plus, mais plus facilement envisageable :wink:), j'ai décidé de produire une image pour voir si ça rend bien.

Les nombreux articles que j'ai lus disent que l'œuvre est composée de (près de) 330 Rubik's cubes. La Joconde de Leonardo fait 53 x 77 cm. En supposant qu'Invader a essayé d'avoir un format proche de l'original, faisons quelques calculs :

```
$ calc

; r=53/77
; sqrt(330*r)
	15.07125930846049582551
; 330/15
	22
```

On aurait donc 15 x 22 cubes ou 45 x 66 « pixels ». Si ce sont des cubes standard, le tableau doit mesurer environ 85 x 125 cm avec une densité de 1.33 dpi. Cool !

Première tâche, trouver une image de la Joconde en bonne résolution. Rapide recherche sur Google images, je tombe [ici](https://www.lequotidiendelart.com/articles/15526-la-joconde-d%C3%A9m%C3%A9nage.html). 1400 x 2052 pixels, magnifique ! Heureusement j'ai un écran 4K me permettant de voir l'image entier en 100%. Un petit passage par Gimp pour couper un peu les bords afin de passer à 1350 x 1980, soit 30*45 x 30*66 et c'est parti !


## Première tentative

Tout d'abord je dois réduire la taille de mon image à 45 x 66 pixels. Euh, pourquoi j'ai cherché une image de bonne résolution ? Au début je pensais séparer l'image en carrés 30 x 30 et calculer la couleur moyenne de chaque carrée, mais j'ai décidé de faire confiance à Processing qui fait peut-être la même chose mais en mieux :

```java
final int LISA_W = 45;
final int LISA_H = 66;
final int LISA_PSIZE = 30;

PImage lisa = loadImage("joconde1350x1980.jpg");
lisa.resize(LISA_W, LISA_H);
lisa.loadPixels();
```

Maintenant il ne reste qu'à agrandir les pixels  et les dessiner en carrés :

```java
lisa.loadPixels();
stroke(0);
int i = 0;
for (int y = 0; y < LISA_H; y++) {
  for (int x = 0; x < LISA_W; x++) {
    fill(lisa.pixels[i++]);
    rect(x * LISA_PSIZE, y * LISA_PSIZE, LISA_PSIZE, LISA_PSIZE, LISA_PSIZE / 6);
  }
}
```

Et voici le résultat :

![lisa01](lisa01.png)

Pas mal !
