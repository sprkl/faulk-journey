# Crue

## Brief et contraintes

Instrumental électronique sombre et chaud, porté par le grave, 112 bpm, **Si mineur** (éolien, puis dorien), 96 mesures (3 min 25). Le titre : une crue, l'eau qui monte sans jamais redescendre. Un seul ostinato, très bas au début, grossit par transformation (subdivision, filtre, harmonie) jusqu'à un plateau, puis tout s'arrête sur un accord tenu.

Form: F3 Un seul long crescendo

Profil : morzak

- **Tempo** : 112 bpm, la famille « groove médian » du profil (112–123), lue telle quelle (pas de demi-temps). 4/4, sauf la mesure 64, en **2/4**.
- **Tonalité** : Si mineur. 1–32 en éolien (Si m – Mi m, i – iv) ; 33–64 en dorien (Si m – Mi, i – IV majeur : le Sol devient Sol♯) ; 65–88 sur la grille descendante (Si m – La – Sol – Fa♯ m, i – ♭VII – ♭VI – v) ; un seul accord de Si majeur, à la mesure 85.
- **Palette par rôles** (six pistes, cinq rôles) : pouls = batterie (grosse caisse, clap) et un charley sur sa propre piste ; basse = dent de scie mono derrière un passe-bas ; ostinato = dent de scie pincée derrière un filtre qui s'ouvre (le rôle qui porte la forme) ; nappe = dent de scie lente, loin ; chant = carré adouci, le seul lead.
- **Longueur** : 96 mesures, dont une de 2/4 (382 temps, 3 min 25 à 112 bpm).
- **Forme** : F3, la carte de `forms.md` telle quelle (graine 1–32, accrétion 33–64, plateau 65–88, coupure 89–96). Les deux fiches précédentes sont F8 (« Détour ») et F10 (« Ronde ») : exclues. Le profil préfère F3, F6 et F12 ; F12 a servi il y a trois runs (« Col »), F6 il y a six (« Court-circuit »), F3 n'a jamais servi : je prends F3. Les cinq dernières fiches (F8, F10, F12, F11, F9) n'ont pas de F0.

Trois contraintes (deux viennent du profil) :

1. **Une grille plus riche et plus rapide pour le sommet seulement** (profil, « Où va le style », 2) : le cycle de deux accords qui tient 64 mesures s'ouvre à 65 sur quatre accords dont la basse descend d'un degré par mesure.
2. **Un arpège qui évolue section par section** (profil, geste 6) : l'ostinato passe des noires (1–32) aux croches (33–48) puis aux doubles croches (49–88), son registre monte, son filtre s'ouvre.
3. **Plus rien n'entre après la mesure 33** (la mienne) : à partir de l'accrétion, les six pistes sont là ; tout ce qui grossit ensuite est une transformation (subdivision, filtre, harmonie, niveau), jamais une partie de plus.

Hypothèses : pas de voix, pas d'échantillons ; les sons sont ceux de Faulk (Oscillator, Drums, Filter, Echo, Reverb, Bloom, Compressor, Ceiling) et ses presets d'usine. La notation de la fiche ne connaît que le 4/4 : la mesure 64 y est écrite en 4/4 avec une fenêtre `[to=64.3]` sur chaque partie (deux temps joués, deux temps de vide dans le rendu MIDI) ; dans le morceau, la mesure 64 dure deux temps et le plateau commence aussitôt.

Écarts au profil : aucun « swing » (le profil le propose, pas retenu) ; le sommet tient 24 mesures sur 96 (68–92 %, dans la fourchette « tard » du profil) ; la fin est un accord tenu de huit mesures qui se ferme (le geste 3 du profil, « une fin qui prend son temps », par la coupure de F3).

## Catalogue d'attributs

- **Tempo** : 112 bpm, groove médian.
- **Mode et harmonie** : mineur ; cycles de deux accords tenus deux mesures chacun ; couleur dorienne (IV majeur) à partir de 33 ; ♭VII, ♭VI et v mineur au sommet.
- **Son** : une basse mono qui domine, un arpège pincé comme rôle à part entière, une batterie simple, cinq rôles, peu de réverbération dans le grave, des sons plutôt nus.
- **Rythme** : doubles croches droites ; densité modérée (grosse caisse aux temps, clap sur 2 et 4, charley en croches puis en doubles au sommet).
- **Mélodie** : un chant qui s'énonce (17–32), se varie (33–64), s'étend au sommet (65–88) et revient seul, réduit à sa cellule (89–90).
- **Forme** : un arc dont le moment le plus dense est tard, fin par un accord tenu.
- **Mix** : le grave domine, présence et air discrets, dynamique gardée (pas de master écrasé).
- **Signature** : l'accord qui change de tierce, une seule fois, au moment le plus dense : Si majeur à la mesure 85, chanté par le lead (Ré♯), puis Si mineur tenu à la fin.

## Boucle de départ

Le porteur du pouls et de la forme d'abord : l'ostinato, en noires, sur la quinte et la tierce de chaque accord ; le Si grave ne bouge pas (note commune de Si m et Mi m).

```pattern notes "Ost Q" bars=4 grid=4 octave=4 key="B minor" role=arp
B3 F#4 D4 F#4 | B3 F#4 D4 A4 | B3 G4 E4 G4 | B3 G4 E4 F#4 |
```

Le charley, discret, présent de la première à la mesure 88 : c'est l'élément qui vit entre 3 et 8 kHz d'un bout à l'autre.

```pattern drums "Hat A" bars=1 grid=16
CHat |x.x.x.xox.x.x.xo|
```

La basse : les fondamentales, une note tenue par mesure.

```pattern notes "Bass A" bars=4 grid=4 octave=1 key="B minor" role=bass
B1 - - - | B1 - - - | E2 - - - | E2 - - - |
```

La grosse caisse aux temps, seule.

```pattern drums "Beat A" bars=1 grid=16
Kick |x...x...x...x...|
```

Le chant, énoncé : une cellule de trois notes (Fa♯, Ré, Mi), un seul sommet (La5, mesure 6).

```pattern notes "Chant A" bars=8 grid=8 octave=5 key="B minor" role=lead
F#5 - - - D5 - E5 - | F#5 - - - - - . . | G5 - - - E5 - F#5 - | E5 - - - - - . . |
F#5 - - - D5 - E5 - | F#5 - - - A5 - - - | G5 - - - E5 - D5 - | E5 - - - B4 - - - |
```

## Variations

Génération 2, le rythme : l'ostinato en croches, et l'harmonie passe en dorien (Mi majeur, Sol♯).

```pattern notes "Ost 8" bars=4 grid=8 octave=4 key="B dorian" role=arp
B3 F#4 D4 F#4 B4 F#4 D4 F#4 | B3 F#4 D4 F#4 B4 F#4 C#5 F#4 |
B3 G#4 E4 G#4 B4 G#4 E4 G#4 | B3 G#4 E4 G#4 B4 G#4 A4 F#4 |
```

Génération 3, le rythme encore : l'ostinato en doubles croches, une cascade de deux octaves. La note la plus haute se répète (remarque attendue de l'outil sur un arpège : je garde la figure).

```pattern notes "Ost 16" bars=4 grid=16 octave=4 key="B dorian" role=arp
B3 D4 F#4 B4 D5 B4 F#4 D4 B3 D4 F#4 B4 D5 B4 F#4 D4 |
B3 D4 F#4 B4 D5 B4 F#4 D4 B3 D4 F#4 B4 C#5 B4 F#4 D4 |
B3 E4 G#4 B4 E5 B4 G#4 E4 B3 E4 G#4 B4 E5 B4 G#4 E4 |
B3 E4 G#4 B4 E5 B4 G#4 E4 B3 E4 G#4 B4 C#5 B4 G#4 E4 |
```

Génération 4, l'harmonie : la même cascade sur la grille descendante du sommet, un accord par mesure.

```pattern notes "Ost C" bars=4 grid=16 octave=4 key="B minor" role=arp
B3 D4 F#4 B4 D5 B4 F#4 D4 B3 D4 F#4 B4 D5 B4 F#4 D4 |
A3 C#4 E4 A4 C#5 A4 E4 C#4 A3 C#4 E4 A4 C#5 A4 E4 C#4 |
G3 B3 D4 G4 B4 G4 D4 B3 G3 B3 D4 G4 B4 G4 D4 B3 |
F#3 A3 C#4 F#4 A4 F#4 C#4 A3 F#3 A3 C#4 F#4 A4 C#5 A4 F#4 |
```

Génération 5, la signature : la première mesure en Si majeur (Ré♯), le reste inchangé. Pas de `key=` : le Ré♯ est hors de la gamme, exprès.

```pattern notes "Ost C flip" bars=4 grid=16 octave=4 role=arp
B3 D#4 F#4 B4 D#5 B4 F#4 D#4 B3 D#4 F#4 B4 D#5 B4 F#4 D#4 |
A3 C#4 E4 A4 C#5 A4 E4 C#4 A3 C#4 E4 A4 C#5 A4 E4 C#4 |
G3 B3 D4 G4 B4 G4 D4 B3 G3 B3 D4 G4 B4 G4 D4 B3 |
F#3 A3 C#4 F#4 A4 F#4 C#4 A3 F#3 A3 C#4 F#4 A4 C#5 A4 F#4 |
```

La basse en croches (33–64) : fondamentale, quinte, un Do♯ de passage qui ramène au Si. Aucune tierce : elle vaut pour Mi mineur comme pour Mi majeur.

```pattern notes "Bass B" bars=4 grid=8 octave=1 key="B dorian" role=bass
B1 . B1 B1 . B1 F#2 B1 | B1 . B1 B1 . B1 A1 B1 | E2 . E2 E2 . E2 B1 E2 | E2 . E2 E2 . E2 B1 C#2 |
```

La basse du sommet : elle descend d'un degré par mesure, en 3-3-2, l'octave sur le dernier appui.

```pattern notes "Bass C" bars=4 grid=16 octave=1 key="B minor" role=bass
B1 . . B1 . . B1 . B1 . . B1 . . B2 . |
A1 . . A1 . . A1 . A1 . . A1 . . A2 . |
G1 . . G1 . . G1 . G1 . . G1 . . G2 . |
F#1 . . F#1 . . F#1 . F#1 . . F#1 . . F#2 . |
```

La basse de la fin : un Si tenu huit mesures.

```pattern notes "Bass End" bars=8 grid=4 octave=1 key="B minor" role=bass
B1 - - - | - - - - | - - - - | - - - - | - - - - | - - - - | - - - - | - - - - |
```

La batterie de l'accrétion et du sommet : le clap sur 2 et 4.

```pattern drums "Beat B" bars=1 grid=16
Kick |x...x...x...x...|
Clap |....x.......x...|
```

Le charley du sommet : en doubles croches, un charley ouvert sur chaque contretemps.

```pattern drums "Hat B" bars=1 grid=16
CHat |xo.oxo.oxo.oxo.o|
OHat |..x...x...x...x.|
```

La nappe (elle entre à 33, en dorien) : un accord tenu deux mesures, sous l'ostinato.

```pattern notes "Pad B" bars=4 grid=4 octave=3 key="B dorian" role=pad
D3+F#3+B3 - - - | - - - - | E3+G#3+B3 - - - | - - - - |
```

La nappe du sommet : un accord par mesure, la voix du haut descend avec la basse.

```pattern notes "Pad C" bars=4 grid=4 octave=3 key="B minor" role=pad
D3+F#3+B3 - - - | C#3+E3+A3 - - - | D3+G3+B3 - - - | C#3+F#3+A3 - - - |
```

La nappe de la signature : Si majeur sur la première mesure.

```pattern notes "Pad C flip" bars=4 grid=4 octave=3 role=pad
D#3+F#3+B3 - - - | C#3+E3+A3 - - - | D3+G3+B3 - - - | C#3+F#3+A3 - - - |
```

La nappe de la fin : Si mineur rendu, tenu huit mesures.

```pattern notes "Pad End" bars=8 grid=4 octave=3 key="B minor" role=pad
D3+F#3+B3 - - - | - - - - | - - - - | - - - - | - - - - | - - - - | - - - - | - - - - |
```

Le chant varié (33–64) : la cellule s'anime en croches, monte au Si5 (sommet unique, mesure 6), prend le Sol♯ du dorien.

```pattern notes "Chant B" bars=8 grid=8 octave=5 key="B dorian" role=lead
F#5 - D5 E5 F#5 - A5 - | F#5 - - - D5 - C#5 - | B4 - E5 - G#5 - F#5 E5 | E5 - - - - - . . |
F#5 - D5 E5 F#5 - A5 - | B5 - - - A5 - F#5 - | G#5 - E5 - F#5 - E5 - | B4 - - - - - . . |
```

Le chant étendu (65–84) : une phrase de huit mesures sur deux tours de la grille, sommet unique au Do♯6 (mesure 5).

```pattern notes "Chant D" bars=8 grid=8 octave=5 key="B minor" role=lead
F#5 - B5 - A5 - F#5 - | E5 - C#5 E5 A5 - - - | G5 - B5 - A5 G5 D5 - | C#5 - E5 - F#5 - - - |
F#5 - B5 - C#6 - B5 - | A5 - E5 - C#5 - E5 - | D5 - G5 - F#5 - E5 D5 | C#5 - - - F#5 - - - |
```

Le chant de la signature (85–88) : il chante l'accord qui change de tierce, l'arpège de Si majeur jusqu'au Ré♯6, puis redescend la grille et tient le Fa♯ jusqu'à la coupure. Pas de `key=` (Ré♯).

```pattern notes "Chant E" bars=4 grid=8 octave=5 role=lead
D#5 - F#5 - B5 - D#6 - | C#6 - A5 - E5 - A5 - | B5 - G5 - D5 - G5 - | F#5 - - - - - - - |
```

Vingt et un motifs : un de plus que la fourchette conseillée. Chaque rôle a un motif par état de la transformation (c'est la forme), et la signature en demande trois (ostinato, nappe, chant) ; aucun n'encode un simple montage.

## Arrangement

Form: F3 Un seul long crescendo

```arrangement tempo=112
section Graine1      1-8    : Ost Q, Hat A
section Graine2      9-16   : Ost Q, Hat A, Bass A
section Graine3     17-32   : Ost Q, Hat A, Bass A, Beat A [mute=32], Chant A
section Accretion1  33-48   : Ost 8, Hat A, Bass B, Beat B [mute=48], Pad B, Chant B
section Accretion2  49-64   : Ost 16 [to=64.3], Hat A [to=64.3], Bass B [to=64.3], Beat B [to=64.3], Pad B [to=64.3], Chant B [to=64.3]
section Plateau     65-84   : Ost C, Hat B, Bass C, Beat B, Pad C, Chant D
section Bascule     85-88   : Ost C flip, Hat B, Bass C, Beat B, Pad C flip, Chant E
section Coupure     89-96   : Beat B [to=89.2], Bass End, Pad End, Chant A [to=91]
```

Cycles par section : 1–32 Si m – Mi m (deux mesures chacun) ; 33–64 Si m – Mi (dorien) ; 65–84 Si m – La – Sol – Fa♯ m (une mesure chacun) ; 85–88 **Si** – La – Sol – Fa♯ m ; 89–96 Si m tenu.

Longueurs irrégulières, nommées : la mesure 64 est en 2/4 (dans le morceau : changement de signature 2/4 à la mesure 64, retour à 4/4 à la mesure 65) ; la section « Plateau » fait 20 mesures et « Bascule » 4, soit un plateau de 24 mesures coupé là où l'accord change de tierce (le chant étendu y joue deux tours et demi).

Coutures :

- 8 → 9 : la basse entre sur le premier temps, rien d'autre ne bouge.
- 16 → 17 : la grosse caisse et le chant entrent ensemble ; le filtre de l'ostinato a déjà commencé à s'ouvrir.
- 32 → 33 : la grosse caisse se tait la mesure 32 (montage grossier), puis clap, nappe, croches et dorien arrivent d'un coup.
- 48 → 49 : la batterie se tait la mesure 48 ; l'ostinato passe en doubles croches à 49.
- 64 → 65 : la mesure 64 n'a que deux temps : le plateau arrive deux temps trop tôt (anticipation).
- 88 → 89 : coupure nette sur le premier temps de 89 (une grosse caisse, puis l'accord tenu).

Événements uniques :

1. **33.1** : le Sol devient Sol♯ (Mi majeur, dorien) et la nappe entre.
2. **48** : une mesure sans batterie.
3. **64** : la mesure de 2/4 (structurel : changement de mesure).
4. **85.1** : l'accord change de tierce (Si majeur), le chant monte au Ré♯6.
5. **89.1** : arrêt net ; il reste la basse, la nappe, et le chant qui redit sa cellule seul (89–90).

Arc : la montée est continue ; le moment le plus dense est 85–88 (89–92 % du morceau).

## Automation

Les couloirs visent le premier motif de la piste ; dans Faulk chaque couloir appartient à la piste (tous les motifs d'un rôle sont sur la même piste).

```automation "Ost cutoff" part="Ost Q" param=cutoff curve=linear
1.1 30, 33.1 50 ease-in, 64.2 95 step, 65.1 105 linear, 88.4 115 step, 89.1 30
```

Le filtre passe-bas de l'ostinato : 400 Hz à la mesure 1, 800 Hz à 33 (linéaire, on ne doit pas l'entendre bouger), 3 kHz à la fin de 64 (lente puis rapide : l'ouverture s'emballe), 4 kHz à 65, 6 kHz à la fin de 88, refermé d'un coup à 89.

```automation "Ost resonance" part="Ost Q" param=resonance curve=linear
49.1 25, 64.2 60 step, 65.1 30
```

La résonance de ce filtre : 20 % jusqu'à 49, 45 % à la fin de 64, 25 % d'un coup à 65 (le plateau est large, pas pointu).

```automation "Bass cutoff" part="Bass A" param=cutoff curve=linear
9.1 35, 33.1 45 smooth, 64.2 70 step, 65.1 80
```

Le passe-bas de la basse : 350 Hz à l'entrée, 500 Hz à 33, 900 Hz à la fin de 64 (en S), 1,2 kHz au plateau.

```automation "Pad volume" part="Pad B" param=volume curve=ease-in
33.1 40, 64.2 90 step, 65.1 95 step, 89.1 105 linear, 96.4 30
```

Le volume de la nappe : −24 dB à son entrée, −13 dB à la fin de 64 (lente puis rapide : elle enfle), −12 dB au plateau, −8 dB à 89 où elle reste presque seule, puis elle descend jusqu'à −30 dB à la fin.

```automation "Chant cutoff" part="Chant A" param=cutoff curve=linear
17.1 62, 49.1 62 linear, 64.2 82
```

Le passe-bas du chant : 900 Hz de 17 à 48, puis ouvert jusqu'à 1,8 kHz à la fin de 64 (une octave, borne des règles du lead : pas de baisse de volume), et laissé là.

Trois couloirs de volume, ajoutés après le premier rendu : de la mesure 17 à la mesure 88 il lisait partout −15,8 à −15,3 dBFS RMS (le compresseur du master tenait le niveau dès l'entrée de la grosse caisse), donc pas de crescendo ; le chant s'y lisait à 0,6 dB en fin d'ouverture. La batterie, la basse et le chant montent maintenant avec le reste.

```automation "Beat volume" part="Beat A" param=volume curve=linear
17.1 60, 64.2 88 step, 65.1 92
```

Le volume de la batterie : −17 dB à son entrée, −11 dB à la fin de 64 (linéaire), −10 dB au plateau.

```automation "Bass volume" part="Bass A" param=volume curve=linear
9.1 80, 64.2 100 step, 65.1 104
```

Le volume de la basse : −12 dB à son entrée, −7 dB à la fin de 64, −6 dB au plateau.

```automation "Chant volume" part="Chant A" param=volume curve=linear
17.1 76, 64.2 96 step, 65.1 98
```

Le volume du chant : −13 dB à son entrée, −8,5 dB à la fin de 64 (−9 dB au deuxième rendu : 0,98 dB en fin d'ouverture), −8 dB au plateau. Il monte parce que tout monte, pas pour compenser son filtre.

## Notes de finition

Sons (Faulk), chacun parti d'un preset d'usine de l'Oscillator puis tordu :

- **Ost** : Glass Pluck (attaque 2 ms, déclin 400 ms, maintien 0 %), forme d'onde changée en dent de scie ; Filter passe-bas automatisé (400 Hz → 6 kHz), résonance automatisée (20 % → 45 % → 25 %) ; Echo 1/8 pointé (retour 30 %, mélange 20 %) ; Reverb « Piece » (taille 40 %, amortissement 50 %, pré-délai 40 ms, mélange 20 %), enregistrée comme preset du projet et reprise par le chant.
- **Basse** : Round Bass, forme d'onde changée en dent de scie ; Filter passe-bas automatisé (350 Hz → 1,2 kHz).
- **Nappe** : Soft Pad (dent de scie), attaque 300 ms ; Filter passe-bas 2 kHz ; Bloom Ensemble (phase stéréo 150, tonalité 300 Hz, mélange 45 %) ; Reverb (taille 80 %, amortissement 70 %, mélange 45 %).
- **Chant** : Square Lead (carré) ; Filter passe-bas 900 Hz, ouvert à 1,8 kHz sur 49–64 ; Echo noire (retour 25 %, mélange 20 %) ; Reverb « Piece ».
- **Batterie** : Drums d'usine. **Charley** : Drums sur sa piste, Filter passe-haut 6 kHz.
- **Master** : Compressor (seuil −12 dB, ratio 2, compensation 10 dB), Ceiling −0,3 dB.

Mix: Batterie: −10 dB (−17 to −11 dB bars 17–64), C, front (no Reverb), no width, 40–100 Hz and click above 2 kHz
Mix: Charley: −18 dB, L20 (own Drums track), middle (no Reverb, Filter highpass 6 kHz), no width, above 6 kHz
Mix: Basse: −6 dB (−12 to −7 dB bars 9–64), C, front (no Reverb, Filter lowpass 350 Hz to 1.2 kHz bars 9–65), no width, 60–250 Hz
Mix: Ost: −13 dB, R30, middle (Reverb size 0.4 damping 0.5 mix 0.2 predelay 0.04, Echo eighth_dotted feedback 0.3 mix 0.2, Filter lowpass 400 Hz to 6 kHz bars 1–88, resonance 20 % to 45 % bars 49–64), no width, 120 Hz–6 kHz
Mix: Nappe: −12 dB (−24 to −13 dB bars 33–64, −8 dB at bar 89, down to −30 dB at 96.4), C, back (Reverb size 0.8 damping 0.7 mix 0.45, Filter lowpass 2 kHz), Bloom ensemble stereo_phase 150 depth 40 % tone 300 Hz mix 0.45, 140 Hz–2 kHz
Mix: Chant: −8 dB (−13 to −8.5 dB bars 17–64), C, front edge of the room (Reverb size 0.4 damping 0.5 mix 0.2 predelay 0.04, Echo quarter feedback 0.25 mix 0.2, Filter lowpass cutoff 900 Hz to 1.8 kHz bars 49–64, bounded opening of one octave, no volume compensation), no width, 490 Hz–1.8 kHz
Mono check: 1, 3 and 4 by reading (kick, bass and lead at C; the only Bloom is on the Nappe, whose lowest note is C♯3 at 139 Hz with tone 300 Hz and mix 0.45; no hard pan); 2 does not apply (no mirrored pair); the Bloom switched off once is left to the ear
Lead check: Chant, bars 61–64 (end of its filter opening), −15.6 dBFS RMS, −16.7 without the lead: 1.1 dB (filter closed, bars 17–32: −19.4 and −21.6, 2.2 dB; bars 33–48: −17.6 and −19.3, 1.8 dB; middle of the opening, bars 57–60: −16.0 and −17.1, 1.0 dB; plateau, filter open, bars 65–80: −15.3 and −16.5, 1.2 dB; bars 85–88: −15.3 and −16.5, 1.2 dB; alone over the held chord, bars 89–90: −16.8 and −18.3, 1.5 dB). Opening bounded to one octave (900 Hz to 1.8 kHz), no volume compensation. Three renders: fader −10 dB with no volume lane: 1.1 dB closed, 0.6 dB at the end of the opening, 0.8 dB on the plateau (buried); volume lanes on drums, bass and lead, lead −13 to −9 then −8 dB: 2.1 dB closed, 0.98 dB at the end of the opening; the point at 64.2 raised to −8.5 dB: the figures above. At the plateau the lead sits 2 dB below the bass fader; at bar 64 it is 1.5 dB below it (−8.5 against −7), never level with it.

Master : crête −0,3 dBFS, −17,6 dBFS RMS, facteur de crête 17,3 dB. Niveau par section (dBFS RMS) : 1–8 −31,9 ; 9–16 −24,4 ; 17–32 −19,4 ; 33–48 −17,6 ; 49–60 −16,2 ; 61–64 −15,6 ; 65–80 −15,3 ; 85–88 −15,3 ; 89–90 −16,8 ; 91–96 −20,1 : le niveau monte de section en section jusqu'au plateau (au premier rendu, il était plat de 17 à 88).

Humanisation : aucune (tout est droit ; un Swing sur le charley reste à essayer).

Laissé à l'oreille : la justesse du timbre de l'ostinato quand la résonance passe 40 % (61–64) ; le poids du Ré♯ de la mesure 85 ; la longueur de la queue après l'accord tenu ; la place du chant quand l'ostinato est ouvert à 4 kHz.

Seconde version : un Swing sur le charley et la basse du plateau (contretemps à 0,6) ; la saturation du Filter de la basse automatisée au plateau ; l'ostinato par un arpégiateur dont la division est automatisée (un seul clip d'accords tenus) ; un second Si majeur à la mesure 81 pour préparer celui de 85.

## Check

```

[notes] 'Ost Q'  bars=4 grid=4 notes=16
  OK     all 16 notes are in B minor
  INFO   contour: range 10 semitones, highest note occurs 1x, steps 1 / leaps 14, up 46 / down 39 semitones, 4.0 notes per bar

[drums] 'Hat A'  bars=1 grid=16 notes=10
  NOTE   no kick in this pattern: fine if another part carries the pulse

[notes] 'Bass A'  bars=4 grid=4 notes=4
  OK     all 4 notes are in B minor
  INFO   contour: range 5 semitones, highest note occurs 2x, steps 0 / leaps 1, up 5 / down 0 semitones, 1.0 notes per bar
  INFO   contour: all steps or all leaps; strong lines balance the two

[drums] 'Beat A'  bars=1 grid=16 notes=4

[notes] 'Chant A'  bars=8 grid=8 notes=18
  OK     all 18 notes are in B minor
  INFO   contour: range 10 semitones, highest note occurs 1x, steps 11 / leaps 6, up 18 / down 25 semitones, 2.2 notes per bar

[notes] 'Ost 8'  bars=4 grid=8 notes=32
  OK     all 32 notes are in B dorian
  INFO   contour: range 14 semitones, highest note occurs 1x, steps 1 / leaps 30, up 80 / down 73 semitones, 8.0 notes per bar

[notes] 'Ost 16'  bars=4 grid=16 notes=64
  OK     all 64 notes are in B dorian
  INFO   contour: range 17 semitones, highest note occurs 3x, steps 4 / leaps 59, up 124 / down 119 semitones, 16.0 notes per bar

[notes] 'Ost C'  bars=4 grid=16 notes=64
  OK     all 64 notes are in B minor
  INFO   contour: range 20 semitones, highest note occurs 2x, steps 0 / leaps 63, up 128 / down 121 semitones, 16.0 notes per bar
  INFO   contour: all steps or all leaps; strong lines balance the two

[notes] 'Ost C flip'  bars=4 grid=16 notes=64
  INFO   contour: range 21 semitones, highest note occurs 2x, steps 0 / leaps 63, up 130 / down 123 semitones, 16.0 notes per bar
  INFO   contour: all steps or all leaps; strong lines balance the two

[notes] 'Bass B'  bars=4 grid=8 notes=24
  OK     all 24 notes are in B dorian
  INFO   contour: range 9 semitones, highest note occurs 1x, steps 3 / leaps 6, up 21 / down 19 semitones, 6.0 notes per bar

[notes] 'Bass C'  bars=4 grid=16 notes=24
  OK     all 24 notes are in B minor
  INFO   contour: range 17 semitones, highest note occurs 1x, steps 0 / leaps 7, up 48 / down 41 semitones, 6.0 notes per bar
  INFO   contour: all steps or all leaps; strong lines balance the two

[notes] 'Bass End'  bars=8 grid=4 notes=1
  OK     all 1 notes are in B minor

[drums] 'Beat B'  bars=1 grid=16 notes=6

[drums] 'Hat B'  bars=1 grid=16 notes=16
  NOTE   no kick in this pattern: fine if another part carries the pulse

[notes] 'Pad B'  bars=4 grid=4 notes=6
  OK     all 6 notes are in B dorian

[notes] 'Pad C'  bars=4 grid=4 notes=12
  OK     all 12 notes are in B minor

[notes] 'Pad C flip'  bars=4 grid=4 notes=12

[notes] 'Pad End'  bars=8 grid=4 notes=3
  OK     all 3 notes are in B minor

[notes] 'Chant B'  bars=8 grid=8 notes=27
  OK     all 27 notes are in B dorian
  INFO   contour: range 12 semitones, highest note occurs 1x, steps 14 / leaps 11, up 31 / down 38 semitones, 3.4 notes per bar

[notes] 'Chant D'  bars=8 grid=8 notes=31
  OK     all 31 notes are in B minor
  INFO   contour: range 12 semitones, highest note occurs 1x, steps 15 / leaps 14, up 42 / down 42 semitones, 3.9 notes per bar

[notes] 'Chant E'  bars=4 grid=8 notes=13
  INFO   contour: range 13 semitones, highest note occurs 1x, steps 3 / leaps 9, up 24 / down 21 semitones, 3.2 notes per bar

[arrangement] tempo=112
  Graine1        bars   1-8   ( 8) 2 parts
  Graine2        bars   9-16  ( 8) 3 parts
  Graine3        bars  17-32  (16) 5 parts
                 edits: Beat A [mute=32]
  Accretion1     bars  33-48  (16) 6 parts
                 edits: Beat B [mute=48]
  Accretion2     bars  49-64  (16) 6 parts
                 edits: Ost 16 [to=64.3]; Hat A [to=64.3]; Bass B [to=64.3]; Beat B [to=64.3]; Pad B [to=64.3]; Chant B [to=64.3]
  Plateau        bars  65-84  (20) 6 parts
  Bascule        bars  85-88  ( 4) 6 parts
  Coupure        bars  89-96  ( 8) 4 parts
                 edits: Beat B [to=89.2]; Chant A [to=91]
  total 96 bars

[automation] 'Ost cutoff'  part='Ost Q' cc=74 (cutoff) curve=linear points=6

[automation] 'Ost resonance'  part='Ost Q' cc=71 (resonance) curve=linear points=3

[automation] 'Bass cutoff'  part='Bass A' cc=74 (cutoff) curve=linear points=4

[automation] 'Pad volume'  part='Pad B' cc=7 (volume) curve=ease-in points=5

[automation] 'Chant cutoff'  part='Chant A' cc=74 (cutoff) curve=linear points=3

[automation] 'Beat volume'  part='Beat A' cc=7 (volume) curve=linear points=3
  NOTE   target is a drum pattern: the CC goes to MIDI channel 10

[automation] 'Bass volume'  part='Bass A' cc=7 (volume) curve=linear points=3

[automation] 'Chant volume'  part='Chant A' cc=7 (volume) curve=linear points=3

RESULT ok
```
