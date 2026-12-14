# Ressac

Instrumental chaud et hypnotique, 120 bpm, Mi mineur (puis Fa♯ mineur à la mesure 65), 96 mesures de 4/4 (3 min 12). Deux sommets séparés par une longue vallée : une montée rapide (une piste toutes les deux mesures), un premier sommet sur un cycle de quatre accords, puis vingt-huit mesures sans grosse caisse où la nappe porte la pulsation (son filtre bat à la croche) pendant que la basse tient un Sol sous des accords qui bougent. Le second sommet a les mêmes six pistes que le premier : il est plus haut parce que son harmonie va deux fois plus vite, puis parce que tout monte d'un ton. Une accroche de six notes revient quatre fois, jamais sur les mêmes accords.

## Brief et contraintes

Form: F12 Two peaks and a long valley, 96 bars

Profil : drifting-cycles

- **Brief** : passage du 2026-12-14, profil de style **drifting-cycles**, forme imposée par le brief (**F12**, 96 mesures) ; rester en 4/4 (#1167) ; chaque lead doit se fondre dans le morceau (`mix.md` › Levels, « Measure every lead ») ; la vallée reçoit un couloir de volume que l'on monte en bloc.
- **Tempo** : 120 bpm, la lecture « danse » du profil (118–126), grosse caisse sur tous les temps aux sommets.
- **Tonalité** : Mi mineur naturel, mesures 1–64 (la vallée, 29–56, est entendue en Sol majeur, le relatif : mêmes notes, Sol tenu à la basse) ; **Fa♯ mineur naturel**, mesures 65–96 (la montée tardive d'un ton, à 67 % du morceau). Un seul changement de tonalité.
- **Palette** (sept pistes) : pulsation (boîte à rythmes : grosse caisse et clap ; charley sur sa propre piste, balancé) ; basse (triangle, un sub propre qui peut tenir une pédale) ; harmonie (nappe chaude en dent de scie lente, large) ; couche pincée (arpège en croches, dent de scie pincée derrière un passe-bas) ; accroche (carré derrière un passe-bas, la mélodie courte) ; chant (sinus, la longue phrase du dernier tiers).
- **Longueur** : 96 mesures.
- **Contraintes** :
  1. **L'accroche ne change jamais de notes** (signature du profil) : six notes sur deux mesures, entendues sans accord (11), sur le cycle A (17), sur le cycle B en Sol (37), sur le cycle C deux fois plus rapide (57), et un ton plus haut sur le cycle D (81). Ce sont les accords qui la varient.
  2. **Le second sommet n'a pas une piste de plus que le premier** (la forme) : six pistes à 17 comme à 57 et à 65 ; il monte par l'harmonie (deux accords par mesure, des neuvièmes) et par la montée d'un ton.
  3. **Pas de grosse caisse pendant vingt-huit mesures** (29–56), et la basse n'y joue qu'une note.
- **Signatures du profil** : la basse tient Sol sous des accords qui bougent pendant toute la vallée et ne bouge que sur le premier temps du second sommet ; la même mélodie avec d'autres accords dessous.
- **Hypothèses** : pas de voix, pas d'échantillons ; sons d'usine de Faulk tordus (Oscillator, Drums, Filter, Echo, Reverb, Bloom, Swing, Compressor, Ceiling).
- **Écarts au profil** : pas de bruit filtré en montée (Faulk n'a pas de source de bruit : l'ouverture du filtre de l'arpège en tient lieu, mesures 45–56) ; le lead n'est pas « empilé et désaccordé » (un carré seul, élargi d'un rien par Bloom) ; la montée d'un ton arrive à 67 % (dans la fourchette 65–75 %), au milieu du second sommet et non à son début. Écart à la forme : aucun.

## Catalogue d'attributs

- **Son** : un sub propre, une nappe large et chaude, une couche pincée, une accroche courte au centre, un pompage par le compresseur de la nappe qui écoute la batterie.
- **Harmonie** : un cycle par section, accords étendus (m7, maj7, add9, sus4), une pédale de tonique sous la vallée, une montée d'un ton tardive avec une mesure allégée et une note commune (La).
- **Mélodie** : une accroche de six notes exposée tôt et réharmonisée ; une longue phrase chantée dans le dernier tiers.
- **Rythme** : grosse caisse sur tous les temps aux sommets, charley balancé (lui seul), un seul roulement (mesure 56).
- **Forme** : par sections, une introduction sans accord (arpège et basse), deux sommets et une vallée.
- **Mix** : bas-médium plein, sub propre, nappe large, basse et leads au centre.

## Boucle de départ

L'arpège d'abord, en croches : il dessine Mi mineur sans le dire (Mi, Sol, Si, Ré, puis La), le Si en pédale un temps sur deux.

```pattern notes "Arp A" bars=2 grid=8 octave=4 key="E minor" role=arp
E4 B4 G4 B4 D5 B4 G4 B4 | E4 B4 G4 B4 E5 B4 A4 B4
```

```pattern notes "Basse A" bars=2 grid=8 octave=2 key="E minor" role=bass
E2 . . E2 . . E2 . | E2 . . E2 . G2 . D2
```

La basse en 3 + 3 + 2 sur Mi : avec l'arpège, c'est toute l'introduction sans accord.

```pattern notes "Accroche" bars=2 grid=8 octave=4 key="E minor" role=hook
B4 . D5 E5 - . B4 . | A4 . G4 - . . . .
```

Six notes, un sommet (Mi5), une chute par degrés ; elle tient sur Mi m7, Do maj7, Sol, Ré sus4 comme sur Sol maj7 ou Do add9.

```pattern drums "Beat A" bars=1 grid=16
Kick  |x...x...x...x...|
Clap  |....x.......x...|
```

```pattern drums "Hat A" bars=1 grid=16
CHat  |..o...o...o...o.|
```

## Variations

```pattern drums "Beat kick" bars=1 grid=16
Kick  |x...x...x...x...|
```

Génération 1 (rythme) : la grosse caisse seule, pour son entrée (7–8) et pour la descente (81–88).

```pattern notes "Nappe sus" bars=4 grid=1 octave=3 key="E minor" role=pad
E3+A3+B3 - - -
```

Génération 2 (harmonie) : le premier accord du morceau est un Mi sus4 tenu quatre mesures (13–16) ; son La ne descend sur Sol qu'au sommet.

```pattern notes "Nappe A" bars=4 grid=1 octave=3 key="E minor" role=pad
E3+G3+B3+D4 E3+G3+B3+C4 D3+G3+A3+B3 D3+G3+A3+D4
```

Cycle A : Mi m7 – Do maj7 – Sol add9 – Ré sus4, une mesure chacun. Une seule voix bouge de Mi m7 à Do maj7 (Ré → Do).

```pattern notes "Arp B" bars=4 grid=8 octave=4 key="E minor" role=arp
E4 B4 G4 B4 D5 B4 G4 B4 | E4 B4 G4 B4 C5 B4 G4 B4 | D4 B4 G4 B4 D5 B4 A4 B4 | D4 A4 G4 A4 D5 A4 G4 A4
```

Génération 3 (harmonie) : l'arpège suit le cycle A en ne changeant qu'une ou deux notes par mesure.

```pattern notes "Basse B" bars=4 grid=8 octave=2 key="E minor" role=bass
E2 . E2 . . E2 . D2 | C2 . C2 . . C2 . C2 | G2 . G2 . . G2 . G2 | D2 . D2 . . D2 F#2 .
```

```pattern drums "Hat 8" bars=1 grid=16
CHat  |o.x.o.x.o.x.o.x.|
```

Génération 4 (rythme) : le charley en croches, l'accent sur le contretemps.

```pattern notes "Nappe B" bars=8 grid=1 octave=3 key="G major" role=pad
G3+C4+D4+E4 - D3+A3+D4+G4 - G3+B3+D4+F#4 - G3+B3+D4+E4 -
```

Génération 5 (harmonie) : cycle B, deux mesures par accord, Do add9 – Ré sus4 – Sol maj7 – Mi m7. Le Ré sus4 est gardé du cycle A (l'ancre) ; le Sol majeur du relatif n'arrive qu'à la cinquième mesure.

```pattern notes "Basse pedale" bars=2 grid=1 octave=2 key="G major" role=bass
G2 -
```

Génération 6 (forme) : la pédale. Sol tenu, rejoué toutes les deux mesures, sous les quatre accords du cycle B.

```pattern drums "Roulement" bars=1 grid=16
Clap  |........o.o.oxxX|
```

Le seul roulement, à la mesure 56, sans grosse caisse.

```pattern notes "Arp C" bars=4 grid=8 octave=4 key="E minor" role=arp
E4 B4 F#4 B4 G4 D5 F#4 D5 | E4 C5 G4 C5 E4 C5 A4 C5 | E4 B4 F#4 B4 F#4 D5 A4 D5 | E4 C5 G4 D5 D4 A4 G4 A4
```

```pattern notes "Nappe C" bars=4 grid=2 octave=3 key="E minor" role=pad
E3+G3+B3+F#4 D3+G3+B3+F#4 | C3+G3+B3+E4 C3+G3+A3+E4 | E3+G3+B3+F#4 D3+A3+B3+F#4 | C3+G3+D4+E4 D3+G3+A3+D4
```

Génération 7 (harmonie) : cycle C, deux accords par mesure : Mi m9 Sol maj7 | Do maj7 La m7 | Mi m9 Si m7 | Do add9 Ré sus4. Le Do maj7 et le Ré sus4 sont gardés des cycles précédents.

```pattern notes "Basse C" bars=4 grid=8 octave=2 key="E minor" role=bass
E2 . E2 E2 G2 . G2 . | C2 . C2 C2 A2 . A2 . | E2 . E2 E2 B2 . B2 . | C2 . C2 C2 D2 . D2 D2
```

La basse quitte sa pédale sur le premier temps de 57 et suit les fondamentales, deux par mesure.

```pattern drums "Beat B" bars=1 grid=16
Kick  |x...x...x...x..x|
Clap  |....x.......x...|
```

```pattern drums "Hat 16" bars=1 grid=16
CHat  |ooxoooxoooxoooxo|
```

```pattern notes "Chant levee" bars=1 grid=8 octave=4 role=melody
. . . . A4 - - -
```

Génération 8 (mélodie) : la note commune. La4 est la quinte de Ré sus4 (mesure 64) et la tierce de Fa♯ m (mesure 65) : le chant la pose deux temps avant la montée et la rejoue sur le premier temps de 65. Pas de `key=` : elle appartient aux deux tonalités.

```pattern notes "Arp C+2" bars=4 grid=8 octave=4 key="F# minor" role=arp
F#4 C#5 G#4 C#5 A4 E5 G#4 E5 | F#4 D5 A4 D5 F#4 D5 B4 D5 | F#4 C#5 G#4 C#5 G#4 E5 B4 E5 | F#4 D5 A4 E5 E4 B4 A4 B4
```

```pattern notes "Nappe C+2" bars=4 grid=2 octave=3 key="F# minor" role=pad
F#3+A3+C#4+G#4 E3+A3+C#4+G#4 | D3+A3+C#4+F#4 D3+A3+B3+F#4 | F#3+A3+C#4+G#4 E3+B3+C#4+G#4 | D3+A3+E4+F#4 E3+A3+B3+E4
```

```pattern notes "Basse C+2" bars=4 grid=8 octave=2 key="F# minor" role=bass
F#2 . F#2 F#2 A2 . A2 . | D2 . D2 D2 B2 . B2 . | F#2 . F#2 F#2 C#3 . C#3 . | D2 . D2 D2 E2 . E2 E2
```

Génération 9 (harmonie) : le cycle C un ton plus haut : Fa♯ m9 La maj7 | Ré maj7 Si m7 | Fa♯ m9 Do♯ m7 | Ré add9 Mi sus4.

```pattern notes "Chant" bars=8 grid=8 octave=5 key="F# minor" role=melody
A4 - - - C#5 - E5 - | F#5 - - - - - E5 D5 | C#5 - - - E5 - G#5 - | A5 - - - - - F#5 E5 | F#5 - - - E5 - C#5 - | D5 - - - - - C#5 B4 | A4 - - - C#5 - B4 - | A4 - B4 - - - . .
```

Génération 10 (mélodie) : la longue phrase du dernier tiers. Elle part du La tenu, monte en quatre mesures jusqu'au La5 (le point le plus haut du morceau), redescend en quatre, et s'arrête sur Si, la quinte de Mi sus4, sans conclure.

```pattern notes "Arp A+2" bars=2 grid=8 octave=4 key="F# minor" role=arp
F#4 C#5 A4 C#5 E5 C#5 A4 C#5 | F#4 C#5 A4 C#5 F#5 C#5 B4 C#5
```

```pattern notes "Accroche +2" bars=2 grid=8 octave=4 key="F# minor" role=hook
C#5 . E5 F#5 - . C#5 . | B4 . A4 - . . . .
```

Génération 11 (registre) : l'arpège et l'accroche du début, un ton plus haut, pour la descente.

```pattern notes "Nappe D" bars=16 grid=1 octave=3 key="F# minor" role=pad
F#3+A3+C#4+G#4 - D3+A3+C#4+F#4 - D3+A3+B3+F#4 - E3+A3+B3+E4 - F#3+A3+C#4+G#4 - - - F#3+G#3+C#4+F#4 - - -
```

Génération 12 (harmonie) : cycle D, lent : Fa♯ m9 – Ré maj7 – Si m7 – Mi sus4 (deux mesures chacun), puis Fa♯ m9 quatre mesures et un Fa♯ sus2 final, sans tierce.

```pattern notes "Basse D" bars=16 grid=1 octave=2 key="F# minor" role=bass
F#2 - D2 - B1 - E2 - F#2 - - - F#2 - - .
```

Vingt-huit motifs : chaque section a son cycle, donc ses notes ; les quatre « +2 » sont des copies transposées.

## Arrangement

Form: F12 Two peaks and a long valley, 96 bars

```arrangement tempo=120
section Montee    1-16  : Arp A, Hat A [from=3], Basse A [from=5], Beat kick [from=7 to=9], Beat A [from=9 mute=16.4], Accroche [from=11 mute=13-14], Nappe sus [from=13]
section Sommet1   17-28 : Arp B, Hat 8, Basse B, Beat A [to=28.3], Nappe A, Accroche
section Vallee1   29-44 : Nappe B, Basse pedale, Accroche [from=37 mute=39-40,43-44]
section Vallee2   45-56 : Nappe B, Basse pedale, Accroche [mute=47-48,51-52,55-56], Arp A, Hat A [to=56], Roulement [from=56]
section Sommet2a  57-64 : Arp C, Hat 16 [to=64], Basse C [to=64.3], Beat B [to=64], Nappe C, Accroche, Chant levee [from=64]
section Sommet2b  65-80 : Arp C+2, Hat 16, Basse C+2, Beat B [mute=80.4], Nappe C+2, Chant
section Descente  81-96 : Arp A+2 [to=93], Hat 8 [to=89], Hat A [from=89 to=93], Beat kick [to=89], Basse D, Nappe D, Accroche +2 [mute=83-84,87-96]
```

Cycles d'accords :
- 1–12 : aucun accord (arpège et basse sur Mi) ; 13–16 : **Mi sus4** tenu.
- 17–28, cycle A : **Mi m7 – Do maj7 – Sol add9 – Ré sus4**, une mesure chacun.
- 29–56, cycle B, sur une pédale de Sol : **Do add9 – Ré sus4 – Sol maj7 – Mi m7**, deux mesures chacun ; il s'arrête à mi-chemin, sur Ré sus4 (55–56).
- 57–64, cycle C : **Mi m9 Sol maj7 | Do maj7 La m7 | Mi m9 Si m7 | Do add9 Ré sus4**, deux accords par mesure.
- 65–80 : le cycle C en Fa♯ mineur.
- 81–96, cycle D : **Fa♯ m9 – Ré maj7 – Si m7 – Mi sus4** (deux mesures chacun), **Fa♯ m9** (quatre mesures), **Fa♯ sus2** (quatre mesures).

Coutures :
- 16 → 17 : la grosse caisse saute le quatrième temps de 16 (hésitation) ; le La du Mi sus4 descend sur Sol.
- 28 → 29 : la batterie s'arrête deux temps avant la barre (28.3, anticipation) ; charley, arpège et accroche se taisent à 29, la basse tombe sur Sol.
- 44 → 45 : l'arpège du début et le charley fantôme reviennent ensemble, le filtre de l'arpège presque fermé.
- 56 → 57 : le charley s'arrête à 56, roulement de clap seul ; la basse quitte Sol sur le premier temps de 57.
- 64 → 65 : mesure allégée (ni batterie ni charley, la basse s'arrête au troisième temps) ; le chant pose La4 à 64.3 et le rejoue à 65.1, tout le reste monte d'un ton.
- 80 → 81 : la grosse caisse saute le quatrième temps de 80 ; le chant s'arrête sur Si, l'accroche revient un ton plus haut.

Événements uniques :
1. **13.1** : le premier accord, un Mi sus4 tenu quatre mesures, résolu seulement à 17.
2. **28.3** : la batterie tombe deux temps trop tôt.
3. **29.1 – 56.4** (structurel, échange de rôles) : vingt-huit mesures sans grosse caisse ; la nappe devient la section rythmique (son passe-bas bat à la croche, au tempo) et la basse tient une seule note sous quatre accords.
4. **56** : le seul roulement de clap.
5. **64.3 → 65.1** : la note commune, puis la montée d'un ton.
6. **93.1** : un Fa♯ sus2 seul, sans tierce, avec la basse.

## Automation

Huit couloirs, relus dans le projet enregistré (31 points). Les valeurs 0–127 de la notation suivent la course du réglage ; les valeurs réelles sont dans la phrase sous chaque bloc.

```automation "Nappe coupure" part="Nappe B" param=cutoff curve=step
1.1 80 step, 29.1 52 ease-in, 57.1 86
```

Le passe-bas de la nappe : 2,4 kHz jusqu'à 28, refermé d'un coup à 700 Hz à l'entrée de la vallée, rouvert sur vingt-huit mesures, lentement puis vite, jusqu'à 3 kHz à 57.

```automation "Nappe pulsation" part="Nappe B" param=modulation curve=step
1.1 0, 29.1 60, 57.1 0
```

La profondeur du LFO du filtre de la nappe (au tempo, à la croche) : 0 aux sommets, 2,4 octaves dans la vallée. En paliers : la pulsation prend la place de la grosse caisse au premier temps de 29 et la rend à 57.

```automation "Nappe volume" part="Nappe B" param=volume curve=step
1.1 96, 29.1 106 linear, 53.1 108 step, 57.1 96
```

La nappe porte la vallée : −12 dB aux sommets, −8 dB à 29 (palier), une rampe jusqu'à −7 dB à 53, retour à −12 dB à 57. Les deux points de la vallée ont été montés en bloc de 2 dB après la mesure des niveaux (ils étaient à −10 et −9).

```automation "Basse volume" part="Basse pedale" param=volume curve=step
1.1 110, 29.1 100, 57.1 110, 81.1 105
```

Ajouté après la première mesure : la basse tenue pesait plus que la nappe dans la vallée (−4,9 dB sans elle). −6 dB aux sommets, −10 dB sous la pédale, −8 dB sur les notes tenues de la descente.

```automation "Arp coupure" part="Arp A" param=cutoff curve=step
1.1 60 ease-in, 17.1 84 step, 45.1 48 ease-in, 57.1 92 step, 81.1 92 ease-out, 93.1 50
```

Le passe-bas de l'arpège : il s'ouvre pendant la montée (700 Hz à 2 kHz, lentement puis vite), se referme à 500 Hz pour son retour à 45 et se rouvre jusqu'à 2,6 kHz à 57 (ce qui tient lieu de montée de bruit), puis se referme pendant la descente, vite puis lentement, jusqu'à 600 Hz.

```automation "Accroche coupure" part="Accroche" param=cutoff curve=step
1.1 64 step, 17.1 64 ease-in, 28.4 76 step, 29.1 64
```

Le passe-bas de l'accroche s'ouvre pendant le premier sommet, de 900 Hz à 1,6 kHz (0,83 octave : ouverture bornée, sans baisse de volume), et revient à 900 Hz pour la vallée.

```automation "Accroche volume" part="Accroche" param=volume curve=step
1.1 104, 29.1 96, 57.1 104, 81.1 96
```

L'accroche est presque seule avec la nappe dans la vallée et pendant la descente : −7,5 dB aux sommets, −10,5 dB ailleurs. Tout le couloir a été monté en bloc de 2,5 dB après le premier contrôle (elle se lisait 0,6 à 0,8 dB, enterrée).

```automation "Batterie volume" part="Beat kick" param=volume curve=step
1.1 100, 81.1 100 linear, 89.1 78
```

La grosse caisse s'éloigne pendant les huit premières mesures de la descente (−10 à −16 dB).

## Notes de finition

Sons (tels que construits) :
- **Batterie** : Drums d'usine ; **Charley** sur sa propre piste Drums, avec Swing (grille 1/16, 56 %) : lui seul est balancé.
- **Basse** : Oscillator, preset Round Bass (triangle), passe-bas 900 Hz.
- **Nappe** : Soft Pad (dent de scie, attaque 300 ms, relâchement 600 ms), Filter passe-bas (couloir), LFO au tempo à la croche (profondeur par couloir), Compressor qui écoute la Batterie (seuil −24 dB, ratio 4), Bloom Ensemble, Reverb.
- **Arp** : Glass Pluck passé en dent de scie, Filter passe-bas (couloir), Echo 1/8 pointée.
- **Accroche** : Square Lead, Filter passe-bas (couloir, 900 Hz à 1,6 kHz), Bloom Chorus léger, Reverb de la pièce du milieu.
- **Chant** : Oscillator sinus, maintien 100 %, attaque 30 ms, Reverb de la même pièce.
- **Master** : Compressor (seuil −12 dB, ratio 2, compensation 9 dB), Ceiling (−0,3 dB).

Mix: Batterie: −10 dB (−16 à la fin de la descente, couloir), C, front (no Reverb), no width, kick 50–100 Hz
Mix: Charley: −18 dB, L20 (own Drums track), front (no Reverb), no width, above 5 kHz
Mix: Basse: −6 dB (−10 sous la pédale, −8 dans la descente, couloir), C, front (no Reverb, Filter lowpass 900 Hz), no width, 60–250 Hz
Mix: Nappe: −12 dB (−8 puis −7 dans la vallée, couloir), C, back (Reverb size 0.7 damping 0.6 mix 0.4, Filter lowpass 700 Hz to 3 kHz), Bloom ensemble stereo_phase 150 mix 0.45 tone 300 Hz, 150 Hz–3 kHz
Mix: Arp: −13 dB, R30, middle (Echo eighth_dotted feedback 0.3 mix 0.2, Filter lowpass 500 Hz to 2.6 kHz), no width, 300 Hz–3 kHz
Mix: Accroche: −7.5 dB (−10.5 dans la vallée et la descente, couloir), C, front edge of the room (Reverb size 0.4 damping 0.5 mix 0.2 predelay 0.04, Filter lowpass 900 Hz, cutoff 900 Hz to 1.6 kHz bars 17–28, bounded under an octave, no volume dip), Bloom chorus stereo_phase 90 mix 0.25, 400 Hz–2 kHz
Mix: Chant: −8 dB, C, front edge of the room (Reverb size 0.4 damping 0.5 mix 0.2 predelay 0.04, no Filter), no width, 440 Hz–900 Hz
Mono check: 1, 3 and 4 by reading; 2 without object (no mirrored pair)
Lead check: Accroche, bars 17–20 (filter closed), −16.37 dBFS RMS, −17.84 without the lead: 1.47 dB
Lead check: Accroche, bars 25–28 (end of its opening), −16.75 dBFS RMS, −18.02 without the lead: 1.27 dB
Lead check: Accroche, bars 57–64 (densest section where it plays), −16.00 dBFS RMS, −17.23 without the lead: 1.23 dB
Lead check: Accroche, bars 37–38 (valley), −18.98 dBFS RMS, −20.57 without the lead: 1.59 dB
Lead check: Accroche, bars 81–82 (way down), −17.34 dBFS RMS, −18.53 without the lead: 1.19 dB
Lead check: Chant, bars 65–80, −15.34 dBFS RMS, −17.00 without the lead: 1.66 dB

L'accroche finit à 1,5 dB sous le fader de la basse, plus haut que la fourchette de départ (2 à 4 dB) : à −10 dB elle se lisait 0,7 dB dans la section la plus dense ; le contrôle sur le rendu l'emporte.

Niveaux par section (dBFS RMS, export) : 1–8 −22,0 ; 9–16 −17,1 ; 17–28 −16,5 ; 29–36 −20,8 ; 37–44 −19,6 ; 45–52 −18,8 ; 53–56 −18,7 ; 57–64 −16,0 ; 65–80 −15,3 ; 81–88 −18,6 ; 89–92 −21,0 ; 93–96 −22,1. La vallée est 2 à 4 dB sous le premier sommet ; le second sommet est 0,5 puis 1,2 dB au-dessus du premier, avec le même nombre de pistes.

Humanisation : le balancement du charley seulement ; rien d'autre ne bouge dans le temps.

Laissé à l'oreille (rien n'a été écouté) : la profondeur de la pulsation de la nappe (elle bat en timbre, le niveau bouge de moins de 1 dB), le dosage du pompage, la largeur de la nappe, l'équilibre entre la vallée et les sommets.

Version suivante : doubler l'accroche à l'octave au second sommet ; un vrai bruit filtré avant 57 ; faire répondre le chant par l'accroche dans les silences de 72 et 80.

## Vérification

```

[notes] 'Arp A'  bars=2 grid=8 notes=16
  OK     all 16 notes are in E minor
  INFO   contour: range 12 semitones, highest note occurs 1x, steps 2 / leaps 13, up 36 / down 29 semitones, 8.0 notes per bar

[notes] 'Basse A'  bars=2 grid=8 notes=7
  OK     all 7 notes are in E minor
  INFO   contour: range 5 semitones, highest note occurs 1x, steps 0 / leaps 2, up 3 / down 5 semitones, 3.5 notes per bar
  INFO   contour: all steps or all leaps; strong lines balance the two

[notes] 'Accroche'  bars=2 grid=8 notes=6
  OK     all 6 notes are in E minor
  INFO   contour: range 9 semitones, highest note occurs 1x, steps 3 / leaps 2, up 5 / down 9 semitones, 3.0 notes per bar

[drums] 'Beat A'  bars=1 grid=16 notes=6

[drums] 'Hat A'  bars=1 grid=16 notes=4
  NOTE   no kick in this pattern: fine if another part carries the pulse

[drums] 'Beat kick'  bars=1 grid=16 notes=4

[notes] 'Nappe sus'  bars=4 grid=1 notes=3
  OK     all 3 notes are in E minor

[notes] 'Nappe A'  bars=4 grid=1 notes=16
  OK     all 16 notes are in E minor

[notes] 'Arp B'  bars=4 grid=8 notes=32
  OK     all 32 notes are in E minor
  INFO   contour: range 12 semitones, highest note occurs 3x, steps 8 / leaps 23, up 68 / down 63 semitones, 8.0 notes per bar

[notes] 'Basse B'  bars=4 grid=8 notes=16
  OK     all 16 notes are in E minor
  INFO   contour: range 7 semitones, highest note occurs 4x, steps 2 / leaps 3, up 11 / down 9 semitones, 4.0 notes per bar

[drums] 'Hat 8'  bars=1 grid=16 notes=8
  NOTE   no kick in this pattern: fine if another part carries the pulse

[notes] 'Nappe B'  bars=8 grid=1 notes=16
  OK     all 16 notes are in G major

[notes] 'Basse pedale'  bars=2 grid=1 notes=1
  OK     all 1 notes are in G major

[drums] 'Roulement'  bars=1 grid=16 notes=6
  NOTE   no kick in this pattern: fine if another part carries the pulse

[notes] 'Arp C'  bars=4 grid=8 notes=32
  OK     all 32 notes are in E minor
  INFO   contour: range 12 semitones, highest note occurs 5x, steps 2 / leaps 29, up 100 / down 95 semitones, 8.0 notes per bar

[notes] 'Nappe C'  bars=4 grid=2 notes=32
  OK     all 32 notes are in E minor

[notes] 'Basse C'  bars=4 grid=8 notes=21
  OK     all 21 notes are in E minor
  INFO   contour: range 11 semitones, highest note occurs 2x, steps 1 / leaps 6, up 21 / down 23 semitones, 5.2 notes per bar

[drums] 'Beat B'  bars=1 grid=16 notes=7

[drums] 'Hat 16'  bars=1 grid=16 notes=16
  NOTE   no kick in this pattern: fine if another part carries the pulse

[notes] 'Chant levee'  bars=1 grid=8 notes=1

[notes] 'Arp C+2'  bars=4 grid=8 notes=32
  OK     all 32 notes are in F# minor
  INFO   contour: range 12 semitones, highest note occurs 5x, steps 2 / leaps 29, up 100 / down 95 semitones, 8.0 notes per bar

[notes] 'Nappe C+2'  bars=4 grid=2 notes=32
  OK     all 32 notes are in F# minor

[notes] 'Basse C+2'  bars=4 grid=8 notes=21
  OK     all 21 notes are in F# minor
  INFO   contour: range 11 semitones, highest note occurs 2x, steps 1 / leaps 6, up 21 / down 23 semitones, 5.2 notes per bar

[notes] 'Chant'  bars=8 grid=8 notes=23
  OK     all 23 notes are in F# minor
  INFO   contour: range 12 semitones, highest note occurs 1x, steps 15 / leaps 7, up 26 / down 24 semitones, 2.9 notes per bar

[notes] 'Arp A+2'  bars=2 grid=8 notes=16
  OK     all 16 notes are in F# minor
  INFO   contour: range 12 semitones, highest note occurs 1x, steps 2 / leaps 13, up 36 / down 29 semitones, 8.0 notes per bar

[notes] 'Accroche +2'  bars=2 grid=8 notes=6
  OK     all 6 notes are in F# minor
  INFO   contour: range 9 semitones, highest note occurs 1x, steps 3 / leaps 2, up 5 / down 9 semitones, 3.0 notes per bar

[notes] 'Nappe D'  bars=16 grid=1 notes=24
  OK     all 24 notes are in F# minor

[notes] 'Basse D'  bars=16 grid=1 notes=6
  OK     all 6 notes are in F# minor
  INFO   contour: range 7 semitones, highest note occurs 3x, steps 1 / leaps 3, up 7 / down 7 semitones, 0.4 notes per bar

[arrangement] tempo=120
  Montee         bars   1-16  (16) 7 parts
                 edits: Hat A [from=3]; Basse A [from=5]; Beat kick [from=7 to=9]; Beat A [from=9 mute=16.4]; Accroche [from=11 mute=13-14]; Nappe sus [from=13]
  Sommet1        bars  17-28  (12) 6 parts
                 edits: Beat A [to=28.3]
  Vallee1        bars  29-44  (16) 3 parts
                 edits: Accroche [from=37 mute=39-40,43-44]
  Vallee2        bars  45-56  (12) 6 parts
                 edits: Accroche [mute=47-48,51-52,55-56]; Hat A [to=56]; Roulement [from=56]
  Sommet2a       bars  57-64  ( 8) 7 parts
                 edits: Hat 16 [to=64]; Basse C [to=64.3]; Beat B [to=64]; Chant levee [from=64]
  Sommet2b       bars  65-80  (16) 6 parts
                 edits: Beat B [mute=80.4]
  Descente       bars  81-96  (16) 7 parts
                 edits: Arp A+2 [to=93]; Hat 8 [to=89]; Hat A [from=89 to=93]; Beat kick [to=89]; Accroche +2 [mute=83-84,87-96]
  total 96 bars

[automation] 'Nappe coupure'  part='Nappe B' cc=74 (cutoff) curve=step points=3

[automation] 'Nappe pulsation'  part='Nappe B' cc=1 (modulation) curve=step points=3

[automation] 'Nappe volume'  part='Nappe B' cc=7 (volume) curve=step points=4

[automation] 'Basse volume'  part='Basse pedale' cc=7 (volume) curve=step points=4

[automation] 'Arp coupure'  part='Arp A' cc=74 (cutoff) curve=step points=6

[automation] 'Accroche coupure'  part='Accroche' cc=74 (cutoff) curve=step points=4

[automation] 'Accroche volume'  part='Accroche' cc=7 (volume) curve=step points=4

[automation] 'Batterie volume'  part='Beat kick' cc=7 (volume) curve=step points=3
  NOTE   target is a drum pattern: the CC goes to MIDI channel 10

RESULT ok
```
