# Deux rives

Instrumental électronique en deux morceaux cousus, 120 bpm, 80 mesures (2 min 40). Première rive : **Mi mineur**, lente (grosse caisse et clap à mi-temps, ressenti 60), sombre, une basse qui ne quitte pas le Mi. Seconde rive : **Sol majeur** puis **La majeur**, quatre temps au sol, claire, une harmonie qui change à chaque mesure. Entre les deux, quatre mesures où un seul accord tient (Sol, Si, Ré) pendant que tout le reste est remplacé.

## Brief et contraintes

- **Brief** : passage du 2026-12-08, profil de style **drifting-cycles**, forme imposée par le brief, F5 ; chaque lead doit se fondre dans le morceau (règles de `mix.md` › Levels).
- **Tempo** : 120 bpm, 4/4, un seul tempo écrit. Lecture « danse » du profil (118–126) pour la seconde rive ; la première se joue à mi-temps (grosse caisse sur 1, clap sur 3 : ressenti 60). Le changement de famille de tempo que demande la forme est un changement de carrure, pas de tempo.
- **Tonalité** : Mi mineur (1–32), Sol majeur, son relatif (33–56), La majeur après une montée d'un ton (57–80).
- **Palette**, deux jeux de rôles :
  - rive 1 : pouls à mi-temps (grosse caisse, clap), sub tenu (un mono rond), nappe lente, une cellule de cinq notes (carré derrière un passe-bas) ;
  - rive 2 : quatre temps au sol, charley balancé sur sa piste, basse en croches (dent de scie filtrée, qui pompe sous la grosse caisse), nappe, arpège (accords tenus passés par un arpégiateur), chant (sinus) ;
  - commun : la nappe, seule à traverser la charnière.
- **Longueur** : 80 mesures.
- **Contraintes** :
  1. (profil, « Moves to try » 2) **Une montée tardive d'un ton** à 70 % (mesure 57), précédée d'une mesure amincie (56) et d'une note tenue à travers la coupe (Mi5).
  2. (profil, « Moves to try » 5) **La mélodie est réharmonisée, pas réécrite** : la cellule de la rive 1 revient au chant de la rive 2 sur d'autres accords ; la longue phrase 57–64 revient en 65–72 sur un autre cycle.
  3. (la mienne) **Les deux rives ne partagent qu'une piste**, la nappe : sub, cellule et batterie à mi-temps d'un côté ; basse, charley, arpège et chant de l'autre.
- **Hypothèses** : pas de voix, pas de bruit ; sons d'usine de Faulk tordus.
- **Profil de style** : drifting-cycles. Gardé : un cycle par section avec un accord d'ancrage (Mi m7 et Do passent du cycle 1 au cycle 2), accords étendus ou suspendus, une section de pédale, la montée tardive, l'accord suspendu résolu au sommet (Mi sus4 → La), l'accroche courte énoncée tôt, la longue phrase dans le dernier tiers, le pompage, le balancement sur le charley seul, le roulement seulement avant un changement de section, l'intro sans accords. Plié : la forme (F5 n'est pas dans les formes favorites du profil ; imposée par la rotation) ; deux changements de tonalité au lieu d'un (la charnière de F5 passe au relatif, sans changer d'armure ; la seule vraie modulation est la montée de 57). Laissé : le lead empilé désaccordé, les montées de bruit filtré.

## Catalogue d'attributs

- **Son** : deux palettes ; sombre et étroit (sub, carré filtré), puis clair et large (arpège, sinus, nappe élargie, charley).
- **Harmonie** : Mi m7 – Do/Mi – La m/Mi – Si sus4/Mi (deux mesures par accord, pédale de Mi) ; Sol add9 – Mi m7 – Do maj7 – Ré sus4 (une mesure par accord) ; pédale de Mi sous Do, Ré, Mi sus4 ; La add9 – Fa♯ m7 – Ré maj7 – Mi sus4, puis Fa♯ m7 – Ré maj7 – La add9 – Mi sus4.
- **Mélodie** : une cellule de cinq notes (Si, Sol, La, Fa♯, Mi) ; une longue phrase de huit mesures dans le dernier tiers.
- **Rythme** : mi-temps puis quatre temps au sol ; balancement sur le charley seul ; un roulement de clap à 56.
- **Forme** : F5, charnière 33–36, montée à 57 (70 %).
- **Mix** : bas-médium plein, sub propre, nappe large, basse et leads au centre.

## Boucle de départ

La cellule d'abord (elle doit tenir sur deux harmonies), puis la pédale.

```pattern notes "Cellule" bars=2 grid=8 octave=4 key="E minor" role=hook
B4 . . G4 . . A4 . | F#4 . E4 - - - . .
```

Cinq notes, un sommet (Si4) en tête, descente par degrés vers le Mi.

```pattern notes "Sub pédale" bars=2 grid=8 octave=2 key="E minor" role=bass
E2 - - - - - - . | E2 - - . . E2 - .
```

Le Mi tenu sous tous les accords de la rive 1 (signature du profil : il ne bougera qu'au premier accord de la rive 2, où une autre basse prend le Sol).

```pattern drums "Beat demi" bars=1 grid=16
Kick  |x.........x.....|
Clap  |........x.......|
```

```pattern notes "Nappe 1" bars=8 grid=4 octave=3 key="E minor" role=pad
G3+B3+D4 - - - | - - - - | G3+C4+E4 - - - | - - - - | A3+C4+E4 - - - | - - - - | F#3+B3+E4 - - - | - - - -
```

Mi m7, Do/Mi, La m/Mi, Si sus4/Mi : deux mesures chacun, la voix du bas descend, celle du haut reste.

## Variations

```pattern notes "Cellule haute" bars=2 grid=8 octave=4 key="E minor" role=hook
B4 . . D5 . . A4 . | G4 . E4 - - - . .
```

Génération 1 (mélodie) : la réponse ; le Sol monte au Ré5 (seul sommet), la fin est la même.

```pattern notes "Cellule reste" bars=2 grid=8 octave=4 key="E minor" role=hook
B4 . . G4 . . . . | . . . . . . . .
```

Génération 2 (forme) : il ne reste que les deux premières notes.

```pattern drums "Beat nu" bars=1 grid=16
Kick  |x...............|
```

```pattern notes "Sub fin" bars=2 grid=8 octave=2 key="E minor" role=bass
E2 - - - - - - - | - - - - - - - -
```

```pattern notes "Nappe pont" bars=4 grid=4 octave=3 key="E minor" role=pad
G3+B3+D4 - - - | - - - - | - - - - | - - - -
```

Génération 3 (harmonie) : l'accord commun. Sur le Mi du sub c'est Mi m7 ; sans lui (33–36) c'est Sol majeur. Les mêmes trois notes, tenues douze mesures.

```pattern drums "Beat B" bars=1 grid=16
Kick  |x...x...x...x...|
Clap  |....x.......x...|
```

```pattern drums "Hat 8" bars=1 grid=16
CHat  |..o...o...o...o.|
```

```pattern drums "Hat 16" bars=1 grid=16
CHat  |ooxoooxoooxoooxo|
```

Génération 4 (rythme) : la seconde carrure. Le charley sur sa piste, à contretemps puis en doubles croches avec l'accent sur le contretemps.

```pattern notes "Basse G" bars=4 grid=8 octave=2 key="G major" role=bass
G2 . G2 G2 . G2 . G2 | E2 . E2 E2 . E2 . E2 | C2 . C2 C2 . C2 . G2 | D2 . D2 D2 . D2 . A2
```

```pattern notes "Nappe G" bars=4 grid=4 octave=3 key="G major" role=pad
A3+B3+D4 - - - | G3+B3+D4 - - - | G3+B3+E4 - - - | G3+A3+D4 - - -
```

Sol add9, Mi m7, Do maj7, Ré sus4 : une mesure par accord. Mi m7 et Do viennent du cycle 1 (ancrage).

```pattern notes "Arp pont" bars=1 grid=4 octave=4 key="G major" role=chords
G4+B4+D5 - - -
```

```pattern notes "Arp G" bars=4 grid=4 octave=4 key="G major" role=chords
A4+B4+D5 - - - | G4+B4+D5 - - - | G4+B4+E5 - - - | G4+A4+D5 - - -
```

Les accords de la nappe une octave plus haut, tenus : dans Faulk un arpégiateur (Cascade, montant, doubles croches) en fait l'arpège ; le rendu MIDI de la fiche joue les accords tenus.

```pattern notes "Chant cellule" bars=2 grid=8 octave=5 key="G major" role=lead
B5 . G5 . A5 . . F#5 | . . E5 . G5 - - -
```

Génération 5 (harmonie et rythme) : la cellule de la rive 1, une octave plus haut, resserrée sur la nouvelle carrure, et une sixième note : elle ne finit plus sur le Mi mais sur le Sol, la nouvelle maison. Les accords dessous ne sont plus les mêmes.

```pattern notes "Basse pédale" bars=1 grid=8 octave=2 key="G major" role=bass
E2 - - - - - - .
```

```pattern notes "Nappe pédale" bars=4 grid=4 octave=3 key="G major" role=pad
G3+C4+E4 - - - | F#3+A3+D4 - - - | A3+B3+E4 - - - | - - - -
```

Do/Mi, Ré/Mi, Mi sus4 : le Mi revient à la basse (souvenir de la rive 1), l'accord suspendu attend.

```pattern notes "Note tenue" bars=2 grid=8 octave=5 key="A major" role=lead
E5 - - - - - - - | - - - - - - - -
```

Le son de la cellule revient pour une seule note, tenue sur la mesure amincie ; le chant la reprend à 57.

```pattern drums "Roulement" bars=1 grid=16
Clap  |........o.o.xxXX|
```

```pattern notes "Basse A" bars=4 grid=8 octave=2 key="A major" role=bass
A2 . A2 A2 . A2 . A2 | F#2 . F#2 F#2 . F#2 . F#2 | D2 . D2 D2 . D2 . A2 | E2 . E2 E2 . E2 . B2
```

```pattern notes "Nappe A" bars=4 grid=4 octave=3 key="A major" role=pad
B3+C#4+E4 - - - | A3+C#4+E4 - - - | A3+C#4+F#4 - - - | A3+B3+E4 - - -
```

```pattern notes "Arp A" bars=4 grid=4 octave=4 key="A major" role=chords
B4+C#5+E5 - - - | A4+C#5+E5 - - - | A4+C#5+F#5 - - - | A4+B4+E5 - - -
```

Génération 6 (harmonie) : le cycle 2 un ton plus haut. La add9, Fa♯ m7, Ré maj7, Mi sus4.

```pattern notes "Chant long" bars=8 grid=8 octave=5 key="A major" role=lead
E5 - - - F#5 - A5 - | G#5 - - - E5 - - - | F#5 - - - A5 - - - | B5 - - - - - . . | C#6 - - - E6 - C#6 - | A5 - - - F#5 - - - | A5 - - - F#5 - D5 - | E5 - - - - - . .
```

Génération 7 (mélodie) : la longue phrase du dernier tiers. Elle part du Mi tenu, monte en quatre mesures, touche son sommet (Mi6) une fois à la cinquième, redescend sans se refermer (elle finit sur la quinte).

```pattern notes "Basse A2" bars=4 grid=8 octave=2 key="A major" role=bass
F#2 . F#2 F#2 . F#2 . F#2 | D2 . D2 D2 . D2 . A2 | A2 . A2 A2 . A2 . A2 | E2 . E2 E2 . E2 . B2
```

```pattern notes "Nappe A2" bars=4 grid=4 octave=3 key="A major" role=pad
A3+C#4+E4 - - - | A3+C#4+F#4 - - - | B3+C#4+E4 - - - | A3+B3+E4 - - -
```

```pattern notes "Arp A2" bars=4 grid=4 octave=4 key="A major" role=chords
A4+C#5+E5 - - - | A4+C#5+F#5 - - - | B4+C#5+E5 - - - | A4+B4+E5 - - -
```

Génération 8 (harmonie) : les mêmes accords dans un autre ordre, Fa♯ m7 en tête. La longue phrase rejouée dessus change de couleur (signature du profil : la même mélodie deux fois, d'autres accords dessous).

```pattern notes "Chant cellule A" bars=2 grid=8 octave=5 key="A major" role=lead
C#6 . A5 . B5 . . G#5 | . . F#5 . A5 - - -
```

```pattern notes "Chant fin" bars=4 grid=8 octave=5 key="A major" role=lead
A5 - - - - - - - | - - - - - - - - | . . . . . . . . | . . . . . . . .
```

```pattern notes "Nappe fin" bars=4 grid=4 octave=3 key="A major" role=pad
B3+C#4+E4 - - - | - - - - | - - - - | - - - -
```

Dispositif structurel : **le remplacement**. À la charnière, sept rôles sur huit changent ; un seul accord tient.

## Arrangement

Form: F5 Two tracks in one

```arrangement tempo=120
section Intro      1-8   : Sub pédale, Cellule
section Sombre     9-24  : Beat demi, Sub pédale, Nappe 1, Cellule [to=17], Cellule haute [from=17]
section Reste     25-32  : Beat nu [to=29], Sub pédale [to=29], Sub fin [from=29 to=31], Nappe pont, Cellule reste [to=29]
section Charniere 33-36  : Nappe pont, Hat 8, Arp pont [from=35], Beat B [from=36]
section Clair     37-52  : Beat B, Basse G, Nappe G, Arp G, Hat 8 [to=45], Hat 16 [from=45], Chant cellule [from=45]
section Pedale    53-56  : Beat nu [to=56], Roulement [from=56], Basse pédale [to=56], Nappe pédale, Hat 16, Note tenue [from=55]
section Envol     57-64  : Beat B, Basse A, Nappe A, Arp A, Hat 16, Chant long
section Envol2    65-72  : Beat B [to=72.4], Basse A2, Nappe A2, Arp A2, Hat 16, Chant long
section Sortie    73-80  : Nappe A [to=77], Nappe fin [from=77], Arp A [to=77], Hat 8 [to=77], Chant cellule A [to=77], Chant fin [from=77]
```

**Cycles par section** : Intro : aucun accord (sub et cellule). Sombre : Mi m7 – Do/Mi – La m/Mi – Si sus4/Mi, deux mesures chacun, pédale de Mi. Reste et Charnière : un seul accord, Sol-Si-Ré (Mi m7 tant que le sub joue, Sol ensuite). Clair : Sol add9 – Mi m7 – Do maj7 – Ré sus4, une mesure chacun. Pédale : Do/Mi – Ré/Mi – Mi sus4 – Mi sus4. Envol : La add9 – Fa♯ m7 – Ré maj7 – Mi sus4. Envol 2 : Fa♯ m7 – Ré maj7 – La add9 – Mi sus4. Sortie : le cycle de l'Envol une fois, puis La add9 tenu.

**Longueurs irrégulières** : aucune ; les deux rives font 32 et 44 mesures, la charnière 4.

**Coutures** :
- 8 → 9 : la batterie à mi-temps et la nappe entrent ensemble.
- 24 → 25 : le clap se retire, la cellule perd trois notes.
- 28 → 29 : presque l'arrêt. Une note de sub de deux mesures, la nappe qui baisse, puis deux mesures de nappe seule.
- 32 → 33 : le sub ne revient pas ; le charley entre très bas et monte.
- 35 : l'arpège entre sur l'accord tenu ; 36 : la grosse caisse à quatre temps arrive une mesure avant la basse (anticipation).
- 52 → 53 : la batterie retombe sur le « Beat nu » de la rive 1, l'arpège se tait, la nappe passe hachée par le charley.
- 56 : mesure amincie : ni grosse caisse ni basse, un roulement de clap, le Mi5 tenu.
- 72.4 : la grosse caisse saute le dernier temps avant la sortie (hésitation).
- 76 → 77 : l'arpège, qui a ralenti, s'arrête ; un accord et une note tenus.

**Événements uniques** :
1. Mesures 29–32 : presque l'arrêt (structurel).
2. Mesure 33, temps 1 : le sub disparaît et l'accord tenu change de sens ; à 37 toute la palette est remplacée (structurel : échange de rôles).
3. Mesure 36 : la grosse caisse à quatre temps une mesure avant sa section.
4. Mesures 53–56 : la nappe hachée par le charley (une porte à l'écoute de la piste du charley), nulle part ailleurs.
5. Mesure 56, temps 3 et 4 : le roulement de clap.
6. Mesure 57, temps 1 : la montée d'un ton, Mi sus4 résolu sur La.
7. Mesures 73–76 : l'arpège ralentit (doubles croches, croches à 73, noires à 75).

## Automation

```automation "Cellule cutoff" part="Cellule" param=cutoff curve=ease-in
9.1 60, 24.4 90 step, 25.1 60 linear, 28.4 40
```

Le passe-bas de la cellule s'ouvre d'une octave sur la section sombre, lentement puis vite (900 Hz → 1,8 kHz, borné, sans baisse de volume), retombe d'un coup à 25 et se ferme sur les restes (900 → 500 Hz).

```automation "Nappe volume" part="Nappe 1" param=volume curve=linear
9.1 92, 29.1 92, 32.4 80, 36.4 100
```

La nappe est 2 dB plus bas sous la cellule (−14 dB sur 9–28, retouche après mesure), baisse sur le presque-arrêt (−18 dB) et remonte à −12 dB sur la charnière : c'est elle qui ouvre la porte.

```automation "Charley volume" part="Hat 8" param=volume curve=ease-in
33.1 40, 36.4 100
```

Le charley entre de loin (−30 → −18 dB).

```automation "Basse cutoff" part="Basse G" param=cutoff curve=linear
37.1 50, 52.4 75 step, 53.1 40 ease-in, 56.4 85 step, 57.1 80
```

Le filtre de la basse monte sur la section claire (400 → 800 Hz), retombe sous la pédale (300 Hz) et s'ouvre vite vers la montée (900 Hz).

```automation "Nappe porte" part="Nappe pédale" cc=20 curve=step
1.1 0, 53.1 100, 57.1 0
```

La profondeur de la porte de la nappe (Sluice, à l'écoute du charley) : 0 dB partout, 18 dB sur les quatre mesures de pédale.

```automation "Arp division" part="Arp A" cc=21 curve=step
35.1 100, 73.1 66, 75.1 33
```

La division de l'arpégiateur : doubles croches, croches à 73, noires à 75.

```automation "Chant volume" part="Chant long" param=volume curve=linear
1.1 100 step, 73.1 78, 77.1 68
```

Ajouté après mesure : le chant garde son niveau (−7 dB) jusqu'à 72, tombe d'un coup à −12,5 dB à 73 où il n'a plus que la nappe, l'arpège et le charley avec lui, et glisse jusqu'à −15 dB sur la note finale. Sans cela il se lisait 6 dB puis 8,5 dB au-dessus du reste.

## Notes de finition

**Sons** (presets d'usine de Faulk comme point de départ, puis tordus) :
- Sub : Oscillator « Round Bass » (triangle), tel quel.
- Batterie : Drums, réglages d'usine. Charley : Drums sur sa piste, avec un Swing (58 %, grille 1/16) : seul le charley balance.
- Basse : « Round Bass » passé en dent de scie, Filter passe-bas dont la coupure bouge (400 → 800 Hz, 300 → 900 Hz), Compressor à l'écoute de la piste Batterie (seuil −18 dB, ratio 4) : elle pompe sous la grosse caisse.
- Nappe : « Soft Pad », attaque 300 ms ; Sluice à l'écoute de la piste Charley (seuils −30 / −36 dB, profondeur 0 dB, 18 dB sur 53–56), Bloom en ensemble, Reverb longue.
- Cellule : « Square Lead », Filter passe-bas 900 Hz → 1,8 kHz, Echo croche pointée, Reverb de la pièce du milieu (preset du projet « Pièce »).
- Arp : « Glass Pluck » passé en dent de scie, derrière Cascade (montant, 1/16, puis 1/8 à 73 et 1/4 à 75), Filter passe-bas 3 kHz, Reverb « Pièce ».
- Chant : Oscillator sinus, maintien 100 %, Echo croche pointée, Reverb « Pièce ».
- Master : Compressor (seuil −12 dB, ratio 2, compensation 10 dB), puis Ceiling à −0,3 dB.

**Mix**

- Mix: Batterie: −10 dB, C, devant, mono, 40–100 Hz et le claquement au-dessus de 2 kHz.
- Mix: Sub (basse de la rive 1): −6 dB, C, devant, mono, 80–250 Hz.
- Mix: Basse (rive 2): −6 dB, C, devant, mono, 65–250 Hz ; Filter passe-bas 400 Hz à 900 Hz (couloir), Compressor à l'écoute de la batterie.
- Mix: Charley: −18 dB (entre à −30 dB sur 33–36, couloir), L20, devant, mono, au-dessus de 5 kHz.
- Mix: Nappe: −12 dB (−14 dB sur 9–28, −18 dB à 32, couloir), L15 (compense la réverbération qui penche à droite), arrière (Reverb taille 0,75, amortissement 0,7, mélange 0,4), large (Bloom ensemble, phase stéréo 150, tonalité 300 Hz, mélange 0,5), 180 Hz–2 kHz.
- Mix: Arp: −15 dB, R30 (à l'opposé du charley), milieu (Reverb « Pièce » taille 0,4, amortissement 0,5, pré-délai 40 ms, mélange 0,2 ; Filter passe-bas 3 kHz), étroit, 400 Hz–3 kHz.
- Mix: Cellule (lead de la rive 1): −8 dB (2 dB sous le fader du sub), C, bord avant de la pièce du milieu (Reverb « Pièce », mélange 0,2 ; Echo croche pointée, retour 0,3, mélange 0,2 ; Filter passe-bas), étroit, 330 Hz–1,8 kHz ; cutoff 900 Hz à 1,8 kHz mesures 9–24 (une octave, bornée, sans baisse de volume), 900 → 500 Hz mesures 25–28.
- Mix: Chant (lead de la rive 2): −7 dB (1 dB sous le fader de la basse : un sinus ; −12,5 dB à 73, −15 dB à 77, couloir), L20 (compense la réverbération qui penche à droite sur ses notes longues), bord avant de la pièce du milieu (la même Reverb, mélange 0,2 ; Echo retour 0,3, mélange 0,2), étroit, 590 Hz–1,3 kHz.

Mono check: 1, 3 et 4 par lecture (grosse caisse, sub, basse et cellule à C ; Bloom seulement sur la nappe, tonalité 300 Hz, mélange 0,5 ; aucune piste à fond d'un côté) ; pas de paire en miroir (2 sans objet). Le chant est à L20 et non à C : écart voulu, pour compenser la Reverb (#1089). Balance lue sur le rendu : gauche −17,81, droite −17,65 dBFS RMS (0,16 dB) ; sections à 0,0–0,2 dB, sauf la pédale (droite 0,4 dB plus forte), l'envol (droite 0,3–0,4 dB plus forte, 0,5 dB avant les deux pans) et les quatre dernières mesures (droite 1,5 dB plus forte, 1,9 dB avant). L'oreille reste à faire.

Lead check (un export avec les deux leads coupés ; ils ne jouent jamais ensemble) :
- Lead check: Cellule, seule avec le sub, mesures 1–8, −19,1 dBFS RMS, −21,1 sans : 2,0 dB.
- Lead check: Cellule, filtre fermé, section la plus dense où elle joue, mesures 9–12, −17,5 dBFS RMS, −18,7 sans : 1,1 dB.
- Lead check: Cellule, milieu de l'ouverture, mesures 17–20, −17,5 dBFS RMS, −18,7 sans : 1,2 dB.
- Lead check: Cellule, fin de l'ouverture (900 Hz → 1,8 kHz), mesures 21–24, −17,6 dBFS RMS, −18,7 sans : 1,1 dB.
- Lead check: Cellule, les restes (deux notes par deux mesures, filtre qui se ferme), mesures 25–28, −19,1 dBFS RMS, −19,7 sans : 0,6 dB. Sous la fourchette, voulu : la cellule s'efface, il n'en reste que deux notes sur seize croches.
- Lead check: Cellule (la note tenue), mesures 55–56, −19,6 dBFS RMS, −21,4 sans : 1,8 dB.
- Lead check: Chant, section la plus dense où il joue (la cellule transformée), mesures 45–52, −15,7 dBFS RMS, −16,8 sans : 1,1 dB.
- Lead check: Chant (la longue phrase), mesures 57–64, −15,4 dBFS RMS, −16,9 sans : 1,4 dB ; mesures 65–72, −15,4 dBFS RMS, −16,9 sans : 1,5 dB.
- Lead check: Chant, sortie, mesures 73–76, −23,7 dBFS RMS, −25,5 sans : 1,8 dB ; mesures 77–80 (une note tenue sur un accord), −25,1 dBFS RMS, −28,0 sans : 2,9 dB.
Quatre retouches au panneau « Niveau » avant l'export : Cellule de −9 à −8 dB (0,9 et 0,8 dB, enterrée, puis 1,1 et 1,0 dB) ; Nappe à −14 dB sur 9–28 (1,1 dB partout) ; Arp de −13 à −15 dB (Chant 45–52 : 1,0 puis 1,1 dB) ; un couloir de volume sur le Chant pour la sortie (6,0 et 8,5 dB, puis 2,0 et 2,9 dB).

Master mesuré : crête −0,4 dBFS, −17,7 dBFS RMS, facteur de crête 17,3 dB. RMS par section : intro −19,1 ; sombre −17,5 ; restes −19,1 ; presque-arrêt −23,1 ; charnière −23,7 ; clair −16,8 puis −15,7 ; pédale −19,5 ; envol −15,4 ; envol 2 −15,4 ; sortie −23,7 puis −25,1 dBFS.

**Humanisation** : le Swing du charley (58 %) ; rien d'autre. **Laissé à l'oreille** : le niveau de la cellule dans la rive 1 (1,1 dB, bas de la fourchette), la profondeur de la porte sur la nappe (18 dB), la couleur de l'arpège, le chant à L20. **Version suivante** : un vrai changement de tempo à la charnière (Faulk n'a qu'un tempo par morceau) ; un lead empilé désaccordé pour le chant ; une montée de bruit filtré avant 57 ; la note tenue qui traverse réellement la barre de 57.

**Écarts entre la fiche et Faulk** : l'arpège est écrit en accords tenus (Cascade les égrène à la lecture ; le rendu MIDI joue les accords) ; la note tenue s'arrête à la barre de 57 et le chant reprend le même Mi5 (deux clips sur deux pistes).

## Contrôle

`python sheet_tool.py check fiche-deux-rives.md` :

```

[notes] 'Cellule'  bars=2 grid=8 notes=5
  OK     all 5 notes are in E minor
  INFO   contour: range 7 semitones, highest note occurs 1x, steps 2 / leaps 2, up 2 / down 9 semitones, 2.5 notes per bar

[notes] 'Sub p�dale'  bars=2 grid=8 notes=3
  OK     all 3 notes are in E minor
  INFO   contour: range 0 semitones, highest note occurs 3x, steps 0 / leaps 0, up 0 / down 0 semitones, 1.5 notes per bar

[drums] 'Beat demi'  bars=1 grid=16 notes=3

[notes] 'Nappe 1'  bars=8 grid=4 notes=12
  OK     all 12 notes are in E minor

[notes] 'Cellule haute'  bars=2 grid=8 notes=5
  OK     all 5 notes are in E minor
  INFO   contour: range 10 semitones, highest note occurs 1x, steps 1 / leaps 3, up 3 / down 10 semitones, 2.5 notes per bar

[notes] 'Cellule reste'  bars=2 grid=8 notes=2
  OK     all 2 notes are in E minor

[drums] 'Beat nu'  bars=1 grid=16 notes=1

[notes] 'Sub fin'  bars=2 grid=8 notes=1
  OK     all 1 notes are in E minor

[notes] 'Nappe pont'  bars=4 grid=4 notes=3
  OK     all 3 notes are in E minor

[drums] 'Beat B'  bars=1 grid=16 notes=6

[drums] 'Hat 8'  bars=1 grid=16 notes=4
  NOTE   no kick in this pattern: fine if another part carries the pulse

[drums] 'Hat 16'  bars=1 grid=16 notes=16
  NOTE   no kick in this pattern: fine if another part carries the pulse

[notes] 'Basse G'  bars=4 grid=8 notes=20
  OK     all 20 notes are in G major
  INFO   contour: range 9 semitones, highest note occurs 1x, steps 0 / leaps 5, up 14 / down 12 semitones, 5.0 notes per bar
  INFO   contour: all steps or all leaps; strong lines balance the two

[notes] 'Nappe G'  bars=4 grid=4 notes=12
  OK     all 12 notes are in G major

[notes] 'Arp pont'  bars=1 grid=4 notes=3
  OK     all 3 notes are in G major

[notes] 'Arp G'  bars=4 grid=4 notes=12
  OK     all 12 notes are in G major

[notes] 'Chant cellule'  bars=2 grid=8 notes=6
  OK     all 6 notes are in G major
  INFO   contour: range 7 semitones, highest note occurs 1x, steps 2 / leaps 3, up 5 / down 9 semitones, 3.0 notes per bar

[notes] 'Basse p�dale'  bars=1 grid=8 notes=1
  OK     all 1 notes are in G major

[notes] 'Nappe p�dale'  bars=4 grid=4 notes=9
  OK     all 9 notes are in G major

[notes] 'Note tenue'  bars=2 grid=8 notes=1
  OK     all 1 notes are in A major

[drums] 'Roulement'  bars=1 grid=16 notes=6
  NOTE   no kick in this pattern: fine if another part carries the pulse

[notes] 'Basse A'  bars=4 grid=8 notes=20
  OK     all 20 notes are in A major
  INFO   contour: range 9 semitones, highest note occurs 1x, steps 0 / leaps 5, up 14 / down 12 semitones, 5.0 notes per bar
  INFO   contour: all steps or all leaps; strong lines balance the two

[notes] 'Nappe A'  bars=4 grid=4 notes=12
  OK     all 12 notes are in A major

[notes] 'Arp A'  bars=4 grid=4 notes=12
  OK     all 12 notes are in A major

[notes] 'Chant long'  bars=8 grid=8 notes=17
  OK     all 17 notes are in A major
  INFO   contour: range 14 semitones, highest note occurs 1x, steps 6 / leaps 10, up 22 / down 22 semitones, 2.1 notes per bar

[notes] 'Basse A2'  bars=4 grid=8 notes=20
  OK     all 20 notes are in A major
  INFO   contour: range 9 semitones, highest note occurs 1x, steps 0 / leaps 4, up 14 / down 9 semitones, 5.0 notes per bar
  INFO   contour: all steps or all leaps; strong lines balance the two

[notes] 'Nappe A2'  bars=4 grid=4 notes=12
  OK     all 12 notes are in A major

[notes] 'Arp A2'  bars=4 grid=4 notes=12
  OK     all 12 notes are in A major

[notes] 'Chant cellule A'  bars=2 grid=8 notes=6
  OK     all 6 notes are in A major
  INFO   contour: range 7 semitones, highest note occurs 1x, steps 2 / leaps 3, up 5 / down 9 semitones, 3.0 notes per bar

[notes] 'Chant fin'  bars=4 grid=8 notes=1
  OK     all 1 notes are in A major

[notes] 'Nappe fin'  bars=4 grid=4 notes=3
  OK     all 3 notes are in A major

[arrangement] tempo=120
  Intro          bars   1-8   ( 8) 2 parts
  Sombre         bars   9-24  (16) 5 parts
                 edits: Cellule [to=17]; Cellule haute [from=17]
  Reste          bars  25-32  ( 8) 5 parts
                 edits: Beat nu [to=29]; Sub p�dale [to=29]; Sub fin [from=29 to=31]; Cellule reste [to=29]
  Charniere      bars  33-36  ( 4) 4 parts
                 edits: Arp pont [from=35]; Beat B [from=36]
  Clair          bars  37-52  (16) 7 parts
                 edits: Hat 8 [to=45]; Hat 16 [from=45]; Chant cellule [from=45]
  Pedale         bars  53-56  ( 4) 6 parts
                 edits: Beat nu [to=56]; Roulement [from=56]; Basse p�dale [to=56]; Note tenue [from=55]
  Envol          bars  57-64  ( 8) 6 parts
  Envol2         bars  65-72  ( 8) 6 parts
                 edits: Beat B [to=72.4]
  Sortie         bars  73-80  ( 8) 6 parts
                 edits: Nappe A [to=77]; Nappe fin [from=77]; Arp A [to=77]; Hat 8 [to=77]; Chant cellule A [to=77]; Chant fin [from=77]
  total 80 bars

[automation] 'Cellule cutoff'  part='Cellule' cc=74 (cutoff) curve=ease-in points=4

[automation] 'Nappe volume'  part='Nappe 1' cc=7 (volume) curve=linear points=4

[automation] 'Charley volume'  part='Hat 8' cc=7 (volume) curve=ease-in points=2
  NOTE   target is a drum pattern: the CC goes to MIDI channel 10

[automation] 'Basse cutoff'  part='Basse G' cc=74 (cutoff) curve=linear points=5

[automation] 'Nappe porte'  part='Nappe p�dale' cc=20 (cc20) curve=step points=3

[automation] 'Arp division'  part='Arp A' cc=21 (cc21) curve=step points=3

[automation] 'Chant volume'  part='Chant long' cc=7 (volume) curve=linear points=3

RESULT ok
```
