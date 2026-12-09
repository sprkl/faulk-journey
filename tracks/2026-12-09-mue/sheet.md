# Mue

Instrumental électronique lent et rêveur, 92 bpm, 96 mesures dont une de 2/4 (4 min 09). Cinq états qui sortent l'un de l'autre sans jamais revenir : une boucle d'accords, une cellule de basse sous un chant, le chant devenu nappe, une harmonie qui se déplace sous une troisième idée, et cette troisième idée seule.

## Brief et contraintes

Form: F11 Through-composed morph

- **Brief** : passage du 2026-12-09, sans profil de style, forme imposée par le brief (F11, 96 mesures) ; chaque lead doit se fondre dans le morceau (`mix.md` › Levels) ; au moins un changement de signature traversé par un effet calé sur la mesure.
- **Tempo** : 92 bpm. 4/4, sauf la mesure 48, en **2/4**.
- **Tonalité** : Ré dorien (1–48), puis Fa majeur (49–96) : un seul bémol de plus, le Si devient Si♭ au moment où l'harmonie se déplace.
- **Palette** (rôles) : pouls (grosse caisse lente, puis droite) ; charley sur sa piste (balancé, puis droit) ; basse (mono rond) ; accords pincés (dent de scie derrière un passe-bas) ; chant (carré derrière un passe-bas), lead des sections 2 et 3 ; nappe (dent de scie lente, large, filtre qui respire à la mesure) ; motif (sinus pincé), lead des sections 4 et 5.
- **Longueur** : 96 mesures (382 temps).
- **Contraintes** :
  1. **Rien ne revient** : chaque section n'hérite que d'un fragment de la précédente (le rythme des accords passe à la basse, les notes du chant deviennent les accords de la nappe, le rythme de l'ostinato devient le motif) ; aucun motif d'une section passée n'est rejoué tel quel.
  2. **Le rythme 3+3+2 est le seul fil** : accords de S1, basse de S2, et il revient en S5 comme texture, sur l'harmonie de S4.
  3. **Trois voix au plus par accord**, et pas de crash, pas de montée de bruit : les coutures se font par retrait.
- **Hypothèses** : pas de voix ; sons d'usine de Faulk tordus.
- **Profil de style** : aucun.

## Boucle de départ

Les accords d'abord (ils portent le rythme qui traversera tout), puis le pouls.

```pattern notes "Accords A" bars=4 grid=8 octave=3 key="D dorian" role=chords
F3+A3+C4 . . F3+A3+C4 . . F3+A3+C4 . | G3+B3+D4 . . G3+B3+D4 . . G3+B3+D4 . | G3+B3+E4 . . G3+B3+E4 . . G3+B3+E4 . | G3+C4+E4 . . G3+C4+E4 . . G3+C4+E4 .
```

Ré m7, Sol, Do maj7, La m7 : une mesure chacun, trois coups par mesure en 3+3+2. Le Si bécarre du deuxième accord dit le dorien.

```pattern notes "Basse ronde" bars=4 grid=4 octave=2 key="D dorian" role=bass
D2 - - . | G2 - - . | C2 - - . | A1 - - .
```

Les fondamentales, une par mesure.

```pattern drums "Pouls" bars=1 grid=16
Kick  |x.........x.....|
```

Un pouls lent : le premier temps et le contretemps du troisième.

```pattern drums "Hat swing" bars=1 grid=16
CHat  |o.ooo.ooo.ooo.oo|
```

Le charley, sur sa piste, balancé (la dernière double croche de chaque temps est retardée par un Swing en 1/16).

## Variations

```pattern notes "Accords reste" bars=4 grid=8 octave=3 key="D dorian" role=chords
F3+A3+C4 . . . . . . . | G3+B3+D4 . . . . . . . | G3+B3+E4 . . . . . . . | G3+C4+E4 . . . . . . .
```

Génération 1 (forme) : la boucle perd deux coups sur trois, puis disparaît.

```pattern notes "Basse cellule" bars=2 grid=8 octave=2 key="D dorian" role=bass
D2 . . D2 . . F2 G2 | D2 . . D2 . . C2 A1
```

Génération 2 (rythme) : le 3+3+2 des accords passe à la basse ; l'harmonie se réduit à une pédale de Ré.

```pattern drums "Pouls 2" bars=1 grid=16
Kick  |x.........x.....|
Clap  |........x.......|
```

```pattern notes "Chant A" bars=8 grid=8 octave=4 key="D dorian" role=lead
A4 - - - C5 - D5 - | E5 - - - D5 - C5 - | A4 - - - . . G4 A4 | C5 - - - - - . . | A4 - - - C5 - D5 - | F5 - - - E5 - D5 - | E5 - - C5 - - B4 - | D5 - - - - - . .
```

Génération 3 (mélodie) : l'idée nouvelle de S2. Elle monte par degrés, touche son sommet (Fa5) une fois à la sixième mesure, et se pose sur le Ré.

```pattern notes "Chant B" bars=8 grid=8 octave=4 key="D dorian" role=lead
A4 - - - C5 - D5 - | E5 - - - D5 - C5 - | A4 - - - . . G4 A4 | C5 - - - - - . . | A4 - - - C5 - D5 - | F5 - - - E5 - D5 - | E5 - - C5 - - B4 - | A4 - - - - - - -
```

Génération 4 (mélodie) : la seconde fois elle ne se ferme pas sur le Ré mais retombe sur le La, la note qui servira de basse à la nappe.

```pattern notes "Nappe mélodie" bars=8 grid=4 octave=3 key="D dorian" role=pad
A3+D4+E4 - - - | - - - - | G3+A3+C4 - - - | - - - - | A3+D4+F4 - - - | - - - - | B3+D4+E4 - - - | - - - -
```

Génération 5 (harmonie) : le chant devient l'harmonie. Chaque accord empile les notes de deux mesures du chant (La-Do-Ré-Mi → La-Ré-Mi ; La-Sol-Do → Sol-La-Do ; La-Ré-Fa ; Mi-Si-Ré → Si-Ré-Mi). Sur la basse : Ré sus2, La m7, Ré m, Mi m7.

```pattern notes "Basse S3" bars=8 grid=8 octave=2 key="D dorian" role=bass
D2 . . D2 . D2 . . | D2 . . D2 . D2 . A1 | A1 . . A1 . A1 . . | A1 . . A1 . A1 . C2 | D2 . . D2 . D2 . . | D2 . . D2 . D2 . E2 | E2 . . E2 . E2 . . | E2 . . E2 . E2 . D2
```

```pattern drums "Beat droit" bars=1 grid=16
Kick  |x...x...x...x...|
Clap  |....x.......x...|
```

```pattern drums "Hat droit" bars=1 grid=16
CHat  |o.x.o.x.o.x.o.x.|
```

Génération 6 (rythme) : la batterie change de carrure. Quatre temps au sol, le charley en croches droites (aucune note sur les doubles croches que le Swing retarde).

```pattern notes "Ostinato" bars=2 grid=8 octave=4 key="D dorian" role=chords
D4 . D4 D4 . D4 . E4 | D4 . D4 D4 . D4 . A3
```

Le son des accords, réduit à une note : un rythme droit, x.xx.x.x, dont sortira la troisième idée.

```pattern notes "Chant reste" bars=4 grid=8 octave=4 key="D dorian" role=lead
A4 - - - C5 - D5 - | E5 - - - - - - - | . . . . . . . . | . . . . . . . .
```

Génération 7 (forme) : du chant il ne reste que la première montée, deux fois, puis plus rien.

```pattern notes "Basse pivot" bars=3 grid=8 octave=2 key="D dorian" role=bass
D2 . . D2 . D2 . . | D2 . . D2 . D2 . . | C2 . . C2 . C2 . .
```

```pattern notes "Nappe pivot" bars=3 grid=4 octave=3 key="D dorian" role=pad
A3+D4+E4 - - - | - - - - | G3+C4+E4 - - -
```

Ré sus2 deux mesures, puis Do : la dominante de Fa, qui prépare le déplacement.

```pattern notes "Motif germe" bars=4 grid=8 octave=5 key="F major" role=hook
D5 . F5 A5 . . . . | C5 . F5 A5 . . . . | D5 . F5 Bb5 . . . . | E5 . G5 G5 . . . .
```

Génération 8 (mélodie) : la troisième idée, en germe. Les trois premières frappes du rythme de l'ostinato (x.xx), sur les notes de la nouvelle harmonie.

```pattern notes "Motif A" bars=4 grid=8 octave=5 key="F major" role=hook
D5 . F5 A5 . F5 . D5 | C5 . F5 A5 . F5 . C5 | D5 . F5 Bb5 . F5 . D5 | E5 . G5 G5 . E5 . C5
```

Le motif entier : tout le rythme de l'ostinato (x.xx.x.x), un sommet (Si♭5) à la troisième mesure.

```pattern notes "Motif B" bars=4 grid=8 octave=5 key="F major" role=hook
D5 . F5 A5 . F5 . D5 | C5 . F5 A5 . F5 . C5 | D5 . F5 Bb5 . F5 . D5 | E5 . G5 C6 . G5 . E5
```

La quatrième mesure monte au Do6 : le sommet du morceau.

```pattern notes "Basse F" bars=4 grid=8 octave=1 key="F major" role=bass
Bb1 . . Bb1 . Bb1 . . | A1 . . A1 . A1 . . | G1 . . G1 . G1 . . | C2 . . C2 . C2 . E2
```

```pattern notes "Nappe F" bars=4 grid=4 octave=3 key="F major" role=pad
A3+D4+F4 - - - | A3+C4+F4 - - - | Bb3+D4+F4 - - - | G3+C4+E4 - - -
```

Si♭ maj7, Fa/La, Sol m7, Do : l'harmonie bouge à chaque mesure, la basse descend par degrés puis saute à la dominante.

```pattern notes "Stabs F" bars=4 grid=8 octave=3 vel=60 key="F major" role=chords
A3+D4+F4 . . A3+D4+F4 . . A3+D4+F4 . | A3+C4+F4 . . A3+C4+F4 . . A3+C4+F4 . | Bb3+D4+F4 . . Bb3+D4+F4 . . Bb3+D4+F4 . | G3+C4+E4 . . G3+C4+E4 . . G3+C4+E4 .
```

Le rythme de S1 (3+3+2) sur l'harmonie de S4, doux : la texture de S5. Ce n'est pas un retour : ni les accords ni le niveau de S1.

```pattern notes "Motif reste" bars=4 grid=8 octave=5 key="F major" role=hook
D5 . F5 . . . . . | C5 . F5 . . . . . | D5 . F5 . . . . . | C5 - - - - - - -
```

```pattern notes "Motif fin" bars=4 grid=8 octave=5 key="F major" role=hook
F5 - - - - - - - | - - - - - - - - | . . . . . . . . | . . . . . . . .
```

```pattern notes "Stabs fin" bars=4 grid=8 octave=3 vel=60 key="F major" role=chords
A3+C4+F4 . . . . . . . | A3+C4+F4 . . . . . . . | A3+C4+F4 . . . . . . . | . . . . . . . .
```

Dispositif structurel : **la transmission**. Chaque section garde un seul paramètre de la précédente (un rythme, un jeu de notes) et change tout le reste.

## Arrangement

Form: F11 Through-composed morph

```arrangement tempo=92
section S1        1-12  : Accords A, Basse ronde, Pouls, Hat swing [from=5]
section S2a      13-20  : Accords reste [to=17], Basse cellule, Pouls 2, Hat swing, Chant A
section S2b      21-28  : Basse cellule, Pouls 2, Hat swing [to=28], Chant B
section S3a      29-36  : Beat droit, Hat droit, Basse S3, Nappe mélodie, Ostinato
section S3b      37-44  : Beat droit, Hat droit, Basse S3, Nappe mélodie, Ostinato, Chant reste
section Pivot    45-47  : Beat droit [to=47.2], Hat droit [to=47], Basse pivot, Nappe pivot, Ostinato [to=47]
section Hoquet   48-48  : Motif germe
section S4a      49-56  : Beat droit, Hat droit, Basse F, Nappe F, Motif germe
section S4b      57-64  : Beat droit, Hat droit, Basse F, Nappe F, Motif A
section S4c      65-72  : Beat droit [to=72.4], Hat droit, Basse F, Nappe F, Motif B
section S5a      73-80  : Motif A, Stabs F, Nappe F
section S5b      81-88  : Motif germe, Stabs F
section S5c      89-92  : Motif reste, Stabs F
section Fin      93-96  : Motif fin, Stabs fin
```

**Cycles par section** : S1 : Ré m7 – Sol – Do maj7 – La m7, une mesure chacun. S2 : pédale de Ré (la cellule de basse), sans accord. S3 : Ré sus2 – La m7 – Ré m – Mi m7, deux mesures chacun ; pivot : Ré sus2 (deux mesures) – Do. S4 et S5 : Si♭ maj7 – Fa/La – Sol m7 – Do, une mesure chacun (S5 sans basse : les accords sont ceux des stabs).

**Longueurs irrégulières**, nommées : la mesure 48 est en 2/4 (dans le morceau : changement de signature 2/4 à la mesure 48, retour à 4/4 à la mesure 49 ; la fiche l'écrit comme une mesure de 4/4 dont les temps 3 et 4 sont vides, le rendu MIDI dure donc deux temps de plus) ; le pivot fait 3 mesures et le hoquet 1 : ensemble, avec S3, 20 mesures. S1 fait 12 mesures (trois tours du cycle), comme la forme le demande.

**Coutures** :
- 12 → 13 : les accords perdent deux coups sur trois (13–16) puis se taisent ; la basse reprend leur rythme ; le chant entre.
- 28 : le charley se tait une mesure avant le changement de carrure ; le chant tient son La jusqu'à la barre.
- 28 → 29 : du balancé au droit ; la nappe arrive de loin (couloir de volume) sur les notes du chant.
- 44 → 45 : le chant a disparu ; 47 : la grosse caisse ne joue que le premier temps, le charley et l'ostinato se taisent (retrait).
- 48 : une mesure de deux temps, le germe du motif seul (anticipation) ; 49 : tout entre sur Si♭.
- 72.4 : la batterie saute le dernier temps (hésitation) ; 73 : batterie et basse ne reviennent plus.
- 80 → 81 : la nappe s'est éteinte ; le motif reperd sa seconde moitié.
- 92 → 93 : une note tenue, trois coups espacés, une mesure de résonance.

**Événements uniques** :
1. Mesures 13–16 : la boucle d'accords se défait (un coup par mesure).
2. Mesure 29, temps 1 : la carrure passe du balancé au droit.
3. Mesure 48 : la mesure de 2/4, le germe du motif seul (structurel : changement de mesure).
4. Mesure 49, temps 1 : le Si devient Si♭, l'harmonie se déplace (changement de tonalité).
5. Mesure 72, temps 4 : le temps sauté ; à 73 la batterie et la basse disparaissent (structurel : retrait des rôles porteurs).
6. Mesures 73–92 : le 3+3+2 de S1 revient en texture sous le motif.

## Automation

```automation "Accords cutoff" part="Accords A" param=cutoff curve=ease-in
1.1 55, 12.4 85 step, 13.1 70 linear, 16.4 50 step, 29.1 70 step, 73.1 60 linear, 96.4 40
```

Le passe-bas des accords s'ouvre sur S1, lentement puis vite (700 Hz → 1,8 kHz), se referme sur les restes (1,2 kHz → 600 Hz), se tient à 1,2 kHz sous l'ostinato et se ferme lentement sur la texture de S5 (900 → 450 Hz).

```automation "Chant cutoff" part="Chant A" param=cutoff curve=ease-in
13.1 60, 28.4 90
```

Le passe-bas du chant s'ouvre d'une octave sur S2 (900 Hz → 1,8 kHz, borné : pas de baisse de volume).

```automation "Nappe volume" part="Nappe mélodie" param=volume curve=ease-out
29.1 60, 36.4 100 linear, 73.1 100 linear, 80.4 40
```

La nappe arrive de loin sur huit mesures (−24 → −12 dB, vite puis lentement) et s'éteint sur 73–80.

```automation "Motif volume" part="Motif A" param=volume curve=linear
72.4 100 step, 73.1 90, 89.1 84, 96.4 60
```

Ajusté après mesure : le motif garde son niveau en S4 (−7 dB) ; à 73, où il n'a plus que la nappe qui s'éteint et les stabs avec lui, il tombe d'un coup à −9,5 dB, glisse à −11 dB à 89 et à −18 dB sur la note finale. Sans cela il se lisait 6,1 dB au-dessus du reste.

```automation "Accords volume" part="Stabs F" param=volume curve=linear
72.4 80 step, 73.1 100, 96.4 88
```

Ajouté après mesure : les stabs de S5 montent d'un coup de −12 à −7 dB à 73 (la texture doit porter la section à elle seule) et redescendent à −10 dB ; S5 se lisait 10 dB sous S4.

```automation "Charley swing" part="Hat swing" cc=22 curve=step
1.1 74, 29.1 64
```

La quantité du Swing du charley : 58 % jusqu'à 28, 50 % (droit) ensuite. Les notes de « Hat droit » ne tombent de toute façon sur aucune double croche retardée : le couloir dit l'intention.

Hors notation (pas un contrôleur) : le Filter de la nappe a un LFO calé sur **deux mesures** (un souffle par accord en S3, un toutes les deux mesures en S4 ; profondeur une octave et demie) de 29 à 80 ; il traverse la mesure de 2/4 et repart sur la barre de 49. La fiche voulait un souffle par mesure : Faulk n'a pas de valeur « 1 mesure » pour ce LFO (#1163), et « 1/1 » se décale d'une demi-mesure après la mesure de 2/4.

## Notes de finition

**Sons** (presets d'usine de Faulk comme point de départ) :
- Batterie : Drums, réglages d'usine. Charley : Drums sur sa piste, Swing (grille 1/16, quantité 58 % jusqu'à 28, 50 % ensuite par un couloir en palier).
- Basse : Oscillator « Round Bass », tel quel.
- Accords : « Glass Pluck » passé en dent de scie, Filter passe-bas (couloir, 700 Hz → 1,8 kHz…), Reverb de la pièce du milieu (preset du projet « Pièce » : taille 40 %, amortissement 50 %, pré-délai 40 ms, mélange 20 %).
- Chant : « Square Lead », Filter passe-bas 900 Hz → 1,8 kHz (couloir), Echo croche pointée (retour 30 %, mélange 20 %), Reverb « Pièce ».
- Nappe : « Soft Pad », attaque 300 ms, Filter passe-bas 900 Hz avec LFO au tempo de deux mesures (triangle, profondeur 1,5 octave), Bloom en ensemble (phase stéréo 150, tonalité 300 Hz, mélange 50 %), Reverb longue (taille 75 %, amortissement 70 %, mélange 40 %).
- Motif : « Glass Pluck » (sinus), maintien 60 %, Echo croche pointée (30 %, 20 %), Reverb « Pièce ».
- Master : Compressor (seuil −12 dB, ratio 2, compensation 10 dB), puis Ceiling à −0,3 dB.

**Mix** (mesuré sur le rendu)

- Mix: Batterie: −10 dB, C, devant, mono, 40–100 Hz et le claquement au-dessus de 2 kHz.
- Mix: Basse: −6 dB, C, devant, mono, 50–250 Hz.
- Mix: Charley: −18 dB, L20, devant, mono, au-dessus de 5 kHz.
- Mix: Accords: −12 dB (−7 dB à 73, −10 dB à 96, couloir), R25 (à l'opposé du charley), milieu (Reverb « Pièce » taille 0,4, amortissement 0,5, pré-délai 40 ms, mélange 0,2 ; Filter passe-bas 700 Hz à 1,8 kHz sur S1, 1,2 kHz sous l'ostinato, 900 → 450 Hz sur S5, couloir), étroit, 170 Hz–1,8 kHz.
- Mix: Nappe: −12 dB (−24 dB à 29, −30 dB à 80, couloir), L45 (compense la Reverb, qui penche à droite au mélange partiel : #1162), arrière (Reverb taille 0,75, amortissement 0,7, mélange 0,4 ; Filter passe-bas 900 Hz, LFO de deux mesures), large (Bloom ensemble, phase stéréo 150, tonalité 300 Hz, mélange 0,5), 200 Hz–2 kHz.
- Mix: Chant (lead de S2 et S3): −9 dB (3 dB sous le fader de la basse), C, bord avant de la pièce du milieu (Reverb « Pièce », mélange 0,2 ; Echo croche pointée, retour 0,3, mélange 0,2 ; Filter passe-bas), étroit, 390 Hz–1,8 kHz ; cutoff 900 Hz à 1,8 kHz mesures 13–28 (une octave, bornée, sans baisse de volume).
- Mix: Motif (lead de S4 et S5): −7 dB (1 dB sous le fader de la basse : un sinus ; −9,5 dB à 73, −11 dB à 89, −18 dB à 96, couloir), L22 (même compensation que la nappe), bord avant de la pièce du milieu (la même Reverb, mélange 0,2 ; Echo retour 0,3, mélange 0,2), étroit, 520 Hz–1 kHz.

Mono check: 1, 3 et 4 par lecture (grosse caisse, basse et chant à C ; Bloom seulement sur la nappe, tonalité 300 Hz, mélange 0,5 ; aucune piste à fond d'un côté) ; pas de paire en miroir (2 sans objet). La nappe à L45 et le motif à L22 ne sont pas à C : écart voulu, pour compenser la Reverb (#1162). Balance lue sur le rendu : sections à 0,0–0,2 dB, sauf les quatre dernières mesures (droite 1,1 dB plus forte : stabs à R25 et queues) ; au premier rendu, tout à C, S4 sortait 0,5 dB plus fort à droite.

Lead check (un export avec les deux leads coupés ; ils ne jouent jamais ensemble) :
- Lead check: Chant, filtre fermé, mesures 13–16, −17,5 dBFS RMS, −19,7 sans : 2,2 dB.
- Lead check: Chant, milieu de l'ouverture, mesures 21–24, −17,8 dBFS RMS, −19,9 sans : 2,1 dB.
- Lead check: Chant, fin de l'ouverture (900 Hz → 1,8 kHz), mesures 25–28, −17,9 dBFS RMS, −19,9 sans : 2,1 dB.
- Lead check: Chant, les restes, mesures 37–38 et 41–42, −17,1 dBFS RMS, −18,2 sans : 1,1 dB.
- Lead check: Motif, le germe (trois notes par mesure), mesures 49–56, −17,4 dBFS RMS, −18,2 sans : 0,7 dB. Sous la fourchette, laissé : le motif n'est pas encore entier, et le monter le mettrait au niveau de la basse.
- Lead check: Motif, section la plus dense où il joue, mesures 57–64, −16,9 dBFS RMS, −18,2 sans : 1,2 dB ; mesures 65–72, −16,9 dBFS RMS, −18,2 sans : 1,3 dB.
- Lead check: Motif, S5, mesures 73–80, −23,2 dBFS RMS, −26,0 sans : 2,8 dB ; mesures 81–88, −25,6 dBFS RMS, −28,3 sans : 2,7 dB ; mesures 89–92, −26,7 dBFS RMS, −29,0 sans : 2,3 dB ; mesures 93–96 (une note tenue, trois stabs), −32,5 dBFS RMS, −35,3 sans : 2,8 dB.
- Mesure 48 (le hoquet) : le motif y est seul, l'écart (10 dB) n'a pas de sens.
Deux retouches au panneau « Niveau » avant l'export : Motif de −8 à −7 dB (1,0 puis 1,3 dB sur 57–72) ; couloirs de volume sur le Motif et sur les Accords pour S5 (6,1 dB sur 73–80, puis 2,9 dB).

Master mesuré : crête −0,3 dBFS, −18,8 dBFS RMS, facteur de crête 18,5 dB. RMS par section : S1 −19,1 ; S2 −17,6 puis −17,8 ; S3 −18,3 puis −17,6 ; pivot −19,0 ; hoquet −21,8 ; S4 −17,4, −16,9, −16,9 ; S5 −23,1, −25,6, −26,7 ; fin −32,5 dBFS.

**Humanisation** : le Swing du charley sur S1 et S2 ; rien d'autre. **Laissé à l'oreille** : la profondeur du souffle de la nappe, le niveau de la texture en S5 (six décibels sous S4), le germe du motif à 0,7 dB. **Version suivante** : une vraie section en 6/8 pour S5 ; un second timbre pour le motif quand il reste seul ; un souffle par mesure quand le LFO saura compter une mesure.

**Écarts entre la fiche et Faulk** : le LFO de la nappe est à deux mesures et non une (#1163) ; la mesure de 2/4 s'écrit ici comme une mesure de 4/4 à moitié vide (la notation ne connaît que le 4/4), dans Faulk c'est un vrai changement de signature (2/4 à 48, 4/4 à 49) et le germe de la mesure 48 est un clip de deux temps (« Motif hoquet ») ; « Hat droit » s'arrête à la fin de 46 et « Beat droit » après le premier temps de 47, comme les fenêtres le demandent.

## Contrôle

`python sheet_tool.py check fiche-mue.md` :

```

[notes] 'Accords A'  bars=4 grid=8 notes=36
  OK     all 36 notes are in D dorian

[notes] 'Basse ronde'  bars=4 grid=4 notes=4
  OK     all 4 notes are in D dorian
  INFO   contour: range 10 semitones, highest note occurs 1x, steps 0 / leaps 3, up 5 / down 10 semitones, 1.0 notes per bar
  INFO   contour: all steps or all leaps; strong lines balance the two

[drums] 'Pouls'  bars=1 grid=16 notes=2

[drums] 'Hat swing'  bars=1 grid=16 notes=12
  NOTE   no kick in this pattern: fine if another part carries the pulse

[notes] 'Accords reste'  bars=4 grid=8 notes=12
  OK     all 12 notes are in D dorian

[notes] 'Basse cellule'  bars=2 grid=8 notes=8
  OK     all 8 notes are in D dorian
  INFO   contour: range 10 semitones, highest note occurs 1x, steps 2 / leaps 3, up 5 / down 10 semitones, 4.0 notes per bar

[drums] 'Pouls 2'  bars=1 grid=16 notes=3

[notes] 'Chant A'  bars=8 grid=8 notes=20
  OK     all 20 notes are in D dorian
  INFO   contour: range 10 semitones, highest note occurs 1x, steps 11 / leaps 8, up 25 / down 20 semitones, 2.5 notes per bar

[notes] 'Chant B'  bars=8 grid=8 notes=20
  OK     all 20 notes are in D dorian
  INFO   contour: range 10 semitones, highest note occurs 1x, steps 12 / leaps 7, up 22 / down 22 semitones, 2.5 notes per bar

[notes] 'Nappe mélodie'  bars=8 grid=4 notes=12
  OK     all 12 notes are in D dorian

[notes] 'Basse S3'  bars=8 grid=8 notes=28
  OK     all 28 notes are in D dorian
  INFO   contour: range 7 semitones, highest note occurs 7x, steps 3 / leaps 2, up 7 / down 7 semitones, 3.5 notes per bar

[drums] 'Beat droit'  bars=1 grid=16 notes=6

[drums] 'Hat droit'  bars=1 grid=16 notes=8
  NOTE   no kick in this pattern: fine if another part carries the pulse

[notes] 'Ostinato'  bars=2 grid=8 notes=10
  OK     all 10 notes are in D dorian
  INFO   contour: range 7 semitones, highest note occurs 1x, steps 2 / leaps 1, up 2 / down 7 semitones, 5.0 notes per bar

[notes] 'Chant reste'  bars=4 grid=8 notes=4
  OK     all 4 notes are in D dorian
  INFO   contour: range 7 semitones, highest note occurs 1x, steps 2 / leaps 1, up 7 / down 0 semitones, 1.0 notes per bar

[notes] 'Basse pivot'  bars=3 grid=8 notes=9
  OK     all 9 notes are in D dorian
  INFO   contour: range 2 semitones, highest note occurs 6x, steps 1 / leaps 0, up 0 / down 2 semitones, 3.0 notes per bar
  INFO   contour: all steps or all leaps; strong lines balance the two

[notes] 'Nappe pivot'  bars=3 grid=4 notes=6
  OK     all 6 notes are in D dorian

[notes] 'Motif germe'  bars=4 grid=8 notes=12
  OK     all 12 notes are in F major
  INFO   contour: range 10 semitones, highest note occurs 1x, steps 0 / leaps 10, up 27 / down 22 semitones, 3.0 notes per bar
  INFO   contour: all steps or all leaps; strong lines balance the two

[notes] 'Motif A'  bars=4 grid=8 notes=20
  OK     all 20 notes are in F major
  INFO   contour: range 10 semitones, highest note occurs 1x, steps 3 / leaps 15, up 31 / down 33 semitones, 5.0 notes per bar

[notes] 'Motif B'  bars=4 grid=8 notes=20
  OK     all 20 notes are in F major
  INFO   contour: range 12 semitones, highest note occurs 1x, steps 3 / leaps 16, up 36 / down 34 semitones, 5.0 notes per bar

[notes] 'Basse F'  bars=4 grid=8 notes=13
  OK     all 13 notes are in F major
  INFO   contour: range 9 semitones, highest note occurs 1x, steps 2 / leaps 2, up 9 / down 3 semitones, 3.2 notes per bar

[notes] 'Nappe F'  bars=4 grid=4 notes=12
  OK     all 12 notes are in F major

[notes] 'Stabs F'  bars=4 grid=8 notes=36
  OK     all 36 notes are in F major

[notes] 'Motif reste'  bars=4 grid=8 notes=7
  OK     all 7 notes are in F major
  INFO   contour: range 5 semitones, highest note occurs 3x, steps 0 / leaps 6, up 11 / down 13 semitones, 1.8 notes per bar
  INFO   contour: the highest note repeats; a memorable line usually has a single peak
  INFO   contour: all steps or all leaps; strong lines balance the two

[notes] 'Motif fin'  bars=4 grid=8 notes=1
  OK     all 1 notes are in F major

[notes] 'Stabs fin'  bars=4 grid=8 notes=9
  OK     all 9 notes are in F major

[arrangement] tempo=92
  S1             bars   1-12  (12) 4 parts
                 edits: Hat swing [from=5]
  S2a            bars  13-20  ( 8) 5 parts
                 edits: Accords reste [to=17]
  S2b            bars  21-28  ( 8) 4 parts
                 edits: Hat swing [to=28]
  S3a            bars  29-36  ( 8) 5 parts
  S3b            bars  37-44  ( 8) 6 parts
  Pivot          bars  45-47  ( 3) 5 parts  <- length not a multiple of 4 bars
                 edits: Beat droit [to=47.2]; Hat droit [to=47]; Ostinato [to=47]
  Hoquet         bars  48-48  ( 1) 1 parts  <- length not a multiple of 4 bars
  S4a            bars  49-56  ( 8) 5 parts
  S4b            bars  57-64  ( 8) 5 parts
  S4c            bars  65-72  ( 8) 5 parts
                 edits: Beat droit [to=72.4]
  S5a            bars  73-80  ( 8) 3 parts
  S5b            bars  81-88  ( 8) 2 parts
  S5c            bars  89-92  ( 4) 2 parts
  Fin            bars  93-96  ( 4) 2 parts
  total 96 bars

[automation] 'Accords cutoff'  part='Accords A' cc=74 (cutoff) curve=ease-in points=7

[automation] 'Chant cutoff'  part='Chant A' cc=74 (cutoff) curve=ease-in points=2

[automation] 'Nappe volume'  part='Nappe mélodie' cc=7 (volume) curve=ease-out points=4

[automation] 'Motif volume'  part='Motif A' cc=7 (volume) curve=linear points=4

[automation] 'Accords volume'  part='Stabs F' cc=7 (volume) curve=linear points=3

[automation] 'Charley swing'  part='Hat swing' cc=22 (cc22) curve=step points=2
  NOTE   target is a drum pattern: the CC goes to MIDI channel 10

RESULT ok
```
