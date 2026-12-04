# Lanterne

## Brief et contraintes

Instrumental électronique sombre et chaud, nocturne, 118 bpm, **Fa mineur** (dorien dans la boucle, puis une boucle à couleur empruntée), 64 mesures (2 min 10). Le titre : une lanterne qu'on porte dans le noir, la même flamme tout le long, qui s'éteint une fois et se rallume d'une autre couleur.

Form: F6 Boucle avec une interruption

Profil : morzak

Profil de style : **morzak** (demandé par le brief).

- **Tempo** : 118 bpm, 4/4, la famille « groove médian » du profil (112–123), lue telle quelle (pas de demi-temps).
- **Tonalité** : Fa mineur, la tonalité maison du profil. Boucle A en dorien (Fa m7 – Si♭ majeur, le IV majeur dorien) ; boucle B avec la tonique qui passe de majeur à mineur dans le cycle (Fa – Fa m – Ré♭ – Mi♭).
- **Palette par rôles** (six pistes, six rôles) : pouls = batterie (grosse caisse, clap) ; un charley discret sur sa piste, présent du début à la fin ; basse = mono, dent de scie derrière un passe-bas ; arpège = dent de scie pincée, figure de trois notes ; harmonie = nappe douce ; lead = le chant, un carré adouci.
- **Longueur** : 64 mesures (256 temps, 2 min 10 à 118 bpm). Le profil va de 3 min 30 à 7 min : court, assumé (la carte de F6 tient en 64 mesures).
- **Forme** : F6. Le brief écarte F7, F1, F3 et F8 (les quatre dernières fiches) ; les cinq dernières : F7, F1, F3, F8, F10, aucune F0, et le brief ne dit rien d'une échelle : F0 écartée. Le profil nomme F3 (écartée), F6 et F12 : F12 a servi au passage morzak du 26 novembre, F6 à celui du 23 ; F6 est la plus ancienne des deux et la plus proche du « plateau » du profil. Carte de `forms.md` telle quelle : boucle 1–28, rupture 29–32, retour ré-harmonisé 33–60, arrêt en pleine phrase 61–64.

Trois contraintes (deux gestes du profil, une de moi) :

1. *(profil, « Où va le style » 1)* **Deux cycles qui alternent par section sur un groove constant** : la boucle A (Fa m7 – Si♭) tient 1–28, la boucle B (Fa – Fa m – Ré♭ – Mi♭) tient 33–64 ; la batterie et le charley ne changent pas d'un cycle à l'autre.
2. *(profil, « Gestes à essayer » 8)* **Le cycle reste, le timbre bouge** : de 1 à 28 aucune note ne change sauf le chant ; ce sont les couloirs (coupure et résonance de l'arpège, coupure de la basse, coupure du chant, volume du charley) qui font monter la boucle.
3. *(moi)* **Une seule interruption, et rien d'autre ne coupe** : pas de relance de batterie, pas de mesure vide ailleurs ; la boucle est coupée une fois, au milieu de la mesure 28.

Signature du profil : la bascule de tierce. La boucle B s'ouvre sur **Fa majeur**, qui retombe en Fa mineur à la mesure suivante ; on l'entend pour la première fois à la mesure 33, au retour de la boucle, et le chant la dit à 37–38 (La4, puis La♭4, la même cellule). Écart : le geste 2 du profil en ferait un événement unique ; ici elle revient à chaque tour de la boucle B (c'est la couleur empruntée du geste « deux cycles »).

Ce que je garde du profil : mineur modal, IV majeur dorien, cycles courts (deux puis quatre accords), basse dominante, six rôles, charley discret du début à la fin (geste 1), arpège et chant qui se répondent, chant qui se développe (énoncé, varié, étendu, coupé), couloirs d'automation. Ce que je plie : la longueur (2 min 10) ; la fin (le geste 3 demande une fin qui prend son temps : les parties sortent de 53 à 60, mais F6 s'arrête en pleine phrase à 64.3). Ce que je laisse : le balancement des contretemps, la grille riche du dernier sommet.

## Catalogue d'attributs (profil morzak, adapté)

- **Tempo** : 118 bpm, groove médian.
- **Mode et harmonie** : Fa mineur ; deux cycles, deux accords puis quatre, une ou deux mesures par accord ; IV majeur dorien (Si♭) ; ♭VI et ♭VII (Ré♭, Mi♭) ; la tonique entendue majeure puis mineure.
- **Son** : une voix pincée pour l'arpège, un carré adouci pour le chant, une basse mono, une boîte à rythmes, six rôles, peu de réverbération en bas.
- **Rythme** : doubles croches droites ; densité modérée ; pas de relance.
- **Mélodie** : un arpège en cascade (figure de trois notes sur une mesure à quatre temps), un chant qui porte l'émotion et se développe.
- **Forme** : le plateau du profil (tout est là dans les dix premières secondes), une interruption, un retour.
- **Mix** : la basse domine ; peu de présence ; master peu compressé.

## Boucle de départ

Le pouls d'abord, puis la basse (c'est elle qui porte le style), puis l'arpège.

```pattern drums "Beat A" bars=1 grid=16
Kick  |x...x...x...x...|
Clap  |....x.......x...|
```

Quatre temps, le clap sur 2 et 4. Rien d'autre : la densité reste modérée.

```pattern drums "Hat A" bars=1 grid=16
CHat  |..x...x...x...x.|
```

Le charley à contretemps, sur sa propre piste, discret et présent du début à la fin (l'élément à 3–8 kHz du profil).

```pattern notes "Bass A" bars=4 grid=16 octave=1 key="F dorian" role=bass
F1 . . F1 . . F1 . . . F2 . . . Eb2 . | F1 . . F1 . . F1 . . . C2 . Eb2 . F2 . | Bb1 . . Bb1 . . Bb1 . . . Bb2 . . . F2 . | Bb1 . . Bb1 . . Bb1 . . . D2 . F2 . D2 . |
```

Fa pendant deux mesures, Si♭ pendant deux : la fondamentale en figure 3 + 3 + 2, puis l'octave et la septième ; le Ré de la mesure 4 dit le IV majeur.

```pattern notes "Arp A" bars=4 grid=16 octave=4 key="F dorian" role=arp
C5 Ab4 F4 C5 Ab4 F4 C5 Ab4 F4 C5 Ab4 F4 C5 Ab4 F4 Eb5 | C5 Ab4 F4 C5 Ab4 F4 C5 Ab4 F4 C5 Ab4 F4 Eb5 C5 Ab4 F4 | D5 Bb4 F4 D5 Bb4 F4 D5 Bb4 F4 D5 Bb4 F4 D5 Bb4 F4 F5 | D5 Bb4 F4 D5 Bb4 F4 D5 Bb4 F4 D5 Bb4 F4 F5 D5 Bb4 F4 |
```

Une figure de trois notes qui descend, en doubles croches : elle se décale contre la mesure (trois contre quatre) et se recale par une note haute en fin de mesure. La note la plus haute répétée est voulue (c'est un arpège).

```pattern notes "Pad A" bars=4 grid=4 octave=3 key="F dorian" role=pad
Ab3+C4+Eb4 - - - | - - - - | Bb3+D4+F4 - - - | - - - - |
```

La nappe tient chaque accord deux mesures, sans la fondamentale (elle est à la basse).

```pattern notes "Chant A" bars=4 grid=8 octave=4 key="F dorian" role=lead
C5 - . Ab4 . G4 F4 . | . . Ab4 . C5 - Eb5 - | D5 - - . F5 . D5 . | C5 . Bb4 . D5 - - - |
```

Le chant, énoncé : il part de la quinte, monte jusqu'au Fa5 (un seul sommet, mesure 3) et finit en l'air sur le Ré5, la tierce majeure de Si♭.

## Variations

Générations, une chose changée à chaque fois :

1. **Chant A2** (mélodie) : le chant varié pour 17–28, le sommet monté au Sol5, la fin qui redescend sur le Si♭.

```pattern notes "Chant A2" bars=4 grid=8 octave=4 key="F dorian" role=lead
C5 - . Ab4 . G4 F4 G4 | Ab4 . C5 . Eb5 - F5 . | G5 - F5 . D5 . F5 . | D5 . C5 . Bb4 - - - |
```

2. **Pad R** (harmonie, son) : l'accord de la rupture, Ré♭ majeur 7, tenu quatre mesures, seul.

```pattern notes "Pad R" bars=4 grid=4 octave=3 key="F minor" role=pad
Db3+Ab3+C4+F4 - - - | - - - - | - - - - | - - - - |
```

3. **Chant R** (rythme) : quatre notes longues au-dessus de l'accord tenu, sans pouls : la phrase « hors du temps » de la rupture.

```pattern notes "Chant R" bars=4 grid=4 octave=5 key="F minor" role=lead
F5 - - - | Eb5 - - - | C5 - - Ab4 | C5 - - - |
```

4. **Bass B** (harmonie) : la boucle ré-harmonisée, Fa – Fa m – Ré♭ – Mi♭. Le La bécarre de la mesure 1 sort de Fa mineur : c'est la bascule de tierce, voulue.

```pattern notes "Bass B" bars=4 grid=16 octave=1
F1 . . F1 . . F1 . . . A1 . . . C2 . | F1 . . F1 . . F1 . . . Ab1 . . . C2 . | Db2 . . Db2 . . Db2 . . . Ab1 . . . Db2 . | Eb2 . . Eb2 . . Eb2 . . . Bb1 . Eb2 . G2 . |
```

5. **Arp B** (harmonie) : la même figure sur les quatre accords ; la mesure 1 a le La bécarre, la mesure 2 le La♭.

```pattern notes "Arp B" bars=4 grid=16 octave=4
C5 A4 F4 C5 A4 F4 C5 A4 F4 C5 A4 F4 C5 A4 F4 F5 | C5 Ab4 F4 C5 Ab4 F4 C5 Ab4 F4 C5 Ab4 F4 Eb5 C5 Ab4 F4 | Db5 Ab4 F4 Db5 Ab4 F4 Db5 Ab4 F4 Db5 Ab4 F4 Db5 Ab4 F4 F5 | Eb5 Bb4 G4 Eb5 Bb4 G4 Eb5 Bb4 G4 Eb5 Bb4 G4 G5 Eb5 Bb4 G4 |
```

6. **Arp B haut** (registre) : Arp B une octave plus haut, pour 45–60. Dans Faulk : une copie du clip et `+12` dans Hauteur, aucune note réécrite.

```pattern notes "Arp B haut" bars=4 grid=16 octave=5
C6 A5 F5 C6 A5 F5 C6 A5 F5 C6 A5 F5 C6 A5 F5 F6 | C6 Ab5 F5 C6 Ab5 F5 C6 Ab5 F5 C6 Ab5 F5 Eb6 C6 Ab5 F5 | Db6 Ab5 F5 Db6 Ab5 F5 Db6 Ab5 F5 Db6 Ab5 F5 Db6 Ab5 F5 F6 | Eb6 Bb5 G5 Eb6 Bb5 G5 Eb6 Bb5 G5 Eb6 Bb5 G5 G6 Eb6 Bb5 G5 |
```

7. **Pad B** (harmonie) : la nappe de la boucle B, un accord par mesure ; la voix du milieu ne bouge pas, celle du bas dit la bascule (La3, puis La♭3).

```pattern notes "Pad B" bars=4 grid=4 octave=3
A3+C4+F4 - - - | Ab3+C4+F4 - - - | Ab3+Db4+F4 - - - | G3+Bb3+Eb4 - - - |
```

8. **Chant B** (forme) : le chant étendu sur huit mesures. La cellule de la mesure 1 (La4, Do5) revient à la mesure 2 avec le La♭ : le chant dit la bascule. Sommet unique, La♭5, mesure 6.

```pattern notes "Chant B" bars=8 grid=8 octave=4 role=lead
A4 - C5 . A4 . F4 . | Ab4 - C5 . Ab4 . F4 . | F4 . Ab4 . Db5 - C5 . | Bb4 - G4 . Bb4 . Eb5 - | F5 - . C5 . A4 C5 . | Ab5 - G5 . F5 . Eb5 . | F5 - Db5 . Ab4 . C5 . | Bb4 - - . G4 . Bb4 . |
```

Procédé de structure (« Progressing ») : la décision sur le silence. La boucle est coupée au milieu de la mesure 28 (28.3), deux temps de vide, puis quatre mesures sans pouls.

## Arrangement

Form: F6 Boucle avec une interruption

```arrangement tempo=118
section BoucleI      1-8   : Beat A, Hat A, Bass A, Arp A, Pad A
section BoucleII     9-16  : Beat A, Hat A, Bass A, Arp A, Pad A, Chant A
section BoucleIII   17-28  : Beat A [to=28.3], Hat A [to=28.3], Bass A [to=28.3], Arp A [to=28.3], Pad A [to=28.3], Chant A2 [to=28.3]
section Rupture     29-32  : Pad R, Chant R
section RetourNu    33-36  : Beat A, Hat A, Bass B, Arp B, Pad B
section RetourI     37-44  : Beat A, Hat A, Bass B, Arp B, Pad B, Chant B
section RetourII    45-60  : Beat A [to=57], Hat A, Bass B, Arp B haut, Pad B, Chant B
section Arret       61-64  : Hat A [to=64.3], Arp B haut [to=64.3], Pad B [to=64.3], Chant B [to=64.3]
```

Cycles d'accords par section :

- **Boucle I, II, III** (1–28) : Fa m7 – Fa m7 – Si♭ – Si♭ (i – IV dorien), sept fois ; le septième tour est coupé à 28.3.
- **Rupture** (29–32) : Ré♭ maj7 tenu (♭VI), sans basse.
- **Retour nu, Retour I, Retour II, Arrêt** (33–64) : Fa – Fa m – Ré♭ – Mi♭ (I, i, ♭VI, ♭VII), huit fois ; le dernier tour s'arrête à 64.3, sur Mi♭.

Coutures :

- 8 → 9 : rien ne change que l'entrée du chant ; le couloir du charley finit sa montée à 8.4.
- 16 → 17 : le chant passe à sa variante ; les ouvertures de filtre (arpège, basse, chant) partent de 17.
- 28 → 29 : **la coupure**. Tout s'arrête à 28.3 ; deux temps où il ne reste que la queue de la réverbération ; l'accord de Ré♭ arrive seul à 29 (anticipation par le vide).
- 32 → 33 : la boucle revient d'un coup, sans le chant (hésitation : le chant attend 37) ; les filtres repartent de plus bas.
- 44 → 45 : l'arpège monte d'une octave ; le filtre du chant recommence à s'ouvrir.
- 56 → 57 : la batterie sort, le charley reste. 60 → 61 : la basse sort.
- 64 : arrêt à 64.3, en pleine phrase du chant (le Si♭ tenu n'a pas sa suite).

Événements uniques :

1. **28.3** (structurel) : la boucle coupée au milieu de la mesure, deux temps de vide.
2. **29–32** (structurel) : la rupture, un accord tenu et quatre notes longues, sans pouls.
3. **33** : Fa majeur, la bascule de tierce entendue pour la première fois (arpège, nappe, basse).
4. **37–38** : le chant dit la bascule (La4, puis La♭4).
5. **45** : l'arpège une octave plus haut.
6. **64.3** : l'arrêt en pleine phrase.

Arc : un plateau (tout est là à la mesure 1, le chant à 9), monté par le timbre jusqu'à 28 ; le vide ; un second plateau plus haut par le registre et l'harmonie, le moment le plus dense à 45–52 (70 à 81 % du morceau) ; puis les parties sortent et la phrase est coupée.

## Automation

```automation "Arp cutoff" part="Arp A" param=cutoff curve=ease-in
1.1 30, 28.2 100 step, 33.1 60 smooth, 52.4 110 linear, 60.4 70
```

Le passe-bas de l'arpège : 400 Hz à 3 kHz sur toute la première boucle, lent puis rapide (la montée se sent surtout à la fin) ; il repart de 1 kHz au retour, monte en S jusqu'à 4 kHz à 52, puis redescend à 1,5 kHz pendant la sortie. 30 = 400 Hz, 60 = 1 kHz, 70 = 1,5 kHz, 100 = 3 kHz, 110 = 4 kHz.

```automation "Arp resonance" part="Arp A" param=resonance curve=ease-in
17.1 25, 28.2 60 step, 33.1 25
```

La résonance de ce filtre : 20 % à 50 % sur 17–28, pour que la fin de la boucle siffle un peu avant la coupure ; retour à 20 %. 25 = 20 %, 60 = 50 %.

```automation "Basse cutoff" part="Bass A" param=cutoff curve=smooth
1.1 35, 17.1 60 linear, 28.2 80 step, 33.1 60
```

Le passe-bas de la basse : 250 Hz à 500 Hz en S sur 1–16, puis jusqu'à 900 Hz à 28 ; 500 Hz au retour. 35 = 250 Hz, 60 = 500 Hz, 80 = 900 Hz.

```automation "Chant cutoff" part="Chant A2" param=cutoff curve=ease-in
17.1 64, 28.2 90 step, 29.1 64 step, 45.1 64, 52.4 90
```

Le passe-bas du chant : 900 Hz à 1,8 kHz (une octave, sans baisse de volume) sur 17–28, refermé pour la rupture, rouvert sur 45–52 et tenu. 64 = 900 Hz, 90 = 1,8 kHz.

```automation "Nappe volume" part="Pad A" param=volume curve=step
1.1 90, 29.1 105, 33.1 90, 61.1 100
```

Le volume de la nappe en paliers : −12 dB, −8 dB quand elle porte seule la rupture, −12 dB au retour, −9,5 dB pour l'arrêt. 90 = −12 dB, 100 = −9,5 dB, 105 = −8 dB.

```automation "Charley volume" part="Hat A" param=volume curve=ease-in
1.1 60, 8.4 80
```

Le charley monte de −24 dB à −18 dB sur les huit premières mesures. 60 = −24 dB, 80 = −18 dB.

```automation "Chant volume" part="Chant A" param=volume curve=step
1.1 96, 29.1 84, 33.1 96
```

Ajouté après le premier rendu (contrôle du lead) : le volume du chant en paliers, −9 dB partout, −13 dB sur la rupture où il n'a que la nappe avec lui. 96 = −9 dB, 84 = −13 dB.

## Notes de finition

Sons (Faulk), chacun parti d'un preset d'usine de l'Oscillator puis tordu :

- **Basse** : Round Bass, forme d'onde changée en dent de scie ; Filter passe-bas automatisé (250 Hz à 900 Hz).
- **Arp** : Glass Pluck, forme d'onde changée en dent de scie ; Filter passe-bas automatisé (400 Hz à 4 kHz), résonance automatisée ; Echo 1/8 pointé (retour 30 %, mélange 20 %) ; Reverb « Piece » (taille 40 %, amortissement 50 %, mélange 20 %).
- **Nappe** : Soft Pad, attaque 300 ms ; Bloom Ensemble (phase stéréo 150, tonalité 300 Hz, mélange 45 %) ; Reverb (taille 80 %, amortissement 70 %, mélange 45 %).
- **Chant** (lead) : Square Lead ; Filter passe-bas automatisé (900 Hz à 1,8 kHz) ; Reverb « Piece » (pré-délai 40 ms, mélange 20 %).
- **Batterie** : Drums d'usine. **Charley** : Drums sur sa piste.
- **Master** : Compressor (seuil −12 dB, ratio 2, compensation 10 dB), Ceiling −0,3 dB.

Mix: Batterie: −10 dB, C, avant (pas de Reverb), pas de largeur, 40–100 Hz et le claquement du clap
Mix: Basse: −6 dB, C, avant (pas de Reverb, Filter passe-bas 250 Hz à 900 Hz), pas de largeur, 40–250 Hz (Fa1 à Si♭2)
Mix: Charley: −18 dB (couloir : −24 dB à 1, −18 dB à 8.4), L25 (sa piste Drums), milieu (pas de Reverb), pas de largeur, au-dessus de 5 kHz
Mix: Arp: −13 dB, R20 (à l'opposé du charley ; R35 au premier rendu, ramené après lecture de la balance), milieu (Echo 1/8 pointé retour 0,3 mélange 0,2 ; Reverb « Piece » taille 0,4 amortissement 0,5 mélange 0,2 ; Filter passe-bas 400 Hz à 4 kHz), pas de largeur, 350 Hz–4 kHz (Fa4 à Sol6)
Mix: Nappe: −12 dB (couloir en paliers : −8 dB sur 29–32, −9,5 dB à 61), L25 (C au premier rendu : sa Reverb sort 3,7 dB plus fort à droite sur un accord tenu, le pan compense), arrière (Reverb taille 0,8 amortissement 0,7 mélange 0,45), Bloom ensemble stereo_phase 150 mélange 0,45 tonalité 300 Hz, 200 Hz–2 kHz (Ré♭3 à Fa4)
Mix: Chant: −9 dB par un couloir de volume en paliers (3 dB sous le fader de la basse ; −10 dB au premier rendu ; −13 dB sur la rupture 29–32), C, bord avant de la pièce (Reverb « Piece » taille 0,4 amortissement 0,5 mélange 0,2 pré-délai 0,04 ; Filter passe-bas 900 Hz à 1,8 kHz sur 17–28 et 45–52, une octave, sans baisse de volume), pas de largeur, 350 Hz–2 kHz (Fa4 à La♭5)
Mono check: 1, 3 et 4 par lecture (grosse caisse, basse et chant à C ; Bloom seulement sur la nappe, tonalité 300 Hz, mélange 0,45 ; aucune piste à fond d'un côté) ; 2 sans objet (pas de paire en miroir). Balance lue sur le rendu : gauche −15,96, droite −15,75 dBFS RMS sur tout le morceau (droite 0,2 dB plus forte) ; sections denses 0,0 à 0,3 dB ; rupture 0,7 dB, arrêt 0,7 dB à droite (1,1 et 1,2 dB avant de ramener l'arpège à R20 et la nappe à L25) ; l'oreille reste à faire
Lead check: Chant, filtre fermé, mesures 9–16 : −15,0 dBFS RMS, −16,3 sans le lead : 1,4 dB ; début de l'ouverture, mesures 17–20 : −14,7, −16,4 sans : 1,7 dB ; fin de la première ouverture, mesures 25–27 : −14,9, −16,3 sans : 1,35 dB ; filtre fermé au retour, mesures 37–44 : −15,0, −16,4 sans : 1,3 dB ; fin de la seconde ouverture, mesures 49–52 : −15,2, −16,5 sans : 1,3 dB ; filtre tenu ouvert, mesures 53–56 : −15,4, −16,5 sans : 1,1 dB (ouvertures bornées à une octave, 900 Hz à 1,8 kHz, sans baisse de volume). Là où la forme laisse le chant presque seul : rupture, mesures 29–32 (avec la nappe seule) : −19,1, −22,1 sans : 3,0 dB (le bord de la fourchette, tenu par le palier à −13 dB) ; arrêt, mesures 61–63 (nappe, arpège, charley) : −18,0, −20,8 sans : 2,8 dB. Trois tours : au premier (chant à −10 dB partout) 1,05 à 1,4 dB dans les sections denses, 0,9 dB filtre ouvert (enterré), 4,6 dB sur la rupture ; au deuxième (couloir à −9 / −13 dB) les chiffres ci-dessus à 0,05 dB près ; le troisième ne change que les pans. Le panneau « Niveau » de Faulk, sur les mesures 1–64 : −15,7 dBFS RMS, −16,9 chant coupé, écart 1,2 dB ; les deux exports sur les mêmes mesures : −15,72, −16,95, écart 1,23 dB.

Humanisation : aucune, les notes sont droites (le balancement du profil est laissé de côté).

Laissé à l'oreille : la couleur du chant, le niveau du charley, la résonance de l'arpège en fin de boucle, la nappe décalée à gauche pour compenser sa réverbération.

Master mesuré : crête −0,3 dBFS, −15,85 dBFS RMS, facteur de crête 15,6 dB (le profil : 11 à 16 dB). RMS par section : boucle I −16,5 ; boucle II −15,0 ; boucle III −14,7 ; rupture −19,1 ; retour nu −16,2 ; retour I −15,0 ; retour II −15,2 puis −15,4 ; sortie 57–60 −16,6 ; arrêt −18,4 dBFS.

Version suivante : la grille riche du profil pour 45–60 ; le balancement sur le charley et la basse ; une rupture en mesure libre.

## Contrôle

`python sheet_tool.py check fiche-lanterne.md` :

```
[drums] 'Beat A'  bars=1 grid=16 notes=6

[drums] 'Hat A'  bars=1 grid=16 notes=4
  NOTE   no kick in this pattern: fine if another part carries the pulse

[notes] 'Bass A'  bars=4 grid=16 notes=22
  OK     all 22 notes are in F dorian
  INFO   contour: range 17 semitones, highest note occurs 1x, steps 2 / leaps 11, up 43 / down 34 semitones, 5.5 notes per bar

[notes] 'Arp A'  bars=4 grid=16 notes=64
  OK     all 64 notes are in F dorian
  INFO   contour: range 12 semitones, highest note occurs 2x, steps 0 / leaps 63, up 165 / down 172 semitones, 16.0 notes per bar
  INFO   contour: all steps or all leaps; strong lines balance the two

[notes] 'Pad A'  bars=4 grid=4 notes=6
  OK     all 6 notes are in F dorian

[notes] 'Chant A'  bars=4 grid=8 notes=13
  OK     all 13 notes are in F dorian
  INFO   contour: range 12 semitones, highest note occurs 1x, steps 5 / leaps 7, up 17 / down 15 semitones, 3.2 notes per bar

[notes] 'Chant A2'  bars=4 grid=8 notes=16
  OK     all 16 notes are in F dorian
  INFO   contour: range 14 semitones, highest note occurs 1x, steps 9 / leaps 6, up 17 / down 19 semitones, 4.0 notes per bar

[notes] 'Pad R'  bars=4 grid=4 notes=4
  OK     all 4 notes are in F minor

[notes] 'Chant R'  bars=4 grid=4 notes=5
  OK     all 5 notes are in F minor
  INFO   contour: range 9 semitones, highest note occurs 1x, steps 1 / leaps 3, up 4 / down 9 semitones, 1.2 notes per bar

[notes] 'Bass B'  bars=4 grid=16 notes=21
  INFO   contour: range 14 semitones, highest note occurs 1x, steps 2 / leaps 10, up 31 / down 17 semitones, 5.2 notes per bar

[notes] 'Arp B'  bars=4 grid=16 notes=64
  INFO   contour: range 14 semitones, highest note occurs 1x, steps 1 / leaps 62, up 159 / down 164 semitones, 16.0 notes per bar

[notes] 'Arp B haut'  bars=4 grid=16 notes=64
  INFO   contour: range 14 semitones, highest note occurs 1x, steps 1 / leaps 62, up 159 / down 164 semitones, 16.0 notes per bar

[notes] 'Pad B'  bars=4 grid=4 notes=12

[notes] 'Chant B'  bars=8 grid=8 notes=31
  INFO   contour: range 15 semitones, highest note occurs 1x, steps 8 / leaps 21, up 48 / down 47 semitones, 3.9 notes per bar

[arrangement] tempo=118
  BoucleI        bars   1-8   ( 8) 5 parts
  BoucleII       bars   9-16  ( 8) 6 parts
  BoucleIII      bars  17-28  (12) 6 parts
                 edits: Beat A [to=28.3]; Hat A [to=28.3]; Bass A [to=28.3]; Arp A [to=28.3]; Pad A [to=28.3]; Chant A2 [to=28.3]
  Rupture        bars  29-32  ( 4) 2 parts
  RetourNu       bars  33-36  ( 4) 5 parts
  RetourI        bars  37-44  ( 8) 6 parts
  RetourII       bars  45-60  (16) 6 parts
                 edits: Beat A [to=57]
  Arret          bars  61-64  ( 4) 4 parts
                 edits: Hat A [to=64.3]; Arp B haut [to=64.3]; Pad B [to=64.3]; Chant B [to=64.3]
  total 64 bars

[automation] 'Arp cutoff'  part='Arp A' cc=74 (cutoff) curve=ease-in points=5

[automation] 'Arp resonance'  part='Arp A' cc=71 (resonance) curve=ease-in points=3

[automation] 'Basse cutoff'  part='Bass A' cc=74 (cutoff) curve=smooth points=4

[automation] 'Chant cutoff'  part='Chant A2' cc=74 (cutoff) curve=ease-in points=5

[automation] 'Nappe volume'  part='Pad A' cc=7 (volume) curve=step points=4

[automation] 'Charley volume'  part='Hat A' cc=7 (volume) curve=ease-in points=2
  NOTE   target is a drum pattern: the CC goes to MIDI channel 10

RESULT ok
```

Notes du projet Faulk relues contre la fiche (`check_notes.py`) : 12 clips mélodiques sur 12 identiques, mesure par mesure (hauteurs, positions, longueurs) ; les deux clips de batterie relus dans `notes.tsv` (Beat A 6 notes, Hat A 4).
