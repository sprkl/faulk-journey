# Balancelle

## Brief et contraintes

- **Brief** : un morceau songeur qui part d'un groove à quatre temps, s'assoit un moment sur une balancelle (une section entière en 6/8, dans le ton relatif, mélodie en notes longues), puis revient au groove en rapportant la mélodie de la visite. Pas de profil de style. Forme imposée **F8**, 72 mesures.
- **Tempo** : 104 bpm à la noire, d'un bout à l'autre ; en 6/8 la croche garde sa durée (une mesure de 6/8 = trois noires), le temps ressenti devient la noire pointée (69 à la minute).
- **Tonalité** : **Do mineur** (naturel) pour A (1–24) et A' (49–72) ; **Mi♭ majeur**, son relatif, pour B (25–48). Les deux tons ont les mêmes notes : c'est le centre qui bouge, pas l'armure.
- **Palette (rôles)** : pouls = grosse caisse, clap et charley sur une seule piste de boîte à rythmes ; basse = sub rond (triangle) ; harmonie rythmique et accroche de A = accords pincés (dent de scie derrière un passe-bas), le « Riff » ; harmonie de B = nappe chaude ; lead = le « Chant », une voix sinus aux notes longues.
- **Longueur** : 72 mesures : 24 de 4/4, 24 de 6/8, 24 de 4/4 (264 noires, 2 min 32).
- **Contraintes** :
  1. **A n'a jamais plus de trois parties** (riff, basse, batterie), et elles entrent une par une ;
  2. **la cellule du Chant garde son rythme** (noire pointée, noire pointée, longue) dans les deux mesures : en 6/8 elle remplit la mesure, en 4/4 elle devient un 3 + 3 + 2 posé sur le groove ;
  3. **un seul roulement** dans tout le morceau (mesure 64), et **une seule note au-dessus de Sol5** (La♭5, mesure 43).
- **Hypothèses** : pas de voix humaine, pas de source de bruit, pas de désaccord dans l'Oscillator ; tout se joue avec l'Oscillator et Drums.
- **Profil utilisé** : aucun.

Form: F8 A B A' with a B in another meter

## Boucle de départ

Le riff : trois accords pincés par mesure sur un 3 + 3 + 4 de doubles croches, puis deux reprises ; la dernière attaque de chaque mesure joue déjà l'accord de la mesure suivante (une anticipation écrite dans le motif). C'est la partie qui définit A, elle est écrite en premier. Do m7, La♭ maj7, Fa m7, Sol m7, sans fondamentale (la basse la porte).

```pattern notes "Riff A" bars=4 grid=16 octave=4 key="C minor" role=chords
Eb4+G4+Bb4 - . Eb4+G4+Bb4 - . Eb4+G4+Bb4 - - . Eb4+G4+Bb4 - . Eb4+G4+C5 - . |
Eb4+G4+C5 - . Eb4+G4+C5 - . Eb4+G4+C5 - - . Eb4+G4+C5 - . Eb4+Ab4+C5 - . |
Eb4+Ab4+C5 - . Eb4+Ab4+C5 - . Eb4+Ab4+C5 - - . Eb4+Ab4+C5 - . D4+F4+Bb4 - . |
D4+F4+Bb4 - . D4+F4+Bb4 - . D4+F4+Bb4 - - . D4+F4+Bb4 - . Eb4+G4+Bb4 - . |
```

La basse : la fondamentale sur le premier temps et sur la septième double croche (avec le troisième accord du riff), puis deux notes de l'accord en levée.

```pattern notes "Bass A" bars=4 grid=16 octave=2 key="C minor" role=bass
C - . . . . C . . . G . . . Bb . |
Ab1 - . . . . Ab1 . . . Eb . . . G . |
F1 - . . . . F1 . . . C . . . Eb . |
G1 - . . . . G1 . . . D . . . G1 Bb1 |
```

Le pouls : grosse caisse sur chaque temps, clap sur 2 et 4, charley sur les contretemps avec des fantômes sur les temps.

```pattern drums "Beat A" bars=1 grid=16
Kick  |x...x...x...x...|
Clap  |....x.......x...|
CHat  |o.x.o.x.o.x.o.xo|
```

## Variations

Génération 2, le seul roulement du morceau (mesure 64) : le charley se tait sur le dernier temps, grosse caisse et clap se serrent.

```pattern drums "Beat A fill" bars=1 grid=16
Kick  |x...x...x...x.x.|
Clap  |....x.......x.xx|
CHat  |o.x.o.x.o.x.....|
```

Génération 3, la batterie réduite à un pouls en 6/8 : une grosse caisse par mesure, le charley sur les croches 3, 4 et 6 (le balancement).

```pattern drums "Pulse B" bars=1 meter=6/8
Kick  |x...........|
CHat  |....o.x...o.|
```

Génération 4, le même pouls avec un clap doux sur le second temps pointé, et le charley sur 2, 3, 5, 6.

```pattern drums "Pulse B2" bars=1 meter=6/8
Kick  |x...........|
Clap  |......o.....|
CHat  |..o.o...o.o.|
```

Génération 5, l'harmonie passe au relatif et aux notes tenues : Mi♭ maj7, Do m7, La♭ maj7, Si♭ sus4, deux mesures de 6/8 chacun, les voix bougent d'un degré au plus.

```pattern notes "Pad B" bars=8 grid=6 meter=6/8 octave=3 key="Eb major" role=pad
G3+Bb3+D4 - - - - - | - - - - - - | G3+Bb3+Eb4 - - - - - | - - - - - - |
G3+C4+Eb4 - - - - - | - - - - - - | F3+Bb3+Eb4 - - - - - | - - - - - - |
```

Génération 6, le troisième passage de B change d'ordre et prépare le retour : La♭ maj7, Fa m7, Do m7, puis Sol sus4 et une quinte à vide qui s'arrête au milieu de la mesure 48.

```pattern notes "Pad B2" bars=8 grid=6 meter=6/8 octave=3 key="Eb major" role=pad
G3+C4+Eb4 - - - - - | - - - - - - | Ab3+C4+Eb4 - - - - - | - - - - - - |
G3+Bb3+Eb4 - - - - - | - - - - - - | G3+C4+D4 - - - - - | G3+D4 - - . . . |
```

La basse de B : une note par mesure et une levée sur la cinquième croche une mesure sur deux.

```pattern notes "Bass B" bars=8 grid=6 meter=6/8 octave=2 key="Eb major" role=bass
Eb - - - - - | Eb - - - Bb1 - | C - - - - - | C - - - G1 - |
Ab1 - - - - - | Ab1 - - - Eb - | Bb1 - - - - - | Bb1 - - - F - |
```

```pattern notes "Bass B2" bars=8 grid=6 meter=6/8 octave=2 key="Eb major" role=bass
Ab1 - - - - - | Ab1 - - - Eb - | F1 - - - - - | F1 - - - C - |
C - - - - - | C - - - G1 - | G1 - - - - - | G1 - - . . . |
```

Le Chant, la cellule : Si♭, Sol (deux noires pointées), Mi♭ aigu (une mesure entière). La phrase de huit mesures répond par une descente.

```pattern notes "Chant B" bars=8 grid=6 meter=6/8 octave=4 key="Eb major" role=lead
Bb - - G - - | Eb5 - - - - - | D5 - - C5 - - | G - - - - - |
C5 - - Bb - - | Ab - - - - - | Bb - - - - - | - - - . . . |
```

Génération 7, la même cellule monte plus haut (Sol5).

```pattern notes "Chant B2" bars=8 grid=6 meter=6/8 octave=4 key="Eb major" role=lead
Bb - - G - - | Eb5 - - - F5 - | G5 - - - - - | Eb5 - - D5 - - |
C5 - - - - - | Eb5 - - C5 - - | Bb - - - - - | - - - - - - |
```

Génération 8, la phrase du troisième passage : elle part d'en bas, touche la seule note au-dessus de Sol5 (La♭5, mesure 43) et finit sur un Ré tenu deux mesures, quinte de Sol, qui reste seul par-dessus la coupe de la mesure 48.

```pattern notes "Chant B3" bars=8 grid=6 meter=6/8 octave=4 key="Eb major" role=lead
C5 - - Eb5 - - | F5 - - - - - | Ab5 - - G5 - - | F5 - - - - - |
Eb5 - - - - - | G - - C5 - - | D5 - - - - - | - - - - - - |
```

Génération 9, la cellule rapportée dans le 4/4 : même rythme (trois croches, trois croches, puis la longue), donc un 3 + 3 + 2 sur le groove de A.

```pattern notes "Chant A2" bars=4 grid=8 octave=4 key="C minor" role=lead
Bb - - G - - Eb5 - | - - - - - - . . | D5 - - C5 - - Ab - | G - - - - - . . |
```

Génération 10, sa variante haute (Sol5), quand la nappe entre dans A'.

```pattern notes "Chant A3" bars=4 grid=8 octave=4 key="C minor" role=lead
Bb - - G - - Eb5 - | - - - F5 - - G5 - | - - - F5 - - Eb5 - | D5 - - - - - . . |
```

La nappe de A' : les accords de A, tenus une mesure chacun.

```pattern notes "Pad A2" bars=4 grid=2 octave=3 key="C minor" role=pad
G3+Bb3+Eb4 - | G3+C4+Eb4 - | Ab3+C4+Eb4 - | F3+Bb3+D4 - |
```

La fin (69–72) : La♭ maj7 deux mesures, puis Do mineur avec la neuvième, tenu. Le riff ralentit de moitié (ses attaques retrouvent l'écart de noire pointée de B), le Chant finit sur Ré, la note qui tenait par-dessus la coupe de 48.

```pattern notes "Riff End" bars=4 grid=8 octave=4 key="C minor" role=chords
Eb4+G4+C5 - . Eb4+G4+C5 - . . . | Eb4+G4+C5 - . Eb4+G4+C5 - . . . | D4+Eb4+G4 - - - - - - - | - - - - - - - - |
```

```pattern notes "Bass End" bars=4 grid=8 octave=2 key="C minor" role=bass
Ab1 - - - - - Ab1 - | - - - - - - Eb - | C - - - - - - - | - - - - - - - - |
```

```pattern notes "Pad End" bars=4 grid=2 octave=3 key="C minor" role=pad
G3+C4+Eb4 - | - - | G3+D4+Eb4 - | - - |
```

```pattern notes "Chant End" bars=4 grid=8 octave=4 key="C minor" role=lead
C5 - - - - - - - | Bb - - - G - - - | D5 - - - - - - - | - - - - - - - - |
```

## Arrangement

Form: F8 A B A' with a B in another meter

```arrangement tempo=104
section A1    1-4             : Riff A
section A2    5-8             : Riff A, Bass A, Beat A [from=8.4]
section A3    9-24            : Riff A, Bass A [to=24.3], Beat A [to=24.3]
section B1   25-32 meter=6/8  : Pulse B, Pad B, Chant B
section B2   33-40 meter=6/8  : Pulse B2, Pad B, Bass B, Chant B2
section B3   41-48 meter=6/8  : Pulse B2 [mute=48], Pad B2, Bass B2, Chant B3
section A4   49-56            : Beat A, Bass A, Riff A, Chant A2
section A5   57-64            : Beat A [mute=64], Beat A fill [from=64], Bass A, Riff A, Pad A2, Chant A3
section A6   65-68            : Beat A, Bass A, Riff A, Pad A2, Chant A2
section Fin  69-72            : Beat A [to=71], Bass End, Riff End, Pad End, Chant End
```

Les numéros de mesure sont ceux du projet : 1–24 en 4/4, 25–48 en 6/8, 49–72 en 4/4.

**Cycles par section**

- A (1–24) et A' (49–68), Do mineur : **Do m7 – La♭ maj7 – Fa m7 – Sol m7**, une mesure chacun.
- B, passages 1 et 2 (25–40), Mi♭ majeur : **Mi♭ maj7 – Do m7 – La♭ maj7 – Si♭ sus4**, deux mesures de 6/8 chacun.
- B, passage 3 (41–48) : **La♭ maj7 – Fa m7 – Do m7 – Sol sus4**, puis la quinte à vide Sol–Ré (48).
- Fin (69–72) : **La♭ maj7** (deux mesures) **– Do m add9** (deux mesures).

**Coutures**

- 8 → 9 : la batterie entre sur le quatrième temps de la mesure 8 (`Beat A [from=8.4]`), une levée.
- 24 → 25 : batterie et basse lâchent deux temps avant la barre (`[to=24.3]`) ; le riff reste seul, son filtre se referme, et sa dernière attaque (Mi♭ Sol Si♭) est déjà l'accord de tonique du ton relatif.
- 32 → 33 : le Chant se tait trois croches avant la barre (fin de « Chant B ») ; la basse entre sur 33.1.
- 40 → 41 : le Chant tient son Si♭ par-dessus la barre jusqu'à la fin de 40 ; le cycle change d'ordre à 41.
- 48 → 49 : la nappe et la basse s'arrêtent au milieu de la mesure 48, le pouls se tait toute la mesure, le Ré du Chant tient seul jusqu'à la barre ; à 49.1 tout le groove de A revient d'un coup, avec la cellule.
- 64 → 65 : le roulement (mesure 64).
- 68 → 69 : le riff ralentit de moitié ; la batterie s'arrête à la fin de 70.

**Événements uniques**

1. **25.1** (structurel) : la mesure passe en 6/8 et le centre au relatif Mi♭ majeur ; la batterie se réduit à un pouls.
2. **24.3** : batterie et basse lâchent deux temps avant le changement de mesure.
3. **43.1** : La♭5, la seule note au-dessus de Sol5 de tout le morceau.
4. **48.4** (structurel) : une demi-mesure de vide, le Ré du Chant seul par-dessus le retour au 4/4.
5. **64** : le seul roulement du morceau.
6. **71.1** : l'accord final Do m add9, le Chant sur la neuvième (Ré), la note de la coupe de 48.

## Automation

Le filtre du riff s'ouvre lentement puis vite pendant les seize premières mesures (une octave, de 600 Hz à 1,2 kHz dans Faulk), tient, puis se referme avant B ; il revient ouvert d'un coup à 49. Dans Faulk : Riff › Filter › Fréquence de coupure.

```automation "Riff cutoff" part="Riff A" param=cutoff
1.1 40 ease-in, 16.4 80 linear, 23.1 80 ease-out, 24.4 50 step, 49.1 80
```

La nappe arrive par un fondu de deux mesures, rapide puis lent, pour que le 6/8 s'installe sans attaque, et tient plus fort pendant B, où elle porte l'harmonie seule ; elle redescend d'un coup à 49. Dans Faulk : Nappe › Volume (−22 dB vers −9 dB, puis −12 dB en palier à 49.1).

```automation "Pad swell" part="Pad B" param=volume
25.1 50 ease-out, 27.1 100 step, 49.1 85
```

Le Chant est plus bas quand il est presque seul (B1), un peu plus haut quand la basse entre (B2, B3), à son niveau dans A' (réglé au contrôle des leads). Dans Faulk : Chant › Volume, en paliers (−11,5 dB à 25.1, −9,5 dB à 33.1, −8 dB à 49.1).

```automation "Chant level" part="Chant B" param=volume
25.1 75 step, 33.1 88 step, 49.1 100
```

Au troisième passage de B le filtre de la nappe s'ouvre (800 Hz vers 2,4 kHz, lent puis rapide), puis retombe d'un coup au milieu de la mesure 48. Dans Faulk : Nappe › Filter › Fréquence de coupure ; le couloir de la piste reçoit en plus un palier à 49.1 (1,2 kHz) pour la nappe de A', qui est une autre partie dans la fiche.

```automation "Pad cutoff" part="Pad B2" param=cutoff
41.1 60 ease-in, 47.1 100 step, 48.4 50
```

## Notes de finition

**Sons** (points de départ dans Faulk)

- Batterie : Drums, réglages d'usine.
- Basse : Oscillator, preset Round Bass.
- Riff : Oscillator, preset Glass Pluck passé en dent de scie, derrière un Filter passe-bas (600 Hz, résonance 20 %), Echo au tempo (1/8 pointé, mélange 15 %), Reverb « pièce » partagée.
- Nappe : Oscillator, preset Soft Pad, attaque 300 ms, Filter passe-bas 800 Hz, Bloom en mode Ensemble, Reverb.
- Chant : Oscillator sinus, maintien 100 %, attaque 20 ms, relâchement 400 ms, la même Reverb que le riff.
- Master : Compressor doux puis Ceiling.

**Mix** (niveaux de départ ; les chiffres mesurés sont dans le journal et `analyse-wav.txt`)

- Mix Batterie : −10 dB, centre, plan avant, mono, grave (grosse caisse) et aigu (charley).
- Mix Basse : −6 dB, centre, plan avant, mono, 40–200 Hz.
- Mix Riff : −11 dB, R15, plan du milieu (Echo et pièce partagée), étroit, 300 Hz–1,2 kHz ; coupure 600 Hz à 1,2 kHz mesures 1–16 (une octave : pas de baisse de volume).
- Mix Nappe : −12 dB, L20, plan du fond (Reverb longue), large (Bloom), 200 Hz–2,4 kHz.
- Mix Chant : −8 dB dans A' (2 dB sous la basse), −11,5 dB en B1 et −9,5 dB en B2–B3 par un couloir de volume en paliers ; L25 (la Reverb à 20 % penche à droite sur ces notes, 1,8 dB sur 41–48 en solo : le panoramique compense) ; plan du milieu (pièce partagée avec le riff), mono, 400 Hz–1,6 kHz.
- Master : Compressor seuil −12 dB, ratio 2, compensation 9,5 dB, puis Ceiling à −0,3 dB.
- Contrôle mono (export final) : stéréo −17,02 dBFS RMS, mono (G+D)/2 −17,16 : 0,15 dB de perte, rien ne s'annule ; gauche −17,12, droite −16,91 (0,2 dB). Laissé à l'oreille : la largeur de la nappe (Bloom) une fois repliée.
- Lead check Riff (export avec le Riff coupé, mesures de A où il est l'accroche) : 5–8 (filtre encore fermé, avec la basse seule) 2,48 dB ; 9–12 1,19 dB ; 13–16 (fin de l'ouverture) 1,18 dB ; 17–22 (filtre ouvert) 1,18 dB. Ouverture d'une octave, sans baisse de volume. Dans A' le riff n'est plus le lead mais l'accompagnement : 0,5 dB sur 49–64, voulu.
- Lead check Chant (export avec le Chant coupé) : 25–32 2,35 dB ; 33–40 1,67 dB ; 41–48 1,75 dB (43, la note la plus haute : 1,92 dB) ; 49–56 1,88 dB ; 57–64 (section la plus dense) 1,61 dB ; 65–68 1,58 dB ; 69–72 1,96 dB. Premier réglage (−8 dB partout, nappe à −12 dB) : 5,6 dB sur 25–32 et 2,8 dB sur 33–48, corrigé par les deux couloirs de volume. Pas de filtre sur le Chant.

**Humaniser** : les fantômes du charley ; rien d'autre.

**Laissé à l'oreille** : la durée du vide de la mesure 48 ; le poids du retour à 49 ; l'équilibre du Chant en B, où il est presque seul.

**Version suivante** : une mesure de 3/8 en plus avant le retour ; le riff doublé à l'octave dans A' ; un vrai souffle filtré sous le vide de 48.

## Contrôle

```

[notes] 'Riff A'  bars=4 grid=16 notes=60
  OK     all 60 notes are in C minor

[notes] 'Bass A'  bars=4 grid=16 notes=17
  OK     all 17 notes are in C minor
  INFO   contour: range 17 semitones, highest note occurs 1x, steps 0 / leaps 12, up 41 / down 43 semitones, 4.2 notes per bar
  INFO   contour: all steps or all leaps; strong lines balance the two

[drums] 'Beat A'  bars=1 grid=16 notes=15

[drums] 'Beat A fill'  bars=1 grid=16 notes=15

[drums] 'Pulse B'  bars=1 grid=12 notes=4 meter=6/8

[drums] 'Pulse B2'  bars=1 grid=12 notes=6 meter=6/8

[notes] 'Pad B'  bars=8 grid=6 notes=12 meter=6/8
  OK     all 12 notes are in Eb major

[notes] 'Pad B2'  bars=8 grid=6 notes=14 meter=6/8
  OK     all 14 notes are in Eb major

[notes] 'Bass B'  bars=8 grid=6 notes=12 meter=6/8
  OK     all 12 notes are in Eb major
  INFO   contour: range 10 semitones, highest note occurs 1x, steps 2 / leaps 5, up 17 / down 15 semitones, 1.5 notes per bar

[notes] 'Bass B2'  bars=8 grid=6 notes=11 meter=6/8
  OK     all 11 notes are in Eb major
  INFO   contour: range 10 semitones, highest note occurs 1x, steps 0 / leaps 4, up 14 / down 15 semitones, 1.4 notes per bar
  INFO   contour: all steps or all leaps; strong lines balance the two

[notes] 'Chant B'  bars=8 grid=6 notes=10 meter=6/8
  OK     all 10 notes are in Eb major
  INFO   contour: range 8 semitones, highest note occurs 1x, steps 5 / leaps 4, up 15 / down 15 semitones, 1.2 notes per bar

[notes] 'Chant B2'  bars=8 grid=6 notes=11 meter=6/8
  OK     all 11 notes are in Eb major
  INFO   contour: range 12 semitones, highest note occurs 1x, steps 5 / leaps 5, up 15 / down 15 semitones, 1.4 notes per bar

[notes] 'Chant B3'  bars=8 grid=6 notes=10 meter=6/8
  OK     all 10 notes are in Eb major
  INFO   contour: range 13 semitones, highest note occurs 1x, steps 5 / leaps 4, up 15 / down 13 semitones, 1.2 notes per bar

[notes] 'Chant A2'  bars=4 grid=8 notes=7
  OK     all 7 notes are in C minor
  INFO   contour: range 8 semitones, highest note occurs 1x, steps 3 / leaps 3, up 8 / down 11 semitones, 1.8 notes per bar

[notes] 'Chant A3'  bars=4 grid=8 notes=8
  OK     all 8 notes are in C minor
  INFO   contour: range 12 semitones, highest note occurs 1x, steps 5 / leaps 2, up 12 / down 8 semitones, 2.0 notes per bar

[notes] 'Pad A2'  bars=4 grid=2 notes=12
  OK     all 12 notes are in C minor

[notes] 'Riff End'  bars=4 grid=8 notes=15
  OK     all 15 notes are in C minor

[notes] 'Bass End'  bars=4 grid=8 notes=4
  OK     all 4 notes are in C minor
  INFO   contour: range 7 semitones, highest note occurs 1x, steps 0 / leaps 2, up 7 / down 3 semitones, 1.0 notes per bar
  INFO   contour: all steps or all leaps; strong lines balance the two

[notes] 'Pad End'  bars=4 grid=2 notes=6
  OK     all 6 notes are in C minor

[notes] 'Chant End'  bars=4 grid=8 notes=4
  OK     all 4 notes are in C minor
  INFO   contour: range 7 semitones, highest note occurs 1x, steps 1 / leaps 2, up 7 / down 5 semitones, 1.0 notes per bar

[arrangement] tempo=104
  A1             bars   1-4   ( 4) 1 parts
  A2             bars   5-8   ( 4) 3 parts
                 edits: Beat A [from=8.4]
  A3             bars   9-24  (16) 3 parts
                 edits: Bass A [to=24.3]; Beat A [to=24.3]
  B1             bars  25-32  ( 8) 3 parts meter=6/8
  B2             bars  33-40  ( 8) 4 parts meter=6/8
  B3             bars  41-48  ( 8) 4 parts meter=6/8
                 edits: Pulse B2 [mute=48]
  A4             bars  49-56  ( 8) 4 parts
  A5             bars  57-64  ( 8) 6 parts
                 edits: Beat A [mute=64]; Beat A fill [from=64]
  A6             bars  65-68  ( 4) 5 parts
  Fin            bars  69-72  ( 4) 5 parts
                 edits: Beat A [to=71]
  total 72 bars

[automation] 'Riff cutoff'  part='Riff A' cc=74 (cutoff) curve=linear points=5

[automation] 'Pad swell'  part='Pad B' cc=7 (volume) curve=linear points=3

[automation] 'Chant level'  part='Chant B' cc=7 (volume) curve=linear points=3

[automation] 'Pad cutoff'  part='Pad B2' cc=74 (cutoff) curve=linear points=3

RESULT ok
```
