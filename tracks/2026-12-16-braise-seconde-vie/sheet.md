# Braise

## Brief et contraintes

- **Brief** : un morceau nocturne et chaud qui semble s'éteindre, puis reprend plus fort ; profil de style **morzak** ; forme imposée **F9** (fausse fin, puis une seconde vie, 88 mesures) ; 4/4 d'un bout à l'autre.
- **Tempo** : 116 bpm (la famille « groove moyen » du profil, 112–123) ; la reprise des mesures 45–60 se lit en demi-temps (58).
- **Tonalité** : Fa mineur (éolien, avec un IV majeur dorien au premier pic) pour les mesures 1–60 ; **Si♭ mineur** (une quarte plus haut) pour 61–88. Le Fa est la note commune : tonique de la première partie, quinte de la seconde.
- **Palette (rôles)** : pouls = grosse caisse et clap (boîte à rythmes), charley fermé à part ; basse = mono ronde (triangle) ; harmonie = nappe douce ; arpège = voix pincée derrière un passe-bas (le rôle « arpège FM » du profil) ; lead = chant au carré filtré ; texture = la pédale de Fa de la nappe.
- **Longueur** : 88 mesures (3 min 02). Écart avec le profil (3 min 30 à 7 min) : la forme imposée fixe 88 mesures.
- **Contraintes** :
  1. (profil, « Where the style is going » 2) **une grille plus riche et plus rapide pour le dernier pic seulement** : Si♭m – La♭ – Sol♭ – Fa m, un accord par mesure, la voix grave de l'harmonie descend d'un degré par mesure ;
  2. (profil, « Moves to try » 2) **la tierce qui bascule est un événement unique** : Fa mineur entendu pendant tout le morceau, Fa **majeur** une seule fois, mesure 80, au moment le plus dense (le seul La naturel du morceau, chanté par le lead) ;
  3. (la mienne) **le premier chant n'a que cinq notes** (Fa La♭ Si♭ Do Mi♭) et c'est lui, transposé d'une quarte, que la basse joue au second pic.
- **Hypothèses** : pas de voix humaine, pas de bruit ; tout se joue avec l'Oscillator et Drums ; pas de balancement (croches et doubles droites).
- **Profil utilisé** : morzak. Gardé : mineur, Fa mineur comme tonalité de départ, cycles de quatre mesures tenus par section, IV majeur dorien, ♭VI et ♭VII de passage, basse dominante, cinq à six rôles, arpège comme rôle à part, chant qui se développe, un élément aigu discret tout du long (le charley), fin avec du temps dedans (la fausse fin de F9). Plié : la durée (3 min 02). Laissé : le balancement des contretemps.

## Catalogue d'attributs

- **Son** : une basse mono ronde qui porte le morceau, un arpège pincé et filtré, un chant simple au carré adouci, une nappe sombre et étroite, une boîte à rythmes sèche ; peu de réverbération dans le grave.
- **Harmonie** : mineur ; cycles de trois ou quatre accords ; IV majeur dorien (Si♭ majeur en Fa mineur) ; ♭VI et ♭VII (Ré♭, Mi♭) ; un V majeur une fois (Fa majeur avant Si♭ mineur).
- **Mélodie** : un chant de quatre mesures énoncé, varié, étendu au pic, éclairci dans la sortie ; des arpèges en cascade.
- **Rythme** : doubles croches droites, densité modérée, pas de roulement de charley.
- **Forme** : un arc avec une fausse fin ; le moment le plus dense tard (mesures 77–84, 88 à 95 %).
- **Mix** : le grave domine, peu de présence et d'air, master dynamique (facteur de crête visé 11 à 16 dB).

## Boucle de départ

Le pouls d'abord : le charley sur les contretemps, des fantômes sur les temps.

```pattern drums "Charley A" bars=1 grid=16
CHat  |o.x.o.x.o.x.o.x.|
```

```pattern drums "Beat kick" bars=1 grid=16
Kick  |x...x...x...x...|
```

La basse définit le style : la fondamentale sur le temps, une réponse à l'octave ou à la quinte. Cycle A : Fa m – Fa m – Ré♭ – Mi♭.

```pattern notes "Bass A" bars=4 grid=8 octave=1 key="F minor" role=bass
F1 - . F1 . F2 . F1 |
F1 - . F1 . C2 Eb2 . |
Db2 - . Db2 . Ab1 . Db2 |
Eb2 - . Eb2 . Bb1 . Eb2 |
```

L'arpège en croches, la même figure sur chaque accord.

```pattern notes "Arp A" bars=4 grid=8 octave=3 key="F minor" role=arp
F3 C4 Ab3 C4 F4 C4 Ab3 C4 |
F3 C4 Ab3 C4 Eb4 C4 Ab3 C4 |
Db3 Ab3 F3 Ab3 Db4 Ab3 F3 Ab3 |
Eb3 Bb3 G3 Bb3 Eb4 Bb3 G3 Bb3 |
```

Le chant, cinq notes (Fa La♭ Si♭ Do Mi♭), un seul sommet (Mi♭5, mesure 3).

```pattern notes "Chant A" bars=4 grid=8 octave=4 key="F minor pentatonic" role=lead
F4 - Ab4 - C5 - - Bb4 |
Ab4 - - F4 . . Eb4 F4 |
Ab4 - Bb4 - C5 - - Eb5 |
Bb4 - - - . . C5 Bb4 |
```

La nappe, trois voix, un accord par mesure (Fa m deux fois, Ré♭, Mi♭).

```pattern notes "Pad A" bars=4 grid=1 octave=3 key="F minor" role=pad
F3+Ab3+C4 | F3+Ab3+C4 | F3+Ab3+Db4 | G3+Bb3+Eb4 |
```

## Variations

Génération 2 : le clap entre sur 2 et 4.

```pattern drums "Beat A" bars=1 grid=16
Kick  |x...x...x...x...|
Clap  |....x.......x...|
```

Génération 3 (harmonie) : la deuxième mesure du cycle devient le IV majeur dorien (Si♭, avec son Ré naturel : l'avertissement hors gamme est voulu). Cycle A2 : Fa m – Si♭ – Ré♭ – Mi♭.

```pattern notes "Bass A2" bars=4 grid=8 octave=1 key="F dorian" role=bass
F1 - . F1 . F2 . F1 |
Bb1 - . Bb1 . F2 D2 . |
Db2 - . Db2 . Ab1 . Db2 |
Eb2 - . Eb2 . Bb1 G1 . |
```

Le Ré♭ de la troisième mesure est hors du dorien : c'est le ♭VI éolien du cycle, gardé.

Génération 4 (rythme et registre) : l'arpège passe en doubles croches et monte d'une octave au sommet de chaque figure.

```pattern notes "Arp B" bars=4 grid=16 octave=3 role=arp
F3 Ab3 C4 F4 Ab4 F4 C4 Ab3 F3 Ab3 C4 F4 Ab4 F4 C4 Ab3 |
Bb3 D4 F4 Bb4 D5 Bb4 F4 D4 Bb3 D4 F4 Bb4 D5 Bb4 F4 D4 |
Db3 F3 Ab3 Db4 F4 Db4 Ab3 F3 Db3 F3 Ab3 Db4 F4 Db4 Ab3 F3 |
Eb3 G3 Bb3 Eb4 G4 Eb4 Bb3 G3 Eb3 G3 Bb3 Eb4 G4 Eb4 Bb3 G3 |
```

(Sans `key=` : la figure mêle le Ré naturel dorien et le Ré♭ éolien, exprès.)

Génération 5 (mélodie) : le chant varié et étendu sur huit mesures ; son seul Fa5 tombe mesure 28 (quatrième mesure du motif), le sommet de la première partie.

```pattern notes "Chant A2" bars=8 grid=8 octave=4 key="F minor pentatonic" role=lead
F4 - Ab4 - C5 - - Bb4 |
Bb4 - - F4 . . Bb4 C5 |
Ab4 - Bb4 - C5 - Eb5 - |
F5 - - Eb5 - C5 Bb4 - |
C5 - - Ab4 . . F4 Ab4 |
Bb4 - - - . . F4 - |
Ab4 - - F4 . . Eb4 - |
Eb4 - . . . . . . |
```

Génération 6 (mélodie, éclaircie) : la dernière phrase, en blanches, qui se pose sur le Fa.

```pattern notes "Chant fin" bars=4 grid=8 octave=4 key="F minor pentatonic" role=lead
F4 - - - Ab4 - - - |
C5 - - - Bb4 - - - |
Ab4 - - - - - F4 - |
F4 - - - - - - - |
```

La note qui reste : la pédale de Fa, seule de 37 à 60.

```pattern notes "Pédale" bars=4 grid=1 octave=3 key="F minor" role=pad
F3 | - | - | - |
```

Génération 7 (forme) : la reprise en demi-temps. La batterie d'abord, la basse ensuite, l'arpège revient clairsemé et laisse entendre Si♭ mineur (Ré♭, Si♭ autour du Fa).

```pattern drums "Beat demi" bars=1 grid=16
Kick  |x.........x.....|
Clap  |........x.......|
```

```pattern drums "Beat fill" bars=1 grid=16
Kick  |x.........x.....|
Clap  |........x..xx.xx|
```

```pattern notes "Bass R" bars=4 grid=8 octave=1 key="F minor" role=bass
F1 - - - - - . F1 |
F1 - - - . . . . |
F1 - - - - - . F1 |
F1 - - - . . Eb1 F1 |
```

```pattern notes "Arp R" bars=4 grid=8 octave=4 key="F minor" role=arp
F4 . C4 . F4 . . . |
F4 . C4 . Eb4 . . . |
F4 . Db4 . Bb3 . . . |
F4 . Db4 . Bb3 . Db4 . |
```

Génération 8 (le second pic, Si♭ mineur) : la grille riche, un accord par mesure, Si♭m – La♭ – Sol♭ – Fa. La nappe descend en accords parallèles ; sur le Fa elle ne joue que la quinte à vide, c'est l'arpège qui dit la tierce.

```pattern notes "Pad C" bars=4 grid=1 octave=3 key="Bb minor" role=pad
Bb3+Db4+F4 | Ab3+C4+Eb4 | Gb3+Bb3+Db4 | F3+C4 |
```

```pattern notes "Arp C" bars=4 grid=16 octave=3 key="Bb minor" role=arp
Bb3 Db4 F4 Bb4 Db5 Bb4 F4 Db4 Bb3 Db4 F4 Bb4 Db5 Bb4 F4 Db4 |
Ab3 C4 Eb4 Ab4 C5 Ab4 Eb4 C4 Ab3 C4 Eb4 Ab4 C5 Ab4 Eb4 C4 |
Gb3 Bb3 Db4 Gb4 Bb4 Gb4 Db4 Bb3 Gb3 Bb3 Db4 Gb4 Bb4 Gb4 Db4 Bb3 |
F3 Ab3 C4 F4 Ab4 F4 C4 Ab3 F3 Ab3 C4 F4 Ab4 F4 C4 Ab3 |
```

La bascule : la même figure sur Fa **majeur**, une mesure, une seule fois (mesure 80). Le La naturel est hors gamme, exprès.

```pattern notes "Arp bascule" bars=1 grid=16 octave=3 key="Bb minor" role=arp
F3 A3 C4 F4 A4 F4 C4 A3 F3 A3 C4 F4 A4 F4 C4 A3 |
```

Le premier chant passe à la basse, une quarte plus haut (Si♭ Ré♭ Mi♭ Fa La♭), plié à la grille : la mesure 2 part du Mi♭ (quinte de La♭), la mesure 4 du Fa (réponse tonale, un degré de la pentatonique plus haut).

```pattern notes "Basse thème" bars=4 grid=8 octave=2 key="Bb minor pentatonic" role=bass
Bb1 - Db2 - F2 - - Eb2 |
Eb2 - - Bb1 . . Ab1 Bb1 |
Db2 - Eb2 - F2 - - Ab2 |
F2 - - - . . Ab2 F2 |
```

Le lead répond dans les trous de la basse (contre-chant, 69–76), sommet La♭5 une fois.

```pattern notes "Chant B" bars=8 grid=8 octave=5 key="Bb minor" role=lead
. . . . F5 - Eb5 - |
. . Eb5 - - - C5 - |
Db5 - - - . . Bb4 Db5 |
C5 - - - - - . . |
. . . . F5 - Ab5 - |
. . Eb5 - - - C5 Eb5 |
Db5 - - - Bb4 - Db5 - |
F5 - - - - - . . |
```

Puis il reprend le thème avec la basse, deux octaves au-dessus, et l'étend : La5 naturel sur le Fa majeur (mesure 80), sommet Si♭5 mesure 81, une seule fois.

```pattern notes "Chant C" bars=8 grid=8 octave=5 key="Bb minor" role=lead
Bb4 - Db5 - F5 - - Eb5 |
Eb5 - - C5 . . Ab4 C5 |
Db5 - Eb5 - F5 - - Ab5 |
C5 - F5 - A5 - - - |
Bb5 - - - Ab5 - F5 - |
Eb5 - - - C5 - Eb5 - |
Db5 - - Bb4 . . Db5 - |
C5 - - - - - - - |
```

Le pouls du second pic : un coup de grosse caisse de plus, le charley ouvert sur les contretemps, le charley fermé en doubles.

```pattern drums "Beat C" bars=1 grid=16
Kick  |x...x...x...x..x|
Clap  |....x.......x...|
OHat  |..x...x...x...x.|
```

```pattern drums "Charley 16" bars=1 grid=16
CHat  |xoxoxoxoxoxoxoxo|
```

23 motifs : trois de plus que la vingtaine conseillée, parce que les deux moitiés du morceau sont dans deux tonalités ; aucun n'est une retouche d'arrangement (celles-ci sont des fenêtres).

## Arrangement

Form: F9 False ending, then a second life

```arrangement tempo=116
section Intro      1-8    : Arp A, Charley A [from=5]
section Montée     9-16   : Arp A, Charley A, Beat kick, Bass A
section Thème     17-24   : Arp A, Charley A, Beat A, Bass A, Pad A, Chant A
section Pic1      25-32   : Arp B, Charley A, Beat A [to=32.3], Bass A2, Pad A, Chant A2
section Dissout   33-40   : Arp A [to=36.3], Charley A [to=35], Bass A [to=35], Chant fin [to=37], Pad A [to=37], Pédale [from=37]
section Queue     41-44   : Pédale
section Reprise   45-60   : Pédale, Beat demi [to=60], Beat fill [from=60], Charley A [from=49], Bass R [from=53], Arp R [from=53]
section Pic2a     61-68   : Beat C [from=61.2], Charley 16, Basse thème, Pad C, Arp C
section Pic2b     69-76   : Beat C, Charley 16, Basse thème, Pad C, Arp C, Chant B
section Pic2c     77-84   : Beat C, Charley 16, Basse thème [mute=80.4], Pad C, Arp C [mute=80], Arp bascule [from=80 to=81], Chant C
section Coupe     85-88   : Beat C [to=88.3], Charley 16 [to=88.3], Basse thème [to=88.3]
```

**Cycles par section**

- Intro, Montée, Thème (1–24) : Fa m – Fa m – Ré♭ – Mi♭ (i, i, ♭VI, ♭VII), une mesure chacun.
- Pic 1 (25–32) : Fa m – Si♭ – Ré♭ – Mi♭ (i, IV dorien, ♭VI, ♭VII).
- Dissout (33–36) : le cycle A une dernière fois, puis le Fa seul (37–44).
- Reprise (45–60) : pédale de Fa ; de 53 à 60 l'arpège fait entendre Fa (quinte à vide) deux mesures puis Si♭m sur Fa deux mesures : le pivot vers la nouvelle tonalité.
- Pic 2 (61–84) : Si♭m – La♭ – Sol♭ – Fa m (i, ♭VII, ♭VI, v), une mesure chacun, la voix grave de la nappe descend d'un degré par mesure ; mesure 80 seulement, Fa **majeur** (V).
- Coupe (85–88) : le thème à la basse et la batterie, sans harmonie.

**Coutures**

- 4→5 : le charley entre seul (fenêtre `from=5`).
- 32→33 : la batterie s'arrête deux temps avant la barre (`to=32.3`), le chant tient son Mi♭ : hésitation.
- 34→37 : sorties échelonnées (basse et charley à 35, arpège à 36.3, chant et nappe à 37).
- 44→45 : presque rien (la pédale à −30 dB), puis la grosse caisse sur le temps.
- 60→61 : roulement de clap (Beat fill), la grosse caisse saute le premier temps de 61 (`from=61.2`) : le thème à la basse entre seul sur le temps.
- 80→81 : la basse lâche le dernier temps de 80 (`mute=80.4`) sous le Fa majeur : un trou avant le sommet.
- 88 : coupe nette au troisième temps (`to=88.3`).

**Événements uniques**

1. 28.1 : le Fa5 du chant, le seul de la première partie.
2. 37–44 (structurel) : la fausse fin. Tout s'est retiré, il reste un Fa, qui s'éteint de 41 à 45.
3. 45.1 (structurel) : la reprise en demi-temps, batterie seule sur la pédale.
4. 61.1 (structurel) : changement de tonalité (une quarte plus haut) et échange de rôles : le chant passe à la basse.
5. 80 : la tierce bascule (Fa majeur), La5 naturel au chant, la basse se tait sur le dernier temps.
6. 88.3 : la coupe.

## Automation

La coupure de l'arpège fait les montées (contrainte du profil : le timbre bouge, pas seulement les couches). Elle s'ouvre lentement puis vite jusqu'au premier pic, se referme pendant la dissolution, repart à la reprise et finit grande ouverte pour le dernier tour.

```automation "Arp coupure" part="Arp A" param=cutoff curve=linear
1.1 40 ease-in, 25.1 85 step, 33.1 85 ease-out, 37.1 30 step, 53.1 45 ease-in, 77.1 100
```

Dans Faulk : Filter de la piste Arp, Fréquence de coupure ; 30 = 450 Hz, 40 = 600 Hz, 45 = 700 Hz, 85 = 2,4 kHz, 100 = 3,2 kHz.

La coupure du chant s'ouvre d'une octave (bornée, sans baisse de volume) vers chaque sommet, en S pour qu'on ne l'entende pas partir.

```automation "Chant coupure" part="Chant A" param=cutoff curve=step
17.1 60, 25.1 60 ease-in, 28.1 80 step, 33.1 60, 77.1 60 smooth, 81.1 80
```

Dans Faulk : Filter de la piste Chant ; 60 = 900 Hz, 80 = 1,8 kHz.

Le volume de la nappe fait la fausse fin : la pédale prend le devant quand elle reste seule, s'éteint vite puis lentement, revient sous la batterie.

```automation "Nappe volume" part="Pédale" param=volume curve=step
17.1 80, 37.1 100, 41.1 100 ease-out, 45.1 20 ease-in, 53.1 95, 61.1 80
```

Dans Faulk : volume de la piste Nappe ; 80 = −12 dB, 100 = −8 dB, 95 = −9 dB, 20 = −30 dB.

Ajoutés après la première mesure du rendu (le second pic ne dépassait le premier que de 0,7 dB, et le chant se lisait enterré à 29–32, 69–76 et 81–84) : la batterie reste 2 dB plus bas pendant toute la première partie, et le chant suit la densité par paliers (plus bas quand il reste presque seul, 33–36 ; plus haut contre le second pic).

```automation "Batterie volume" part="Beat kick" param=volume curve=step
9.1 80, 61.1 90
```

Dans Faulk : volume de la piste Batterie ; 80 = −12 dB, 90 = −10 dB.

```automation "Chant volume" part="Chant A" param=volume curve=step
17.1 100, 33.1 90, 69.1 102
```

Dans Faulk : volume de la piste Chant ; 100 = −8 dB, 90 = −10 dB, 102 = −7,5 dB.

## Notes de finition

**Sons**

- Batterie : Drums tel quel ; charley fermé sur sa propre piste pour le doser.
- Basse : Oscillator, preset Round Bass (triangle) ; rien d'autre. Au second pic elle chante une octave plus haut (Si♭1 à La♭2) : même son.
- Nappe : Soft Pad, attaque 300 ms, passe-bas à 1,2 kHz, Reverb (pièce partagée).
- Arpège : Glass Pluck passé en dent de scie, derrière un Filter passe-bas automatisé, Echo au tempo (1/8 pointée, mélange 20 %).
- Chant : Square Lead derrière un Filter passe-bas (900 Hz, ouvert à 1,8 kHz aux sommets), Reverb de la même pièce que la nappe (preset du projet), mélange 20 %.
- Master : Compressor (−12 dB, ratio 2, compensation 10 dB) puis Ceiling.

**Mix**

- Mix Batterie : −12 dB de 9 à 60, −10 dB à partir de 61 (couloir de volume en palier), centre, plan avant, mono, grave et médium (grosse caisse 50–100 Hz, clap 1–3 kHz).
- Mix Charley : −18 dB, R15, plan avant, mono, 5–10 kHz (l'élément aigu discret tout du long).
- Mix Basse : −6 dB, centre, plan avant, mono, 40–210 Hz ; pas de réverbération.
- Mix Nappe : −12 dB (−8 dB quand la pédale reste seule, 37–41 ; −30 dB à 45 ; −9 dB à 53 ; couloir de volume), L20, plan arrière (Reverb 35 %), étroite, 170–600 Hz.
- Mix Arp : −13 dB, R20, plan médian (Echo 20 %), 170 Hz–3 kHz selon la coupure (450 Hz à 3,2 kHz, couloir).
- Mix Chant : −8 dB de 17 à 32, −10 dB de 33 à 36, −7,5 dB de 69 à 84 (couloir de volume en paliers ; 2 dB puis 1,5 dB sous la basse : le contrôle sur le rendu l'emporte sur la fourchette des faders, à −9 dB il se lisait 0,8 à 0,9 dB aux fins d'ouverture), L20 (compense en partie la Reverb, qui le tire à droite), plan médian (la pièce de la nappe, Reverb 20 %), mono, 350 Hz–1,8 kHz ; coupure 900 Hz à 1,8 kHz mesures 25–28 et 77–81 (une octave, bornée, sans baisse de volume).
- **Contrôle mono** : la basse et la batterie sont au centre et mono ; nappe et arpège se répondent à L20 / R20 ; rien de large dans le grave. Lu sur l'export : gauche et droite à 0,3 dB près sur tout le morceau (G −16,9 / D −16,6 dBFS au rendu final), 0,6 dB à droite sur 69–84. La Reverb à mélange partiel penche selon la note (limite connue) : le chant en solo, au centre, sortait 1,85 dB plus fort à droite sur 81–84 (0,7 dB sur 17–24) ; avec le panoramique à L20, 1,4 dB et 0,25 dB. La pédale de la nappe, pourtant à L20, sort 0,8 dB plus fort à droite. La somme mono n'a pas été écoutée (agent).
- **Lead check** (un lead, le chant ; export avec le chant coupé, RMS avec / sans, écart) :
  - 17–24, filtre fermé (900 Hz) : −15,03 / −16,83 : **1,80 dB** ;
  - 25–28, pendant l'ouverture : −14,69 / −16,38 : **1,69 dB** ;
  - 29–31, fin de l'ouverture (1,8 kHz ; la mesure 32 est presque un silence du chant) : −15,12 / −16,46 : **1,34 dB** ;
  - 33–36, le chant presque seul (dissolution) : −17,64 / −19,93 : **2,29 dB** ;
  - 69–76, filtre fermé, second pic : −13,91 / −15,11 : **1,20 dB** ;
  - 77–80, pendant l'ouverture : −13,80 / −15,24 : **1,44 dB** ;
  - 81–84, fin de l'ouverture, section la plus dense : −14,04 / −15,17 : **1,13 dB**.
  - Ouverture bornée à une octave (900 Hz à 1,8 kHz), sans baisse de volume. Premier tour (chant à −9 dB partout, au panneau Niveau) : 1,3 / 1,2 / 0,8 / 3,0 / 0,9 / 1,2 / 0,9 dB : enterré aux fins d'ouverture et au début du second pic, d'où le couloir de volume.
  - La basse qui porte le thème (61–68), pour information : 1,7 dB sans elle au panneau Niveau.

**Humaniser** : rien dans cette version (boîte à rythmes droite) ; une dérive lente de la coupure de la nappe irait bien.

**Laissé à l'oreille** : le poids de la basse au second pic (elle chante plus haut, elle peut manquer de fond) ; la durée de la quasi-silence (44) ; le niveau du charley ouvert.

**Version suivante** : balancer les contretemps du charley (0,6) ; un arpège à trois pas sur quatre temps au second pic ; une vraie fin dissoute après la coupe.

## Check

```
[drums] 'Charley A'  bars=1 grid=16 notes=8
  NOTE   no kick in this pattern: fine if another part carries the pulse

[drums] 'Beat kick'  bars=1 grid=16 notes=4

[notes] 'Bass A'  bars=4 grid=8 notes=16
  OK     all 16 notes are in F minor
  INFO   contour: range 12 semitones, highest note occurs 1x, steps 2 / leaps 8, up 34 / down 24 semitones, 4.0 notes per bar

[notes] 'Arp A'  bars=4 grid=8 notes=32
  OK     all 32 notes are in F minor
  INFO   contour: range 16 semitones, highest note occurs 1x, steps 0 / leaps 31, up 74 / down 69 semitones, 8.0 notes per bar
  INFO   contour: all steps or all leaps; strong lines balance the two

[notes] 'Chant A'  bars=4 grid=8 notes=15
  OK     all 15 notes are in F minor pentatonic
  INFO   contour: range 12 semitones, highest note occurs 1x, steps 8 / leaps 6, up 21 / down 16 semitones, 3.8 notes per bar

[notes] 'Pad A'  bars=4 grid=1 notes=12
  OK     all 12 notes are in F minor

[drums] 'Beat A'  bars=1 grid=16 notes=6

[notes] 'Bass A2'  bars=4 grid=8 notes=16
  WARN   3 note(s) outside F dorian: C#2 at bar 3 beat 1, C#2 at bar 3 beat 2.5, C#2 at bar 3 beat 4.5. Keep each one only if it is a decision.
  INFO   contour: range 12 semitones, highest note occurs 2x, steps 2 / leaps 9, up 31 / down 29 semitones, 4.0 notes per bar

[notes] 'Arp B'  bars=4 grid=16 notes=64
  INFO   contour: range 25 semitones, highest note occurs 2x, steps 2 / leaps 61, up 128 / down 126 semitones, 16.0 notes per bar

[notes] 'Chant A2'  bars=8 grid=8 notes=26
  OK     all 26 notes are in F minor pentatonic
  INFO   contour: range 14 semitones, highest note occurs 1x, steps 10 / leaps 13, up 33 / down 35 semitones, 3.2 notes per bar

[notes] 'Chant fin'  bars=4 grid=8 notes=7
  OK     all 7 notes are in F minor pentatonic
  INFO   contour: range 7 semitones, highest note occurs 1x, steps 2 / leaps 3, up 7 / down 7 semitones, 1.8 notes per bar

[notes] 'Pédale'  bars=4 grid=1 notes=1
  OK     all 1 notes are in F minor

[drums] 'Beat demi'  bars=1 grid=16 notes=3

[drums] 'Beat fill'  bars=1 grid=16 notes=7

[notes] 'Bass R'  bars=4 grid=8 notes=8
  OK     all 8 notes are in F minor
  INFO   contour: range 2 semitones, highest note occurs 7x, steps 2 / leaps 0, up 2 / down 2 semitones, 2.0 notes per bar
  INFO   contour: all steps or all leaps; strong lines balance the two

[notes] 'Arp R'  bars=4 grid=8 notes=13
  OK     all 13 notes are in F minor
  INFO   contour: range 7 semitones, highest note occurs 5x, steps 1 / leaps 10, up 20 / down 24 semitones, 3.2 notes per bar

[notes] 'Pad C'  bars=4 grid=1 notes=11
  OK     all 11 notes are in Bb minor

[notes] 'Arp C'  bars=4 grid=16 notes=64
  OK     all 64 notes are in Bb minor
  INFO   contour: range 20 semitones, highest note occurs 2x, steps 0 / leaps 63, up 124 / down 126 semitones, 16.0 notes per bar
  INFO   contour: all steps or all leaps; strong lines balance the two

[notes] 'Arp bascule'  bars=1 grid=16 notes=16
  WARN   6 note(s) outside Bb minor: A3 at bar 1 beat 1.25, A4 at bar 1 beat 2, A3 at bar 1 beat 2.75, A3 at bar 1 beat 3.25, A4 at bar 1 beat 4, A3 at bar 1 beat 4.75. Keep each one only if it is a decision.
  INFO   contour: range 16 semitones, highest note occurs 2x, steps 0 / leaps 15, up 32 / down 28 semitones, 16.0 notes per bar
  INFO   contour: all steps or all leaps; strong lines balance the two

[notes] 'Basse thème'  bars=4 grid=8 notes=15
  OK     all 15 notes are in Bb minor pentatonic
  INFO   contour: range 12 semitones, highest note occurs 2x, steps 5 / leaps 8, up 22 / down 15 semitones, 3.8 notes per bar

[notes] 'Chant B'  bars=8 grid=8 notes=17
  OK     all 17 notes are in Bb minor
  INFO   contour: range 10 semitones, highest note occurs 1x, steps 4 / leaps 11, up 22 / down 22 semitones, 2.1 notes per bar

[notes] 'Chant C'  bars=8 grid=8 notes=25
  WARN   1 note(s) outside Bb minor: A5 at bar 4 beat 3. Keep each one only if it is a decision.
  INFO   contour: range 14 semitones, highest note occurs 1x, steps 9 / leaps 14, up 35 / down 33 semitones, 3.1 notes per bar

[drums] 'Beat C'  bars=1 grid=16 notes=11

[drums] 'Charley 16'  bars=1 grid=16 notes=16
  NOTE   no kick in this pattern: fine if another part carries the pulse

[arrangement] tempo=116
  Intro          bars   1-8   ( 8) 2 parts
                 edits: Charley A [from=5]
  Montée         bars   9-16  ( 8) 4 parts
  Thème          bars  17-24  ( 8) 6 parts
  Pic1           bars  25-32  ( 8) 6 parts
                 edits: Beat A [to=32.3]
  Dissout        bars  33-40  ( 8) 6 parts
                 edits: Arp A [to=36.3]; Charley A [to=35]; Bass A [to=35]; Chant fin [to=37]; Pad A [to=37]; Pédale [from=37]
  Queue          bars  41-44  ( 4) 1 parts
  Reprise        bars  45-60  (16) 6 parts
                 edits: Beat demi [to=60]; Beat fill [from=60]; Charley A [from=49]; Bass R [from=53]; Arp R [from=53]
  Pic2a          bars  61-68  ( 8) 5 parts
                 edits: Beat C [from=61.2]
  Pic2b          bars  69-76  ( 8) 6 parts
  Pic2c          bars  77-84  ( 8) 7 parts
                 edits: Basse thème [mute=80.4]; Arp C [mute=80]; Arp bascule [from=80 to=81]
  Coupe          bars  85-88  ( 4) 3 parts
                 edits: Beat C [to=88.3]; Charley 16 [to=88.3]; Basse thème [to=88.3]
  total 88 bars

[automation] 'Arp coupure'  part='Arp A' cc=74 (cutoff) curve=linear points=6

[automation] 'Chant coupure'  part='Chant A' cc=74 (cutoff) curve=step points=6

[automation] 'Nappe volume'  part='Pédale' cc=7 (volume) curve=step points=6

[automation] 'Batterie volume'  part='Beat kick' cc=7 (volume) curve=step points=2
  NOTE   target is a drum pattern: the CC goes to MIDI channel 10

[automation] 'Chant volume'  part='Chant A' cc=7 (volume) curve=step points=3

RESULT ok
```
