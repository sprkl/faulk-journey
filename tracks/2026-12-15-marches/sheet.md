# Marches

## Brief et contraintes

- **Brief** : un morceau chaud, à tempo moyen, qui hoche la tête ; forme imposée F0 « Ladder » (l'escalier de densité) ; pas de profil de style ; 4/4 d'un bout à l'autre.
- **Tempo** : 108 bpm (entre la marche et la danse : assez lent pour que chaque entrée s'entende).
- **Tonalité** : Sol dorien (Sol La Si♭ Do Ré Mi Fa) ; le Mi naturel du Do 7 est la couleur du mode.
- **Palette (rôles)** : pouls = charley fermé seul puis grosse caisse et clap ; basse = triangle rond ; harmonie = accords pincés (dent de scie derrière un passe-bas) et nappe douce ; lead = accroche au carré filtré ; texture = une voix sinus, dans le break seulement.
- **Longueur** : 64 mesures (2 min 22).
- **Contraintes** : (1) l'accroche n'a que cinq notes (Sol Si♭ Do Ré Fa) ; (2) aucun charley ouvert ; (3) l'escalier est strict : une entrée toutes les quatre mesures (touches 1, charley 5, basse 9, grosse caisse 13, clap et nappe 17, accroche 21) et les sorties dans l'ordre inverse (accroche 49, nappe et clap 53, grosse caisse 57, basse 59, charley 61, touches seules à la fin).
- **Hypothèses** : pas de voix humaine, pas de bruit ; tout se joue avec l'Oscillator et Drums.

## Boucle de départ

Le pouls d'abord : le charley sur les contretemps, avec des fantômes sur les temps.

```pattern drums "Hats A" bars=1 grid=16
CHat  |o.x.o.x.o.x.o.xo|
```

Les accords pincés portent le cycle A (Sol m7, Do 7, Sol m7, Fa maj7), trois coups par mesure en 3+3+2.

```pattern notes "Keys A" bars=4 grid=8 octave=3 key="G dorian" role=chords
G3+Bb3+D4+F4 . . G3+Bb3+D4+F4 . . G3+Bb3+D4+F4 . |
G3+Bb3+C4+E4 . . G3+Bb3+C4+E4 . . G3+Bb3+C4+E4 . |
G3+Bb3+D4+F4 . . G3+Bb3+D4+F4 . . G3+Bb3+D4+F4 . |
F3+A3+C4+E4 . . F3+A3+C4+E4 . . F3+A3+C4+E4 . |
```

La basse pose la fondamentale sur le premier temps puis répond dans la seconde moitié de la mesure.

```pattern notes "Bass A" bars=4 grid=8 octave=2 key="G dorian" role=bass
G - . G . D3 F3 . |
C - . C . E G . |
G - . G . D3 F3 . |
F - . F . A C3 D3 |
```

```pattern drums "Beat kick" bars=1 grid=16
Kick  |x...x...x...x...|
```

```pattern drums "Beat A" bars=1 grid=16
Kick  |x...x...x...x...|
Clap  |....x.......x...|
```

## Variations

Génération 2, la nappe : le haut des accords en notes tenues (une mesure chacune).

```pattern notes "Pad A" bars=4 grid=1 octave=4 key="G dorian" role=pad
D4+F4+Bb4 | E4+G4+Bb4 | D4+F4+Bb4 | C4+E4+A4 |
```

Génération 3, l'accroche : cinq notes, une descente depuis Ré5 qui se pose sur Do5. Le Ré5 revient deux fois : c'est voulu, le vrai sommet (Fa5) est gardé pour le pic.

```pattern notes "Hook A" bars=4 grid=8 octave=4 key="G dorian" role=lead
D5 . C5 Bb . G . . |
. . Bb C5 . Bb G . |
D5 . C5 Bb . G . Bb |
C5 - - . . . . . |
```

Génération 4, le break : un autre cycle, vers le relatif majeur (Si♭ maj7, Do 7, La m7, Ré m7, deux mesures chacun). Les touches ne gardent qu'un coup et son écho par mesure, la basse tient ses notes, la nappe s'élargit.

```pattern notes "Keys B" bars=8 grid=8 octave=3 key="G dorian" role=chords
F3+A3+Bb3+D4 . . F3+A3+Bb3+D4 . . . . | F3+A3+Bb3+D4 . . . . . . . |
G3+Bb3+C4+E4 . . G3+Bb3+C4+E4 . . . . | G3+Bb3+C4+E4 . . . . . . . |
G3+A3+C4+E4 . . G3+A3+C4+E4 . . . . | G3+A3+C4+E4 . . . . . . . |
F3+A3+C4+D4 . . F3+A3+C4+D4 . . . . | F3+A3+C4+D4 . . . . . . . |
```

```pattern notes "Bass B" bars=8 grid=1 octave=2 key="G dorian" role=bass
Bb1 | - | C | - | A1 | - | D | - |
```

```pattern notes "Pad B" bars=8 grid=1 octave=4 key="G dorian" role=pad
D4+F4+A4 | - | E4+G4+Bb4 | - | E4+G4+C5 | - | D4+F4+A4 | - |
```

Génération 5, la voix du break : une phrase longue au sinus, sommet Fa5 une seule fois.

```pattern notes "Voix" bars=8 grid=4 octave=5 key="G dorian" role=melody
D5 - - F5 | - - D5 C5 | Bb4 - - C5 | - - - . |
C5 - - E5 | - - C5 A4 | D5 - - - | - - . . |
```

Génération 6, le pic : troisième cycle, qui avance (Sol m7, Si♭ maj7, Do 7, Ré m7). La basse passe aux octaves, les touches ajoutent un coup, le charley se subdivise en doubles croches, la grosse caisse pousse la mesure suivante.

```pattern notes "Bass C" bars=4 grid=8 octave=2 key="G dorian" role=bass
G . G G3 . G . G3 |
Bb1 . Bb1 Bb . Bb1 . Bb |
C . C C3 . C . C3 |
D . D D3 . D F A |
```

```pattern notes "Keys C" bars=4 grid=8 octave=3 key="G dorian" role=chords
G3+Bb3+D4+F4 . . G3+Bb3+D4+F4 . . G3+Bb3+D4+F4 G3+Bb3+D4+F4 |
F3+A3+Bb3+D4 . . F3+A3+Bb3+D4 . . F3+A3+Bb3+D4 F3+A3+Bb3+D4 |
G3+Bb3+C4+E4 . . G3+Bb3+C4+E4 . . G3+Bb3+C4+E4 G3+Bb3+C4+E4 |
F3+A3+C4+D4 . . F3+A3+C4+D4 . . F3+A3+C4+D4 F3+A3+C4+D4 |
```

```pattern notes "Pad C" bars=4 grid=1 octave=4 key="G dorian" role=pad
D4+F4+Bb4 | D4+F4+A4 | E4+G4+Bb4 | F4+A4+C5 |
```

```pattern notes "Hook B" bars=4 grid=8 octave=4 key="G dorian" role=lead
D5 . C5 Bb . G . . |
. . Bb C5 . D5 F5 - |
D5 . C5 Bb . G . Bb |
C5 - . Bb G - - . |
```

```pattern drums "Hats B" bars=1 grid=16
CHat  |xoxoxoxoxoxoxoxo|
```

```pattern drums "Beat B" bars=1 grid=16
Kick  |x...x...x...x..x|
Clap  |....x.......x...|
```

Génération 7, les coutures : un roulement de clap, et la fin des touches (deux mesures du cycle, puis un Sol m7 laissé seul).

```pattern drums "Beat fill" bars=1 grid=16
Kick  |x...x...x.......|
Clap  |....x.....x.x.xx|
```

```pattern notes "Keys fin" bars=4 grid=8 octave=3 key="G dorian" role=chords
G3+Bb3+D4+F4 . . G3+Bb3+D4+F4 . . G3+Bb3+D4+F4 . |
G3+Bb3+C4+E4 . . G3+Bb3+C4+E4 . . G3+Bb3+C4+E4 . |
G3+Bb3+D4+F4 . . G3+Bb3+D4+F4 . . . . |
G3+Bb3+D4+F4 - - - . . . . |
```

## Arrangement

Form: F0 Ladder

```arrangement tempo=108
section Intro   1-8   : Keys A, Hats A [from=5]
section A1      9-16  : Keys A, Hats A, Bass A, Beat kick [from=13]
section A2      17-24 : Keys A, Hats A, Bass A, Beat A [mute=24], Beat fill [from=24], Pad A, Hook A [from=21]
section Break   25-32 : Keys B [to=32], Pad B [to=32], Bass B [to=32], Voix, Hats A [from=29 to=32]
section Peak    33-48 : Beat B [mute=40.4,48], Beat fill [from=48], Hats B, Bass C [to=48.3], Keys C, Pad C, Hook B
section Exit1   49-56 : Keys A, Hats A, Bass A, Beat A [to=53], Beat kick [from=53], Pad A [to=53]
section Exit2   57-64 : Keys A [to=61], Keys fin [from=61], Hats A [to=61], Bass A [to=59]
```

- **Cycles** : Intro, A et Exit : Sol m7 – Do 7 – Sol m7 – Fa maj7 (une mesure chacun). Break : Si♭ maj7 – Do 7 – La m7 – Ré m7 (deux mesures chacun, le relatif majeur). Pic : Sol m7 – Si♭ maj7 – Do 7 – Ré m7 (le cycle du break resserré et ramené sur la tonique). Fin : Sol m7 – Do 7 – Sol m7 tenu.
- **Arc** : escalier de densité, sommet aux mesures 33–48 (52 à 75 % du morceau), sortie par soustraction dans l'ordre inverse des entrées.
- **Coutures** : 24 roulement de clap (la grosse caisse se tait sur le temps 4) ; 32 silence ; 40.4 la batterie saute un temps avant la seconde moitié du pic ; 48 roulement et la basse s'arrête au temps 3 ; 53, 57, 59, 61 les sorties.
- **Événements uniques** : (1) mesure 24, roulement de clap ; (2) **mesure 32, structurel : tout s'arrête**, seule la voix finit sa note (deux temps), puis deux temps de vide avant le pic ; (3) 40.4, un temps sans batterie ; (4) 34.4, le Fa5 de l'accroche, seule fois où elle dépasse Ré5 avant de le rejouer à 38, 42 et 46 (le pic répète son sommet : c'est le refrain) ; (5) 48.3, la basse lâche avant la descente ; (6) 63–64, un Sol m7 pincé laissé seul.

## Automation

Le passe-bas des touches raconte l'escalier : presque fermé au début, il s'ouvre lentement puis vite jusqu'à l'entrée de l'accroche, se referme en palier pour le break, s'ouvre d'un coup au pic, et se referme vite puis lentement dans la sortie. Coupure : 30 ≈ 500 Hz, 45 ≈ 900 Hz, 75 ≈ 2 kHz, 85 ≈ 2,6 kHz, 25 ≈ 400 Hz.

```automation "Keys cutoff" part="Keys A" param=cutoff curve=linear
1.1 30 ease-in, 21.1 75 step, 25.1 45 step, 33.1 85 step, 49.1 85 ease-out, 64.1 25
```

Le passe-bas de l'accroche : fermé (900 Hz ≈ 50) quand elle entre, il s'ouvre d'une octave au plus (1,8 kHz ≈ 72) sur le pic, en S ; ouverture bornée, sans baisse de volume.

```automation "Hook cutoff" part="Hook B" param=cutoff curve=linear
21.1 50 step, 33.1 50 smooth, 45.1 72
```

Le volume de la nappe : elle porte le break (plus forte), puis rentre sous le pic, en paliers. 80 ≈ −12 dB, 95 ≈ −8 dB, 84 ≈ −11 dB.

```automation "Pad volume" part="Pad B" param=volume curve=step
17.1 80, 25.1 95, 33.1 84, 49.1 80
```

## Notes de finition

- **Sons** : Touches = Glass Pluck passé en dent de scie, derrière un Filter passe-bas (le couloir) ; Basse = Round Bass ; Nappe = Soft Pad, attaque 300 ms ; Accroche = Square Lead derrière un Filter passe-bas 900 Hz ; Voix = sinus, maintien 100 %, attaque 30 ms ; Batterie et Charley = Drums (deux pistes, pour décaler le charley).
- **Master** : Compressor (seuil −12 dB, ratio 2, compensation à régler sur la crête) puis Ceiling.

Mix: Batterie : −10 dB, C, avant (pas de Reverb), pas de largeur, corps 40–100 Hz et claquement au-dessus de 2 kHz
Mix: Basse : −6 dB, C, avant (pas de Reverb), pas de largeur, 40–250 Hz
Mix: Touches : −12 dB, R25, milieu (Reverb taille 0,4 amortissement 0,5 mélange 0,2 ; Echo 1/8 pointée retour 0,3 mélange 0,15 ; Filter passe-bas 500 Hz à 2,6 kHz par le couloir), pas de largeur, 200 Hz–3 kHz
Mix: Nappe : −12 dB (couloir : −8 dans le break, −11 au pic), C, arrière (Reverb taille 0,7 amortissement 0,7 mélange 0,4 ; Filter passe-bas 3 kHz), Bloom ensemble phase stéréo 150 mélange 0,45 tonalité 300 Hz, 250 Hz–3 kHz
Mix: Accroche : −8 dB (−9 à l'écriture ; montée de 1 dB après le premier tour de mesure, 1,0 dB : au bord d'enterrée), C, bord avant de la pièce (Reverb taille 0,4 amortissement 0,5 mélange 0,2 pré-délai 0,04 ; Filter passe-bas 900 Hz à 1,8 kHz mesures 33–45, une octave, sans baisse de volume), pas de largeur, 400 Hz–2 kHz
Mix: Voix : −8 dB, C, bord avant de la pièce (Reverb taille 0,4 amortissement 0,5 mélange 0,2 pré-délai 0,04), pas de largeur, 450 Hz–700 Hz
Mix: Charley : −18 dB, L25 (sa propre piste Drums), avant (pas de Reverb), pas de largeur, au-dessus de 5 kHz
Mono check: 1, 3 et 4 à la lecture ; 2 sans objet (pas de paire en miroir)
Lead check: Accroche, filtre fermé, mesures 21–24, −15,32 dBFS RMS, −16,58 sans le lead : 1,26 dB
Lead check: Accroche, section la plus dense, mesures 33–40, −14,54 dBFS RMS, −15,77 sans le lead : 1,23 dB
Lead check: Accroche, fin de l'ouverture, mesures 45–48, −14,84 dBFS RMS, −16,05 sans le lead : 1,21 dB (41–44, en cours d'ouverture : 1,09 dB)
Lead check: Voix, mesures 25–31, −15,87 dBFS RMS, −17,95 sans le lead : 2,08 dB
Niveaux par section (dBFS RMS) : 1–8 −26,3 ; 9–16 −18,1 ; 17–24 −15,9 ; 25–32 −16,3 ; 33–40 −14,5 ; 41–48 −14,7 ; 49–56 −16,8 ; 57–64 −23,8. Crête −0,30 dBFS, RMS −16,96 dBFS.
Écart avec la fiche d'origine : l'accroche montée de 1 dB. Le break se lit presque au niveau de A2 (la voix y pèse 2 dB) : laissé tel quel, à juger à l'oreille. Rien n'a été écouté (agent).

- **Humanisation** : aucune écrite ; le charley fantôme (vélocité 60) tient lieu de respiration.
- **Laissé à l'oreille** : le niveau de la voix dans le break, la longueur du silence de la mesure 32.
- **Version suivante** : une réponse de la voix dans la sortie ; un second timbre pour l'accroche au pic.

## Vérification

`python scripts/sheet_tool.py check fiche-marches.md` :

```
[drums] 'Hats A'  bars=1 grid=16 notes=9
  NOTE   no kick in this pattern: fine if another part carries the pulse

[notes] 'Keys A'  bars=4 grid=8 notes=48
  OK     all 48 notes are in G dorian

[notes] 'Bass A'  bars=4 grid=8 notes=17
  OK     all 17 notes are in G dorian
  INFO   contour: range 17 semitones, highest note occurs 2x, steps 1 / leaps 10, up 36 / down 29 semitones, 4.2 notes per bar

[drums] 'Beat kick'  bars=1 grid=16 notes=4

[drums] 'Beat A'  bars=1 grid=16 notes=6

[notes] 'Pad A'  bars=4 grid=1 notes=12
  OK     all 12 notes are in G dorian

[notes] 'Hook A'  bars=4 grid=8 notes=14
  OK     all 14 notes are in G dorian
  INFO   contour: range 7 semitones, highest note occurs 2x, steps 7 / leaps 6, up 17 / down 19 semitones, 3.5 notes per bar
  INFO   contour: the highest note repeats; a memorable line usually has a single peak

[notes] 'Keys B'  bars=8 grid=8 notes=48
  OK     all 48 notes are in G dorian

[notes] 'Bass B'  bars=8 grid=1 notes=4
  OK     all 4 notes are in G dorian
  INFO   contour: range 5 semitones, highest note occurs 1x, steps 1 / leaps 2, up 7 / down 3 semitones, 0.5 notes per bar

[notes] 'Pad B'  bars=8 grid=1 notes=12
  OK     all 12 notes are in G dorian

[notes] 'Voix'  bars=8 grid=4 notes=11
  OK     all 11 notes are in G dorian
  INFO   contour: range 8 semitones, highest note occurs 1x, steps 3 / leaps 6, up 14 / down 14 semitones, 1.4 notes per bar

[notes] 'Bass C'  bars=4 grid=8 notes=21
  OK     all 21 notes are in G dorian
  INFO   contour: range 21 semitones, highest note occurs 2x, steps 0 / leaps 16, up 91 / down 89 semitones, 5.2 notes per bar
  INFO   contour: all steps or all leaps; strong lines balance the two

[notes] 'Keys C'  bars=4 grid=8 notes=64
  OK     all 64 notes are in G dorian

[notes] 'Pad C'  bars=4 grid=1 notes=12
  OK     all 12 notes are in G dorian

[notes] 'Hook B'  bars=4 grid=8 notes=16
  OK     all 16 notes are in G dorian
  INFO   contour: range 10 semitones, highest note occurs 1x, steps 8 / leaps 7, up 15 / down 22 semitones, 4.0 notes per bar

[drums] 'Hats B'  bars=1 grid=16 notes=16
  NOTE   no kick in this pattern: fine if another part carries the pulse

[drums] 'Beat B'  bars=1 grid=16 notes=7

[drums] 'Beat fill'  bars=1 grid=16 notes=8

[notes] 'Keys fin'  bars=4 grid=8 notes=36
  OK     all 36 notes are in G dorian

[arrangement] tempo=108
  Intro          bars   1-8   ( 8) 2 parts
                 edits: Hats A [from=5]
  A1             bars   9-16  ( 8) 4 parts
                 edits: Beat kick [from=13]
  A2             bars  17-24  ( 8) 7 parts
                 edits: Beat A [mute=24]; Beat fill [from=24]; Hook A [from=21]
  Break          bars  25-32  ( 8) 5 parts
                 edits: Keys B [to=32]; Pad B [to=32]; Bass B [to=32]; Hats A [from=29 to=32]
  Peak           bars  33-48  (16) 7 parts
                 edits: Beat B [mute=40.4,48]; Beat fill [from=48]; Bass C [to=48.3]
  Exit1          bars  49-56  ( 8) 6 parts
                 edits: Beat A [to=53]; Beat kick [from=53]; Pad A [to=53]
  Exit2          bars  57-64  ( 8) 4 parts
                 edits: Keys A [to=61]; Keys fin [from=61]; Hats A [to=61]; Bass A [to=59]
  total 64 bars

[automation] 'Keys cutoff'  part='Keys A' cc=74 (cutoff) curve=linear points=6

[automation] 'Hook cutoff'  part='Hook B' cc=74 (cutoff) curve=linear points=3

[automation] 'Pad volume'  part='Pad B' cc=7 (volume) curve=step points=4

RESULT ok
```

Rendu MIDI : `marches.mid` (19 pistes, 64 mesures à 108 bpm, 3 couloirs en CC).
