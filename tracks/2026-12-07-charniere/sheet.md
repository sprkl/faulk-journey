# Charnière

Instrumental électronique sombre et chaud, porté par la basse, 116 bpm, **Ré dorien** (couplets) et **Ré mineur naturel** (drops), 72 mesures (2 min 29). Le titre : tout le morceau tourne autour de deux mesures presque vides, la 25 et la 50. Le drop a moins de parties que le couplet ; son poids vient de la mesure qui le précède.

## Brief et contraintes

- **Brief** : passage du 2026-12-07, profil de style **morzak**, forme imposée par le brief, F2 ; le lead doit se fondre dans le morceau (règles de `mix.md` › Levels).
- **Tempo** : 116 bpm, 4/4, dans la famille « groove moyen » du profil (112–123).
- **Tonalité** : Ré mineur, en deux couleurs. Cycle A (couplets) : Ré m – Sol, deux mesures chacun, le IV majeur dorien. Cycle B (drops) : Ré m – Ré m – Si♭ – Do, une mesure chacun, ♭VI et ♭VII éoliens. Le profil a Fa mineur comme maison trois fois sur huit ; les deux derniers passages morzak étaient en Fa mineur et en Si mineur, d'où Ré.
- **Palette** (rôles, puis familles de sons) :
  - pouls : batterie (grosse caisse, clap) et un charley sur sa piste, qui ne se tait qu'aux deux vides (l'élément à 3–8 kHz du profil) ;
  - basse : un mono rond derrière un passe-bas qui bouge ;
  - harmonie : une nappe lente, deux accords ;
  - lead 1 : une phrase pincée (dent de scie pincée derrière un passe-bas) dans les couplets ;
  - lead 2 : une accroche courte (carré derrière un passe-bas) dans les drops et la sortie ;
  - texture : la nappe hachée par le charley dans le couplet 2 (une porte qui écoute la piste du charley).
- **Longueur** : 72 mesures.
- **Contraintes** :
  1. **Le drop a moins de parties que le couplet** (quatre contre cinq) et aucune harmonie tenue : batterie, basse, accroche, charley.
  2. **L'accroche n'a que trois notes** (Ré, Fa, La), sur deux mesures, plus de silences que de notes.
  3. (profil, « Where the style is going » 4) **Les montées se font en jouant, pas en empilant** : la préparation 17–24 n'ajoute aucune partie, le filtre s'ouvre et la phrase raccourcit ; le drop 2 monte par le filtre de la basse et de l'accroche.
  4. (profil, « Moves to try » 2) **La tierce qui bascule est un événement unique**, au moment le plus dense : Sol majeur à 56, Sol mineur à 57.
- **Hypothèses** : pas de voix, pas de source de bruit ; sons d'usine de Faulk tordus.
- **Profil de style** : morzak. Gardé : tempo, mineur modal, cycles de deux à quatre accords, cinq ou six rôles, basse dominante, la bascule de tierce, le IV dorien, deux cycles qui alternent par section, une fin qui prend son temps (15 mesures), un balancement sur une seule partie (le charley). Plié : la forme (F2 n'est pas une des formes favorites du profil ; imposée par la rotation). Laissé : l'arpège FM comme rôle à part entière (la phrase pincée en tient lieu).

## Catalogue d'attributs

- **Son** : six rôles, sons simples, basse mono devant, peu de réverbération dans le grave.
- **Harmonie** : mineur, IV majeur dorien dans les couplets, ♭VI et ♭VII dans les drops, une tierce qui bascule (Sol → Sol m).
- **Mélodie** : une phrase pincée qui descend par accords brisés et se développe sur huit mesures ; une accroche de trois notes.
- **Rythme** : doubles croches droites, charley balancé (58 %), densité modérée.
- **Forme** : F2, deux vides d'une mesure ; le moment le plus dense à 55–57 (78 %), sortie de 15 mesures.
- **Mix** : basse et sub dominants, peu de présence, master dynamique.

## Boucle de départ

La basse du drop d'abord (c'est elle qui porte le style), puis l'accroche, puis le reste.

```pattern notes "Basse drop" bars=4 grid=16 octave=2 key="D minor" role=bass
D2 . . D2 . . . . . . D2 . . . . . | D2 . . D2 . . . . . . D2 . F2 . . . | Bb1 . . Bb1 . . . . . . Bb1 . . . . . | C2 . . C2 . . . . . . C2 . E2 . . .
```

Trois coups par mesure, le reste est du vide. Ré – Ré – Si♭ – Do ; la note de passage (Fa, Mi) n'arrive qu'une mesure sur deux.

```pattern notes "Hook" bars=2 grid=16 octave=5 key="D minor" role=hook
D5 . . D5 . . F5 - . . . . . . . . | D5 . . D5 . . A4 - . . . . F5 . D5 .
```

Trois notes, le rythme de la basse (3 + 3) puis un silence d'une demi-mesure. Le Fa5 revient trois fois : la remarque du contrôle sur le sommet répété est attendue, c'est une accroche.

```pattern drums "Beat drop" bars=1 grid=16
Kick  |x...x...x...x...|
Clap  |....x.......x...|
```

```pattern drums "Hat 8" bars=1 grid=16
CHat  |..o...o...o...o.|
```

Le charley sur sa propre piste, à contretemps, doux.

## Variations

```pattern notes "Phrase" bars=8 grid=8 octave=4 key="D dorian" role=lead
D5 . A4 . F4 . A4 . | D5 . A4 . E5 - . . | D5 . B4 . G4 . B4 . | D5 . B4 . A4 - . . | F5 . D5 . A4 . D5 . | F5 . D5 . G5 - . . | E5 . D5 . B4 . G4 . | A4 - - - . . . .
```

Génération 1 (mélodie) : l'accroche dépliée en accords brisés sur le cycle A. Un seul sommet, Sol5 à la mesure 6 ; la phrase finit sur La4, la quinte, sans se refermer.

```pattern notes "Pre 8" bars=2 grid=8 octave=4 key="D dorian" role=lead
D5 . A4 . F4 . A4 . | D5 . A4 . E5 - . .
```

```pattern notes "Pre 4" bars=1 grid=8 octave=4 key="D dorian" role=lead
D5 . A4 . F4 . A4 .
```

```pattern notes "Pre 2" bars=1 grid=8 octave=4 key="D dorian" role=lead
D5 . A4 . D5 . A4 .
```

```pattern notes "Pre 1" bars=1 grid=8 octave=4 key="D dorian" role=lead
D5 A4 D5 A4 D5 A4 D5 A4
```

Générations 2 à 5 (forme) : la tête de la phrase répétée de plus en plus court, 8 temps, 4, 2, puis 1. Le sommet répété est voulu : la phrase se referme sur deux notes.

```pattern notes "Note seule" bars=1 grid=8 octave=4 key="D dorian" role=lead
A4 - - - . . . .
```

La mesure 25 : une seule note, la quinte, et sa queue.

```pattern notes "Hook pluck" bars=2 grid=16 octave=4 key="D minor" role=hook
D4 . . D4 . . F4 - . . . . . . . . | D4 . . D4 . . A3 - . . . . F4 . D4 .
```

Génération 6 (son) : l'accroche sur l'instrument de la phrase, une octave plus bas.

```pattern notes "Hook mut" bars=2 grid=16 octave=5 key="D minor" role=hook
. . D5 . . D5 . . F5 - . . . . . . | . . D5 . . D5 . . A5 - . . F5 . D5 .
```

Génération 7 (rythme et mélodie) : l'accroche en retard d'une croche, et son La monte d'une octave (un seul sommet, La5).

```pattern notes "Hook fin" bars=2 grid=16 octave=5 key="D minor" role=hook
D5 . . D5 . . F5 - . . . . . . . . | D5 - - - - - - - . . . . . . . .
```

```pattern notes "Basse tenue" bars=4 grid=8 octave=2 key="D dorian" role=bass
D2 - - - - - - . | D2 - - - - . A1 - | G1 - - - - - - . | G1 - - - - . B1 -
```

Génération 8 (rythme) : la basse des couplets, en notes longues sur le cycle A ; le Si annonce le Sol majeur.

```pattern notes "Basse flip" bars=3 grid=16 octave=2 key="D minor" role=bass
D2 . . D2 . . . . . . D2 . . . . . | G1 . . G1 . . . . . . G1 . . . . . | G1 . . G1 . . . . . . G1 . Bb1 . . .
```

Le rythme du drop sur Ré, Sol, Sol ; le Si♭ de la dernière mesure dit la tierce mineure.

```pattern notes "Nappe A" bars=4 grid=4 octave=3 key="D dorian" role=pad
D3+F3+A3 - - - | - - - - | D3+G3+B3 - - - | - - - -
```

```pattern notes "Nappe flip" bars=3 grid=4 octave=3 role=pad
D3+F3+A3 - - - | D3+G3+B3 - - - | D3+G3+Bb3 - - -
```

Sans `key=` : le Si puis le Si♭ sur la même fondamentale sont l'idée (la signature du profil).

```pattern notes "Nappe fin" bars=4 grid=4 octave=3 key="D dorian" role=pad
D3+F3+A3 - - - | - - - - | - - - - | - - - -
```

```pattern drums "Beat leger" bars=1 grid=16
Kick  |x.........x.....|
```

```pattern drums "Beat demi" bars=1 grid=16
Kick  |x.........x.....|
Clap  |........x.......|
```

```pattern drums "Hat 16" bars=1 grid=16
CHat  |oox.oox.oox.oox.|
```

Dispositif structurel : **le silence**. Deux mesures presque vides (25, 50) tiennent la forme ; la seconde est un vrai silence.

## Arrangement

Form: F2 Silence-hinged drop

```arrangement tempo=116
section Couplet    1-16  : Nappe A, Phrase, Hat 8, Beat leger [from=9], Basse tenue [from=9]
section Pre       17-24  : Nappe A, Pre 8 [to=21], Pre 4 [from=21 to=23], Pre 2 [from=23 to=24], Pre 1 [from=24], Hat 16, Beat leger [to=23], Basse tenue [to=24]
section Vide      25-25  : Note seule
section Drop      26-41  : Beat drop [to=41.4], Basse drop [to=41.4], Hook, Hat 8
section Couplet2  42-49  : Nappe A, Hook pluck, Beat demi, Basse tenue, Hat 8
section Vide2     50-50  :
section Drop2     51-54  : Beat drop, Basse drop, Hook mut, Hat 16
section Bascule   55-57  : Beat drop [to=57.4], Basse flip, Hook mut, Hat 16, Nappe flip
section Sortie    58-65  : Hook, Hat 8
section Queue     66-72  : Hook fin [to=68], Nappe fin [to=70]
```

**Cycles par section** : Couplet et Pre : Ré m – Ré m – Sol – Sol (cycle A, dorien). Drop : Ré m – Ré m – Si♭ – Do (cycle B, éolien). Couplet 2 : cycle A. Drop 2 : cycle B une fois (51–54), puis Ré m – Sol – **Sol m** (55–57). Sortie : l'accroche seule, sans basse (Ré m sous-entendu). Queue : Ré m tenu.

**Longueurs irrégulières, voulues** : les deux vides d'une mesure (25, 50) ; le drop 2 de 7 mesures (4 + 3), plus court que le premier comme le veut la forme ; la queue de 7 mesures (4 d'accord, 3 de résonance).

**Coutures** :
- 8 → 9 : la grosse caisse et la basse entrent, rien ne sort.
- 16 → 17 : le charley passe en doubles croches ; aucune partie ajoutée.
- 22 → 23 : la grosse caisse se retire deux mesures avant le vide ; la basse une mesure avant (24).
- 24 → 25 → 26 : le vide. Une note, sa queue, puis tout le drop sur le premier temps.
- 41.4 : le dernier temps du drop sans grosse caisse ni basse (hésitation).
- 49 → 50 → 51 : silence complet, seules les queues de réverbération sonnent.
- 57.4 : la grosse caisse saute le dernier temps avant la sortie.
- 65 → 66 : le charley s'est éteint par son volume ; la nappe revient seule.

**Événements uniques** :
1. Mesure 25, temps 1 : une note seule (La4), le reste vide (structurel).
2. Mesure 50 : une mesure de silence (structurel).
3. Mesures 56–57 : la tierce bascule, Sol majeur puis Sol mineur, à la nappe (Si puis Si♭) et à la basse (Si♭ à 57.4).
4. Mesures 17–24 : la phrase raccourcit (8, 8, 4, 4, 2, 2, 1 × 4 temps).
5. Mesure 42 : la nappe revient hachée par le charley (la porte s'ouvre à 18 dB de profondeur).
6. Mesure 55 : la nappe entre dans un drop, pour trois mesures seulement.

## Automation

```automation "Pluck cutoff" part="Pre 8" param=cutoff curve=ease-in
17.1 50, 25.1 100 step, 26.1 50
```

Le passe-bas de la phrase s'ouvre lentement puis vite sur la préparation (dans Faulk : 1,2 kHz → 3,2 kHz ; 800 Hz au premier jet, relevé après mesure : la phrase était enterrée), reste ouvert sur la note seule, se referme d'un coup.

```automation "Pluck volume" part="Phrase" param=volume curve=linear
1.1 85 step, 9.1 100, 17.1 100, 25.1 96 step, 26.1 100
```

Deux gestes sur le volume de la phrase : un palier plus bas (−13 dB) tant qu'elle n'a que la nappe et le charley avec elle (1–8), puis −8 dB dès que la grosse caisse et la basse entrent ; et la baisse de 1 dB qui compense l'ouverture du filtre sur 17–24 (règle de `mix.md`).

```automation "Basse volume" part="Basse drop" param=volume curve=step
1.1 80, 26.1 100, 42.1 80, 51.1 100
```

Ajouté après mesure : la basse tenue des couplets est 5 dB sous celle des drops (−11 contre −6 dB), en paliers. Sans cela la phrase pincée se lisait enterrée (0,2 à 0,8 dB) sous une dent de scie tenue.

```automation "Basse cutoff" part="Basse drop" param=cutoff curve=linear
26.1 40, 41.4 80 step, 42.1 40 step, 51.1 60 ease-in, 57.4 90
```

Le filtre de la basse monte en ligne droite sur tout le drop (300 → 700 Hz), retombe pour le couplet 2, et monte plus haut et plus vite sur le drop 2 (450 → 900 Hz).

```automation "Hook cutoff" part="Hook mut" param=cutoff curve=ease-in
51.1 60, 57.4 90 step, 58.1 60 linear, 68.1 35
```

L'accroche s'ouvre d'une octave sur le drop 2 (900 Hz → 1,8 kHz, bornée, sans baisse de volume), puis se ferme sur la sortie (900 → 500 Hz).

```automation "Charley volume" part="Hat 8" param=volume curve=linear
58.1 100, 65.4 40
```

Le charley s'éteint sur la sortie (−18 → −30 dB).

```automation "Nappe porte" part="Nappe A" cc=20 curve=step
1.1 0, 42.1 100
```

La profondeur de la porte de la nappe (le device Sluice, à l'écoute du charley) : fermée à 0 dB (la nappe passe entière) jusqu'à 42, puis 18 dB (la nappe hachée à contretemps).

## Notes de finition

**Sons** (presets d'usine de Faulk comme point de départ, puis tordus) :
- Basse : Oscillator « Round Bass » passé en dent de scie, derrière un Filter passe-bas dont la coupure bouge (300 → 700 Hz, puis 450 → 900 Hz).
- Batterie : Drums, réglages d'usine. Charley : Drums sur sa piste, avec un Swing (58 %, grille 1/16) : seul le charley balance.
- Nappe : « Soft Pad », attaque 300 ms ; Sluice à l'écoute de la piste Charley (seuils −30 / −36 dB, profondeur 0 puis 18 dB à 42), Bloom en ensemble, Reverb longue.
- Pluck : « Glass Pluck » passé en dent de scie, maintien 50 %, Filter passe-bas 1,2 kHz, Echo croche pointée, Reverb de la pièce du milieu.
- Hook : « Square Lead », Filter passe-bas 900 Hz, Echo, la même Reverb.
- Master : Compressor (seuil −12 dB, ratio 2, compensation 10 dB), puis Ceiling à −0,3 dB.

**Mix**

- Mix: Batterie: −10 dB, C, devant, mono, 40–100 Hz et le claquement au-dessus de 2 kHz.
- Mix: Basse: −6 dB dans les drops, −11 dB dans les couplets (couloir de volume en paliers), C, devant, mono, 40–250 Hz ; Filter passe-bas 300 Hz à 900 Hz (couloir).
- Mix: Charley: −18 dB (−30 dB en fin de sortie, couloir), L20, devant, mono, au-dessus de 5 kHz.
- Mix: Nappe: −12 dB, C, arrière (Reverb taille 0,75, amortissement 0,7, mélange 0,4), large (Bloom ensemble, phase stéréo 150, tonalité 300 Hz, mélange 0,5), 150 Hz–2 kHz.
- Mix: Pluck (lead des couplets): −8 dB (2 dB sous le fader de la basse ; −13 dB sur 1–8 où il n'a que la nappe avec lui ; −9 dB en fin d'ouverture), C, bord avant de la pièce du milieu (Reverb taille 0,4, amortissement 0,5, pré-délai 40 ms, mélange 0,2 ; Echo croche pointée, retour 0,3, mélange 0,2), étroit, 350 Hz–3 kHz ; cutoff 1,2 kHz à 3,2 kHz mesures 17–24, volume −1 dB sur les mêmes mesures.
- Mix: Hook (lead des drops): −9 dB (3 dB sous le fader de la basse), C, bord avant de la pièce du milieu (la même Reverb, mélange 0,2 ; Echo retour 0,25, mélange 0,15), étroit, 440 Hz–2 kHz ; cutoff 900 Hz à 1,8 kHz mesures 51–57 (une octave, sans baisse de volume).

Mono check: grosse caisse, basse et les deux leads à C ; Bloom seulement sur la nappe (tonalité 300 Hz) ; aucune piste à fond d'un côté ; pas de paire en miroir. Balance lue sur le rendu : gauche −19,19, droite −19,10 dBFS RMS (0,09 dB) ; sections 0,0 à 0,2 dB, sauf le couplet nu 1–8 (droite 0,8 dB plus forte : la réverbération de la nappe) et la résonance finale (droite 2 à 8 dB plus forte, à −53 dBFS). L'oreille reste à faire.

Lead check (un export avec les deux leads coupés ; ils ne jouent jamais ensemble) :
- Pluck, seul avec la nappe et le charley, mesures 1–8 : −25,8 dBFS RMS, −27,9 sans : 2,1 dB.
- Pluck, section la plus dense où il joue, filtre fermé, mesures 9–16 : −18,9, −20,1 sans : 1,2 dB.
- Pluck, début de l'ouverture, mesures 17–18 : −18,7, −19,9 sans : 1,1 dB.
- Pluck, fin de l'ouverture (1,2 → 3,2 kHz, volume −1 dB), mesures 21–24 : −19,8, −21,7 sans : 1,9 dB.
- Pluck (l'accroche une octave plus bas), mesures 42–49 : −19,2, −20,7 sans : 1,5 dB.
- Hook, drop, mesures 26–33 : −16,8, −18,3 sans : 1,6 dB ; mesures 34–41 : −16,9, −18,6 sans : 1,6 dB.
- Hook, drop 2, filtre fermé, mesures 51–54 : −16,8, −18,3 sans : 1,5 dB.
- Hook, fin de l'ouverture (900 Hz → 1,8 kHz), section la plus dense, mesures 55–57 : −17,1, −18,3 sans : 1,2 dB.
- Hook, sortie, mesures 58–65 : il n'a que le charley avec lui (27 dB) : l'écart n'a pas de sens, la forme le laisse seul.
Trois tours au panneau « Niveau » avant l'export : au premier (Pluck à −12 dB, filtre à 800 Hz, basse à −6 dB partout) 0,2 à 0,3 dB dans les couplets (enterré) ; au deuxième (filtre à 1,2 kHz, maintien 30 %, −9 dB) 0,5 à 0,8 dB ; au troisième (maintien 50 %, −8 dB, basse des couplets à −11 dB) les chiffres ci-dessus. Le Hook était dans la fourchette au premier essai.

Master mesuré : crête −0,3 dBFS, −19,1 dBFS RMS, facteur de crête 18,8 dB (plus dynamique que le profil, 11 à 16 dB : les deux vides et le couplet nu). RMS par section : couplet nu −25,8 ; couplet −18,9 ; préparation −19,3 ; vide −27,0 ; drop −16,8 ; couplet 2 −19,2 ; vide 2 −36,5 ; drop 2 −16,8 ; bascule −17,1 ; sortie −21,2 ; queue −25,8 dBFS.

**Humanisation** : le Swing du charley (58 %) ; rien d'autre. **Laissé à l'oreille** : la couleur de la phrase pincée, la profondeur de la porte sur la nappe (18 dB), le niveau du couplet nu (9 dB sous le drop). **Version suivante** : une phrase à trois temps contre quatre dans la préparation ; un arpège FM comme rôle à part ; un charley ouvert sur le drop 2.

## Contrôle

`python sheet_tool.py check fiche-charniere.md` :

```
[notes] 'Basse drop'  bars=4 grid=16 notes=14
  OK     all 14 notes are in D minor
  INFO   contour: range 7 semitones, highest note occurs 1x, steps 1 / leaps 3, up 9 / down 7 semitones, 3.5 notes per bar

[notes] 'Hook'  bars=2 grid=16 notes=8
  OK     all 8 notes are in D minor
  INFO   contour: range 8 semitones, highest note occurs 2x, steps 0 / leaps 5, up 11 / down 11 semitones, 4.0 notes per bar
  INFO   contour: the highest note repeats; a memorable line usually has a single peak
  INFO   contour: all steps or all leaps; strong lines balance the two

[drums] 'Beat drop'  bars=1 grid=16 notes=6

[drums] 'Hat 8'  bars=1 grid=16 notes=4
  NOTE   no kick in this pattern: fine if another part carries the pulse

[notes] 'Phrase'  bars=8 grid=8 notes=26
  OK     all 26 notes are in D dorian
  INFO   contour: range 14 semitones, highest note occurs 1x, steps 4 / leaps 21, up 46 / down 51 semitones, 3.2 notes per bar

[notes] 'Pre 8'  bars=2 grid=8 notes=7
  OK     all 7 notes are in D dorian
  INFO   contour: range 11 semitones, highest note occurs 1x, steps 0 / leaps 6, up 16 / down 14 semitones, 3.5 notes per bar
  INFO   contour: all steps or all leaps; strong lines balance the two

[notes] 'Pre 4'  bars=1 grid=8 notes=4
  OK     all 4 notes are in D dorian
  INFO   contour: range 9 semitones, highest note occurs 1x, steps 0 / leaps 3, up 4 / down 9 semitones, 4.0 notes per bar
  INFO   contour: all steps or all leaps; strong lines balance the two

[notes] 'Pre 2'  bars=1 grid=8 notes=4
  OK     all 4 notes are in D dorian
  INFO   contour: range 5 semitones, highest note occurs 2x, steps 0 / leaps 3, up 5 / down 10 semitones, 4.0 notes per bar
  INFO   contour: the highest note repeats; a memorable line usually has a single peak
  INFO   contour: all steps or all leaps; strong lines balance the two

[notes] 'Pre 1'  bars=1 grid=8 notes=8
  OK     all 8 notes are in D dorian
  INFO   contour: range 5 semitones, highest note occurs 4x, steps 0 / leaps 7, up 15 / down 20 semitones, 8.0 notes per bar
  INFO   contour: the highest note repeats; a memorable line usually has a single peak
  INFO   contour: all steps or all leaps; strong lines balance the two

[notes] 'Note seule'  bars=1 grid=8 notes=1
  OK     all 1 notes are in D dorian

[notes] 'Hook pluck'  bars=2 grid=16 notes=8
  OK     all 8 notes are in D minor
  INFO   contour: range 8 semitones, highest note occurs 2x, steps 0 / leaps 5, up 11 / down 11 semitones, 4.0 notes per bar
  INFO   contour: the highest note repeats; a memorable line usually has a single peak
  INFO   contour: all steps or all leaps; strong lines balance the two

[notes] 'Hook mut'  bars=2 grid=16 notes=8
  OK     all 8 notes are in D minor
  INFO   contour: range 7 semitones, highest note occurs 1x, steps 0 / leaps 5, up 10 / down 10 semitones, 4.0 notes per bar
  INFO   contour: all steps or all leaps; strong lines balance the two

[notes] 'Hook fin'  bars=2 grid=16 notes=4
  OK     all 4 notes are in D minor
  INFO   contour: range 3 semitones, highest note occurs 1x, steps 0 / leaps 2, up 3 / down 3 semitones, 2.0 notes per bar
  INFO   contour: all steps or all leaps; strong lines balance the two

[notes] 'Basse tenue'  bars=4 grid=8 notes=6
  OK     all 6 notes are in D dorian
  INFO   contour: range 7 semitones, highest note occurs 2x, steps 1 / leaps 2, up 4 / down 7 semitones, 1.5 notes per bar

[notes] 'Basse flip'  bars=3 grid=16 notes=10
  OK     all 10 notes are in D minor
  INFO   contour: range 7 semitones, highest note occurs 3x, steps 0 / leaps 2, up 3 / down 7 semitones, 3.3 notes per bar
  INFO   contour: all steps or all leaps; strong lines balance the two

[notes] 'Nappe A'  bars=4 grid=4 notes=6
  OK     all 6 notes are in D dorian

[notes] 'Nappe flip'  bars=3 grid=4 notes=9

[notes] 'Nappe fin'  bars=4 grid=4 notes=3
  OK     all 3 notes are in D dorian

[drums] 'Beat leger'  bars=1 grid=16 notes=2

[drums] 'Beat demi'  bars=1 grid=16 notes=3

[drums] 'Hat 16'  bars=1 grid=16 notes=12
  NOTE   no kick in this pattern: fine if another part carries the pulse

[arrangement] tempo=116
  Couplet        bars   1-16  (16) 5 parts
                 edits: Beat leger [from=9]; Basse tenue [from=9]
  Pre            bars  17-24  ( 8) 8 parts
                 edits: Pre 8 [to=21]; Pre 4 [from=21 to=23]; Pre 2 [from=23 to=24]; Pre 1 [from=24]; Beat leger [to=23]; Basse tenue [to=24]
  Vide           bars  25-25  ( 1) 1 parts  <- length not a multiple of 4 bars
  Drop           bars  26-41  (16) 4 parts
                 edits: Beat drop [to=41.4]; Basse drop [to=41.4]
  Couplet2       bars  42-49  ( 8) 5 parts
  Vide2          bars  50-50  ( 1) 0 parts  <- length not a multiple of 4 bars
  Drop2          bars  51-54  ( 4) 4 parts
  Bascule        bars  55-57  ( 3) 5 parts  <- length not a multiple of 4 bars
                 edits: Beat drop [to=57.4]
  Sortie         bars  58-65  ( 8) 2 parts
  Queue          bars  66-72  ( 7) 2 parts  <- length not a multiple of 4 bars
                 edits: Hook fin [to=68]; Nappe fin [to=70]
  total 72 bars

[automation] 'Pluck cutoff'  part='Pre 8' cc=74 (cutoff) curve=ease-in points=3

[automation] 'Pluck volume'  part='Phrase' cc=7 (volume) curve=linear points=5

[automation] 'Basse volume'  part='Basse drop' cc=7 (volume) curve=step points=4

[automation] 'Basse cutoff'  part='Basse drop' cc=74 (cutoff) curve=linear points=5

[automation] 'Hook cutoff'  part='Hook mut' cc=74 (cutoff) curve=ease-in points=4

[automation] 'Charley volume'  part='Hat 8' cc=7 (volume) curve=linear points=2
  NOTE   target is a drum pattern: the CC goes to MIDI channel 10

[automation] 'Nappe porte'  part='Nappe A' cc=20 (cc20) curve=step points=2

RESULT ok
```

Notes du projet Faulk relues contre la fiche (`check_notes.py`) : 16 clips mélodiques sur 16 identiques, mesure par mesure (hauteurs, positions, longueurs) ; les cinq clips de batterie relus dans `notes.tsv` (Beat leger 2 notes, Beat drop 6, Beat demi 3, Hat 8 4, Hat 16 12).
