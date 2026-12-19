# Sans retour

## Brief et contraintes

- **Brief** : un morceau sombre et chaud qui ne revient jamais sur ses pas : chaque section naît d'un fragment de la précédente (le rythme des accords devient la cellule de basse, la mélodie devient l'harmonie, le rythme de la basse devient l'arpège) et rien n'est repris tel quel. Profil de style **morzak**. Forme imposée **F11**, 96 mesures.
- **Tempo** : 112 bpm (famille « groove moyen » du profil, bas de la fourchette), 3 min 26.
- **Tonalité** : **Ré dorien** de 1 à 48 (le Sol majeur, IV dorien, à la place d'un V fonctionnel), **Ré mineur naturel** de 49 à 96 (le Si♭ arrive avec le ♭VI). Un seul accord sort de la gamme : le Ré majeur des mesures 67 et 71.
- **Palette (rôles)** : pouls = grosse caisse et clap sur une piste, charley sur la sienne (il est le seul à balancer) ; basse = mono, dent de scie derrière un passe-bas ; harmonie de S1 = accords pincés (la « Boucle ») ; lead de S2 et S3 = le « Chant », un carré filtré ; harmonie de S3 et S4 = nappe sombre ; troisième idée = l'« Arp », une dent de scie pincée, lead de S4 et seule voix de S5.
- **Longueur** : 96 mesures (12 + 16 + 20 + 24 + 24).
- **Contraintes** :
  1. **rien ne revient** : un motif ne joue que dans sa section ; ce qui passe d'une section à l'autre est un fragment (un rythme, des hauteurs), jamais le motif ;
  2. (profil, « Où va le style » 4) **les sommets se font en jouant** : le sommet de 65–72 a le même nombre de parties que 49–64 ; ce qui le fait est le filtre de l'arpège ouvert et l'accord qui change de tierce ;
  3. (profil, geste 5) **une seule partie balance** : le charley, de 13 à 28 (contretemps à 0,6 du temps) ; à 29 il devient droit, c'est le changement de pied de la forme.
- **Signature du profil** : l'accord qui retourne sa tierce, Ré majeur puis Ré mineur dans le même cycle, entendu deux fois, au sommet seulement (67–68 et 71–72).
- **Hypothèses** : pas de source de bruit ni de désaccord dans l'Oscillator ; la FM du profil est remplacée par une dent de scie pincée derrière un passe-bas automatisé.
- **Écarts au profil** : la forme n'est pas une de ses préférées (F3, F6, F12) : le brief impose F11 ; trois cycles d'accords au lieu d'un seul tenu ; 3 min 26 au lieu de 3 min 30 au moins.

Form: F11 Through-composed morph

## Catalogue d'attributs

- **Tempo** : 112 bpm, doubles croches droites, sauf le charley de S2.
- **Harmonie** : mineur modal ; cycles de deux à quatre accords : Ré m – Sol (IV dorien), puis La m – Ré m – Fa – Sol sur un La commun, puis Si♭ – Do – Ré m (♭VI, ♭VII, i).
- **Son** : peu de couches (six rôles), basse mono en avant, sons simples, peu de réverbération dans le grave.
- **Rythme** : densité modérée, pas de roulement.
- **Mélodie** : un chant qui s'énonce, varie, s'amincit ; un arpège qui évolue en densité (cellule, doubles croches pleines, croches, noires) et en ouverture de filtre.
- **Forme** : un arc, le moment le plus dense à 68–75 % (65–72), une fin de 24 mesures qui se défait.
- **Mix** : la basse domine, rien de brillant ni de large qui la couvre, master peu compressé.

## Boucle de départ

La Boucle : trois accords pincés par mesure sur un 3 + 3 + 2 de croches. Ré mineur deux mesures (la dernière attaque passe par La mineur), Sol majeur deux mesures (la dernière ajoute la sixte). C'est la partie qui définit S1, écrite en premier ; son rythme est le fragment que tout le morceau se repasse.

```pattern notes "Boucle" bars=4 grid=8 octave=3 key="D dorian" role=chords
A3+D4+F4 . . A3+D4+F4 . . A3+D4+F4 . |
A3+D4+F4 . . A3+D4+F4 . . A3+C4+E4 . |
G3+B3+D4 . . G3+B3+D4 . . G3+B3+D4 . |
G3+B3+D4 . . G3+B3+D4 . . G3+B3+E4 . |
```

Le pouls lent : la grosse caisse sur 1 et 3, une levée à la fin de la deuxième mesure, un seul clap toutes les deux mesures.

```pattern drums "Pouls lent" bars=2 grid=16
Kick  |x.......x.......|x.......x..x....|
Clap  |................|............x...|
```

## Variations

Génération 2 : la Boucle se réduit à ses fondamentales et garde son 3 + 3 + 2 : c'est la cellule de basse, deux fois plus rapide (un accord par mesure).

```pattern notes "Cellule basse" bars=2 grid=8 octave=2 key="D dorian" role=bass
D2 - . D2 - . F2 - | G2 - . G2 - . A2 . |
```

Génération 3 : le pouls se casse (la troisième attaque de la Boucle passe à la grosse caisse), le clap vient sur 2 et 4.

```pattern drums "Beat balancé" bars=1 grid=16
Kick  |x.....x...x.....|
Clap  |....x.......x...|
```

Le charley en croches, fantôme sur le temps, appuyé sur le contretemps ; le device Swing le retarde (grille 1/8, 60 %).

```pattern drums "Charley balancé" bars=1 grid=16
CHat  |o.x.o.x.o.x.o.x.|
```

Génération 4 : la mélodie nouvelle. Des longues sur le premier temps, une réponse courte ; un seul sommet (Fa5, mesure 19).

```pattern notes "Chant A" bars=8 grid=8 octave=4 key="D dorian" role=lead
A4 - - . C5 - A4 . | B4 - - - . . G4 A4 |
A4 - - . C5 - D5 . | B4 - - - - - . . |
D5 - - . E5 - D5 . | B4 - - - . . G4 A4 |
F5 - - E5 - D5 - . | D5 - - - - - . . |
```

Génération 5 : le chant varié et prolongé ; il monte plus tôt, touche Sol5 une fois (mesure 25) et finit sur un La tenu, seul sur la mesure 28.

```pattern notes "Chant B" bars=8 grid=8 octave=4 key="D dorian" role=lead
A4 - - . C5 - A4 . | B4 - - - . . D5 E5 |
F5 - - . E5 - D5 . | E5 - - - - - . . |
G5 - - . F5 - E5 . | D5 - - - . . B4 A4 |
C5 - - B4 - A4 - . | A4 - - - - - - - |
```

Génération 6 : la mélodie devient l'harmonie. Les notes du chant (La, Do, Mi, Ré, Fa, Si, Sol) s'empilent en accords tenus de deux mesures autour du La qui ouvrait chaque phrase : La m, Ré m, Fa, Sol.

```pattern notes "Nappe mélodie" bars=8 grid=1 octave=4 key="D dorian" role=pad
A3+C4+E4 - A3+D4+F4 - A3+C4+F4 - G3+B3+D4 -
```

Le pied change : grosse caisse sur chaque temps, charley droit en doubles croches aérées.

```pattern drums "Beat droit" bars=1 grid=16
Kick  |x...x...x...x...|
Clap  |....x.......x...|
```

```pattern drums "Charley droit" bars=1 grid=16
CHat  |x.oox.o.x.oox.o.|
```

La basse quitte le 3 + 3 + 2 pour un rythme droit de doubles croches (attaques sur 1, 4, 6, 9, 12, 14 : le rythme de S3), fondamentale, et l'octave ou la quinte à la fin de chaque deuxième mesure.

```pattern notes "Basse droite" bars=8 grid=16 octave=2 key="D dorian" role=bass
A1 - . A1 . A1 - . A1 - . A1 . A1 - . | A1 - . A1 . A1 - . A1 - . A1 . A2 - . |
D2 - . D2 . D2 - . D2 - . D2 . D2 - . | D2 - . D2 . D2 - . D2 - . D2 . D3 - . |
F2 - . F2 . F2 - . F2 - . F2 . F2 - . | F2 - . F2 . F2 - . F2 - . F2 . C3 - . |
G2 - . G2 . G2 - . G2 - . G2 . G2 - . | G2 - . G2 . G2 - . G2 - . G2 . D3 - . |
```

Le chant s'amincit : une mesure sur deux, des fragments de ses deux versions.

```pattern notes "Chant écho" bars=8 grid=8 octave=4 key="D dorian" role=lead
A4 - - . C5 - A4 . | . . . . . . . . |
D5 - - . E5 - D5 . | . . . . . . . . |
F5 - - E5 - C5 - . | . . . . . . . . |
D5 - - - - - . . | . . . . . . . . |
```

Génération 7 : la troisième idée. Le rythme de la basse de S3 passe à l'aigu sur les notes des accords : l'arpège. L'harmonie bouge : Si♭, Do, Ré m, Ré m, un accord par mesure, la basse monte d'un degré par mesure.

```pattern notes "Arp B" bars=4 grid=16 octave=4 key="D minor" role=lead
D4 - . F4 . Bb4 - . D5 - . Bb4 . F4 - . |
E4 - . G4 . C5 - . E5 - . C5 . G4 - . |
F4 - . A4 . D5 - . F5 - . D5 . A4 - . |
A4 - . D5 . F5 - . A5 - . F5 . D5 - . |
```

```pattern notes "Basse B" bars=4 grid=16 octave=2 key="D minor" role=bass
Bb1 - . Bb1 . Bb1 - . Bb1 - . Bb1 . Bb1 - . |
C2 - . C2 . C2 - . C2 - . C2 . C2 - . |
D2 - . D2 . D2 - . D2 - . D2 . D2 - . |
D2 - . D2 . D2 - . D2 - . D2 . D3 - . |
```

```pattern notes "Nappe B" bars=4 grid=1 octave=4 key="D minor" role=pad
Bb3+D4+F4 C4+E4+G4 A3+D4+F4 -
```

Génération 8 : l'arpège se remplit (dix attaques par mesure au lieu de six), même contour, un seul La5.

```pattern notes "Arp B plein" bars=4 grid=16 octave=4 key="D minor" role=lead
D4 . F4 Bb4 . D5 Bb4 . D4 . F4 Bb4 . D5 Bb4 . |
E4 . G4 C5 . E5 C5 . E4 . G4 C5 . E5 C5 . |
F4 . A4 D5 . F5 D5 . F4 . A4 D5 . F5 D5 . |
A4 . D5 F5 . A5 F5 . A4 . D5 F5 . G5 F5 . |
```

Génération 9 : la tierce se retourne. La troisième mesure du cycle est en Ré majeur (Fa♯), la quatrième revient en Ré mineur. Le Fa♯ est hors gamme : c'est la décision (signature du profil).

```pattern notes "Arp B bascule" bars=4 grid=16 octave=4 key="D minor" role=lead
D4 . F4 Bb4 . D5 Bb4 . D4 . F4 Bb4 . D5 Bb4 . |
E4 . G4 C5 . E5 C5 . E4 . G4 C5 . E5 C5 . |
F#4 . A4 D5 . F#5 D5 . F#4 . A4 D5 . F#5 D5 . |
A4 . D5 F5 . A5 F5 . A4 . D5 F5 . G5 F5 . |
```

```pattern notes "Nappe B bascule" bars=4 grid=1 octave=4 key="D minor" role=pad
Bb3+D4+F4 C4+E4+G4 A3+D4+F#4 A3+D4+F4
```

Génération 10 : il ne reste que la troisième idée. L'arpège reprend sa cellule de six attaques, plus bas, sur Ré m et Si♭ deux mesures chacun ; puis en croches, puis en noires.

```pattern notes "Arp C" bars=4 grid=16 octave=4 key="D minor" role=lead
D4 - . F4 . A4 - . D5 - . A4 . F4 - . |
D4 - . F4 . A4 - . E5 - . A4 . F4 - . |
D4 - . F4 . Bb4 - . D5 - . Bb4 . F4 - . |
D4 - . F4 . Bb4 - . F5 - . D5 . Bb4 - . |
```

```pattern notes "Arp D" bars=4 grid=8 octave=4 key="D minor" role=lead
D4 - F4 - A4 - - . | D5 - - - A4 - - . |
D4 - F4 - Bb4 - - . | D5 - - - . . . . |
```

```pattern notes "Arp fin" bars=4 grid=4 octave=4 key="D minor" role=lead
D4 F4 A4 . | D5 - - - | - - - - | . . . . |
```

La basse ne fait plus que tenir : une pédale de deux mesures par accord.

```pattern notes "Basse pédale" bars=4 grid=1 octave=2 key="D minor" role=bass
D2 - Bb1 -
```

Le rythme de S1 revient en texture : le 3 + 3 + 2 de la Boucle, au charley, en fantômes.

```pattern drums "Texture 332" bars=1 grid=16
CHat  |o.....o.....o...|
```

## Arrangement

Form: F11 Through-composed morph

```arrangement tempo=112
section S1   1-12  : Boucle, Pouls lent [to=12.3]
section S2a 13-20  : Beat balancé, Charley balancé, Cellule basse, Chant A, Boucle [to=17]
section S2b 21-28  : Beat balancé [mute=28], Charley balancé [mute=28], Cellule basse [mute=28], Chant B
section S3a 29-36  : Beat droit, Charley droit, Basse droite, Nappe mélodie
section S3b 37-44  : Beat droit, Charley droit, Basse droite, Nappe mélodie, Chant écho
section S3c 45-48  : Beat droit [to=48.3], Charley droit [to=48.3], Basse droite [to=48.3], Nappe mélodie
section S4a 49-56  : Beat droit, Charley droit, Basse B, Nappe B, Arp B
section S4b 57-64  : Beat droit, Charley droit, Basse B, Nappe B, Arp B plein
section S4c 65-72  : Beat droit, Charley droit, Basse B, Nappe B bascule, Arp B bascule
section S5a 73-84  : Arp C, Basse pédale, Texture 332
section S5b 85-92  : Arp D, Basse pédale [to=89], Texture 332
section S5c 93-96  : Arp fin
```

**Cycles d'accords** :

- S1 (1–12) et S2 (13–28) : Ré m – Sol, deux mesures chacun dans S1, une mesure chacun dans S2 (la boucle se resserre) ;
- S3 (29–48) : La m – Ré m/La – Fa/La – Sol, deux mesures chacun ; la section s'arrête au milieu du troisième tour, sur Ré m ;
- S4 (49–64) : Si♭ – Do – Ré m – Ré m, une mesure chacun ; 65–72 : Si♭ – Do – **Ré – Ré m** ;
- S5 (73–92) : Ré m – Si♭, deux mesures chacun ; 93–96 : Ré seul.

**Coutures** :

- 12.3 : le pouls lent s'arrête une demi-mesure avant S2 (hésitation) ;
- 13–16 : la Boucle continue quatre mesures sous la cellule de basse pendant que son filtre se ferme (elle se fond dans la basse) ;
- 28 : batterie, charley et basse se taisent, le Chant tient son La seul ;
- 48.3 : batterie, charley et basse lâchent une demi-mesure avant S4, la nappe tient ;
- 73 : tout tombe d'un coup sauf l'arpège (coupe franche), la pédale de basse et le 3 + 3 + 2 du charley arrivent à sa place ;
- 89 : la pédale s'arrête, l'arpège finit seul avec la texture.

**Événements uniques** :

1. 12.3 : une demi-mesure sans pouls ;
2. 28 : **une mesure où seul le Chant sonne** (structurel) ;
3. 29 : le charley passe du balancé au droit (**changement de pied**, structurel) ;
4. 48.3 : une demi-mesure de nappe seule ;
5. 67 et 71 : la tierce retournée, Ré majeur une mesure, Ré mineur la suivante ;
6. 73 : la coupe franche ; 94 : le dernier Ré tenu deux mesures.

## Automation

Le filtre de la Boucle s'ouvre lentement puis vite sur S1 (500 Hz à 1,2 kHz), et se referme en S pendant qu'elle se fond dans la basse.

```automation "Boucle coupure" part="Boucle" param=cutoff curve=ease-in
1.1 45, 12.4 80 smooth, 16.4 25
```

Le balancement du charley : 60 % jusqu'à 28, 50 % (droit) à 29, d'un saut. CC 20 = la Quantité du device Swing (76 = 60 %, 64 = 50 %).

```automation "Charley balancement" part="Charley balancé" cc=20 curve=step
1.1 76, 29.1 64
```

La nappe entre par un fondu de quatre mesures (−22 à −12 dB), puis recule d'un palier sous l'arpège à 49 (−15,5 dB). Volumes : CC 7, 100 = −6 dB, 5 unités par dB.

```automation "Nappe volume" part="Nappe mélodie" param=volume curve=ease-in
29.1 20, 33.1 70 step, 49.1 52
```

Le filtre de l'arpège fait le sommet : 1,2 kHz à 49, ouvert à 2,4 kHz à 64.4 (une octave, lent puis rapide), tenu jusqu'à 72, puis il se referme sur toute la fin jusqu'à 900 Hz (rapide puis lent). Première écriture : 600 Hz à 49 et 500 Hz à 96 ; l'arpège s'y lisait enterré (0,3 dB), l'ouverture a été bornée à une octave.

```automation "Arp coupure" part="Arp B" param=cutoff curve=ease-in
49.1 75, 64.4 105 step, 73.1 105 ease-out, 96.1 65
```

Le volume de l'arpège compense l'ouverture (−6,5 dB à 49, −7,5 dB à 64.4 : la cellule de six attaques a besoin du niveau, la figure pleine non), recule d'un palier quand il reste seul (−9 dB à 73), puis descend sur les huit dernières mesures (−12 dB).

```automation "Arp volume" part="Arp B" param=volume curve=linear
49.1 97, 64.4 92 step, 73.1 85 step, 89.1 85 ease-out, 96.4 70
```

La batterie et la basse montent d'un palier à 49 : le sommet vient de S4, pas de l'entrée de la grosse caisse. La pédale de basse de S5 recule pour laisser l'arpège seul devant.

```automation "Batterie volume" part="Pouls lent" param=volume curve=step
1.1 67, 49.1 75
```

```automation "Basse volume" part="Cellule basse" param=volume curve=step
1.1 90, 49.1 100, 73.1 77
```

## Notes de finition

**Sons** (Oscillator et Drums) :

- Boucle : Glass Pluck passé en dent de scie, derrière un Filter passe-bas automatisé ;
- Basse : Round Bass passé en dent de scie, passe-bas 450 Hz ;
- Chant : Square Lead derrière un passe-bas à 1,4 kHz (fixe), Echo 1/8 pointé, Reverb de la pièce ;
- Nappe : Soft Pad, attaque 300 ms, passe-bas 1,8 kHz, Bloom Ensemble, Reverb du fond ;
- Arp : Glass Pluck en dent de scie, déclin 300 ms, maintien 50 % (à 0 % il se lisait enterré), passe-bas automatisé, Echo 1/8, Reverb de la pièce ;
- Charley : Swing (grille 1/8, 60 %), passe-haut 6 kHz.

Mix: Batterie : −12,5 dB jusqu'à 48 puis −11 dB (couloir en paliers), C, avant (aucune Reverb), sans largeur, 40–100 Hz et le clap
Mix: Charley : −18 dB, L20 (sa propre piste Drums), milieu (Filter passe-haut 6 kHz, aucune Reverb), sans largeur, au-dessus de 6 kHz
Mix: Basse : −8 dB jusqu'à 48, −6 dB de 49 à 72, −10,5 dB pour la pédale de 73 à 88 (couloir en paliers), C, avant (aucune Reverb, Filter passe-bas 450 Hz), sans largeur, 40–250 Hz
Mix: Boucle : −11 dB, C, milieu (Reverb size 0.4 damping 0.5 mix 0.2, Filter passe-bas 500 Hz à 1,2 kHz mesures 1–12 puis 300 Hz à 16.4), sans largeur, 200 Hz–2 kHz
Mix: Chant : −9 dB, C, bord avant de la pièce (Reverb size 0.4 damping 0.5 mix 0.18 predelay 0.04, Echo 1/8 pointé feedback 0.25 mix 0.18, Filter passe-bas 1,4 kHz), sans largeur, 400 Hz–3 kHz
Mix: Nappe : −12 dB puis −15,5 dB à partir de 49 (couloir), C, fond (Reverb size 0.7 damping 0.7 mix 0.4, Filter passe-bas 1,8 kHz), Bloom ensemble stereo_phase 150 mix 0.4 tone 300 Hz, 200 Hz–2 kHz
Mix: Arp : −6,5 dB à 49, −7,5 dB à 64.4, −9 dB à partir de 73 (couloir), L25 (compense la Reverb qui penche à droite, #1162 ; le rôle reste au centre à l'écoute), bord avant de la pièce (Reverb size 0.4 damping 0.5 mix 0.18 predelay 0.03, Echo 1/8 feedback 0.25 mix 0.15, Filter passe-bas 1,2 kHz à 2,4 kHz mesures 49–64, une octave, volume −1 dB sur les mêmes mesures), sans largeur, 300 Hz–3 kHz
Mono check: 1, 3 et 4 par lecture ; 2 sans objet (aucune paire en miroir)
Lead check: Chant, mesures 13–20, −17,98 dBFS RMS, −19,58 sans le lead : 1,61 dB
Lead check: Chant, mesures 21–27, −18,48 dBFS RMS, −20,32 sans le lead : 1,84 dB (mesure 28 : il est seul, l'écart n'a pas de sens)
Lead check: Chant, mesures 37, 39, 41 et 43 (ses fragments, silences exclus), −17,34 dBFS RMS, −18,70 sans le lead : 1,36 dB
Lead check: Arp, mesures 49–56 (filtre à 1,2 kHz), −16,57 dBFS RMS, −17,63 sans le lead : 1,06 dB
Lead check: Arp, mesures 61–64 (fin de l'ouverture), −16,36 dBFS RMS, −17,64 sans le lead : 1,28 dB
Lead check: Arp, mesures 65–72 (section la plus dense, filtre ouvert), −16,42 dBFS RMS, −17,66 sans le lead : 1,24 dB
Lead check: Arp, mesures 73–84 (seul avec la pédale et la texture), −22,31 dBFS RMS, −25,13 sans le lead : 2,82 dB ; 85–92 : 3,04 dB (bord de la fourchette, il porte seul la fin)

**Master** : Compressor −12 dB ratio 2, compensation 9,5 dB, puis Ceiling −0,3 dB ; rendu : crête −0,3 dBFS, −19,0 dBFS RMS ; crête 11 dB au moins au-dessus du RMS (profil : pas de master écrasé).

**Laissé à l'oreille** : la couleur du passe-bas de la basse, la longueur de la queue de la nappe à 48.3, la dose d'Echo de l'arpège quand il reste seul.

**Version suivante** : une source de bruit filtré à la place du charley de texture ; un arpège en triolets sur 81–84.

## Contrôle

```

[notes] 'Boucle'  bars=4 grid=8 notes=36
  OK     all 36 notes are in D dorian

[drums] 'Pouls lent'  bars=2 grid=16 notes=6

[notes] 'Cellule basse'  bars=2 grid=8 notes=6
  OK     all 6 notes are in D dorian
  INFO   contour: range 7 semitones, highest note occurs 1x, steps 2 / leaps 1, up 7 / down 0 semitones, 3.0 notes per bar

[drums] 'Beat balancé'  bars=1 grid=16 notes=5

[drums] 'Charley balancé'  bars=1 grid=16 notes=8
  NOTE   no kick in this pattern: fine if another part carries the pulse

[notes] 'Chant A'  bars=8 grid=8 notes=20
  OK     all 20 notes are in D dorian
  INFO   contour: range 10 semitones, highest note occurs 1x, steps 8 / leaps 9, up 27 / down 22 semitones, 2.5 notes per bar

[notes] 'Chant B'  bars=8 grid=8 notes=20
  OK     all 20 notes are in D dorian
  INFO   contour: range 10 semitones, highest note occurs 1x, steps 12 / leaps 6, up 19 / down 19 semitones, 2.5 notes per bar

[notes] 'Nappe mélodie'  bars=8 grid=1 notes=12
  OK     all 12 notes are in D dorian

[drums] 'Beat droit'  bars=1 grid=16 notes=6

[drums] 'Charley droit'  bars=1 grid=16 notes=10
  NOTE   no kick in this pattern: fine if another part carries the pulse

[notes] 'Basse droite'  bars=8 grid=16 notes=48
  OK     all 48 notes are in D dorian
  INFO   contour: range 17 semitones, highest note occurs 2x, steps 0 / leaps 7, up 38 / down 21 semitones, 6.0 notes per bar
  INFO   contour: all steps or all leaps; strong lines balance the two

[notes] 'Chant écho'  bars=8 grid=8 notes=10
  OK     all 10 notes are in D dorian
  INFO   contour: range 8 semitones, highest note occurs 1x, steps 4 / leaps 5, up 15 / down 10 semitones, 1.2 notes per bar

[notes] 'Arp B'  bars=4 grid=16 notes=24
  OK     all 24 notes are in D minor
  INFO   contour: range 19 semitones, highest note occurs 1x, steps 2 / leaps 20, up 48 / down 36 semitones, 6.0 notes per bar

[notes] 'Basse B'  bars=4 grid=16 notes=24
  OK     all 24 notes are in D minor
  INFO   contour: range 16 semitones, highest note occurs 1x, steps 2 / leaps 1, up 16 / down 0 semitones, 6.0 notes per bar

[notes] 'Nappe B'  bars=4 grid=1 notes=9
  OK     all 9 notes are in D minor

[notes] 'Arp B plein'  bars=4 grid=16 notes=40
  OK     all 40 notes are in D minor
  INFO   contour: range 19 semitones, highest note occurs 1x, steps 2 / leaps 37, up 94 / down 79 semitones, 10.0 notes per bar

[notes] 'Arp B bascule'  bars=4 grid=16 notes=40
  WARN   4 note(s) outside D minor: F#4 at bar 3 beat 1, F#5 at bar 3 beat 2.25, F#4 at bar 3 beat 3, F#5 at bar 3 beat 4.25. Keep each one only if it is a decision.
  INFO   contour: range 19 semitones, highest note occurs 1x, steps 2 / leaps 37, up 94 / down 79 semitones, 10.0 notes per bar

[notes] 'Nappe B bascule'  bars=4 grid=1 notes=12
  WARN   1 note(s) outside D minor: F#4 at bar 3 beat 1. Keep each one only if it is a decision.

[notes] 'Arp C'  bars=4 grid=16 notes=24
  OK     all 24 notes are in D minor
  INFO   contour: range 15 semitones, highest note occurs 1x, steps 0 / leaps 23, up 53 / down 45 semitones, 6.0 notes per bar
  INFO   contour: all steps or all leaps; strong lines balance the two

[notes] 'Arp D'  bars=4 grid=8 notes=9
  OK     all 9 notes are in D minor
  INFO   contour: range 12 semitones, highest note occurs 2x, steps 0 / leaps 8, up 24 / down 12 semitones, 2.2 notes per bar
  INFO   contour: the highest note repeats; a memorable line usually has a single peak
  INFO   contour: all steps or all leaps; strong lines balance the two

[notes] 'Arp fin'  bars=4 grid=4 notes=4
  OK     all 4 notes are in D minor
  INFO   contour: range 12 semitones, highest note occurs 1x, steps 0 / leaps 3, up 12 / down 0 semitones, 1.0 notes per bar
  INFO   contour: all steps or all leaps; strong lines balance the two

[notes] 'Basse pédale'  bars=4 grid=1 notes=2
  OK     all 2 notes are in D minor

[drums] 'Texture 332'  bars=1 grid=16 notes=3
  NOTE   no kick in this pattern: fine if another part carries the pulse

[arrangement] tempo=112
  S1             bars   1-12  (12) 2 parts
                 edits: Pouls lent [to=12.3]
  S2a            bars  13-20  ( 8) 5 parts
                 edits: Boucle [to=17]
  S2b            bars  21-28  ( 8) 4 parts
                 edits: Beat balancé [mute=28]; Charley balancé [mute=28]; Cellule basse [mute=28]
  S3a            bars  29-36  ( 8) 4 parts
  S3b            bars  37-44  ( 8) 5 parts
  S3c            bars  45-48  ( 4) 4 parts
                 edits: Beat droit [to=48.3]; Charley droit [to=48.3]; Basse droite [to=48.3]
  S4a            bars  49-56  ( 8) 5 parts
  S4b            bars  57-64  ( 8) 5 parts
  S4c            bars  65-72  ( 8) 5 parts
  S5a            bars  73-84  (12) 3 parts
  S5b            bars  85-92  ( 8) 3 parts
                 edits: Basse pédale [to=89]
  S5c            bars  93-96  ( 4) 1 parts
  total 96 bars

[automation] 'Boucle coupure'  part='Boucle' cc=74 (cutoff) curve=ease-in points=3

[automation] 'Charley balancement'  part='Charley balancé' cc=20 (cc20) curve=step points=2
  NOTE   target is a drum pattern: the CC goes to MIDI channel 10

[automation] 'Nappe volume'  part='Nappe mélodie' cc=7 (volume) curve=ease-in points=3

[automation] 'Arp coupure'  part='Arp B' cc=74 (cutoff) curve=ease-in points=4

[automation] 'Arp volume'  part='Arp B' cc=7 (volume) curve=linear points=5

[automation] 'Batterie volume'  part='Pouls lent' cc=7 (volume) curve=step points=2
  NOTE   target is a drum pattern: the CC goes to MIDI channel 10

[automation] 'Basse volume'  part='Cellule basse' cc=7 (volume) curve=step points=3

RESULT ok
```
