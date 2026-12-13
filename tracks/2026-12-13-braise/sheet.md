# Braise

Instrumental sombre et chaud, 112 bpm, Fa mineur (dorien, puis éolien au sommet), 96 mesures de 4/4 (3 min 26). Un seul long crescendo : un ostinato de quatre noires presque inaudible grossit sans jamais s'arrêter, par transformation plus que par ajout (il se subdivise, son filtre s'ouvre, il se double à l'octave), jusqu'à un plateau où le cycle de deux accords s'ouvre en une grille qui descend d'un degré par mesure. Au plus dense, l'accord de Si♭ bascule de majeur à mineur. Puis tout se coupe sur un accord tenu sans tierce.

## Brief et contraintes

Form: F3 Single long crescendo

Profil : morzak

- **Brief** : passage du 2026-12-13, profil de style **morzak**, forme imposée par le brief (**F3**, 96 mesures) ; rester en 4/4 (#1167) ; chaque lead doit se fondre dans le morceau (`mix.md` › Levels, « Measure every lead »).
- **Tempo** : 112 bpm, le bas de la famille médiane du profil ; croches et doubles croches droites.
- **Tonalité** : Fa mineur. Mesures 1–64 en **Fa dorien** (le IV majeur, Si♭, avec son Ré bécarre) ; mesures 65–96 en **Fa mineur naturel** (Ré♭), sauf le Si♭ majeur des mesures 83 et 87.
- **Palette** (six rôles, six pistes) : ostinato (un pincé en dent de scie derrière un passe-bas, l'arpège qui porte la forme) ; basse mono (dent de scie derrière un passe-bas) ; nappe sombre (dent de scie lente) ; chant (sinus), la mélodie qui se développe ; boîte à rythmes (grosse caisse et clap) ; charley sur sa piste, l'élément de 3 à 8 kHz qui ne s'éteint pas.
- **Longueur** : 96 mesures.
- **Contraintes** :
  1. **Les sommets viennent du jeu, pas de l'empilement** (profil, « Where the style is going » 4) : à partir de la mesure 33 aucune piste n'entre plus ; tout ce qui grossit ensuite est une transformation (subdivision, filtre, octave, grille).
  2. **Une grille plus riche pour le dernier sommet seulement** (profil, « Where the style is going » 2) : le cycle Fa m – Si♭ tient 64 mesures, puis s'ouvre en Fa m – Mi♭ – Ré♭ – Do m, la basse descendant d'un degré par mesure.
  3. **L'ostinato garde son squelette** (la mienne) : les quatre noires de la mesure 1 (Do5 La♭4 Sol4 Do4, puis Ré5 Si♭4 La♭4 Ré4) restent sur les temps de toutes ses versions jusqu'à la mesure 64, et la basse les reprend deux octaves plus bas aux mesures 57–64.
- **Signature du profil** : la bascule de tierce, placée comme événement unique au moment le plus dense (Si♭ puis Si♭ m, mesures 83–84 et 87–88) ; le IV dorien à la place d'une dominante.
- **Hypothèses** : pas de voix, pas d'échantillons ; sons d'usine de Faulk tordus (Oscillator, Drums, Filter, Echo, Reverb, Bloom, Compressor, Ceiling).
- **Écarts au profil** : 3 min 26, juste sous les 3 min 30 du profil (la forme fixe 96 mesures) ; pas de sortie lente de 8 à 16 mesures, la forme veut une coupe : l'accord tenu dure huit mesures et le charley y bat encore quatre mesures, c'est le temps laissé à la fin. Écart à la forme : le chant entre à la mesure 33 (le profil veut une mélodie qui se développe) ; c'est la dernière entrée.

## Catalogue d'attributs

- **Son** : six rôles, sons simples ; un pincé pour l'arpège, une basse mono qui domine, peu de réverbération dans le grave.
- **Harmonie** : mineur modal ; un cycle de deux accords d'une mesure tenu 64 mesures (i – IV dorien), puis une grille de quatre accords pour le seul sommet (i – ♭VII – ♭VI – v) ; un accord qui change de tierce.
- **Mélodie** : un arpège en cascade qui évolue par section (noires, croches, doubles croches ; registre ; filtre) ; un chant exposé, varié, étendu au sommet, réduit à une note à la fin.
- **Rythme** : doubles croches droites, densité modérée, un seul roulement (mesure 64).
- **Forme** : un arc, le moment le plus dense tard (mesures 81–88, 84 à 92 %), une fin courte.
- **Mix** : le grave domine, peu de présence, une dynamique large (le niveau monte de section en section, le master ne l'écrase pas).

## Boucle de départ

L'ostinato d'abord, en noires : une cascade qui descend l'accord, avec la neuvième (Sol) sur Fa m et la septième (La♭) sur Si♭.

```pattern notes "Ost Q" bars=2 grid=4 octave=4 key="F dorian" role=arp
C5 Ab4 G4 C4 | D5 Bb4 Ab4 D4
```

```pattern drums "Hat 4" bars=1 grid=16
CHat  |..o...o...o...o.|
```

Le charley en fantôme sur les contretemps, dès la mesure 1 : il ne s'arrêtera qu'à la mesure 93.

```pattern notes "Nappe A" bars=2 grid=1 octave=3 key="F dorian" role=pad
F3+Ab3+C4+Eb4 F3+Bb3+D4+F4
```

Fa m7 puis Si♭ : le Fa3 ne bouge pas, les trois autres voix montent d'un degré.

```pattern notes "Basse longue" bars=2 grid=1 octave=2 key="F dorian" role=bass
F2 Bb1
```

## Variations

```pattern notes "Ost 8" bars=2 grid=8 octave=4 key="F dorian" role=arp
C5 F4 Ab4 F4 G4 F4 C4 Eb4 | D5 F4 Bb4 F4 Ab4 F4 D4 F4
```

Génération 1 (rythme) : en croches. Les quatre noires du départ restent sur les temps, un Fa en pédale entre elles.

```pattern notes "Ost 16" bars=2 grid=16 octave=4 key="F dorian" role=arp
C5 Ab4 F4 Ab4 Ab4 F4 C4 F4 G4 F4 C4 F4 C4 Eb4 F4 Ab4 | D5 Bb4 F4 Bb4 Bb4 F4 D4 F4 Ab4 F4 D4 F4 D4 F4 Ab4 Bb4
```

Génération 2 (rythme) : en doubles croches. Chaque noire du squelette ouvre une cascade de quatre notes ; le dernier temps remonte vers la mesure suivante. Le sommet répété (Do5, Ré5) est celui d'un arpège : gardé.

```pattern notes "Ost 16 double" bars=2 grid=16 octave=4 key="F dorian" role=arp
C4+C5 Ab3+Ab4 F3+F4 Ab3+Ab4 Ab3+Ab4 F3+F4 C3+C4 F3+F4 G3+G4 F3+F4 C3+C4 F3+F4 C3+C4 Eb3+Eb4 F3+F4 Ab3+Ab4 | D4+D5 Bb3+Bb4 F3+F4 Bb3+Bb4 Bb3+Bb4 F3+F4 D3+D4 F3+F4 Ab3+Ab4 F3+F4 D3+D4 F3+F4 D3+D4 F3+F4 Ab3+Ab4 Bb3+Bb4
```

Génération 3 (registre) : la même mesure doublée à l'octave inférieure.

```pattern notes "Basse croches" bars=2 grid=8 octave=2 key="F dorian" role=bass
F2 . F2 . . F2 . Eb2 | Bb1 . Bb1 . . Bb1 . C2
```

Génération 4 (rythme) : la basse quitte ses rondes pour des croches syncopées, la septième puis la quinte en levée.

```pattern notes "Basse squelette" bars=2 grid=4 octave=2 key="F dorian" role=bass
C3 Ab2 G2 C2 | D3 Bb2 Ab2 D2
```

Génération 5 (forme, échange de rôles) : la basse joue les quatre noires de la mesure 1, deux octaves plus bas. Elle quitte la fondamentale pendant huit mesures (quinte de Fa m, tierce de Si♭ sur les premiers temps) : la tension d'avant le plateau, voulue.

```pattern notes "Chant A" bars=8 grid=8 octave=5 key="F dorian" role=melody
C5 - - - . . Eb5 - | D5 - - - - - . . | C5 - - . Ab4 - C5 - | Bb4 - - - - - . . | C5 - - - . . Eb5 - | F5 - - - - - D5 - | C5 - - - Ab4 - G4 - | F4 - - - - - . .
```

Génération 6 (mélodie) : le chant exposé, peu de notes, un sommet (Fa5, mesure 6), au-dessus de l'ostinato.

```pattern notes "Chant B" bars=8 grid=8 octave=5 key="F dorian" role=melody
C5 - Eb5 - F5 - Eb5 - | D5 - - - - - Bb4 C5 | C5 - Eb5 - F5 - G5 - | F5 - - - D5 - - - | C5 - Eb5 - F5 - Eb5 - | D5 - - - F5 - D5 - | C5 - - - Ab4 - G4 - | F4 - - - - - . .
```

Génération 7 (mélodie) : le chant varié, les silences remplis par une montée, le sommet un ton plus haut (Sol5, mesure 3) ; la fin ne change pas.

```pattern notes "Ost grille" bars=4 grid=16 octave=4 key="F minor" role=arp
C4+C5 Ab3+Ab4 F3+F4 Ab3+Ab4 Ab3+Ab4 F3+F4 C3+C4 F3+F4 G3+G4 F3+F4 C3+C4 F3+F4 C3+C4 Eb3+Eb4 F3+F4 Ab3+Ab4 | Bb3+Bb4 G3+G4 Eb3+Eb4 G3+G4 G3+G4 Eb3+Eb4 Bb2+Bb3 Eb3+Eb4 F3+F4 Eb3+Eb4 Bb2+Bb3 Eb3+Eb4 Bb2+Bb3 Db3+Db4 Eb3+Eb4 G3+G4 | Ab3+Ab4 F3+F4 Db3+Db4 F3+F4 F3+F4 Db3+Db4 Ab2+Ab3 Db3+Db4 Eb3+Eb4 Db3+Db4 Ab2+Ab3 Db3+Db4 Ab2+Ab3 C3+C4 Db3+Db4 F3+F4 | G3+G4 Eb3+Eb4 C3+C4 Eb3+Eb4 Eb3+Eb4 C3+C4 G2+G3 C3+C4 F3+F4 C3+C4 G2+G3 C3+C4 G2+G3 Bb2+Bb3 C3+C4 Eb3+Eb4
```

Génération 8 (harmonie) : la grille du sommet, Fa m – Mi♭ – Ré♭ – Do m. La même cascade sur chaque accord, un degré plus bas à chaque mesure, toujours doublée.

```pattern notes "Basse grille" bars=4 grid=8 octave=2 key="F minor" role=bass
F2 . F2 F2 . F2 . F2 | Eb2 . Eb2 Eb2 . Eb2 . Eb2 | Db2 . Db2 Db2 . Db2 . Db2 | C2 . C2 C2 . C2 . Eb2
```

```pattern notes "Nappe grille" bars=4 grid=1 octave=3 key="F minor" role=pad
F3+Ab3+C4+Eb4 Eb3+G3+Bb3+Eb4 Db3+F3+Ab3+C4 C3+Eb3+G3+C4
```

```pattern notes "Chant C" bars=8 grid=8 octave=5 key="F minor" role=melody
C5 - Eb5 - F5 - Ab5 - | G5 - - - Eb5 - - - | F5 - - - Db5 - Eb5 - | Eb5 - - - C5 - - - | C5 - Eb5 - F5 - G5 - | G5 - - - Bb4 - Eb5 - | Db5 - - - F5 - Eb5 - | C5 - - - - - . .
```

Génération 9 (mélodie) : le chant étendu au sommet. Il monte dès la première mesure jusqu'au La♭5, le point le plus haut du morceau, puis suit la descente de la grille.

```pattern notes "Ost bascule" bars=4 grid=16 octave=4 role=arp
C4+C5 Ab3+Ab4 F3+F4 Ab3+Ab4 Ab3+Ab4 F3+F4 C3+C4 F3+F4 G3+G4 F3+F4 C3+C4 F3+F4 C3+C4 Eb3+Eb4 F3+F4 Ab3+Ab4 | Bb3+Bb4 G3+G4 Eb3+Eb4 G3+G4 G3+G4 Eb3+Eb4 Bb2+Bb3 Eb3+Eb4 F3+F4 Eb3+Eb4 Bb2+Bb3 Eb3+Eb4 Bb2+Bb3 Db3+Db4 Eb3+Eb4 G3+G4 | D4+D5 Bb3+Bb4 F3+F4 Bb3+Bb4 Bb3+Bb4 F3+F4 D3+D4 F3+F4 Ab3+Ab4 F3+F4 D3+D4 F3+F4 D3+D4 F3+F4 Ab3+Ab4 Bb3+Bb4 | Db4+Db5 Bb3+Bb4 F3+F4 Bb3+Bb4 Bb3+Bb4 F3+F4 Db3+Db4 F3+F4 Ab3+Ab4 F3+F4 Db3+Db4 F3+F4 Db3+Db4 F3+F4 Ab3+Ab4 Bb3+Bb4
```

Génération 10 (harmonie, la signature) : Fa m – Mi♭ – **Si♭ – Si♭ m**. La troisième mesure est la mesure de Si♭ que l'on entend depuis le début ; la quatrième est la même, Ré devenu Ré♭, rien d'autre ne bouge. Pas de `key=` : le Ré bécarre et le Ré♭ se suivent exprès.

```pattern notes "Basse bascule" bars=4 grid=8 octave=2 role=bass
F2 . F2 F2 . F2 . F2 | Eb2 . Eb2 Eb2 . Eb2 . Eb2 | Bb1 . Bb1 Bb1 . Bb1 . Bb1 | Bb1 . Bb1 Bb1 . Bb1 . C2
```

```pattern notes "Nappe bascule" bars=4 grid=1 octave=3 role=pad
F3+Ab3+C4+Eb4 Eb3+G3+Bb3+Eb4 F3+Bb3+D4+F4 F3+Bb3+Db4+F4
```

```pattern notes "Chant D" bars=4 grid=8 octave=5 role=melody
C5 - Eb5 - F5 - - - | G5 - - - Eb5 - - - | D5 - - - - - F5 - | Db5 - - - - - C5 -
```

Le chant dit la bascule lui-même : Ré tenu sur Si♭, puis Ré♭ tenu sur Si♭ m.

```pattern notes "Nappe fin" bars=8 grid=1 octave=3 key="F minor" role=pad
F3+C4+G4 - - - - - - -
```

Génération 11 (fin) : l'accord tenu n'a pas de tierce (Fa, Do, Sol) : après la bascule, la question reste ouverte.

```pattern notes "Basse fin" bars=8 grid=1 octave=2 key="F minor" role=bass
F2 - - - . . . .
```

```pattern notes "Chant fin" bars=8 grid=1 octave=5 key="F minor" role=melody
C5 - - - . . . .
```

Le chant réduit à une note, la quinte, tenue quatre mesures.

```pattern drums "Hat 8" bars=1 grid=16
CHat  |o.x.o.x.o.x.o.x.|
```

```pattern drums "Hat 16" bars=1 grid=16
CHat  |ooxoooxoooxoooxo|
```

Le charley se subdivise comme l'ostinato : contretemps, croches, doubles croches, l'accent toujours sur le contretemps.

```pattern drums "Beat doux" bars=1 grid=16
Kick  |o...o...o...o...|
```

```pattern drums "Beat A" bars=1 grid=16
Kick  |x...x...x...x...|
Clap  |....x.......x...|
```

```pattern drums "Beat fill" bars=1 grid=16
Kick  |x...x...x...x...|
Clap  |....x.....o.o.xX|
```

```pattern drums "Beat B" bars=1 grid=16
Kick  |x...x...x...x..x|
Clap  |....x.......x...|
```

```pattern drums "Beat stop" bars=1 grid=16
Kick  |X...............|
```

Vingt-neuf motifs, plus que la vingtaine conseillée : dans cette forme la densité est la forme, chaque étage de l'ostinato et de la basse a ses propres notes.

## Arrangement

Form: F3 Single long crescendo

```arrangement tempo=112
section Graine1      1-16  : Ost Q, Hat 4, Nappe A [from=9]
section Graine2      17-32 : Ost 8, Hat 8, Nappe A, Basse longue, Beat doux [from=25 mute=32.4]
section Croissance1  33-48 : Ost 16, Hat 8 [to=48.3], Hat 16 [from=48.3], Nappe A, Basse croches, Beat A, Chant A
section Croissance2  49-64 : Ost 16 double, Hat 16, Nappe A, Basse croches [to=57], Basse squelette [from=57 to=64.3], Beat A [to=64], Beat fill [from=64], Chant B
section Plateau      65-80 : Ost grille, Hat 16, Nappe grille, Basse grille, Beat B [mute=80.4], Chant C
section Bascule      81-88 : Ost bascule, Hat 16, Nappe bascule, Basse bascule, Beat B, Chant D
section Coupe        89-96 : Beat stop [to=90], Hat 4 [to=93], Nappe fin, Basse fin, Chant fin
```

Cycles d'accords : mesures 1–64, **Fa m7 – Si♭** (une mesure chacun, Fa dorien) ; 65–80, **Fa m – Mi♭ – Ré♭ – Do m** (Fa mineur naturel, la basse descend d'un degré par mesure) ; 81–88, **Fa m – Mi♭ – Si♭ – Si♭ m** ; 89–96, **Fa sans tierce** (Fa, Do, Sol).

Coutures :
- 16 → 17 : l'ostinato passe aux croches sans rien d'autre ; la basse entre en rondes sous lui.
- 32 → 33 : la grosse caisse douce se tait sur le quatrième temps de 32 (hésitation), puis le clap, la basse en croches et le chant entrent ensemble : la dernière entrée du morceau.
- 48 → 49 : le charley en doubles croches commence deux temps plus tôt, au troisième temps de 48 (anticipation).
- 64 → 65 : roulement de clap à la mesure 64, la basse s'arrête au troisième temps ; le plateau tombe sur la fondamentale.
- 80 → 81 : la grosse caisse saute le quatrième temps de 80 (hésitation).
- 88 → 89 : la coupe. Un seul coup de grosse caisse accentué sur le premier temps de 89, puis l'accord tenu.

Événements uniques :
1. **25.1** : la grosse caisse entre en fantôme (vélocité 60) sous l'ostinato en croches.
2. **57.1 – 64.2** (structurel, échange de rôles) : la basse joue le squelette de l'ostinato, les quatre noires de la mesure 1, deux octaves plus bas.
3. **64** : le seul roulement de clap.
4. **65.1** : la grille s'ouvre, premier Mi♭, premier Ré♭ du morceau.
5. **83.1 → 84.1** (et 87 → 88) : la bascule de tierce, Si♭ puis Si♭ m, dans l'ostinato, la nappe et le chant.
6. **89.1** : tout se coupe sur un coup de grosse caisse ; reste un accord sans tierce, et le charley du début pendant quatre mesures.

## Automation

Huit couloirs, relus dans le projet enregistré (25 points). Les valeurs 0–127 de la notation suivent la course du réglage ; les valeurs réelles sont dans la phrase sous chaque bloc.

```automation "Ost coupure" part="Ost 16" param=cutoff curve=linear
1.1 40, 17.1 40, 33.1 52 ease-in, 65.1 100
```

La coupure du passe-bas de l'ostinato : 400 Hz tenus jusqu'à 17, 400 → 600 Hz en ligne droite sur 17–32, puis 600 Hz → 3,2 kHz sur 33–64 en « lente puis rapide » : l'ouverture se sent surtout dans les seize dernières mesures. Tenue à 3,2 kHz sur le plateau.

```automation "Ost volume" part="Ost 16" param=volume curve=linear
1.1 76, 17.1 80, 33.1 80, 65.1 80 step, 81.1 82
```

Le volume de l'ostinato : −11 dB au départ, −10 dB de 17 à 80, −9,5 dB sur la bascule (81). La fiche d'origine prévoyait −18 dB au départ (la graine se lisait −39 dBFS, inaudible) et une baisse de 1 dB pendant l'ouverture du filtre : mesurée, la fin de l'ouverture se lisait déjà 1,1 dB et le plateau 0,7 à 0,9 dB (enterré) ; la baisse a été retirée (`mix.md` : retirer la baisse avant de monter le lead).

```automation "Nappe volume" part="Nappe A" param=volume curve=ease-in
9.1 30, 65.1 84 step, 89.1 84 smooth, 96.4 50
```

La nappe qui enfle : de −26 dB à −12,5 dB sur 9–64, lentement puis vite ; tenue sur le plateau (−12,5 dB et non −11 : elle couvrait le chant) ; l'accord final retombe en S jusqu'à −20 dB.

```automation "Nappe coupure" part="Nappe fin" param=cutoff curve=ease-out
89.1 95, 96.4 35
```

Le passe-bas de la nappe se referme sur l'accord tenu, 2,5 kHz → 300 Hz, vite puis lentement.

```automation "Basse coupure" part="Basse croches" param=cutoff curve=ease-in
33.1 40, 65.1 72
```

Le passe-bas de la basse : 400 Hz → 1 kHz sur 33–64.

```automation "Basse volume" part="Basse croches" param=volume curve=linear
17.1 62, 33.1 100 step, 57.1 92 step, 65.1 100
```

Ajouté après la première mesure : la basse entre à −15 dB et monte jusqu'à −6 dB à 33 (à −6 dB d'emblée, la mesure 17 faisait une marche de 11 dB) ; −8 dB en palier sur 57–64, où ses noires tenues pèsent plus que les croches.

```automation "Chant volume" part="Chant A" param=volume curve=step
33.1 92, 49.1 96, 57.1 98
```

Ajouté après la première mesure : −8 dB sur 33–48, −7 dB à 49, −6,5 dB à partir de 57 (en ligne droite après le dernier point), pour que le chant tienne quand tout grossit autour de lui.

```automation "Batterie volume" part="Beat A" param=volume curve=linear
25.1 60, 33.1 80, 65.1 94
```

La batterie monte avec le reste : −16 dB à son entrée, −12 dB à 33, −9 dB au plateau.

## Notes de finition

**Sons** (construits dans Faulk) :
- Ostinato : Oscillator « Glass Pluck » passé en dent de scie (déclin 400 ms, maintien 0), Filter passe-bas (couloir), résonance 30 %, Echo au tempo 1/8 pointée (retour 30 %, mélange 20 %), Reverb (taille 40 %, amortissement 50 %, pré-délai 20 ms, mélange 20 %).
- Basse : « Round Bass » passé en dent de scie, Filter passe-bas (couloir), pas de réverbération.
- Nappe : « Soft Pad », Filter passe-bas 2,5 kHz, Bloom ensemble (phase stéréo 150, tonalité 300 Hz, mélange 45 %), Reverb (taille 80 %, amortissement 70 %, mélange 45 %).
- Chant : sinus, attaque 20 ms, maintien 100 %, relâchement 300 ms ; Echo à la noire (retour 25 %, mélange 20 %), Reverb de la même pièce que l'ostinato (pré-délai 40 ms, mélange 20 %).
- Batterie et Charley : Drums d'usine ; Reverb sur le charley (mélange 15 %).
- Master : Compressor (seuil −10 dB, ratio 2, compensation 8 dB) puis Ceiling −0,3 dB.

Mix: Batterie: −9 dB au plateau (couloir : −16 dB à 25, −12 dB à 33), C, devant (pas de Reverb), pas de largeur, 40–100 Hz et le clap
Mix: Charley: −18 dB, L20 (sa piste Drums), milieu (Reverb size 0.4 damping 0.5 mix 0.15), pas de largeur, au-dessus de 5 kHz
Mix: Basse: −6 dB (couloir : −15 dB à 17, −8 dB sur 57–64), C, devant (pas de Reverb, Filter passe-bas 400 Hz à 1 kHz mesures 33–64), pas de largeur, 40–250 Hz
Mix: Nappe: −12,5 dB au plateau (couloir : −26 dB à 9, −20 dB à la fin), C, fond (Reverb size 0.8 damping 0.7 mix 0.45, Filter passe-bas 2,5 kHz, refermé à 300 Hz sur 89–96), Bloom ensemble stereo_phase 150 mix 0.45 tone 300 Hz, 200 Hz–2,5 kHz
Mix: Ostinato: −10 dB (couloir : −11 dB à 1, −9,5 dB à 81), R30, milieu (Reverb size 0.4 damping 0.5 mix 0.2 predelay 0.02, Echo eighth_dotted feedback 0.3 mix 0.2, Filter passe-bas), pas de largeur, 250 Hz–3 kHz ; coupure 600 Hz à 3,2 kHz mesures 33–64 (2,4 octaves), sans baisse de volume : la fin de l'ouverture se lit 1,58 dB, dans la fourchette
Mix: Chant: −8 dB puis −7 et −6,5 dB (couloir en paliers), C, bord avant de la pièce (Reverb size 0.4 damping 0.5 mix 0.2 predelay 0.04, Echo quarter feedback 0.25 mix 0.2, pas de filtre sur un sinus), pas de largeur, 400 Hz–1 kHz (Sol4 à La♭5)
Mono check: 1, 3 et 4 à la lecture (grosse caisse, basse et chant au centre ; Bloom sur la nappe seulement, tone 300 Hz, mix 0.45 ; aucune piste à fond d'un côté) ; 2 sans objet (pas de paire en miroir)
Lead check: Chant, mesures 33–48, −17,31 dBFS RMS, −18,56 sans le lead : 1,25 dB
Lead check: Chant, mesures 49–56, −15,59 dBFS RMS, −16,73 sans le lead : 1,14 dB
Lead check: Chant, mesures 57–64, −15,23 dBFS RMS, −16,28 sans le lead : 1,05 dB
Lead check: Chant, mesures 65–80 (section la plus dense), −14,80 dBFS RMS, −15,82 sans le lead : 1,02 dB
Lead check: Chant, mesures 81–88, −14,93 dBFS RMS, −15,95 sans le lead : 1,02 dB
Lead check: Ostinato, mesures 17–24 (filtre fermé, presque seul avec une basse tenue), −23,71 dBFS RMS, −27,21 sans le lead : 3,49 dB (au bord, gardé : rien d'autre ne chante)
Lead check: Ostinato, mesures 25–32 (filtre fermé), −21,28 dBFS RMS, −22,68 sans le lead : 1,39 dB
Lead check: Ostinato, mesures 33–48, −17,31 dBFS RMS, −18,37 sans le lead : 1,05 dB
Lead check: Ostinato, mesures 49–56, −15,59 dBFS RMS, −17,30 sans le lead : 1,72 dB
Lead check: Ostinato, mesures 61–64 (fin de l'ouverture), −15,25 dBFS RMS, −16,83 sans le lead : 1,58 dB
Lead check: Ostinato, mesures 65–80, −14,80 dBFS RMS, −15,96 sans le lead : 1,16 dB
Lead check: Ostinato, mesures 81–88, −14,93 dBFS RMS, −16,06 sans le lead : 1,13 dB

**Niveaux par section** (export, dBFS RMS) : 1–8 −31,3 ; 9–16 −30,3 ; 17–24 −23,7 ; 25–32 −21,3 ; 33–48 −17,3 ; 49–56 −15,6 ; 57–64 −15,2 ; 65–80 −14,8 ; 81–88 −14,9 ; 89–92 −18,2 ; 93–96 −32,9. Crête −0,30 dBFS, RMS global −17,58 dBFS.

**Humaniser** : rien dans les notes ; le mouvement vient des huit couloirs. **Laissé à l'oreille** (rien n'a été écouté) : le poids de l'octave grave de l'ostinato contre la basse sur le plateau ; la résonance du filtre de l'ostinato en fin d'ouverture ; la marche de 6,6 dB à l'entrée de la basse (mesure 17) ; le chant, à 1,0 dB sur le plateau, est à la limite basse de la fourchette et à 0,5 dB du fader de la basse : s'il manque, alléger la nappe plutôt que le monter. Le chant seul penche de 1,85 dB à gauche (Reverb à mélange partiel, #1162). **Version suivante** : balancer les contretemps du charley (Swing à 60 %) sur le plateau ; un arpège en triolets sur la bascule ; une vraie voix FM quand Faulk en aura une.

## Vérification

Sortie de `sheet_tool.py check` :

```
[notes] 'Ost Q'  bars=2 grid=4 notes=8
  OK     all 8 notes are in F dorian
  INFO   contour: range 14 semitones, highest note occurs 1x, steps 2 / leaps 5, up 14 / down 24 semitones, 4.0 notes per bar

[drums] 'Hat 4'  bars=1 grid=16 notes=4
  NOTE   no kick in this pattern: fine if another part carries the pulse

[notes] 'Nappe A'  bars=2 grid=1 notes=8
  OK     all 8 notes are in F dorian

[notes] 'Basse longue'  bars=2 grid=1 notes=2
  OK     all 2 notes are in F dorian

[notes] 'Ost 8'  bars=2 grid=8 notes=16
  OK     all 16 notes are in F dorian
  INFO   contour: range 14 semitones, highest note occurs 1x, steps 2 / leaps 13, up 30 / down 37 semitones, 8.0 notes per bar

[notes] 'Ost 16'  bars=2 grid=16 notes=32
  OK     all 32 notes are in F dorian
  INFO   contour: range 14 semitones, highest note occurs 1x, steps 4 / leaps 25, up 51 / down 53 semitones, 16.0 notes per bar

[notes] 'Ost 16 double'  bars=2 grid=16 notes=64
  OK     all 64 notes are in F dorian

[notes] 'Basse croches'  bars=2 grid=8 notes=8
  OK     all 8 notes are in F dorian
  INFO   contour: range 7 semitones, highest note occurs 3x, steps 2 / leaps 1, up 2 / down 7 semitones, 4.0 notes per bar

[notes] 'Basse squelette'  bars=2 grid=4 notes=8
  OK     all 8 notes are in F dorian
  INFO   contour: range 14 semitones, highest note occurs 1x, steps 2 / leaps 5, up 14 / down 24 semitones, 4.0 notes per bar

[notes] 'Chant A'  bars=8 grid=8 notes=15
  OK     all 15 notes are in F dorian
  INFO   contour: range 12 semitones, highest note occurs 1x, steps 8 / leaps 6, up 14 / down 21 semitones, 1.9 notes per bar

[notes] 'Chant B'  bars=8 grid=8 notes=24
  OK     all 24 notes are in F dorian
  INFO   contour: range 14 semitones, highest note occurs 1x, steps 14 / leaps 8, up 22 / down 29 semitones, 3.0 notes per bar

[notes] 'Ost grille'  bars=4 grid=16 notes=128
  OK     all 128 notes are in F minor

[notes] 'Basse grille'  bars=4 grid=8 notes=20
  OK     all 20 notes are in F minor
  INFO   contour: range 5 semitones, highest note occurs 5x, steps 3 / leaps 1, up 3 / down 5 semitones, 5.0 notes per bar

[notes] 'Nappe grille'  bars=4 grid=1 notes=16
  OK     all 16 notes are in F minor

[notes] 'Chant C'  bars=8 grid=8 notes=22
  OK     all 22 notes are in F minor
  INFO   contour: range 10 semitones, highest note occurs 1x, steps 8 / leaps 10, up 28 / down 28 semitones, 2.8 notes per bar

[notes] 'Ost bascule'  bars=4 grid=16 notes=128

[notes] 'Basse bascule'  bars=4 grid=8 notes=20
  INFO   contour: range 7 semitones, highest note occurs 5x, steps 2 / leaps 1, up 2 / down 7 semitones, 5.0 notes per bar

[notes] 'Nappe bascule'  bars=4 grid=1 notes=16

[notes] 'Chant D'  bars=4 grid=8 notes=9
  INFO   contour: range 7 semitones, highest note occurs 1x, steps 4 / leaps 4, up 10 / down 10 semitones, 2.2 notes per bar

[notes] 'Nappe fin'  bars=8 grid=1 notes=3
  OK     all 3 notes are in F minor

[notes] 'Basse fin'  bars=8 grid=1 notes=1
  OK     all 1 notes are in F minor

[notes] 'Chant fin'  bars=8 grid=1 notes=1
  OK     all 1 notes are in F minor

[drums] 'Hat 8'  bars=1 grid=16 notes=8
  NOTE   no kick in this pattern: fine if another part carries the pulse

[drums] 'Hat 16'  bars=1 grid=16 notes=16
  NOTE   no kick in this pattern: fine if another part carries the pulse

[drums] 'Beat doux'  bars=1 grid=16 notes=4

[drums] 'Beat A'  bars=1 grid=16 notes=6

[drums] 'Beat fill'  bars=1 grid=16 notes=9

[drums] 'Beat B'  bars=1 grid=16 notes=7

[drums] 'Beat stop'  bars=1 grid=16 notes=1

[arrangement] tempo=112
  Graine1        bars   1-16  (16) 3 parts
                 edits: Nappe A [from=9]
  Graine2        bars  17-32  (16) 5 parts
                 edits: Beat doux [from=25 mute=32.4]
  Croissance1    bars  33-48  (16) 7 parts
                 edits: Hat 8 [to=48.3]; Hat 16 [from=48.3]
  Croissance2    bars  49-64  (16) 8 parts
                 edits: Basse croches [to=57]; Basse squelette [from=57 to=64.3]; Beat A [to=64]; Beat fill [from=64]
  Plateau        bars  65-80  (16) 6 parts
                 edits: Beat B [mute=80.4]
  Bascule        bars  81-88  ( 8) 6 parts
  Coupe          bars  89-96  ( 8) 5 parts
                 edits: Beat stop [to=90]; Hat 4 [to=93]
  total 96 bars

[automation] 'Ost coupure'  part='Ost 16' cc=74 (cutoff) curve=linear points=4

[automation] 'Ost volume'  part='Ost 16' cc=7 (volume) curve=linear points=5

[automation] 'Nappe volume'  part='Nappe A' cc=7 (volume) curve=ease-in points=4

[automation] 'Nappe coupure'  part='Nappe fin' cc=74 (cutoff) curve=ease-out points=2

[automation] 'Basse coupure'  part='Basse croches' cc=74 (cutoff) curve=ease-in points=2

[automation] 'Basse volume'  part='Basse croches' cc=7 (volume) curve=linear points=4

[automation] 'Chant volume'  part='Chant A' cc=7 (volume) curve=step points=3

[automation] 'Batterie volume'  part='Beat A' cc=7 (volume) curve=linear points=3
  NOTE   target is a drum pattern: the CC goes to MIDI channel 10

RESULT ok
```
