# Reflets

Instrumental électronique mélancolique, à feu doux, 96 bpm, **Do mineur** (avec une visite de **Mi♭ mineur** de 49 à 64), 96 mesures (4 min 00). Le titre : un même thème de huit mesures, regardé six fois sous un autre jour. Rien ne s'ajoute pour faire monter le morceau ; à chaque section un seul paramètre change (le rythme, le registre, la tonalité, la texture), et le thème revient à la fin tel qu'il était, sauf sa dernière note.

## Brief et contraintes

- **Brief** : passage du 2026-12-06, sans profil de style ; forme imposée par le brief, F4 ; le lead doit se fondre dans le morceau (règles de `mix.md` › Levels).
- **Tempo** : 96 bpm, 4/4. Les fiches précédentes étaient à 122, 118, 140 et 108 : ici plus lent, pour que le thème respire.
- **Tonalité** : Do mineur naturel ; Mi♭ mineur naturel de 49 à 64 (une tierce mineure plus haut : le thème, les accords et la basse transposés tels quels) ; retour en Do mineur à 65, vu depuis son relatif (le cycle part de Mi♭ majeur).
- **Palette** (rôles, puis familles de sons) :
  - pouls : batterie (grosse caisse, clap) et un charley sur sa piste ;
  - basse : un sub rond (triangle) ;
  - harmonie : des accords pincés (dent de scie pincée), une nappe lente ; dans la variation 4, un arpège tiré d'accords tenus ;
  - lead : le chant (carré derrière un passe-bas) porte le thème ; une cloche (sinus) joue le canon puis le squelette ;
  - texture : la nappe, et l'arpège de la variation 4.
- **Longueur** : 96 mesures, six sections de 16.
- **Contraintes** :
  1. **Le thème ne change jamais de notes** : il est transposé, déplacé à la basse, renversé, réduit à son squelette, mais aucune variation ne lui ajoute une note ; seule sa dernière note change, à la dernière mesure.
  2. **Six notes** : le thème n'utilise que Do, Mi♭, Fa, Sol, La♭ et Si♭ (pas de Ré).
  3. **Aucun roulement, aucune cymbale** : chaque couture se fait par un retrait (un temps ou une mesure de vide), jamais par un ajout.
- **Hypothèses** : pas de voix, pas de source de bruit ; sons d'usine de Faulk tordus.
- **Profil de style** : aucun.

## Boucle de départ

Le thème d'abord (c'est la forme), puis ce qui le porte.

```pattern notes "Theme" bars=8 grid=8 octave=4 key="C minor" role=lead
G4 - - Eb4 - F4 G4 - | Bb4 - - - G4 - . . | C5 - - Bb4 - G4 Eb4 - | F4 - - - - - . . | Ab4 - - G4 - F4 Eb4 - | F4 - G4 - Ab4 - C5 - | Eb5 - - C5 - Bb4 G4 - | Bb4 - - - - - . .
```

Huit mesures, deux par accord. Une croche pointée posée, une réponse, une tenue ; le sommet (Mi♭5) n'arrive qu'une fois, à la mesure 7, et la phrase finit sur Si♭4, la tierce de l'accord de Sol mineur : elle ne se referme pas.

```pattern notes "Accords A" bars=8 grid=8 octave=4 key="C minor" role=chords
G3+C4+Eb4 . . G3+C4+Eb4 . . G3+C4+Eb4 . | G3+C4+Eb4 . . G3+C4+Eb4 . . G3+C4+Eb4 . | Ab3+C4+Eb4 . . Ab3+C4+Eb4 . . Ab3+C4+Eb4 . | Ab3+C4+Eb4 . . Ab3+C4+Eb4 . . Ab3+C4+Eb4 . | Ab3+C4+F4 . . Ab3+C4+F4 . . Ab3+C4+F4 . | Ab3+C4+F4 . . Ab3+C4+F4 . . Ab3+C4+F4 . | G3+C4+D4 . . G3+C4+D4 . . G3+C4+D4 . | G3+Bb3+D4 . . G3+Bb3+D4 . . G3+Bb3+D4 .
```

Do m – La♭ – Fa m – Sol sus4 puis Sol m, deux mesures par accord, frappés en 3 + 3 + 2. Les voix bougent d'un degré au plus d'un accord à l'autre.

```pattern notes "Basse A" bars=8 grid=8 octave=2 key="C minor" role=bass
C2 - - C2 - . G1 - | C2 - - C2 - . Bb1 - | Ab1 - - Ab1 - . Eb2 - | Ab1 - - Ab1 - . G1 - | F1 - - F1 - . C2 - | F1 - - F1 - . Ab1 - | G1 - - G1 - . D2 - | G1 - - G1 - . Bb1 -
```

La fondamentale deux fois (croche pointée), puis une note de passage sur le quatrième temps ; fondamentale à chaque changement d'accord.

```pattern drums "Beat A" bars=1 grid=16
Kick  |x.........x.....|
Clap  |....x.......x...|
```

```pattern drums "Charley 8" bars=1 grid=16
CHat  |x.o.x.o.x.o.x.o.|
```

Le rythme le plus simple qui tienne : grosse caisse sur 1 et sur le « et » de 3, clap sur 2 et 4, croches au charley (une forte, une fantôme).

## Variations

1. **Beat demi** (rythme) : la même mesure lue en demi-temps, sur deux mesures, le clap sur le troisième temps.

```pattern drums "Beat demi" bars=2 grid=16
Kick  |x..........x....|x.....x.........|
Clap  |........x.......|........x.......|
```

2. **Charley 16** (rythme) : des doubles croches, que le device Swing (grille 1/16) balance ; les croches de « Charley 8 » restent droites sous le même device.

```pattern drums "Charley 16" bars=1 grid=16
CHat  |x.oox.oox.oox.oo|
```

3. **Nappe A** (texture) : deux voix tenues, deux mesures par accord.

```pattern notes "Nappe A" bars=8 grid=1 octave=3 key="C minor" role=pad
Eb3+G3 - Eb3+Ab3 - F3+Ab3 - D3+G3 -
```

4. **Basse theme** (registre) : le thème, deux octaves plus bas, à la basse ; aucune note changée.

```pattern notes "Basse theme" bars=8 grid=8 octave=2 key="C minor" role=bass
G2 - - Eb2 - F2 G2 - | Bb2 - - - G2 - . . | C3 - - Bb2 - G2 Eb2 - | F2 - - - - - . . | Ab2 - - G2 - F2 Eb2 - | F2 - G2 - Ab2 - C3 - | Eb3 - - C3 - Bb2 G2 - | Bb2 - - - - - . .
```

5. **Theme renverse** (mélodie) : le thème en miroir autour de Sol4, dans la gamme (ce qui montait descend). La dernière note est pliée de Mi♭ à Ré pour tenir l'accord de Sol mineur ; le Ré de la mesure 3 sur l'accord de La♭ (sa quarte augmentée) est voulu, une couleur lydienne. Le renversement a son extrême en bas (Si♭3, une seule fois, le miroir du sommet) ; son Si♭4 revient trois fois : le contrôle le signalera, c'est le miroir du Mi♭4 du thème.

```pattern notes "Theme renverse" bars=8 grid=8 octave=4 key="C minor" role=lead
G4 - - Bb4 - Ab4 G4 - | Eb4 - - - G4 - . . | D4 - - Eb4 - G4 Bb4 - | Ab4 - - - - - . . | F4 - - G4 - Ab4 Bb4 - | Ab4 - G4 - F4 - D4 - | Bb3 - - D4 - Eb4 G4 - | D4 - - - - - . .
```

6. **Beat B** (rythme) : une grosse caisse de plus, sur le « et » de 2.

```pattern drums "Beat B" bars=1 grid=16
Kick  |x.....x...x.....|
Clap  |....x.......x...|
```

7. **Mi♭ mineur** (tonalité) : thème, accords, basse et nappe transposés d'une tierce mineure (trois demi-tons), sans une note changée.

```pattern notes "Theme mib" bars=8 grid=8 octave=4 key="Eb minor" role=lead
Bb4 - - Gb4 - Ab4 Bb4 - | Db5 - - - Bb4 - . . | Eb5 - - Db5 - Bb4 Gb4 - | Ab4 - - - - - . . | B4 - - Bb4 - Ab4 Gb4 - | Ab4 - Bb4 - B4 - Eb5 - | Gb5 - - Eb5 - Db5 Bb4 - | Db5 - - - - - . .
```

```pattern notes "Accords mib" bars=8 grid=8 octave=4 key="Eb minor" role=chords
Bb3+Eb4+Gb4 . . Bb3+Eb4+Gb4 . . Bb3+Eb4+Gb4 . | Bb3+Eb4+Gb4 . . Bb3+Eb4+Gb4 . . Bb3+Eb4+Gb4 . | B3+Eb4+Gb4 . . B3+Eb4+Gb4 . . B3+Eb4+Gb4 . | B3+Eb4+Gb4 . . B3+Eb4+Gb4 . . B3+Eb4+Gb4 . | B3+Eb4+Ab4 . . B3+Eb4+Ab4 . . B3+Eb4+Ab4 . | B3+Eb4+Ab4 . . B3+Eb4+Ab4 . . B3+Eb4+Ab4 . | Bb3+Eb4+F4 . . Bb3+Eb4+F4 . . Bb3+Eb4+F4 . | Bb3+Db4+F4 . . Bb3+Db4+F4 . . Bb3+Db4+F4 .
```

```pattern notes "Basse mib" bars=8 grid=8 octave=2 key="Eb minor" role=bass
Eb2 - - Eb2 - . Bb1 - | Eb2 - - Eb2 - . Db2 - | B1 - - B1 - . Gb2 - | B1 - - B1 - . Bb1 - | Ab1 - - Ab1 - . Eb2 - | Ab1 - - Ab1 - . B1 - | Bb1 - - Bb1 - . F2 - | Bb1 - - Bb1 - . Db2 -
```

```pattern notes "Nappe mib" bars=8 grid=1 octave=3 key="Eb minor" role=pad
Gb3+Bb3 - Gb3+B3 - Ab3+B3 - F3+Bb3 -
```

8. **Canon** (forme) : le thème en Mi♭ mineur à la cloche, deux mesures après le chant. Le bloc est écrit tourné de deux mesures (ses mesures 1–2 sont les mesures 7–8 du thème) pour que la fenêtre `from=51` le fasse entrer au bon endroit ; dans Faulk c'est le clip du thème posé à la mesure 51. Aux mesures 55–56 la voix du canon frotte (sa sixte mineure sur l'accord de dominante) : c'est la tension du canon, elle se résout à 57, où la cloche passe au-dessus du chant.

```pattern notes "Canon" bars=8 grid=8 octave=4 key="Eb minor" role=melody
Gb5 - - Eb5 - Db5 Bb4 - | Db5 - - - - - . . | Bb4 - - Gb4 - Ab4 Bb4 - | Db5 - - - Bb4 - . . | Eb5 - - Db5 - Bb4 Gb4 - | Ab4 - - - - - . . | B4 - - Bb4 - Ab4 Gb4 - | Ab4 - Bb4 - B4 - Eb5 -
```

9. **Squelette** (réduction) : une note par mesure, la première note forte de chaque mesure du thème, à la cloche.

```pattern notes "Squelette" bars=8 grid=1 octave=4 key="C minor" role=lead
G4 Bb4 C5 F4 Ab4 C5 Eb5 Bb4
```

10. **Arp tenu, Nappe D, Basse D** (harmonie et texture) : sous le squelette, un autre cycle, vu depuis le relatif majeur : Mi♭ – Fa m7 – La♭ maj7 – Do m7, deux mesures par accord. « Arp tenu » ne contient que des accords tenus ; dans Faulk, le device Cascade en fait l'arpège (montant-descendant, en croches puis en doubles croches à 73).

```pattern notes "Arp tenu" bars=8 grid=1 octave=4 key="C minor" role=chords
G3+Bb3+Eb4 - Ab3+C4+Eb4 - G3+C4+Eb4 - Bb3+C4+G4 -
```

```pattern notes "Nappe D" bars=8 grid=1 octave=3 key="C minor" role=pad
Eb3+Bb3 - F3+C4 - Ab3+C4 - G3+C4 -
```

```pattern notes "Basse D" bars=8 grid=1 octave=2 key="C minor" role=bass
Eb2 - F2 - Ab1 - C2 -
```

11. **La dernière mesure** (le détail changé du retour) : le thème finit enfin sur la tonique. Cinq blocs d'une mesure, joués une seule fois à 96.

```pattern notes "Derniere note" bars=1 grid=1 octave=5 key="C minor" role=lead
C5@75
```

```pattern notes "Accord final" bars=1 grid=1 octave=4 key="C minor" role=chords
G3+C4+Eb4
```

```pattern notes "Basse finale" bars=1 grid=1 octave=2 key="C minor" role=bass
C2
```

```pattern notes "Nappe finale" bars=1 grid=1 octave=3 key="C minor" role=pad
C3+G3
```

```pattern notes "Cloche do" bars=1 grid=1 octave=6 key="C minor" role=melody
C6@50
```

Les deux dernières notes des leads sont jouées plus doucement (vélocités 75 et 50, réglées après la mesure de la dernière mesure : 5,1 dB à vélocité 100, 2,6 dB ainsi).

Vingt-six blocs : plus que la vingtaine conseillée. Quatre sont des copies transposées (une note près : aucune), cinq sont les blocs d'une mesure de la fin, « Canon » est le thème tourné.

## Arrangement

Form: F4 Thème et variations

```arrangement tempo=96
section Theme a      1-8    : Accords A, Theme
section Theme b      9-16   : Accords A, Theme, Basse A, Beat A, Charley 8
section Variation 1  17-32  : Beat demi [to=32.3], Charley 16 [to=32.3], Accords A [to=32.3], Basse A [to=32.3], Nappe A [to=32.3], Theme
section Variation 2  33-48  : Beat A [to=48.3], Charley 8 [to=48.3], Accords A [to=48.3], Nappe A [to=48.3], Basse theme, Theme renverse [from=41 to=48.3]
section Variation 3  49-64  : Beat B, Charley 8, Accords mib, Nappe mib, Basse mib, Theme mib, Canon [from=51]
section Variation 4  65-80  : Arp tenu [to=80], Nappe D [to=80], Basse D [to=80], Charley 8 [to=80], Squelette
section Retour a     81-88  : Accords A, Theme
section Retour b     89-95  : Accords A, Theme, Basse A, Beat A, Charley 8
section Final        96-96  : Derniere note, Accord final, Basse finale, Nappe finale, Cloche do
```

Cycles d'accords par section :

- Thème (1–16), variation 1 (17–32), variation 2 (33–48), retour (81–95) : **Do m – La♭ – Fa m7 – Sol sus4 / Sol m**, deux mesures par accord. Le même cycle sur quatre sections : c'est la forme (les variations gardent les accords) et la contrainte 1.
- Variation 3 (49–64) : le même cycle en **Mi♭ mineur** : Mi♭ m – Do♭ (Si) – La♭ m7 – Si♭ sus4 / Si♭ m.
- Variation 4 (65–80) : **Mi♭ – Fa m7 – La♭ maj7 – Do m7**, deux mesures par accord : Do mineur regardé depuis son relatif majeur ; le squelette du thème y tombe sur des notes d'accord à chaque mesure.
- Final (96) : Do m, seul.

Longueurs irrégulières, voulues : « Retour b » fait 7 mesures et « Final » 1 (la dernière mesure du thème est remplacée).

Coutures :

- 8 → 9 : la batterie et la basse entrent sur le temps, sans annonce (contrainte 3).
- 16 → 17 : le rythme change de lecture, la nappe entre ; rien ne s'arrête.
- 32 → 33 : tout s'arrête à 32.3 sauf le chant, qui tient sa dernière note jusqu'au quatrième temps ; un temps de vide.
- 48 → 49 : tout s'arrête à 48.3 sauf la basse, qui tient la dernière note du thème ; puis la tonalité saute d'une tierce.
- 64 → 65 : la cloche finit sa montée (mesure 6 du thème) et se pose sur la première note du squelette ; la grosse caisse disparaît.
- 80 → 81 : une mesure où seule la cloche tient son Si♭4.
- 95 → 96 : le thème s'arrête avant sa dernière mesure, remplacée par l'accord final.

Événements uniques :

1. **32.3** : tout se tait sauf le chant (deux temps), première respiration du morceau.
2. **33.1** (structurel, échange de rôles) : le thème passe à la basse ; le chant se tait huit mesures, puis répond par le thème renversé (41).
3. **48.3** : la basse seule tient Si♭2 avant le saut de tonalité.
4. **57.1** : la cloche, en canon, passe au-dessus du chant (son Sol♭5 pendant que le chant recommence sur Si♭4) : la seule fois où la seconde voix domine.
5. **80** (structurel, une mesure presque vide) : seule la cloche tient ; le retour entre sur ce silence.
6. **96.1** : le Do6 de la cloche, la seule note du morceau à cette hauteur, sur l'accord final.

## Automation

```automation "Chant coupure" part="Theme mib" param=cutoff curve=ease-in
49.1 64, 57.1 64, 64.4 100 step, 65.1 64
```

Le passe-bas du chant reste fermé (900 Hz = 64) tout le morceau, sauf au second tour de la variation 3 : il s'ouvre d'une octave (1,8 kHz = 100) de 57 à 64, lentement puis vite, et retombe d'un coup à 65. Ouverture bornée à une octave, sans baisse de volume.

```automation "Nappe volume" part="Nappe A" param=volume
17.1 70, 32.1 88 step, 65.1 105 step, 81.1 88 step, 96.1 88 ease-out, 96.4 40
```

La nappe entre bas (70 = −16 dB) et monte à son niveau (88 = −12 dB) pendant la variation 1 ; elle passe à −8 dB (105) quand elle porte la variation 4 ; elle s'éteint sur la dernière mesure, vite puis lentement.

```automation "Arp division" part="Arp tenu" cc=20 curve=step
65.1 40, 73.1 80
```

La Division de Cascade : croches (40) au premier tour de la variation 4, doubles croches (80) au second. En paliers.

```automation "Basse volume" part="Basse theme" param=volume curve=step
1.1 90, 33.1 90, 49.1 90
```

Écrit d'abord avec 2 dB de plus sur 33–48 (la basse y porte le thème) ; retiré après mesure : à −4 dB la basse se lisait 5,1 dB au-dessus du reste, 3,8 dB à −6 dB. Le couloir reste, à plat (90 = −6 dB).

```automation "Charley volume" part="Charley 8" param=volume curve=step
1.1 90, 65.1 70, 81.1 90
```

Le charley recule de 4 dB (70 = −22 dB) sous le squelette.

```automation "Chant volume" part="Theme" param=volume curve=step
1.1 84, 9.1 96, 41.1 100, 81.1 84, 89.1 96
```

Ajouté après le contrôle des leads : le chant en paliers. −12 dB (84) là où il n'a que les accords avec lui (1–8, 81–88), −9 dB (96) sur le groove, −8 dB (100) de 41 à 64 (le renversement sous la basse, puis le canon). Dans Faulk, un sixième point à 49 répète −8 dB.

```automation "Accords volume" part="Accords A" param=volume curve=step
1.1 105, 9.1 88, 81.1 105, 89.1 88
```

Ajouté après le contrôle des leads : les accords à −8 dB (105) quand ils portent seuls le thème (1–8, 81–88), −12 dB (88) ailleurs.

## Notes de finition

Sons (Faulk), chacun parti d'un preset d'usine de l'Oscillator puis tordu :

- **Basse** : Round Bass (triangle).
- **Accords** : Glass Pluck passé en dent de scie, derrière un Filter passe-bas à 1,2 kHz ; Reverb « Piece ».
- **Nappe** : Soft Pad, attaque 300 ms ; Bloom Ensemble ; Reverb longue.
- **Chant** (lead 1) : Square Lead derrière un Filter passe-bas (900 Hz, ouvert à 1,8 kHz sur 57–64) ; Echo 1/4 léger ; Reverb « Piece ».
- **Cloche** (lead 2) : Oscillator en sinus, attaque 10 ms, maintien 100 %, relâchement 600 ms ; Echo 1/4 ; Reverb « Piece ».
- **Arp** : Cascade (montant-descendant, Division automatisée) devant Glass Pluck en dent de scie ; Echo 1/8 pointé ; Reverb « Piece ».
- **Batterie** : Drums d'usine. **Charley** : Drums sur sa piste, derrière Swing (grille 1/16).
- **Master** : Compressor (seuil −12 dB, ratio 2), Ceiling −0,3 dB.

Mix: Batterie: −10 dB, C, avant (pas de Reverb), pas de largeur, 40–100 Hz et le claquement du clap
Mix: Basse: −6 dB partout (les 2 dB de plus prévus sur 33–48 retirés après mesure), C, avant (pas de Reverb), pas de largeur, 40–310 Hz (Fa1 à Mi♭3)
Mix: Charley: −18 dB (−22 dB sur 65–80), L25, milieu (pas de Reverb), pas de largeur, au-dessus de 5 kHz
Mix: Accords: −12 dB par un couloir en paliers (−8 dB sur 1–8 et 81–88, où ils portent seuls le thème), R15, milieu (Reverb « Piece » taille 0,4 mélange 0,2 ; Filter passe-bas 1,2 kHz), pas de largeur, 200 Hz–1,2 kHz (Sol3 à Fa4)
Mix: Nappe: −12 dB par un couloir (−16 à l'entrée, −8 sur 65–80, fondu sur 96), C, arrière (Reverb taille 0,8 amortissement 0,7 mélange 0,45), Bloom ensemble, Compressor à l'écoute de la batterie (seuil −30 dB, ratio 4), 150 Hz–2 kHz (Ré3 à Do4)
Mix: Arp: −13 dB, R20, milieu (Echo 1/8 pointé ; Reverb « Piece »), pas de largeur, 200 Hz–3 kHz
Mix: Chant: −9 dB par un couloir en paliers (3 dB sous le fader de la basse ; −12 dB sur 1–8 et 81–88, −8 dB de 41 à 64), C, bord avant de la pièce (Echo 1/4, Reverb « Piece » ; Filter passe-bas 900 Hz à 1,8 kHz sur 57–64, une octave, sans baisse de volume), pas de largeur, 300 Hz–1,8 kHz (Si♭3 à Sol♭5)
Mix: Cloche: −8 dB (2 dB sous le fader de la basse), C, bord avant de la pièce (Echo 1/4, Reverb « Piece »), pas de largeur, 350 Hz–1,1 kHz (Fa4 à Do6), filtre ouvert (sinus)
Mono check: 1, 3 et 4 par lecture (batterie, basse et les deux leads à C ; Bloom seulement sur la nappe ; aucune piste à fond d'un côté) ; 2 sans objet (pas de paire en miroir). Balance lue sur le rendu : gauche −16,86, droite −16,93 dBFS RMS sur tout le morceau (gauche 0,07 dB plus forte) ; sections 0,0 à 0,2 dB ; dernière mesure 0,8 dB à droite et queue 2,3 dB à droite (la réverbération de la nappe sur l'accord tenu) ; l'oreille reste à faire
Lead check: Chant, seul lead, filtre fermé : mesures 1–8 (avec les accords seuls) −21,3 dBFS RMS, −23,2 sans le lead : 1,9 dB ; 9–16 : −16,6, −17,9 : 1,4 dB ; 17–24 : 1,4 dB ; 25–31 : 1,4 dB ; 41–47 (le renversement, sous la basse qui porte le thème) : −16,1, −17,7 : 1,6 dB ; 81–88 : 1,9 dB ; 89–95 : 1,5 dB (panneau Niveau et les deux exports, à 0,05 dB près). Avec la cloche en canon : 49–56, filtre fermé : −15,0, −16,2 sans le chant : 1,2 dB ; 61–64, fin de l'ouverture (900 Hz à 1,8 kHz, une octave, sans baisse de volume) : −14,6, −15,7 : 1,1 dB (panneau, le chant seul coupé ; les deux leads coupés ensemble, exports : 2,5 et 2,8 dB). Premier tour, chant à −9 dB partout et accords à −12 : 6,3 dB sur 1–8 (sur le mix), 1,0 dB sur 41–47 et 49–56, 0,9 dB en fin d'ouverture (enterré)
Lead check: Cloche (sinus, 2 dB sous le fader de la basse) : en canon avec le chant, mesures 51–58 : −14,7 dBFS RMS, −16,0 sans la cloche : 1,3 dB ; 59–64 : 1,3 dB (panneau) ; seul lead, le squelette, 65–72 : −16,7, −19,2 : 2,5 dB ; 73–79 : −16,4, −18,7 : 2,3 dB (panneau et exports). Dernière mesure (les deux leads sur l'accord final) : −17,4, −20,0 : 2,6 dB
Lead check: Basse (elle porte le thème, 33–40, aucun autre lead) : −17,9 dBFS RMS, −21,7 sans la basse : 3,8 dB (le bord de la fourchette : c'est aussi la fondation, gardée telle quelle ; 5,1 dB avec les 2 dB de plus)

Humanisation : le balancement du charley de la variation 1 (Swing 1/16) ; rien d'autre.

Laissé à l'oreille : la couleur du chant, la tension du canon aux mesures 55–56, le niveau de l'arpège sous le squelette, le pompage de la nappe (réduction lue : moins de 1 dB), la basse quand elle porte le thème.

Master mesuré : crête −0,3 dBFS, −16,9 dBFS RMS, facteur de crête 16,6 dB. RMS par section : thème a −21,3 ; thème b −16,6 ; variation 1 −16,6 ; variation 2 −17,9 puis −16,3 ; variation 3 −15,0 puis −14,8 ; variation 4 −16,7 puis −16,8 ; retour a −21,3 ; retour b −16,5 ; final −17,4 dBFS. La variation 3 (le canon, un ton et demi plus haut) est le sommet, 1,6 dB au-dessus du groove.

Version suivante : un vrai changement de mesure pour une des variations ; le renversement à la cloche plutôt qu'au chant.

## Contrôle

`python sheet_tool.py check fiche-reflets.md` :

```
[notes] 'Theme'  bars=8 grid=8 notes=24
  OK     all 24 notes are in C minor
  INFO   contour: range 12 semitones, highest note occurs 1x, steps 11 / leaps 12, up 32 / down 29 semitones, 3.0 notes per bar

[notes] 'Accords A'  bars=8 grid=8 notes=72
  OK     all 72 notes are in C minor

[notes] 'Basse A'  bars=8 grid=8 notes=24
  OK     all 24 notes are in C minor
  INFO   contour: range 10 semitones, highest note occurs 1x, steps 5 / leaps 10, up 32 / down 34 semitones, 3.0 notes per bar

[drums] 'Beat A'  bars=1 grid=16 notes=4

[drums] 'Charley 8'  bars=1 grid=16 notes=8
  NOTE   no kick in this pattern: fine if another part carries the pulse

[drums] 'Beat demi'  bars=2 grid=16 notes=6

[drums] 'Charley 16'  bars=1 grid=16 notes=12
  NOTE   no kick in this pattern: fine if another part carries the pulse

[notes] 'Nappe A'  bars=8 grid=1 notes=8
  OK     all 8 notes are in C minor

[notes] 'Basse theme'  bars=8 grid=8 notes=24
  OK     all 24 notes are in C minor
  INFO   contour: range 12 semitones, highest note occurs 1x, steps 11 / leaps 12, up 32 / down 29 semitones, 3.0 notes per bar

[notes] 'Theme renverse'  bars=8 grid=8 notes=24
  OK     all 24 notes are in C minor
  INFO   contour: range 12 semitones, highest note occurs 3x, steps 11 / leaps 12, up 29 / down 34 semitones, 3.0 notes per bar
  INFO   contour: the highest note repeats; a memorable line usually has a single peak

[drums] 'Beat B'  bars=1 grid=16 notes=5

[notes] 'Theme mib'  bars=8 grid=8 notes=24
  OK     all 24 notes are in Eb minor
  INFO   contour: range 12 semitones, highest note occurs 1x, steps 11 / leaps 12, up 32 / down 29 semitones, 3.0 notes per bar

[notes] 'Accords mib'  bars=8 grid=8 notes=72
  OK     all 72 notes are in Eb minor

[notes] 'Basse mib'  bars=8 grid=8 notes=24
  OK     all 24 notes are in Eb minor
  INFO   contour: range 10 semitones, highest note occurs 1x, steps 5 / leaps 10, up 32 / down 34 semitones, 3.0 notes per bar

[notes] 'Nappe mib'  bars=8 grid=1 notes=8
  OK     all 8 notes are in Eb minor

[notes] 'Canon'  bars=8 grid=8 notes=24
  OK     all 24 notes are in Eb minor
  INFO   contour: range 12 semitones, highest note occurs 1x, steps 11 / leaps 12, up 29 / down 32 semitones, 3.0 notes per bar

[notes] 'Squelette'  bars=8 grid=1 notes=8
  OK     all 8 notes are in C minor
  INFO   contour: range 10 semitones, highest note occurs 1x, steps 1 / leaps 6, up 15 / down 12 semitones, 1.0 notes per bar

[notes] 'Arp tenu'  bars=8 grid=1 notes=12
  OK     all 12 notes are in C minor

[notes] 'Nappe D'  bars=8 grid=1 notes=8
  OK     all 8 notes are in C minor

[notes] 'Basse D'  bars=8 grid=1 notes=4
  OK     all 4 notes are in C minor
  INFO   contour: range 9 semitones, highest note occurs 1x, steps 1 / leaps 2, up 6 / down 9 semitones, 0.5 notes per bar

[notes] 'Derniere note'  bars=1 grid=1 notes=1
  OK     all 1 notes are in C minor

[notes] 'Accord final'  bars=1 grid=1 notes=3
  OK     all 3 notes are in C minor

[notes] 'Basse finale'  bars=1 grid=1 notes=1
  OK     all 1 notes are in C minor

[notes] 'Nappe finale'  bars=1 grid=1 notes=2
  OK     all 2 notes are in C minor

[notes] 'Cloche do'  bars=1 grid=1 notes=1
  OK     all 1 notes are in C minor

[arrangement] tempo=96
  Theme a        bars   1-8   ( 8) 2 parts
  Theme b        bars   9-16  ( 8) 5 parts
  Variation 1    bars  17-32  (16) 6 parts
                 edits: Beat demi [to=32.3]; Charley 16 [to=32.3]; Accords A [to=32.3]; Basse A [to=32.3]; Nappe A [to=32.3]
  Variation 2    bars  33-48  (16) 6 parts
                 edits: Beat A [to=48.3]; Charley 8 [to=48.3]; Accords A [to=48.3]; Nappe A [to=48.3]; Theme renverse [from=41 to=48.3]
  Variation 3    bars  49-64  (16) 7 parts
                 edits: Canon [from=51]
  Variation 4    bars  65-80  (16) 5 parts
                 edits: Arp tenu [to=80]; Nappe D [to=80]; Basse D [to=80]; Charley 8 [to=80]
  Retour a       bars  81-88  ( 8) 2 parts
  Retour b       bars  89-95  ( 7) 5 parts  <- length not a multiple of 4 bars
  Final          bars  96-96  ( 1) 5 parts  <- length not a multiple of 4 bars
  total 96 bars

[automation] 'Chant coupure'  part='Theme mib' cc=74 (cutoff) curve=ease-in points=4

[automation] 'Nappe volume'  part='Nappe A' cc=7 (volume) curve=linear points=6

[automation] 'Arp division'  part='Arp tenu' cc=20 (cc20) curve=step points=2

[automation] 'Basse volume'  part='Basse theme' cc=7 (volume) curve=step points=3

[automation] 'Charley volume'  part='Charley 8' cc=7 (volume) curve=step points=3
  NOTE   target is a drum pattern: the CC goes to MIDI channel 10

[automation] 'Chant volume'  part='Theme' cc=7 (volume) curve=step points=5

[automation] 'Accords volume'  part='Accords A' cc=7 (volume) curve=step points=4

RESULT ok
```

Notes du projet Faulk relues contre la fiche (`check_notes.py`, hauteurs, positions et longueurs par mesure) : 19 clips mélodiques sur 20 identiques ; le vingtième, « Canon », contient les notes de « Theme mib » posées à la mesure 51 (le bloc de la fiche est le même thème tourné de deux mesures pour la fenêtre `from=51` : ce qui sonne est identique). Les cinq clips de batterie relus dans `notes.tsv` (Beat A 4 notes, Beat demi 6, Beat B 5, Charley 8 8, Charley 16 12). Vélocités de la dernière mesure : Do5 à 75, Do6 à 50.
