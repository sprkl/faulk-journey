# Ricochet

## Brief et contraintes

Instrumental électronique joueur et rythmique, deux-temps syncopé, 140 bpm, **Fa majeur** (avec une visite de la sous-dominante, Si♭ majeur, sur 17–24), 72 mesures (2 min 03). Le titre : un ricochet, le caillou qui rebondit d'une rive à l'autre. Deux groupes se parlent : les accords et le lead posent une question, la batterie et la basse répondent ; ils finissent par parler ensemble.

Form: F7 Appel et réponse entre sections

Profil : aucun

- **Tempo** : 140 bpm, 4/4, dans la fourchette du deux-temps syncopé (130–140). Les deux runs précédents étaient à 112 (« Crue », sombre, Si mineur) et 108 bpm (« Estran », La mineur puis Si mineur) : ici plus vite, en majeur, sec et court.
- **Tonalité** : Fa majeur. Le lead est pentatonique (Fa Sol La Do Ré), ce qui permet de le monter d'une quarte sans sortir de la gamme ; les accords de 17–24 sont ceux de Si♭ majeur (un Mi♭ emprunté).
- **Palette par rôles** (neuf pistes, cinq rôles) : pouls = batterie (grosse caisse, clap), un charley balancé sur sa piste, un charley ouvert à contretemps sur une troisième piste ; basse = sub rond, syncopé ; harmonie = accords piqués, doublés en miroir (deux pistes, deux formes d'onde), et une nappe pour la résolution ; lead = l'appel, un carré adouci ; contre-chant = une cloche pincée.
- **Longueur** : 72 mesures (288 temps, 2 min 03 à 140 bpm).
- **Forme** : F7. Les trois dernières fiches sont F1 (« Estran »), F3 (« Crue ») et F8 (« Détour ») : exclues par le brief. Les cinq dernières : F1, F3, F8, F10, F12, aucune F0, et le brief ne dit rien d'une forme en échelle : F0 écartée. F7 n'a servi dans aucune des dix dernières fiches, et son idée (les sections sont des interlocuteurs, pas des niveaux de densité) convient à une humeur joueuse et rythmique. La carte de `forms.md` fait 64 mesures ; ici 72 : la réponse B dure 12 mesures (« plus longue », dit la carte) et la résolution 20 (12 mesures ensemble, 8 qui s'éclaircissent).

Trois contraintes :

1. **Jamais le lead et la basse ensemble avant la mesure 49.** Jusque-là, qui pose la question se tait pendant la réponse. Tenue : le lead joue 1–8, 17–24 et les mesures d'appel de la fusion ; la basse 9–16, 25–35 et les mesures de réponse.
2. **Le lead n'a que cinq notes** (Fa Sol La Do Ré, et leur quarte supérieure sur 17–24). Le Mi n'arrive qu'au hoquet de 49–52 et dans la cloche.
3. **Pas de caisse claire, pas de crash, pas de montée de bruit** : les coutures se font par des silences (16.4, 24.3, la mesure 36).

## Boucle de départ

Le pouls d'abord (le genre tient à la batterie et à la basse), puis l'appel.

```pattern drums "Beat A" bars=1 grid=16
Kick  |x.........x.....|
Clap  |....x.......x...|
```

Deux-temps : la grosse caisse sur le 1 et sur le « et » du 3, le clap sur 2 et 4. Deux coups de grosse caisse par mesure laissent la place à la basse.

```pattern drums "Hat A" bars=1 grid=16
CHat  |x.ox.ox.x.ox.ox.|
```

Le charley sur sa propre piste (à gauche), avec des fantômes ; le Swing du device le balance.

```pattern drums "Perc A" bars=1 grid=16
OHat  |..x...x...x...x.|
```

Le charley ouvert à contretemps, sur une troisième piste Drums (à droite).

```pattern notes "Bass R" bars=4 grid=16 octave=1 key="F major" role=bass
F1 . . F1 . . F2 . . . F1 . . . C2 . | F1 . . F1 . . F2 . . . A1 . C2 . D2 . | Bb1 . . Bb1 . . Bb2 . . . Bb1 . . . D2 . | F1 . . F1 . . F2 . F1 - - - . . . . |
```

La réponse : Fa – Fa – Si♭ – Fa (cadence plagale), fondamentale, octave et quinte sur la figure de la grosse caisse ; la quatrième mesure se pose sur le Fa au temps 3 et laisse le temps 4 vide.

```pattern notes "Chords A" bars=4 grid=8 octave=4 key="F major" role=chords
A3+C4+F4 . . A3+C4+F4 . . A3+C4+F4 . | A3+C4+E4 . . A3+C4+E4 . . A3+C4+E4 . | Bb3+D4+F4 . . Bb3+D4+F4 . . Bb3+D4+F4 . | C4+E4+G4 . . C4+E4+G4 . . C4+E4+G4 . |
```

L'appel : Fa – La m – Si♭ – Do, trois accords piqués par mesure (3 + 3 + 2 croches), qui montent et s'arrêtent sur la dominante : une question.

```pattern notes "Hook A" bars=4 grid=8 octave=4 key="F major" role=lead
A4 . C5 . D5 C5 . A4 | . G4 . A4 C5 - . . | D5 . F5 . D5 C5 . A4 | G4 . A4 . D5 - - - |
```

Le lead, cinq notes, un seul sommet (Fa5, mesure 3), et une fin qui monte sur le Ré5 tenu (la neuvième de Do) : la question reste en l'air.

## Variations

Générations, une chose changée à chaque fois :

1. **Hook B** (harmonie et registre) : Hook A monté d'une quarte, plus fort (vélocité 115). Dans Faulk : une copie du clip, l'inspecteur de notes (`+5` dans Hauteur, `+15` dans Vélocité).

```pattern notes "Hook B" bars=4 grid=8 octave=5 vel=115 key="Bb major" role=lead
D5 . F5 . G5 F5 . D5 | . C5 . D5 F5 - . . | G5 . Bb5 . G5 F5 . D5 | C5 . D5 . G5 - - - |
```

2. **Chords B** (harmonie) : Chords A monté d'une quarte : Si♭ – Ré m – Mi♭ – Fa. Le Mi♭ sort de Fa majeur : c'est voulu, la section est en Si♭ majeur, et elle finit sur Fa, qui y est la dominante.

```pattern notes "Chords B" bars=4 grid=8 octave=4 key="Bb major" role=chords
D4+F4+Bb4 . . D4+F4+Bb4 . . D4+F4+Bb4 . | D4+F4+A4 . . D4+F4+A4 . . D4+F4+A4 . | Eb4+G4+Bb4 . . Eb4+G4+Bb4 . . Eb4+G4+Bb4 . | F4+A4+C5 . . F4+A4+C5 . . F4+A4+C5 . |
```

3. **Bass T** (harmonie) : la basse passe par le relatif : Ré m – Si♭ – Do – Do.

```pattern notes "Bass T" bars=4 grid=16 octave=2 key="F major" role=bass
D2 . . D2 . . D3 . . . D2 . . . A1 . | Bb1 . . Bb1 . . Bb2 . . . Bb1 . . . F2 . | C2 . . C2 . . C3 . . . C2 . . . G2 . | C2 . . C2 . . C3 . C2 . C3 . E2 . G2 . |
```

4. **Contre** (mélodie) : la cloche, premier contre-chant, deux notes par mesure dans les creux de la basse ; son sommet (Fa5) à la mesure 3.

```pattern notes "Contre" bars=4 grid=8 octave=5 key="F major" role=counter
. . C5 . . A4 . . | . . D5 . . C5 . . | . . F5 . . D5 . . | . . E5 . C5 - - - |
```

5. **Bass M** (forme) : la réponse réduite à deux mesures pour la fusion ; elle finit sur Do et rend la main à l'appel.

```pattern notes "Bass M" bars=2 grid=16 octave=1 key="F major" role=bass
F1 . . F1 . . F2 . . . F1 . A1 . C2 . | Bb1 . . Bb1 . . C2 . . . C2 . . . E2 . |
```

6. **Hocket L** et **Hocket B** (rythme, le procédé de structure) : une seule ligne de croches partagée, la basse sur les temps, le lead sur les contretemps. La contrainte 1 tombe ici, à la mesure 49 : les deux voix parlent enfin ensemble, mais jamais sur la même croche.

```pattern notes "Hocket B" bars=2 grid=8 octave=2 key="F major" role=bass
F1 . F2 . A1 . C2 . | Bb1 . D2 . C2 . E2 . |
```

```pattern notes "Hocket L" bars=2 grid=8 octave=5 key="F major" role=lead
. A4 . C5 . D5 . C5 | . D5 . F5 . E5 . G5 |
```

7. **Chords R** et **Hook R** (harmonie) : la résolution. Les accords restent chez eux (Fa – Ré m – Si♭ – Fa) et le lead finit sa phrase en descendant sur le Fa : la question a sa réponse.

```pattern notes "Chords R" bars=4 grid=8 octave=4 key="F major" role=chords
A3+C4+F4 . . A3+C4+F4 . . A3+C4+F4 . | A3+D4+F4 . . A3+D4+F4 . . A3+D4+F4 . | Bb3+D4+F4 . . Bb3+D4+F4 . . Bb3+D4+F4 . | A3+C4+F4 . . A3+C4+F4 . . A3+C4+F4 . |
```

```pattern notes "Hook R" bars=4 grid=8 octave=4 key="F major" role=lead
A4 . C5 . D5 C5 . A4 | . G4 . A4 C5 - . . | D5 . F5 . D5 C5 . A4 | A4 . G4 . F4 - - - |
```

8. **Pad R** (son) : une nappe tenue sous la résolution, la seule chose longue du morceau.

```pattern notes "Pad R" bars=4 grid=4 octave=4 key="F major" role=pad
C4+F4+A4 - - - | D4+F4+A4 - - - | D4+F4+Bb4 - - - | C4+F4+A4 - - - |
```

9. **Beat fill** (rythme) : une mesure de relance avant la résolution.

```pattern drums "Beat fill" bars=1 grid=16
Kick  |x.....x...x.x...|
Clap  |....x..x.x..x.xx|
```

## Arrangement

Form: F7 Appel et réponse entre sections

```arrangement tempo=140
section AppelA      1-8   : Chords A, Hook A, Hat A [from=5]
section ReponseA    9-16  : Beat A [to=16.4], Hat A [to=16.4], Perc A [from=13 to=16.4], Bass R
section AppelB     17-24  : Chords B [to=24.3], Hook B, Hat A, Perc A [from=21]
section ReponseB   25-36  : Beat A [mute=36], Hat A [mute=36], Perc A [mute=36], Bass R [mute=29-32,36], Bass T [mute=25-28,33-36], Contre [from=29]
section Fusion     37-52  : Chords A [mute=39-40,43-44,47-52], Hook A [mute=39-40,43-44,47-52], Beat A [mute=37-38,41-42,45-46,52], Beat fill [from=52], Hat A, Perc A [mute=37-38,41-42,45-46], Bass M [mute=37-38,41-42,45-46,49-52], Hocket L [from=49], Hocket B [from=49], Pad R [from=49]
section Resolution 53-72  : Beat A [to=65], Hat A [to=69], Perc A [to=65], Bass R [to=69], Chords R [to=69], Hook R [to=65], Contre [from=65], Pad R
```

Cycles d'accords par section :

- **Appel A** (1–8) : Fa – La m – Si♭ – Do, deux fois ; finit sur la dominante.
- **Réponse A** (9–16) : Fa – Fa – Si♭ – Fa, deux fois ; finit sur la tonique.
- **Appel B** (17–24) : Si♭ – Ré m – Mi♭ – Fa, deux fois (la sous-dominante comme centre : voyage harmonique par transposition) ; finit sur Fa, dominante de Si♭.
- **Réponse B** (25–36) : Fa – Fa – Si♭ – Fa, puis Ré m – Si♭ – Do – Do, puis Fa – Fa – Si♭ – (silence).
- **Fusion** (37–52) : deux mesures d'appel (Fa – La m), deux de réponse (Fa – Si♭ Do), trois fois ; puis le hoquet sur Fa – Si♭ Do, deux fois, la nappe dessous (Fa – Ré m – Si♭ – Fa).
- **Résolution** (53–72) : Fa – Ré m – Si♭ – Fa, cinq fois.

Coutures :

- 8 → 9 : le charley entre à la mesure 5 et passe la couture ; le Ré5 du lead tient jusqu'à la barre.
- 16 → 17 : tout se tait sur le temps 4 de la mesure 16 (hésitation) ; l'appel B part sur le 1.
- 24 → 25 : les accords s'arrêtent à 24.3, le Sol5 du lead tient seul jusqu'à la barre.
- 36 → 37 : mesure 36 sans batterie ni basse (la résolution attendue sur Fa est retirée) ; la cloche finit seule ; l'appel revient sur le Fa.
- 48 → 49 : la nappe entre en fondu (couloir de volume) sous le hoquet.
- 52 → 53 : la relance de batterie (Beat fill).
- 64 → 65 : la batterie sort ; la cloche prend la place du lead. 68 → 69 : la basse, les accords et le charley sortent ; nappe et cloche seules.

Événements uniques :

1. **16.4** : un temps de silence complet (une seule fois).
2. **24.3–24.4** : le Sol5 du lead seul, sans accords.
3. **Mesure 36** (structurel) : une mesure sans batterie ni basse, la cloche seule ; la cadence est retirée.
4. **49–52** (structurel, échange de rôles) : le hoquet, la basse et le lead ne font plus qu'une ligne.
5. **52** : la seule relance de batterie du morceau.
6. **65–72** : la cloche devient la dernière voix et finit sur le Do5 tenu au-dessus de l'accord de Fa.

Arc : pas de sommet par accumulation avant 53 ; la densité alterne (deux à quatre parties par section), puis la fusion resserre l'alternance (8 mesures, puis 2, puis la croche du hoquet), et la résolution est le seul moment où tout joue.

## Automation

```automation "Appel B cutoff" part="Hook B" param=cutoff curve=ease-in
17.1 64, 24.4 90 step, 25.1 64
```

Le passe-bas du lead s'ouvre pendant l'appel B (900 Hz à 1,8 kHz, une octave, sans baisse de volume) : lent puis rapide, la question se fait plus pressante ; il retombe d'un coup à 25, quand le lead s'est tu. Sur l'échelle de la fiche, 64 = 900 Hz, 90 = 1,8 kHz.

```automation "Appel R cutoff" part="Hook R" param=cutoff curve=ease-in
53.1 64, 60.4 90
```

Même ouverture sur les huit premières mesures de la résolution, tenue ensuite. Dans Faulk, ces deux blocs sont un seul couloir (Appel › Filter › Fréquence de coupure) avec un point à 900 Hz à la mesure 1.

```automation "Basse cutoff" part="Bass R" param=cutoff curve=smooth
25.1 50, 35.4 85 step, 37.1 50
```

Le passe-bas de la basse s'ouvre en S sur la réponse B (500 Hz à 1,4 kHz) : la réponse prend de l'assurance ; il retombe à 37. 50 = 500 Hz, 85 = 1,4 kHz.

```automation "Nappe volume" part="Pad R" param=volume curve=ease-in
49.1 40, 53.1 90 step, 65.1 90 smooth, 69.1 105
```

La nappe entre en fondu sous le hoquet (−24 dB à −12 dB, lent puis rapide), tient, puis monte de 4 dB (en S) quand elle reste seule avec la cloche. 40 = −24 dB, 90 = −12 dB, 105 = −8 dB.

```automation "Appel volume" part="Hook A" param=volume curve=step
1.1 82, 17.1 76, 37.1 86, 49.1 96
```

Ajouté après le premier rendu (contrôle du lead) : le volume du lead en paliers, plus bas là où il n'a que les accords avec lui (−12 dB sur l'appel A, −13,5 dB sur l'appel B dont les vélocités sont plus fortes, −11 dB sur les appels de la fusion), puis −8,5 dB dès le hoquet. 82 = −12 dB, 76 = −13,5 dB, 86 = −11 dB, 96 = −8,5 dB.

## Notes de finition

Sons (Faulk), chacun parti d'un preset d'usine de l'Oscillator puis tordu :

- **Appel** (lead) : Square Lead (carré) ; Filter passe-bas automatisé (900 Hz, 1,8 kHz) ; Reverb « Piece » (taille 40 %, amortissement 50 %, pré-délai 40 ms, mélange 20 %).
- **Accords G** et **Accords D** : Glass Pluck, forme d'onde changée en dent de scie (G) et en carré (D) ; Reverb « Piece », mélange 20 %. La piste D est une copie de la piste G (clips et placements compris), seule la forme d'onde change.
- **Cloche** (contre-chant) : Glass Pluck (sinus), tel quel ; Echo 1/8 pointé (retour 30 %, mélange 20 %) ; Reverb « Piece ».
- **Nappe** : Soft Pad (dent de scie), attaque 300 ms ; Bloom Ensemble (phase stéréo 150, tonalité 300 Hz, mélange 45 %) ; Reverb (taille 80 %, amortissement 70 %, mélange 45 %).
- **Basse** : Round Bass (triangle) ; Filter passe-bas automatisé (500 Hz, 1,4 kHz).
- **Batterie** : Drums d'usine. **Charley** : Drums sur sa piste, Swing (grille 1/16, 58 %) avant l'instrument. **Perc** : Drums sur sa piste.
- **Master** : Compressor (seuil −12 dB, ratio 2, compensation 10 dB), Ceiling −0,3 dB.

Mix: Batterie: −10 dB, C, avant (pas de Reverb), pas de largeur, 40–100 Hz et le claquement du clap
Mix: Basse: −6 dB, C, avant (pas de Reverb, Filter passe-bas 500 Hz à 1,4 kHz sur 25–35), pas de largeur, 40–250 Hz (Fa1 à Ré3)
Mix: Charley: −18 dB, L25 (sa piste Drums), milieu (pas de Reverb), pas de largeur, au-dessus de 5 kHz
Mix: Perc: −18 dB, R30 (sa piste Drums, à l'opposé du charley), milieu (pas de Reverb), pas de largeur, au-dessus de 5 kHz
Mix: Accords G: −9 dB (−14 au premier rendu), L45 (paire en miroir, dent de scie), milieu (Reverb « Piece » taille 0,4 amortissement 0,5 mélange 0,2), largeur par la paire, 200 Hz–3 kHz (La3 à Do5)
Mix: Accords D: −9 dB (−14 au premier rendu), R45 (paire en miroir, carré), milieu (Reverb « Piece » mélange 0,2), largeur par la paire, 200 Hz–3 kHz
Mix: Nappe: −12 dB (couloir : −24 dB à 49, −12 dB à 53, −8 dB à 69), C, arrière (Reverb taille 0,8 amortissement 0,7 mélange 0,45), Bloom ensemble stereo_phase 150 mélange 0,45 tonalité 300 Hz, 250 Hz–2 kHz (Do4 à Si♭4)
Mix: Cloche: −9 dB, L35, milieu (Echo 1/8 pointé retour 0,3 mélange 0,2 ; Reverb « Piece » mélange 0,2), pas de largeur, 400 Hz–1,5 kHz (La4 à Fa5)
Mix: Appel: −9 dB au fader, couloir de volume en paliers : −12 dB sur 1–16, −13,5 dB sur 17–36, −11 dB sur 37–48, −8,5 dB à partir de 49 (2,5 dB sous le fader de la basse), C, bord avant de la pièce (Reverb « Piece » taille 0,4 amortissement 0,5 mélange 0,2 pré-délai 0,04 ; Filter passe-bas 900 Hz à 1,8 kHz sur 17–24 et 53–60, une octave, sans baisse de volume), pas de largeur, 400 Hz–2 kHz (Sol4 à Si♭5)
Mono check: 1, 3 et 4 par lecture (grosse caisse, basse et lead à C ; Bloom seulement sur la nappe, tonalité 300 Hz, mélange 0,45 ; aucune piste à fond d'un côté, la paire d'accords à L45 / R45 garde 3 dB de chaque signal de l'autre côté) ; 2 par lecture pour la différence des signaux (dent de scie à gauche, carré à droite), l'oreille reste à faire : le carré se lit 1,7 dB plus fort que la dent de scie sur les appels (gauche −21,2, droite −19,5 dBFS RMS sur 1–8)
Lead check: Appel, filtre fermé, hoquet, mesures 49–52 : −15,5 dBFS RMS, −17,5 sans le lead : 2,1 dB ; début de l'ouverture, mesures 53–56 : −15,4, −17,0 sans : 1,6 dB ; fin de l'ouverture, mesures 59–60 : −15,7, −17,1 sans : 1,35 dB ; filtre ouvert, mesures 61–64 : −15,7, −17,0 sans : 1,25 dB (ouverture bornée à une octave, 900 Hz à 1,8 kHz, sans baisse de volume). Sections d'appel, où la forme laisse le lead avec les seuls accords : mesures 1–8 : −20,2, −23,7 sans : 3,5 dB ; mesures 17–20 : −20,0, −23,8 sans : 3,8 dB ; mesures 23–24 (fin de l'ouverture) : −21,0, −24,4 sans : 3,4 dB ; appels de la fusion (37–38, 41–42, 45–46) : −20,3, −23,7 sans : 3,4 dB (le bord de la fourchette, gardé parce que le lead y est l'un des deux seuls interlocuteurs). Trois tours : au premier (lead à −9 dB partout, accords à −14 dB) les appels se lisaient 9,5 à 11,1 dB ; au deuxième (accords à −11 dB, lead à −11 dB sur 1–48) 4,7 à 6,9 dB ; au troisième, les chiffres ci-dessus. Effet de bord : le couloir de volume efface le « plus fort » de l'appel B (−20,3 dBFS RMS contre −20,2 pour l'appel A) ; il reste plus haut et plus ouvert.

Humanisation : le Swing du charley (58 %) ; rien d'autre, les notes sont droites.

Laissé à l'oreille : le niveau des deux charleys, la couleur du lead, l'équilibre de la paire d'accords (le carré de droite se lit plus fort), le niveau des appels (−20 dBFS RMS) face aux réponses (−18,7).

Version suivante : une caisse claire fantôme dans la réponse B ; le hoquet étendu à quatre voix (lead, basse, cloche, accords).

## Contrôle

`python sheet_tool.py check fiche-ricochet.md` :

```
[drums] 'Beat A'  bars=1 grid=16 notes=4

[drums] 'Hat A'  bars=1 grid=16 notes=10
  NOTE   no kick in this pattern: fine if another part carries the pulse

[drums] 'Perc A'  bars=1 grid=16 notes=4
  NOTE   no kick in this pattern: fine if another part carries the pulse

[notes] 'Bass R'  bars=4 grid=16 notes=20
  OK     all 20 notes are in F major
  INFO   contour: range 17 semitones, highest note occurs 1x, steps 1 / leaps 14, up 64 / down 64 semitones, 5.0 notes per bar

[notes] 'Chords A'  bars=4 grid=8 notes=36
  OK     all 36 notes are in F major

[notes] 'Hook A'  bars=4 grid=8 notes=16
  OK     all 16 notes are in F major
  INFO   contour: range 10 semitones, highest note occurs 1x, steps 8 / leaps 7, up 22 / down 17 semitones, 4.0 notes per bar

[notes] 'Hook B'  bars=4 grid=8 notes=16
  OK     all 16 notes are in Bb major
  INFO   contour: range 10 semitones, highest note occurs 1x, steps 8 / leaps 7, up 22 / down 17 semitones, 4.0 notes per bar

[notes] 'Chords B'  bars=4 grid=8 notes=36
  OK     all 36 notes are in Bb major

[notes] 'Bass T'  bars=4 grid=16 notes=22
  OK     all 22 notes are in F major
  INFO   contour: range 17 semitones, highest note occurs 1x, steps 1 / leaps 16, up 78 / down 73 semitones, 5.5 notes per bar

[notes] 'Contre'  bars=4 grid=8 notes=8
  OK     all 8 notes are in F major
  INFO   contour: range 8 semitones, highest note occurs 1x, steps 2 / leaps 5, up 12 / down 12 semitones, 2.0 notes per bar

[notes] 'Bass M'  bars=2 grid=16 notes=11
  OK     all 11 notes are in F major
  INFO   contour: range 12 semitones, highest note occurs 1x, steps 2 / leaps 5, up 25 / down 14 semitones, 5.5 notes per bar

[notes] 'Hocket B'  bars=2 grid=8 notes=8
  OK     all 8 notes are in F major
  INFO   contour: range 12 semitones, highest note occurs 1x, steps 2 / leaps 5, up 23 / down 12 semitones, 4.0 notes per bar

[notes] 'Hocket L'  bars=2 grid=8 notes=8
  OK     all 8 notes are in F major
  INFO   contour: range 10 semitones, highest note occurs 1x, steps 4 / leaps 3, up 13 / down 3 semitones, 4.0 notes per bar

[notes] 'Chords R'  bars=4 grid=8 notes=36
  OK     all 36 notes are in F major

[notes] 'Hook R'  bars=4 grid=8 notes=16
  OK     all 16 notes are in F major
  INFO   contour: range 12 semitones, highest note occurs 1x, steps 8 / leaps 6, up 15 / down 19 semitones, 4.0 notes per bar

[notes] 'Pad R'  bars=4 grid=4 notes=12
  OK     all 12 notes are in F major

[drums] 'Beat fill'  bars=1 grid=16 notes=10

[arrangement] tempo=140
  AppelA         bars   1-8   ( 8) 3 parts
                 edits: Hat A [from=5]
  ReponseA       bars   9-16  ( 8) 4 parts
                 edits: Beat A [to=16.4]; Hat A [to=16.4]; Perc A [from=13 to=16.4]
  AppelB         bars  17-24  ( 8) 4 parts
                 edits: Chords B [to=24.3]; Perc A [from=21]
  ReponseB       bars  25-36  (12) 6 parts
                 edits: Beat A [mute=36]; Hat A [mute=36]; Perc A [mute=36]; Bass R [mute=29-32,36]; Bass T [mute=25-28,33-36]; Contre [from=29]
  Fusion         bars  37-52  (16) 10 parts
                 edits: Chords A [mute=39-40,43-44,47-52]; Hook A [mute=39-40,43-44,47-52]; Beat A [mute=37-38,41-42,45-46,52]; Beat fill [from=52]; Perc A [mute=37-38,41-42,45-46]; Bass M [mute=37-38,41-42,45-46,49-52]; Hocket L [from=49]; Hocket B [from=49]; Pad R [from=49]
  Resolution     bars  53-72  (20) 8 parts
                 edits: Beat A [to=65]; Hat A [to=69]; Perc A [to=65]; Bass R [to=69]; Chords R [to=69]; Hook R [to=65]; Contre [from=65]
  total 72 bars

[automation] 'Appel B cutoff'  part='Hook B' cc=74 (cutoff) curve=ease-in points=3

[automation] 'Appel R cutoff'  part='Hook R' cc=74 (cutoff) curve=ease-in points=2

[automation] 'Basse cutoff'  part='Bass R' cc=74 (cutoff) curve=smooth points=3

[automation] 'Nappe volume'  part='Pad R' cc=7 (volume) curve=ease-in points=4

[automation] 'Appel volume'  part='Hook A' cc=7 (volume) curve=step points=4

RESULT ok
```

Notes du projet Faulk relues contre la fiche (`check_notes.py`) : 13 clips mélodiques sur 13 identiques, mesure par mesure (hauteurs, positions, longueurs).
