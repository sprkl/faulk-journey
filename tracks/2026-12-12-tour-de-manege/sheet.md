# Tour de manège

Instrumental chantant et enjoué, 116 bpm, Sol majeur, 80 mesures de 4/4 (2 min 46). Un rondo : le refrain A revient trois fois avec les mêmes notes, et rapporte quelque chose de chaque couplet qu'il vient de quitter. B part en Mi♭ majeur, sans batterie, avec une nappe et une cloche ; C reste sans basse, sur un accord qui grimpe par degrés et des coups toutes les trois doubles croches contre la grosse caisse à la noire. Le dernier A a la nappe et la cloche de B, le charley de C, puis l'accroche reste seule.

## Brief et contraintes

Form: F10 Rondo (A B A C A)

Profil : aucun

- **Brief** : passage du 2026-12-12, sans profil de style, forme imposée par le brief (**F10**, 80 mesures) ; rester en 4/4 (#1167) ; copies liées et indépendantes pour les trois A ; chaque lead doit se fondre dans le morceau (`mix.md` › Levels).
- **Tempo** : 116 bpm, allant, grosse caisse syncopée (pas sur tous les temps) pour que C, à la noire, sonne plus raide.
- **Tonalité** : Sol majeur (A, mesures 1–16, 25–40, 49–80) ; **Mi♭ majeur** pour B (17–24), une tierce majeure plus bas, avec Sol en note commune ; C (41–48) en La dorien, les mêmes notes que Sol majeur vues depuis le deuxième degré.
- **Palette** (cinq rôles, sept pistes) : pouls (boîte à rythmes : grosse caisse et clap) ; charley sur sa piste ; basse ronde ; accords pincés (dent de scie derrière un passe-bas) ; accroche (carré derrière un passe-bas), le lead de A ; cloche (sinus), le lead de B puis le contre-chant du dernier A ; nappe (dent de scie lente, large), le son de B.
- **Longueur** : 80 mesures.
- **Contraintes** :
  1. **Les notes de A ne changent jamais** : accroche, basse et accords de A sont les mêmes clips aux trois retours (copies liées) ; seuls le registre, le doublage et les parties empruntées changent.
  2. **Chaque couplet possède une chose que A n'a pas, et A la lui prend au retour** : la nappe et la cloche pour B, le charley en trois doubles croches pour C.
  3. **C n'a qu'un accord** : une seule disposition (fondamentale, tierce, septième) montée par degrés de la gamme, La m7 – Si m7 – Do maj7 – Ré 7, frappée toutes les trois doubles croches ; pas de basse.
- **Hypothèses** : pas de voix, pas d'échantillons ; sons d'usine de Faulk tordus (Oscillator, Drums, Filter, Echo, Reverb, Bloom, Compressor, Ceiling).

## Boucle de départ

L'accroche d'abord : huit mesures, une montée par paliers sur les quatre accords, un seul sommet (Si5, mesure 7).

```pattern notes "Accroche" bars=8 grid=8 octave=5 key="G major" role=hook
B4 - D5 - G5 - D5 E5 | - - D5 - B4 - . . | G4 - B4 - E5 - B4 D5 | - - B4 - G4 - . . | E5 - G5 - A5 - G5 E5 | - - G5 - E5 - . . | F#5 - A5 - B5 - A5 F#5 | - - D5 - - - . .
```

Le même geste quatre fois (un arpège qui monte, une note voisine, une retombée), chaque fois un cran plus haut, puis un soupir : c'est le soupir qui laissera la place à la cloche.

```pattern drums "Beat A" bars=1 grid=16
Kick  |x.....x...x.....|
Clap  |....x.......x...|
```

La grosse caisse sur le premier temps, le « et » du deux et le « et » du trois : elle ne marque pas tous les temps, C le fera.

```pattern drums "Hat A" bars=1 grid=16
CHat  |x.xox.xox.xox.xo|
```

```pattern notes "Basse A" bars=8 grid=8 octave=2 key="G major" role=bass
G2 . . G2 . . D3 . | G2 . . G2 . B2 D3 . | E2 . . E2 . . B2 . | E2 . . E2 . G2 B2 . | C2 . . C2 . . G2 . | C2 . . C2 . E2 G2 . | D2 . . D2 . . A2 . | D2 . . D2 . F#2 A2 D3
```

Cycle de A : Sol – Mi m – Do – Ré, deux mesures chacun. La basse joue la fondamentale avec la grosse caisse, puis la quinte ; la deuxième mesure de chaque accord ajoute la tierce.

```pattern notes "Accords A" bars=8 grid=8 octave=4 key="G major" role=chords
. B3+D4+G4 . B3+D4+G4 . . B3+D4+G4 . | . B3+D4+G4 . B3+D4+G4 . . B3+D4+G4 . | . B3+E4+G4 . B3+E4+G4 . . B3+E4+G4 . | . B3+E4+G4 . B3+E4+G4 . . B3+E4+G4 . | . C4+E4+G4 . C4+E4+G4 . . C4+E4+G4 . | . C4+E4+G4 . C4+E4+G4 . . C4+E4+G4 . | . A3+D4+G4 . A3+D4+G4 . . A3+D4+G4 . | . A3+D4+F#4 . A3+D4+F#4 . . A3+D4+F#4 .
```

Des accords pincés sur les contretemps, le Sol4 tenu en haut jusqu'à la dernière mesure (Ré sus4 puis Ré).

## Variations

```pattern notes "Accroche haute" bars=8 grid=8 octave=6 key="G major" role=hook
B5 - D6 - G6 - D6 E6 | - - D6 - B5 - . . | G5 - B5 - E6 - B5 D6 | - - B5 - G5 - . . | E6 - G6 - A6 - G6 E6 | - - G6 - E6 - . . | F#6 - A6 - B6 - A6 F#6 | - - D6 - - - . .
```

Génération 1 (registre) : l'accroche une octave plus haut pour le deuxième A, sans une note changée.

```pattern notes "Nappe B" bars=8 grid=1 octave=3 key="Eb major" role=pad
Eb3+G3+Bb3+D4 - Eb3+G3+Bb3+C4 - Eb3+G3+Ab3+C4 - D3+G3+A3+C4 D3+F#3+A3+C4
```

Génération 2 (harmonie et son) : le cycle de B, Mi♭ maj7 – Do m7 – La♭ maj7 – Ré 7 sus4 – Ré 7. Mi♭ et Sol ne bougent pas pendant six mesures. Les deux dernières mesures sortent de la tonalité exprès (La bécarre, Fa♯) : Ré 7 est la dominante de Sol, la porte du retour.

```pattern notes "Basse B" bars=8 grid=1 octave=2 key="Eb major" role=bass
Eb2 - C2 - Ab1 - D2 -
```

```pattern notes "Cloche B" bars=8 grid=4 octave=5 key="Eb major" role=melody
G5 - - Bb5 | - - Ab5 G5 | Eb5 - - G5 | - - F5 Eb5 | C5 - - Eb5 | - - G5 Ab5 | G5 - - - | F#5 - - .
```

Génération 3 (mélodie) : le chant de B part du Sol, la note commune, et y revient à chaque accord ; le Fa♯ final (hors tonalité, voulu) est la sensible qui ramène Sol majeur.

```pattern drums "Beat levée" bars=1 grid=16
Clap  |............o.xX|
```

Génération 4 (rythme) : la seule percussion de B, sur le dernier temps de la mesure 24.

```pattern notes "Nappe A" bars=8 grid=1 octave=4 key="G major" role=pad
B3+D4+A4 - B3+D4+G4 - B3+E4+G4 - A3+D4+G4 A3+D4+F#4
```

Génération 5 (son) : la nappe de B revient sous A, sur les accords de A (Sol add9 sans fondamentale, Mi m7, Do maj7, Ré sus4, Ré).

```pattern drums "Beat fill" bars=1 grid=16
Kick  |x.....x.........|
Clap  |....x...o.o.xxxX|
```

```pattern drums "Beat C" bars=1 grid=16
Kick  |x...x...x...x...|
```

```pattern drums "Hat 3" bars=3 grid=16
CHat  |x..x..x..x..x..x|..x..x..x..x..x.|.x..x..x..x..x..|
```

Génération 6 (rythme) : trois contre quatre. Le charley frappe toutes les trois doubles croches et ne retombe sur le premier temps qu'au bout de trois mesures ; la grosse caisse, pour une fois, marque les quatre temps.

```pattern notes "Stabs C" bars=8 grid=16 octave=4 key="A dorian" role=chords
A3+C4+G4 . . A3+C4+G4 . . A3+C4+G4 . . A3+C4+G4 . . A3+C4+G4 . . A3+C4+G4 | . . A3+C4+G4 . . A3+C4+G4 . . A3+C4+G4 . . A3+C4+G4 . . A3+C4+G4 . | B3+D4+A4 . . B3+D4+A4 . . B3+D4+A4 . . B3+D4+A4 . . B3+D4+A4 . . B3+D4+A4 | . . B3+D4+A4 . . B3+D4+A4 . . B3+D4+A4 . . B3+D4+A4 . . B3+D4+A4 . | C4+E4+B4 . . C4+E4+B4 . . C4+E4+B4 . . C4+E4+B4 . . C4+E4+B4 . . C4+E4+B4 | . . C4+E4+B4 . . C4+E4+B4 . . C4+E4+B4 . . C4+E4+B4 . . C4+E4+B4 . | D4+F#4+C5 . . D4+F#4+C5 . . D4+F#4+C5 . . D4+F#4+C5 . . D4+F#4+C5 . . D4+F#4+C5 | . . D4+F#4+C5 . . D4+F#4+C5 . . D4+F#4+C5 . . D4+F#4+C5 . . D4+F#4+C5 .
```

Génération 7 (harmonie) : l'accord unique de C, monté d'un degré toutes les deux mesures. Onze coups par accord, le compte repart à chaque changement.

```pattern notes "Cloche contre" bars=8 grid=4 octave=5 key="G major" role=melody
. . . . | . G5 A5 B5 | . . . . | . E5 F#5 G5 | . . . . | . C6 B5 A5 | . . . . | . A5 G5 F#5
```

Génération 8 (forme) : la cloche de B répond à l'accroche dans ses soupirs, une mesure sur deux, au-dessus d'elle ; un seul sommet (Do6, mesure 6).

```pattern notes "Accroche double" bars=8 grid=8 octave=5 key="G major" role=chords
B4+B5 - D5+D6 - G5+G6 - D5+D6 E5+E6 | - - D5+D6 - B4+B5 - . . | G4+G5 - B4+B5 - E5+E6 - B4+B5 D5+D6 | - - B4+B5 - G4+G5 - . . | E5+E6 - G5+G6 - A5+A6 - G5+G6 E5+E6 | - - G5+G6 - E5+E6 - . . | F#5+F#6 - A5+A6 - B5+B6 - A5+A6 F#5+F#6 | - - D5+D6 - - - . .
```

Génération 9 (registre) : les deux octaves ensemble pour le dernier tour de A.

```pattern notes "Accroche coda" bars=8 grid=8 octave=5 key="G major" role=hook
B4 - D5 - G5 - D5 E5 | - - D5 - B4 - . . | G4 - B4 - E5 - B4 D5 | - - B4 - G4 - . . | E5 - G5 - A5 - G5 E5 | - - G5 - E5 - . . | F#5 - A5 - B5 - A5 F#5 | G5 - - - - - - -
```

Génération 10 (fin) : une seule note changée. La dernière mesure ne retombe plus sur Ré, elle monte d'un demi-ton vers Sol et le tient : le manège s'arrête sur la tonique.

## Arrangement

Form: F10 Rondo (A B A C A)

```arrangement tempo=116
section A1   1-16  : Accroche, Accords A, Basse A [to=16.3], Hat A, Beat A [from=5 to=16.3]
section B    17-24 : Nappe B, Cloche B, Basse B, Beat levée [from=24]
section A2   25-40 : Accroche haute, Accords A [from=33], Nappe A [from=33], Basse A, Hat A, Beat A [to=40], Beat fill [from=40]
section C    41-48 : Stabs C [to=48], Beat C [to=48], Hat 3
section A3   49-72 : Accroche [to=65], Accroche double [from=65], Cloche contre [from=57], Accords A, Nappe A, Basse A [to=72.3], Hat 3, Beat A [to=72.3]
section Coda 73-80 : Accroche coda
```

Cycles d'accords : A, Sol – Mi m – Do – Ré (deux mesures chacun, Sol majeur) ; B, Mi♭ maj7 – Do m7 – La♭ maj7 – Ré 7 sus4 – Ré 7 (Mi♭ majeur, puis la dominante de Sol) ; C, La m7 – Si m7 – Do maj7 – Ré 7 (La dorien, un accord monté par degrés).

Coutures :
- 16 → 17 : la batterie et la basse s'arrêtent au troisième temps de 16 ; l'accroche finit seule avec le charley et les accords, puis tout change (tonalité, sons).
- 24 → 25 : la levée de clap sur le quatrième temps de 24, sous le Fa♯ de la cloche (anticipation).
- 40 → 41 : le roulement de clap de la mesure 40.
- 48 → 49 : les coups d'accords et la grosse caisse se taisent toute la mesure 48, le charley en trois reste seul (hésitation), puis A revient entier.
- 72 → 73 : la batterie et la basse s'arrêtent au troisième temps de 72, comme à la mesure 16 : les deux sorties de A riment.

Événements uniques :
1. Mesure 5 : la batterie entre après quatre mesures d'accroche sans elle.
2. Mesure 16, temps 3 : batterie et basse coupées.
3. Mesure 24, temps 4 : la levée de clap, seule percussion de B.
4. Mesure 48 (structurel) : une mesure où il ne reste que le charley de C, à contretemps de tout ; ni accord, ni basse, ni grosse caisse.
5. Mesure 65 : l'accroche doublée à l'octave.
6. Mesure 80 : le Sol tenu, la seule fois où l'accroche finit sur la tonique.

## Automation

```automation "Accroche filtre" part="Accroche" param=cutoff
1.1 64 step, 25.1 80 step, 41.1 64 step, 49.1 64 ease-in, 64.4 80 step, 73.1 80 ease-out, 80.1 54
```

La fréquence de coupure du passe-bas de l'accroche : 900 Hz dans le premier A, un cran à 1,8 kHz pour l'accroche à l'octave (ses fondamentales montent à 2 kHz), retour à 900 Hz, puis une ouverture lente puis rapide de 900 Hz à 1,8 kHz sur les seize premières mesures du dernier A (une octave tout juste : pas de baisse de volume pour la compenser, à vérifier sur le rendu), et une fermeture rapide puis lente vers 600 Hz dans la coda.

```automation "Stabs filtre" part="Stabs C" param=cutoff curve=ease-in
41.1 56, 47.4 100 step, 49.1 70
```

Le passe-bas des accords s'ouvre pendant C (700 Hz à 4 kHz) : la tension monte avec l'accord, puis retombe d'un coup pour A.

```automation "Nappe volume" part="Nappe B" param=volume
17.1 84 ease-in, 24.4 100 step, 33.1 76
```

La nappe enfle pendant B (de −14 à −10 dB) et reste en retrait sous A (−16 dB).

```automation "Cloche volume" part="Cloche B" param=volume curve=step
17.1 100, 57.1 104
```

La cloche mène B (−8 dB), puis répond à l'accroche dans le dernier A, 1 dB plus haut (−7 dB, 1 dB sous la basse) : c'est un sinus aux notes brèves sous un groove complet, et à −11 dB (le premier réglage, 3 dB plus bas qu'en B) elle se lisait enterrée, 0,4 à 0,5 dB.

```automation "Accroche volume" part="Accroche" param=volume curve=step
1.1 96, 57.1 100, 65.1 96
```

Ajouté après le premier rendu : l'accroche monte de 1 dB (−10 à −9 dB) pendant les huit mesures où la cloche lui répond et où son filtre finit de s'ouvrir (57–64) ; sans cela elle s'y lisait à 0,9 dB. Elle revient à −10 dB quand elle est doublée à l'octave (65).

## Notes de finition

- **Sons** : batterie Drums ; basse Round Bass ; accords Glass Pluck passé en dent de scie derrière un passe-bas ; accroche Square Lead derrière un passe-bas ; cloche sinus, déclin long, maintien 60 % ; nappe Soft Pad, attaque 300 ms.
- **Pièce commune** : accords, accroche et cloche partagent la même Reverb (taille 40 %, amortissement 50 %) ; la nappe a la sienne, plus grande.

```
Mix: Batterie: −10 dB, C, devant (pas de Reverb), pas de largeur, 40–100 Hz et claquement
Mix: Charley: −18 dB, L25 (piste Drums à part), devant, pas de largeur, au-dessus de 5 kHz
Mix: Basse: −6 dB, C, devant (pas de Reverb), pas de largeur, 40–250 Hz
Mix: Accords: −12 dB, R20, milieu (Reverb taille 0,4 amortissement 0,5 mélange 0,2, Filter passe-bas 1,2 kHz, ouvert de 700 Hz à 4 kHz mesures 41–47), pas de largeur, 200 Hz–3 kHz
Mix: Accroche: −10 dB (−9 dB mesures 57–64), C, bord avant de la pièce (Reverb taille 0,4 amortissement 0,5 mélange 0,2 pré-délai 0,04, Echo 1/8 pointé retour 0,25 mélange 0,15, Filter passe-bas 900 Hz), coupure 900 Hz à 1,8 kHz mesures 49–64 (une octave, sans baisse de volume), 1,8 kHz en palier pour l'accroche à l'octave (25–40), pas de largeur, 500 Hz–4 kHz
Mix: Cloche: −8 dB en B, −7 dB à partir de 57, C, bord avant de la pièce (Reverb taille 0,4 amortissement 0,5 mélange 0,25 pré-délai 0,04), pas de largeur, 500 Hz–2 kHz
Mix: Nappe: −14 à −10 dB en B, −16 dB sous A, C, fond (Reverb taille 0,8 amortissement 0,7 mélange 0,45), Bloom ensemble phase stéréo 150 mélange 0,45 tonalité 300 Hz, 250 Hz–3 kHz
Master: Compressor seuil −12 dB ratio 2 compensation 10 dB, puis Ceiling −0,3 dB
Contrôle mono : 1, 3 et 4 à la lecture ; 2 sans objet (pas de paire en miroir)
Lead check: Accroche, filtre fermé, mesures 9–16 : −16,45 dBFS RMS, −18,00 sans le lead : 1,55 dB
Lead check: Accroche à l'octave (coupure 1,8 kHz), mesures 25–32 : −16,68 / −18,24 : 1,57 dB ; mesures 33–40 (section la plus dense de A2) : −16,25 / −17,61 : 1,36 dB
Lead check: Accroche, début de l'ouverture, mesures 49–56 : −16,21 / −17,58 : 1,37 dB
Lead check: Accroche, fin de l'ouverture, mesures 61–64 : −15,52 / −16,64 : 1,12 dB (0,91 dB avant la montée de 1 dB du volume ; 57–60 : 1,13 dB)
Lead check: Accroche doublée à l'octave, mesures 65–72 (section la plus dense) : −15,11 / −16,94 : 1,83 dB
Lead check: Accroche, mesures 1–4 (sans batterie) : 2,25 dB ; coda 73–80 : elle est seule, l'écart (17 dB) n'a pas de sens
Lead check: Cloche, B, mesures 17–24 : −17,74 / −19,41 : 1,67 dB
Lead check: Cloche en contre-chant, sur ses mesures (58, 60, 62, 64) : −15,11 / −16,27 : 1,15 dB ; (66, 68, 70, 72) : −14,90 / −15,95 : 1,05 dB ; sur toute la section 57–72, silences compris : 0,58 dB
```

- **Humanisation** : aucune ; le charley de A a ses doubles croches fantômes.
- **Laissé à l'oreille** : l'équilibre de la nappe sous A, la longueur de l'écho de la coda, la coda elle-même (6 à 8 dB sous le reste : l'accroche y est seule), la mesure 48 (le charley seul, −35 dBFS RMS).
- **Gauche / droite** : le morceau entier à 0,10 dB ; B penche de 0,7 dB à gauche (la cloche seule, Reverb à 25 % : 1,7 dB sur les huit mesures, jusqu'à 5,5 dB sur une note tenue ; la nappe, Reverb à 45 % et Bloom : 0,35 dB) : #1162, pas compensé (le côté change avec la note).
- **Prochaine version** : C dans une vraie mesure à trois temps quand la notation le permettra.

## Vérification

Sortie de `sheet_tool.py check fiche-tour-de-manege.md` :

```
[notes] 'Accroche'  bars=8 grid=8 notes=27
  OK     all 27 notes are in G major
  INFO   contour: range 16 semitones, highest note occurs 1x, steps 7 / leaps 19, up 46 / down 43 semitones, 3.4 notes per bar

[drums] 'Beat A'  bars=1 grid=16 notes=5

[drums] 'Hat A'  bars=1 grid=16 notes=12
  NOTE   no kick in this pattern: fine if another part carries the pulse

[notes] 'Basse A'  bars=8 grid=8 notes=29
  OK     all 29 notes are in G major
  INFO   contour: range 14 semitones, highest note occurs 3x, steps 0 / leaps 20, up 61 / down 54 semitones, 3.6 notes per bar
  INFO   contour: all steps or all leaps; strong lines balance the two

[notes] 'Accords A'  bars=8 grid=8 notes=72
  OK     all 72 notes are in G major

[notes] 'Accroche haute'  bars=8 grid=8 notes=27
  OK     all 27 notes are in G major
  INFO   contour: range 16 semitones, highest note occurs 1x, steps 7 / leaps 19, up 46 / down 43 semitones, 3.4 notes per bar

[notes] 'Nappe B'  bars=8 grid=1 notes=20
  WARN   3 note(s) outside Eb major: A3 at bar 7 beat 1, F#3 at bar 8 beat 1, A3 at bar 8 beat 1. Keep each one only if it is a decision.

[notes] 'Basse B'  bars=8 grid=1 notes=4
  OK     all 4 notes are in Eb major
  INFO   contour: range 7 semitones, highest note occurs 1x, steps 0 / leaps 3, up 6 / down 7 semitones, 0.5 notes per bar
  INFO   contour: all steps or all leaps; strong lines balance the two

[notes] 'Cloche B'  bars=8 grid=4 notes=14
  WARN   1 note(s) outside Eb major: F#5 at bar 8 beat 1. Keep each one only if it is a decision.
  INFO   contour: range 10 semitones, highest note occurs 1x, steps 7 / leaps 6, up 15 / down 16 semitones, 1.8 notes per bar

[drums] 'Beat levée'  bars=1 grid=16 notes=3
  NOTE   no kick in this pattern: fine if another part carries the pulse

[notes] 'Nappe A'  bars=8 grid=1 notes=15
  OK     all 15 notes are in G major

[drums] 'Beat fill'  bars=1 grid=16 notes=9

[drums] 'Beat C'  bars=1 grid=16 notes=4

[drums] 'Hat 3'  bars=3 grid=16 notes=16
  NOTE   no kick in this pattern: fine if another part carries the pulse

[notes] 'Stabs C'  bars=8 grid=16 notes=132
  OK     all 132 notes are in A dorian

[notes] 'Cloche contre'  bars=8 grid=4 notes=12
  OK     all 12 notes are in G major
  INFO   contour: range 8 semitones, highest note occurs 1x, steps 8 / leaps 2, up 12 / down 13 semitones, 1.5 notes per bar

[notes] 'Accroche double'  bars=8 grid=8 notes=54
  OK     all 54 notes are in G major

[notes] 'Accroche coda'  bars=8 grid=8 notes=27
  OK     all 27 notes are in G major
  INFO   contour: range 16 semitones, highest note occurs 1x, steps 8 / leaps 18, up 47 / down 39 semitones, 3.4 notes per bar

[arrangement] tempo=116
  A1             bars   1-16  (16) 5 parts
                 edits: Basse A [to=16.3]; Beat A [from=5 to=16.3]
  B              bars  17-24  ( 8) 4 parts
                 edits: Beat levée [from=24]
  A2             bars  25-40  (16) 7 parts
                 edits: Accords A [from=33]; Nappe A [from=33]; Beat A [to=40]; Beat fill [from=40]
  C              bars  41-48  ( 8) 3 parts
                 edits: Stabs C [to=48]; Beat C [to=48]
  A3             bars  49-72  (24) 8 parts
                 edits: Accroche [to=65]; Accroche double [from=65]; Cloche contre [from=57]; Basse A [to=72.3]; Beat A [to=72.3]
  Coda           bars  73-80  ( 8) 1 parts
  total 80 bars

[automation] 'Accroche filtre'  part='Accroche' cc=74 (cutoff) curve=linear points=7

[automation] 'Stabs filtre'  part='Stabs C' cc=74 (cutoff) curve=ease-in points=3

[automation] 'Nappe volume'  part='Nappe B' cc=7 (volume) curve=linear points=3

[automation] 'Cloche volume'  part='Cloche B' cc=7 (volume) curve=step points=2

[automation] 'Accroche volume'  part='Accroche' cc=7 (volume) curve=step points=3

RESULT ok
```
