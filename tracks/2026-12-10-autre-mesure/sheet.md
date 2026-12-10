# Autre mesure

Instrumental électronique sombre et chaud, lent, 88 bpm, Fa mineur dorien, 72 mesures (24 de 4/4, 24 de 6/8, 24 de 4/4 : 264 noires, 3 min 00). Un groove de trois parties en 4/4 ; au milieu, une visite en 6/8 dans le relatif majeur (La♭), la batterie réduite à un pouls, une cloche en valeurs longues ; puis le 4/4 revient, et la cellule de la cloche continue par-dessus en noires pointées avant que le cycle de deux accords ne s'ouvre en une grille descendante pour le sommet.

## Brief et contraintes

Form: F8 A B A' avec un B dans une autre mesure

Profil : morzak

- **Brief** : passage du 2026-12-10, profil de style **morzak**, forme imposée par le brief (F8, 72 mesures), B construit avec les changements de signature de Faulk ; un LFO calé sur « 1 mesure » doit traverser le changement de mesure ; chaque lead doit se fondre dans le morceau (`mix.md` › Levels).
- **Tempo** : 88 bpm (la famille lente du profil, lue telle quelle, pas comme la moitié de 176). A et A' en 4/4 ; B en **6/8**, la croche constante (une mesure de 6/8 = trois noires).
- **Tonalité** : Fa dorien (le Ré bécarre du Si♭ majeur) pour A ; La♭ majeur, le relatif, pour B ; Fa mineur naturel (Ré♭) pour la grille du sommet.
- **Palette** (six rôles, sept pistes) : pouls (boîte à rythmes : grosse caisse et clap) ; charley sur sa piste, présent d'un bout à l'autre ; basse (mono, dent de scie derrière un passe-bas) ; nappe (dent de scie lente, large, dont le filtre respire une fois par mesure) ; arpège (accords tenus arpégés par Cascade, son pincé) ; chant (carré derrière un passe-bas), lead de A et du sommet ; cloche (sinus), lead de B, dont la cellule revient en A'.
- **Longueur** : 72 mesures. Le profil vise 3 min 30 à 7 min : la longueur du brief l'emporte (écart noté).
- **Contraintes** :
  1. (profil, « Where the style is going » 2) **Une grille plus riche et plus rapide pour le dernier sommet seulement** : le cycle de deux accords (Fa m7 – Si♭, deux mesures chacun) tient tout A ; au sommet (57–68) il s'ouvre en Fa m – Mi♭ – Ré♭ – Do m, un accord par mesure, la basse descendant d'un degré par mesure.
  2. (profil, « Moves to try » 6) **Un arpège qui évolue par section** : croches sur une octave en A, six croches par mesure en B (le 6/8 s'entend d'abord là), doubles croches sur deux octaves au sommet, par deux couloirs en paliers (Division, Octaves).
  3. (la mienne) **La mesure est l'unité de souffle** : le filtre de la nappe fait un cycle par mesure, quelle que soit la mesure : quatre noires en A, trois en B ; rien d'autre ne dit le changement de mesure à la nappe.
- **Signature du profil** : l'accord qui change de tierce, une seule fois, à la mesure 56 : Si♭ majeur devient Si♭ mineur (le Ré de la basse devient Ré♭) et ouvre la porte de la grille descendante.
- **Hypothèses** : pas de voix, pas d'échantillons ; sons d'usine de Faulk tordus (Oscillator, Drums, Cascade, Filter, Echo, Reverb, Bloom, Compressor, Ceiling).
- **Écarts au profil** : durée (3 min au lieu de 3 min 30 au moins) ; la forme F8 n'est pas une des formes favorites du profil (brief) ; B a pour centre un accord majeur (La♭), le temps d'une visite : la tonalité du morceau reste Fa mineur.

## Catalogue d'attributs (profil morzak, adapté)

- **Tempo** : 88 bpm, famille lente.
- **Mode et harmonie** : Fa mineur, couleur dorienne (IV majeur) ; cycles de deux accords tenus par section ; ♭VII et ♭VI dans la grille du sommet ; un V majeur (Do) à la fin de B pour ramener Fa mineur.
- **Son** : peu de couches (six rôles), la basse domine, sons simples, peu de réverbération dans le grave.
- **Rythme** : croches et doubles croches droites, densité modérée, aucune relance de batterie.
- **Mélodie** : un chant qui se développe (énoncé, varié, étendu au sommet, réduit en sortie) et un arpège en cascade.
- **Forme** : un arc, le moment le plus dense tard (mesures 57–64, 79 à 89 %).
- **Mix** : grave dominant, peu de présence, facteur de crête de 11 à 16 dB.

## Boucle de départ

La basse d'abord (elle porte le morceau), puis le pouls.

```pattern notes "Basse A" bars=4 grid=8 octave=2 key="F dorian" role=bass
F1 . . F1 . . F2 . | F1 . . F1 . Eb2 . C2 | Bb1 . . Bb1 . . Bb1 . | Bb1 . . Bb1 . D2 . C2
```

Fa deux mesures, Si♭ deux mesures, en 3+3+2 ; le Ré bécarre de la quatrième mesure dit le dorien.

```pattern drums "Beat A" bars=1 grid=16
Kick  |x.....x...x.....|
Clap  |....x.......x...|
```

Un pouls lent et cassé : la grosse caisse sur le premier temps, puis sur les contretemps du deuxième et du troisième ; le clap sur deux et quatre.

```pattern drums "Hat A" bars=1 grid=16
CHat  |o.x.o.x.o.x.o.x.|
```

Le charley en croches, les contretemps accentués : l'élément aigu qui ne s'arrête pas.

```pattern notes "Nappe A" bars=4 grid=1 octave=3 key="F dorian" role=pad
Ab3+C4+Eb4 - Bb3+D4+F4 -
```

Fa m7 sans sa fondamentale, puis Si♭ majeur : les trois voix montent d'un degré ensemble.

## Variations

```pattern notes "Arp A" bars=4 grid=1 octave=3 key="F dorian" role=chords
Ab3+C4+Eb4 - Bb3+D4+F4 -
```

Génération 1 (son) : les accords de la nappe, tenus, sur la piste de l'arpège ; Cascade en fait l'arpège (montant, en croches, une octave). Les blocs « Arp » de cette fiche sont tous des accords tenus : ce que Cascade joue n'est pas noté.

```pattern notes "Chant A" bars=8 grid=8 octave=5 key="F dorian" role=lead
. . C5 - Eb5 - - F5 | - - - - Eb5 - C5 - | D5 - - - - F5 - - | D5 - - - - - . . | . . C5 - Eb5 - - G5 | - - - Ab5 - - G5 F5 | F5 - - D5 - - Bb4 - | C5 - - - - - - .
```

Génération 2 (mélodie) : le chant. Il entre après le temps, monte par la tierce et la quarte, touche son sommet (La♭5) une fois à la sixième mesure et se pose sur le Do, qui laisse le cycle ouvert.

```pattern notes "Chant A2" bars=8 grid=8 octave=5 key="F dorian" role=lead
. . C5 - Eb5 - - F5 | - - - - Eb5 - C5 - | D5 - - - - F5 - - | D5 - - - - - . . | . . C5 - Eb5 - - G5 | - - - Ab5 - - G5 F5 | F5 - - D5 - - C5 - | Eb5 - - - - - - -
```

Génération 3 (mélodie) : la seconde fois, la fin ne redescend pas : elle monte au Mi♭, la quinte de La♭, note commune qui ouvre la porte de B.

```pattern drums "Pouls 68" bars=3 grid=16
Kick  |x...........|x...........|x...........|x...........|
```

```pattern drums "Hat 68" bars=3 grid=16
CHat  |x.o.o.x.o.o.|x.o.o.x.o.o.|x.o.o.x.o.o.|x.o.o.x.o.o.|
```

Génération 4 (mesure) : B en 6/8. La fiche ne connaît que le 4/4 : trois mesures de 4/4 valent quatre mesures de 6/8, et les barres dessinées ici sont celles du 6/8. Le pouls est réduit à une grosse caisse par mesure ; le charley dit deux fois trois croches.

```pattern notes "Basse B" bars=6 grid=8 octave=2 key="Ab major" role=bass
Ab1 - - - - - | Ab1 - - Eb2 - - | C2 - - - - - | C2 - - G1 - - | Db2 - - - - - | Db2 - - Ab1 - - | Eb2 - - - - - | Eb2 - - Bb1 - -
```

```pattern notes "Nappe B" bars=6 grid=2 octave=3 key="Ab major" role=pad
Ab3+C4+Eb4 - - G3+C4+Eb4 - - Ab3+Db4+F4 - - G3+Bb3+Eb4 - -
```

```pattern notes "Arp B" bars=6 grid=2 octave=3 key="Ab major" role=chords
Ab3+C4+Eb4 - - G3+C4+Eb4 - - Ab3+Db4+F4 - - G3+Bb3+Eb4 - -
```

Génération 5 (harmonie) : le cycle de B dans le relatif, La♭ – Do m – Ré♭ – Mi♭, deux mesures de 6/8 par accord (huit mesures de 6/8 = six mesures de 4/4 à l'écriture). La basse tient des valeurs longues ; l'arpège, en croches, donne six notes par mesure.

```pattern notes "Cloche B" bars=6 grid=8 octave=5 key="Ab major" role=lead
Eb5 - - - - - | C5 - - Eb5 - - | G5 - - - - - | Eb5 - - - - - | F5 - - - - - | Ab5 - - F5 - - | G5 - - - - - | Bb4 - - - - -
```

Génération 6 (son, mélodie) : la cloche, lead de B, en valeurs longues (des blanches pointées et des noires pointées). Sa cellule : Mi♭ – Do – Mi♭ – Sol. Un sommet (La♭5) à la sixième mesure.

```pattern notes "Basse B2" bars=6 grid=8 octave=2 role=bass
Ab1 - - - - - | Ab1 - - Eb2 - - | C2 - - - - - | C2 - - G1 - - | Db2 - - - - - | Db2 - - Ab1 - - | C2 - - - - - | C2 - - E2 - -
```

```pattern notes "Nappe B2" bars=6 grid=2 octave=3 role=pad
Ab3+C4+Eb4 - - G3+C4+Eb4 - - Ab3+Db4+F4 - - G3+C4+E4 - -
```

```pattern notes "Arp B2" bars=6 grid=2 octave=3 role=chords
Ab3+C4+Eb4 - - G3+C4+Eb4 - - Ab3+Db4+F4 - - G3+C4+E4 - -
```

```pattern notes "Cloche B2" bars=6 grid=8 octave=5 role=lead
Eb5 - - - - - | C5 - - Eb5 - - | G5 - - - - - | Eb5 - - - - - | F5 - - - - - | Ab5 - - F5 - - | G5 - - - - - | E5 - - - - -
```

Génération 7 (harmonie) : le troisième tour de B finit sur Do majeur au lieu de Mi♭ : le V majeur de Fa mineur, avec son Mi bécarre (hors de La♭ : ces quatre blocs n'ont pas de `key=`, c'est voulu), qui ramène la tonalité de départ.

```pattern notes "Cloche cellule" bars=4 grid=8 octave=5 key="F dorian" role=hook
Eb5 - - C5 - - Eb5 - | - G5 - - - - - - | F5 - - D5 - - F5 - | - Bb5 - - - - - -
```

Génération 8 (rythme) : la cellule de B sur le groove de A, en noires pointées : le 6/8 continue contre le 4/4. Deuxième moitié un ton plus haut, sur le Si♭.

```pattern notes "Basse A bascule" bars=4 grid=8 octave=2 role=bass
F1 . . F1 . . F2 . | F1 . . F1 . Eb2 . C2 | Bb1 . . Bb1 . . Bb1 . | Bb1 . . Bb1 . Db2 . C2
```

```pattern notes "Nappe A bascule" bars=4 grid=1 octave=3 role=pad
Ab3+C4+Eb4 - Bb3+D4+F4 Bb3+Db4+F4
```

```pattern notes "Arp A bascule" bars=4 grid=1 octave=3 role=chords
Ab3+C4+Eb4 - Bb3+D4+F4 Bb3+Db4+F4
```

Génération 9 (harmonie) : la signature du profil. À la quatrième mesure le Si♭ majeur devient Si♭ mineur (Ré → Ré♭, à la nappe, à l'arpège et à la basse). Pas de `key=` : le Ré et le Ré♭ sont tous deux voulus.

```pattern notes "Basse grille" bars=4 grid=8 octave=2 key="F minor" role=bass
F1 . . F1 . . F2 . | Eb2 . . Eb2 . . Eb2 . | Db2 . . Db2 . . Db2 . | C2 . . C2 . G1 . C2
```

```pattern notes "Nappe grille" bars=4 grid=1 octave=3 key="F minor" role=pad
Ab3+C4+F4 G3+Bb3+Eb4 Ab3+Db4+F4 G3+C4+Eb4
```

```pattern notes "Arp grille" bars=4 grid=1 octave=3 key="F minor" role=chords
Ab3+C4+F4 G3+Bb3+Eb4 Ab3+Db4+F4 G3+C4+Eb4
```

Génération 10 (harmonie, forme) : la grille du sommet, i – ♭VII – ♭VI – v, un accord par mesure, la basse descend d'un degré par mesure.

```pattern notes "Chant sommet" bars=8 grid=8 octave=5 key="F minor" role=lead
C5 - - F5 - - Ab5 - | G5 - - - - Eb5 - - | F5 - - Ab5 - - F5 - | G5 - - - Eb5 - C5 - | C5 - - F5 - - Ab5 - | Bb5 - - - - G5 - - | Ab5 - - C6 - - Ab5 - | G5 - - - - - - -
```

Génération 11 (mélodie) : le chant étendu pour le sommet. Il prend le rythme en noires pointées de la cloche, part du même Do, et monte cette fois jusqu'au Do6 (une fois, septième mesure).

```pattern notes "Basse fin" bars=4 grid=8 octave=2 key="F minor" role=bass
F1 - - - - - - - | - - - - - - - - | . . . . . . . . | . . . . . . . .
```

```pattern notes "Nappe fin" bars=4 grid=1 octave=3 key="F minor" role=pad
Ab3+C4+F4 - - -
```

```pattern notes "Arp fin" bars=4 grid=1 octave=3 key="F minor" role=chords
Ab3+C4+F4 - . .
```

```pattern notes "Cloche fin" bars=4 grid=8 octave=5 key="F minor" role=hook
Eb5 - - C5 - - Eb5 - | - G5 - - - - - - | F5 - - - - - - - | - - - - - - - -
```

Génération 12 (forme) : la fin. Fa mineur tenu, la cellule de la cloche une dernière fois, qui se pose enfin sur le Fa.

## Arrangement

Form: F8 A B A' avec un B dans une autre mesure

La fiche compte en mesures de 4/4 : les 24 mesures de 6/8 de B (72 noires) y occupent 18 mesures, et le morceau 66. **Correspondance** : mesures réelles 1–24 = fiche 1–24 ; réelles 25–48 (6/8) = fiche 25–42 (quatre mesures réelles pour trois de la fiche) ; réelles 49–72 = fiche 43–66 (réelle − 6).

```arrangement tempo=88
section A1       1-8    : Beat A, Hat A [from=5], Basse A, Nappe A
section A2       9-16   : Beat A, Hat A, Basse A, Nappe A, Arp A, Chant A
section A3      17-24   : Beat A [to=24.3], Hat A, Basse A, Nappe A, Arp A, Chant A2
section B1      25-30   : Hat 68, Basse B, Nappe B, Arp B
section B2      31-36   : Pouls 68, Hat 68, Basse B, Nappe B, Arp B, Cloche B
section B3      37-42   : Pouls 68 [to=42.2], Hat 68, Basse B2, Nappe B2, Arp B2, Cloche B2
section Retour  43-46   : Beat A, Hat A, Basse A, Nappe A, Arp A, Cloche cellule
section Bascule 47-50   : Beat A, Hat A, Basse A bascule, Nappe A bascule, Arp A bascule, Cloche cellule
section Sommet  51-58   : Beat A, Hat A, Basse grille, Nappe grille, Arp grille, Chant sommet
section Retrait 59-62   : Hat A, Basse grille, Nappe grille, Arp grille, Chant sommet [to=61]
section Fin     63-66   : Basse fin, Nappe fin, Arp fin, Cloche fin
```

En mesures réelles : A1 1–8, A2 9–16, A3 17–24, B1 25–32, B2 33–40, B3 41–48, Retour 49–52, Bascule 53–56, Sommet 57–64, Retrait 65–68, Fin 69–72.

**Longueurs irrégulières, nommées** : B1, B2 et B3 font six mesures à l'écriture, soit huit mesures de 6/8 chacune (réelles 25–32, 33–40, 41–48) ; Retour, Bascule, Retrait et Fin font quatre mesures.

**Cycles d'accords**
- A (1–24) et Retour (49–52) : Fa m7 – Si♭, deux mesures chacun (dorien).
- B (25–48, 6/8) : La♭ – Do m – Ré♭ – Mi♭, deux mesures de 6/8 chacun ; le troisième tour finit sur Do majeur (47–48).
- Bascule (53–56) : Fa m7 (deux mesures) – Si♭ – Si♭ m.
- Sommet et Retrait (57–68) : Fa m – Mi♭ – Ré♭ – Do m, une mesure chacun.
- Fin (69–72) : Fa m.

**Arc** : trois parties (1–4), le charley (5), l'arpège et le chant (9–24), premier plateau → la visite : la batterie se tait deux temps avant, le 6/8 arrive sans grosse caisse (25–32), puis son pouls et la cloche (33–48) → le retour du 4/4 avec la cellule de la cloche (49–56) → la bascule (56) → le sommet (57–64 : la grille, l'arpège en doubles croches sur deux octaves, les filtres de la basse et du chant qui s'ouvrent) → la batterie sort (65), le chant ne laisse que sa première phrase → Fa mineur tenu (69–72).

**Coutures**
- 8 → 9 : aucune retouche, l'arpège et le chant entrent ensemble, le chant après le temps.
- 24 → 25 : la batterie s'arrête au troisième temps de 24 (`Beat A [to=24.3]`) ; le chant tient son Mi♭ par-dessus la barre.
- 32 → 33 : la grosse caisse du 6/8 et la cloche entrent ensemble.
- 48 → 49 : la grosse caisse se tait à la mesure 48 (`Pouls 68 [to=42.2]` à l'écriture), l'accord de Do majeur porte seul.
- 56 → 57 : la bascule de tierce à 56, puis les deux paliers de l'arpège et l'ouverture des filtres à 57.
- 64 → 65 : la batterie sort, l'arpège revient aux croches, le filtre de la basse se referme sur quatre mesures.
- 68 → 69 : tout s'arrête sauf la basse, la nappe, deux mesures d'arpège et la cloche.

**Événements uniques**
1. Mesure 25, **structurel** : le changement de mesure, 4/4 vers 6/8, croche constante.
2. Mesures 47–48 : l'accord de Do majeur, seul Mi bécarre du morceau ; la grosse caisse absente à 48.
3. Mesure 49 : le retour du 4/4, la cellule de la cloche en noires pointées contre lui.
4. Mesure 56 : Si♭ majeur devient Si♭ mineur (la signature du profil), une seule fois.
5. Mesure 57 : la grille descendante, l'arpège passe en doubles croches sur deux octaves.
6. Mesure 63 (septième du chant du sommet) : le Do6, la note la plus haute du morceau.

## Automation

Les positions sont celles de la fiche (mesures de 4/4) ; entre parenthèses, les mesures réelles de Faulk.

```automation "Chant coupure" part="Chant sommet" param=cutoff curve=ease-in
51.1 64, 58.4 84 step, 59.1 64
```

Le passe-bas du chant, 900 Hz à 1,8 kHz (réelles 57.1 à 64.4), lent puis rapide : l'ouverture est bornée à une octave, sans baisse de volume ; il retombe d'un coup à 65.

```automation "Basse coupure" part="Basse grille" param=cutoff curve=ease-in
51.1 50, 58.4 80 ease-out, 62.4 50
```

Le passe-bas de la basse, 400 à 900 Hz sur le sommet (réelles 57.1 à 64.4), puis il se referme sur le retrait (64.4 à 68.4), vite puis lentement.

```automation "Arp division" part="Arp grille" cc=20 curve=step
51.1 127, 59.1 64
```

La Division de Cascade, en paliers : 1/16 de 57 à 64, 1/8 ailleurs (réelles 57.1 et 65.1).

```automation "Arp octaves" part="Arp grille" cc=21 curve=step
51.1 127, 59.1 64
```

Les Octaves de Cascade, en paliers : 2 de 57 à 64, 1 ailleurs.

```automation "Nappe volume" part="Nappe B" param=volume curve=step
25.1 100, 31.1 90
```

Le volume de la nappe, en paliers : −9 dB quand elle porte le premier tour de B (réelles 25–32), −12 dB ailleurs ; et −8 dB sur l'accord final (réelle 69, hors de ce bloc : le couloir vise un autre motif).

```automation "Basse volume" part="Basse B" param=volume curve=step
25.1 88, 43.1 100
```

Ajouté après le premier rendu : le volume de la basse, en paliers, −8,5 dB pendant B (réelles 25–48), −6 dB ailleurs. Les notes tenues de la basse de B pesaient plus que le groove de A : sans ce couloir B sonnait plus fort que le sommet (−15,0 contre −16,1 dBFS RMS).

Hors notation (pas un contrôleur) : le Filter de la nappe a un **LFO calé sur « 1 mesure »** (sinus, profondeur une octave et demie) : un souffle par mesure, de quatre noires en A, de trois en B, qui repart à chaque barre.

## Notes de finition

**Sons**
- Basse : Round Bass passé en dent de scie, derrière un passe-bas à 400 Hz (couloir).
- Batterie : Drums d'usine. Charley : Drums sur sa piste.
- Nappe : Soft Pad, Filter passe-bas 1,2 kHz avec le LFO d'une mesure (sinus, 1,5 octave), Bloom Ensemble calé sur deux mesures (phase stéréo 150, tonalité 300 Hz), Reverb 35 %.
- Arp : Cascade (Montant, 1/8, Octaves 1) devant Glass Pluck passé en dent de scie, Filter passe-bas 1,5 kHz, Echo 1/8 pointée.
- Chant : Square Lead derrière un passe-bas à 900 Hz (couloir), Reverb de la même pièce que la nappe, Echo à la noire.
- Cloche : sinus, maintien 100 %, attaque 20 ms, relâchement 600 ms, Reverb de la même pièce.
- Master : Compressor −12 dB ratio 2, compensation 10 dB, puis Ceiling −0,3 dB.

**Mix**
- Mix Batterie : −10 dB, C, plan avant, étroit, 40–100 Hz et le clap.
- Mix Charley : −18 dB, L20, plan milieu, étroit, au-dessus de 5 kHz.
- Mix Basse : −6 dB (−8,5 pendant B, couloir en paliers), C, plan avant, sans réverbération, étroite, 40–250 Hz (Fa1 à Fa2).
- Mix Nappe : −12 dB (−9 de 25 à 32, −8 sur l'accord final), L35 (pour rattraper la Reverb, qui penche à droite : voir le contrôle mono), plan arrière (Reverb 35 %, taille 50 %), large (Bloom Ensemble), 200 Hz–1,2 kHz.
- Mix Arp : −13 dB, R30, plan milieu (Echo 20 %), étroit, 200 Hz–1,5 kHz.
- Mix Chant : −9 dB, C, bord avant de la pièce (Reverb de la pièce de la nappe à 20 %, pré-délai 40 ms, Echo 15 %), étroit, 500 Hz–2 kHz ; coupure 900 Hz à 1,8 kHz mesures 57–64, une octave, sans baisse de volume.
- Mix Cloche : −9,5 dB (−7 au départ : elle se lisait 2,5 à 2,9 dB), R38 (pour rattraper la Reverb, qui penche à gauche sur ses notes de B), bord avant de la pièce (Reverb à 25 %, pré-délai 40 ms), étroite, 450 Hz–1 kHz.

**Contrôle mono** : rien n'a été écouté ; les seules sources de largeur voulues sont le Bloom de la nappe et les panoramiques du charley (L20) et de l'arpège (R30). Lu sur les exports (`analyse-wav.txt`) : la Reverb à mélange partiel penche (#1162) : la cloche seule (sinus, Mélange 25 %) sort 1,8 dB plus fort à gauche sur 33–40, de +6,7 à −2,1 dB selon la note ; la nappe seule (Mélange 35 %) 1,3 à 2,5 dB plus fort à droite. Compensé au panoramique (cloche R38, nappe L35) : A à 0,2 dB près, B et le sommet à 0,1–0,2 dB, Retour et Bascule 0,7–0,8 dB à droite, Fin 1,5 dB à droite (un panoramique fixe ne rattrape pas un écart qui change avec la note).

**Lead check** (mesuré : export complet et export avec Chant et Cloche coupés ; ils ne jouent jamais ensemble) : Chant, filtre fermé, 9–16 : 1,83 dB ; 17–24 : 1,88 dB ; début de l'ouverture, 57–60 : 1,60 dB ; fin de l'ouverture, 61–64 : 1,37 dB ; restes sans batterie, 65–66 : 2,95 dB. Cloche, B, 33–40 : 1,82 dB ; 41–48 : 1,74 dB ; cellule sur le groove, 49–56 : 1,56 dB ; fin, 69–72 : 2,24 dB. Tout est dans la fourchette de 1 à 3 dB ; l'ouverture du filtre du chant est bornée à une octave, sans baisse de volume.

**Humanisation** : aucune ; les sons sont droits. Une seconde version pourrait balancer le charley de A (Swing en 1/16 sur des doubles croches fantômes).

**Laissé à l'oreille** : tout (rien n'a été écouté) ; en particulier la couture 24 → 25, le trois contre quatre de la cloche de 49 à 56, et le poids du Do majeur de 47–48.

**Une seconde version pourrait** : allonger la fin en une dissolution de huit mesures (le profil le demande, la forme de 72 mesures ne le laisse pas) ; donner à l'arpège de B des triolets ; faire entrer la basse de B une mesure plus tard.

**Écarts entre la fiche et Faulk** : la fiche compte B en mesures de 4/4 (18 mesures, 66 au total), Faulk en 6/8 (24 mesures, 72 au total) par deux changements de signature (6/8 à 25, 4/4 à 49) ; trois changements de tonalité posés dans Faulk (La♭ majeur à 25, Fa dorien à 49, Fa mineur naturel à 57) ; les clips de l'arpège sont les accords tenus de la nappe, collés sur sa piste, que Cascade arpège (ce qu'il joue n'est pas noté) ; la cloche et la nappe sont décalées au panoramique pour rattraper la Reverb (#1162) ; le Bloom de la nappe est calé sur deux mesures.

## Check

```
[notes] 'Basse A'  bars=4 grid=8 notes=14
  OK     all 14 notes are in F dorian
  INFO   contour: range 12 semitones, highest note occurs 1x, steps 2 / leaps 5, up 26 / down 19 semitones, 3.5 notes per bar

[drums] 'Beat A'  bars=1 grid=16 notes=5

[drums] 'Hat A'  bars=1 grid=16 notes=8
  NOTE   no kick in this pattern: fine if another part carries the pulse

[notes] 'Nappe A'  bars=4 grid=1 notes=6
  OK     all 6 notes are in F dorian

[notes] 'Arp A'  bars=4 grid=1 notes=6
  OK     all 6 notes are in F dorian

[notes] 'Chant A'  bars=8 grid=8 notes=18
  OK     all 18 notes are in F dorian
  INFO   contour: range 10 semitones, highest note occurs 1x, steps 8 / leaps 8, up 20 / down 20 semitones, 2.2 notes per bar

[notes] 'Chant A2'  bars=8 grid=8 notes=18
  OK     all 18 notes are in F dorian
  INFO   contour: range 8 semitones, highest note occurs 1x, steps 8 / leaps 8, up 21 / down 18 semitones, 2.2 notes per bar

[drums] 'Pouls 68'  bars=3 grid=16 notes=4

[drums] 'Hat 68'  bars=3 grid=16 notes=24
  NOTE   no kick in this pattern: fine if another part carries the pulse

[notes] 'Basse B'  bars=6 grid=8 notes=12
  OK     all 12 notes are in Ab major
  INFO   contour: range 8 semitones, highest note occurs 3x, steps 0 / leaps 7, up 20 / down 18 semitones, 2.0 notes per bar
  INFO   contour: all steps or all leaps; strong lines balance the two

[notes] 'Nappe B'  bars=6 grid=2 notes=12
  OK     all 12 notes are in Ab major

[notes] 'Arp B'  bars=6 grid=2 notes=12
  OK     all 12 notes are in Ab major

[notes] 'Cloche B'  bars=6 grid=8 notes=10
  OK     all 10 notes are in Ab major
  INFO   contour: range 10 semitones, highest note occurs 1x, steps 2 / leaps 7, up 14 / down 19 semitones, 1.7 notes per bar

[notes] 'Basse B2'  bars=6 grid=8 notes=12
  INFO   contour: range 9 semitones, highest note occurs 1x, steps 0 / leaps 7, up 21 / down 13 semitones, 2.0 notes per bar
  INFO   contour: all steps or all leaps; strong lines balance the two

[notes] 'Nappe B2'  bars=6 grid=2 notes=12

[notes] 'Arp B2'  bars=6 grid=2 notes=12

[notes] 'Cloche B2'  bars=6 grid=8 notes=10
  INFO   contour: range 8 semitones, highest note occurs 1x, steps 2 / leaps 7, up 14 / down 13 semitones, 1.7 notes per bar

[notes] 'Cloche cellule'  bars=4 grid=8 notes=8
  OK     all 8 notes are in F dorian
  INFO   contour: range 10 semitones, highest note occurs 1x, steps 1 / leaps 6, up 15 / down 8 semitones, 2.0 notes per bar

[notes] 'Basse A bascule'  bars=4 grid=8 notes=14
  INFO   contour: range 12 semitones, highest note occurs 1x, steps 2 / leaps 5, up 25 / down 18 semitones, 3.5 notes per bar

[notes] 'Nappe A bascule'  bars=4 grid=1 notes=9

[notes] 'Arp A bascule'  bars=4 grid=1 notes=9

[notes] 'Basse grille'  bars=4 grid=8 notes=13
  OK     all 13 notes are in F minor
  INFO   contour: range 12 semitones, highest note occurs 1x, steps 3 / leaps 3, up 17 / down 10 semitones, 3.2 notes per bar

[notes] 'Nappe grille'  bars=4 grid=1 notes=12
  OK     all 12 notes are in F minor

[notes] 'Arp grille'  bars=4 grid=1 notes=12
  OK     all 12 notes are in F minor

[notes] 'Chant sommet'  bars=8 grid=8 notes=20
  OK     all 20 notes are in F minor
  INFO   contour: range 12 semitones, highest note occurs 1x, steps 6 / leaps 12, up 30 / down 23 semitones, 2.5 notes per bar

[notes] 'Basse fin'  bars=4 grid=8 notes=1
  OK     all 1 notes are in F minor

[notes] 'Nappe fin'  bars=4 grid=1 notes=3
  OK     all 3 notes are in F minor

[notes] 'Arp fin'  bars=4 grid=1 notes=3
  OK     all 3 notes are in F minor

[notes] 'Cloche fin'  bars=4 grid=8 notes=5
  OK     all 5 notes are in F minor
  INFO   contour: range 7 semitones, highest note occurs 1x, steps 1 / leaps 3, up 7 / down 5 semitones, 1.2 notes per bar

[arrangement] tempo=88
  A1             bars   1-8   ( 8) 4 parts
                 edits: Hat A [from=5]
  A2             bars   9-16  ( 8) 6 parts
  A3             bars  17-24  ( 8) 6 parts
                 edits: Beat A [to=24.3]
  B1             bars  25-30  ( 6) 4 parts  <- length not a multiple of 4 bars
  B2             bars  31-36  ( 6) 6 parts  <- length not a multiple of 4 bars
  B3             bars  37-42  ( 6) 6 parts  <- length not a multiple of 4 bars
                 edits: Pouls 68 [to=42.2]
  Retour         bars  43-46  ( 4) 6 parts
  Bascule        bars  47-50  ( 4) 6 parts
  Sommet         bars  51-58  ( 8) 6 parts
  Retrait        bars  59-62  ( 4) 5 parts
                 edits: Chant sommet [to=61]
  Fin            bars  63-66  ( 4) 4 parts
  total 66 bars

[automation] 'Chant coupure'  part='Chant sommet' cc=74 (cutoff) curve=ease-in points=3

[automation] 'Basse coupure'  part='Basse grille' cc=74 (cutoff) curve=ease-in points=3

[automation] 'Arp division'  part='Arp grille' cc=20 (cc20) curve=step points=2

[automation] 'Arp octaves'  part='Arp grille' cc=21 (cc21) curve=step points=2

[automation] 'Nappe volume'  part='Nappe B' cc=7 (volume) curve=step points=2

[automation] 'Basse volume'  part='Basse B' cc=7 (volume) curve=step points=2

RESULT ok
```
