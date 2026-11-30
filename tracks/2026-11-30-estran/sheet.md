# Estran

## Brief et contraintes

Instrumental électronique mélodique dont l'harmonie voyage, 108 bpm, **La mineur** puis **Si mineur**, 80 mesures (2 min 58). Le titre : l'estran, la bande que la mer couvre puis découvre. Le morceau s'ouvre à marée haute (tout est là dès la première mesure), se retire, revient par un autre chemin, monte d'un ton, puis se retire pour de bon.

Form: F1 Arc inversé (ouverture à froid sur le sommet)

Profil : drifting-cycles

- **Tempo** : 108 bpm, la lecture « médiane » du profil (100–112), prise telle quelle (pas de demi-temps, sauf la batterie de 25–40 et 57–64). 4/4.
- **Tonalité** : La mineur naturel (1–48, avec une visite du relatif, Do majeur, sur 41–48) ; Si mineur naturel à partir de 49 (hausse d'un ton).
- **Palette par rôles** (sept pistes, cinq rôles) : pouls = batterie (grosse caisse, clap) et un charley balancé sur sa propre piste ; basse = sub rond qui peut tenir une pédale ; harmonie = nappe chaude et large, qui pompe sous la batterie ; couche pincée = arpège et contre-chant ; lead = accroche carrée adoucie (le lead du morceau) et une voix sinus (la phrase longue du dernier tiers, puis l'accroche seule).
- **Longueur** : 80 mesures (320 temps, 2 min 58 à 108 bpm).
- **Forme** : F1, la carte de `forms.md` telle quelle (sommet 1–16, dénudé 17–24, repousse 25–40, second sommet 41–56, dissolution 57–72, dernière voix 73–80). Les deux fiches précédentes sont F3 (« Crue ») et F8 (« Détour ») : exclues. Les cinq dernières : F3, F8, F10, F12, F11 ; aucune F0. Le profil préfère F4, F9, F10 et F1 : F10 a servi il y a trois runs, F4 et F9 avant ; F1 n'a jamais servi, et son idée (la thèse d'abord, le reste la commente) sert le geste du profil « la même mélodie, d'autres accords dessous » : l'accroche est entendue d'emblée, puis ré-harmonisée.

Trois contraintes (deux gestes du profil, une de moi) :

1. *(profil, geste 5)* **L'accroche est ré-harmonisée, jamais réécrite** : les mêmes vingt notes sur le cycle du sommet (Fa maj7 – Sol 6 – La m7 – Mi m7), puis sur celui du second sommet (Do add9 – Sol – Ré m7 – Fa maj7), puis un ton plus haut.
2. *(profil, geste 2)* **Une hausse tardive d'un ton**, à la mesure 49, après une mesure allégée (48 : ni batterie, ni basse, ni arpège) et avec une note tenue à travers la coupure (le Ré5 de la voix, de 48 à 49).
3. *(la mienne)* **L'accroche n'a que cinq notes** (La, Do, Ré, Mi, Sol : la pentatonique mineure de La) : c'est ce qui la laisse se poser sur chaque cycle.

Hypothèses : pas de voix, pas d'échantillons ; les sons sont ceux de Faulk (Oscillator, Drums, Swing, Filter, Echo, Reverb, Bloom, Compressor, Ceiling) et ses presets d'usine.

Écarts au profil : pas d'intro sans accords (F1 commence au sommet ; le geste 6 n'est pas retenu) ; la hausse tombe à 61 % du morceau (le profil dit 65–75 %) parce que la carte de F1 place le second sommet sur 41–56 et que la hausse le coupe en deux moitiés de huit mesures ; le lead n'est pas « empilé désaccordé » (un carré derrière un passe-bas, élargi à peine par Bloom) ; pas de montée de bruit filtré (Faulk n'a pas de source de bruit) : l'ouverture du filtre de l'arpège sur 25–40 en tient lieu.

## Catalogue d'attributs

- **Tempo** : 108 bpm, lecture médiane.
- **Mode et harmonie** : foyer mineur, relatif majeur visité au milieu (41–48) ; un cycle par section, de deux à quatre accords ; accords étendus (maj7, m7, 6, add9, sus4) ; une section à pédale (25–40, La tenu sous quatre accords) ; une hausse d'un ton à 49.
- **Son** : un lead carré adouci, une couche pincée, une nappe chaude et large, un sub propre, un pompage par sidechain (la nappe écoute la batterie).
- **Rythme** : quatre temps au sol aux sommets, clap en demi-temps dans la repousse et la dissolution ; un roulement seulement avant un changement de section (mesure 40) ; balancement sur le charley seulement.
- **Mélodie** : une accroche courte énoncée d'emblée, variée par les accords ; une phrase longue qui chante dans le dernier tiers (57–72).
- **Forme** : par sections ; F1.
- **Mix** : bas-médium plein, sub propre, haut présent (le charley), nappe large, basse et leads au centre.
- **Signature** : la basse tient le La sous des accords qui bougent (25–40) et ne bouge qu'au premier temps du second sommet (41) ; la même mélodie deux fois avec d'autres accords dessous (1–16 puis 41–48).

## Boucle de départ

L'accroche d'abord, puisque la forme l'énonce à la première mesure : huit mesures, cinq notes, un seul sommet (Sol5, mesure 4), une fin hors de la tonique (Ré).

```pattern notes "Hook A" bars=8 grid=8 octave=5 key="A minor" role=hook
E5 - - D5 - - C5 - | D5 - - - . . A4 C5 | E5 - - D5 - - C5 - | G5 - - - - - . . |
E5 - - D5 - - C5 - | D5 - - - . . A4 C5 | C5 - - D5 - - E5 - | D5 - - - - - . . |
```

La nappe du sommet : quatre accords d'une mesure, sans fondamentale (la basse la donne) : Fa maj7, Sol 6, La m7, Mi m7.

```pattern notes "Pad A" bars=4 grid=4 octave=4 key="A minor" role=pad
A3+C4+E4 - - - | B3+D4+E4 - - - | C4+E4+G4 - - - | B3+D4+G4 - - - |
```

La basse du sommet : la fondamentale en 3-3-2 raccourci, l'octave sur le dernier appui.

```pattern notes "Bass A" bars=4 grid=8 octave=1 key="A minor" role=bass
F1 . F1 . . F1 . F2 | G1 . G1 . . G1 . G2 | A1 . A1 . . A1 . A2 | E1 . E1 . . E1 . E2 |
```

La batterie des sommets : quatre temps au sol, clap sur 2 et 4.

```pattern drums "Beat A" bars=1 grid=16
Kick |x...x...x...x...|
Clap |....x.......x...|
```

Le charley, sur sa piste : croches, et une double croche douce en fin de temps que le Swing retarde.

```pattern drums "Hat A" bars=1 grid=16
CHat |x.xox.xox.xox.xo|
```

L'arpège du sommet : les accords de la nappe, en croches, une octave au-dessus.

```pattern notes "Arp A" bars=4 grid=8 octave=4 key="A minor" role=arp
A4 C5 E5 C5 A4 C5 E5 C5 | B4 D5 E5 D5 B4 D5 E5 D5 | C5 E5 G5 E5 C5 E5 G5 E5 | B4 D5 G5 D5 B4 D5 G5 D5 |
```

## Variations

Génération 2, l'harmonie ralentit (dénudé, 17–24) : deux accords de deux mesures, Ré m7 puis Fa maj7 (l'accord gardé du cycle précédent).

```pattern notes "Pad S" bars=4 grid=4 octave=4 key="A minor" role=pad
A3+C4+F4 - - - | - - - - | A3+C4+E4 - - - | - - - - |
```

Génération 3, la pédale (repousse, 25–40) : La m7, Fa maj7, Ré m7, Mi sus4, deux mesures chacun ; Fa maj7 et Ré m7 sont gardés du dénudé. Le sus4 final ne se résout qu'au second sommet.

```pattern notes "Pad P" bars=8 grid=4 octave=4 key="A minor" role=pad
G3+C4+E4 - - - | - - - - | A3+C4+E4 - - - | - - - - | A3+C4+F4 - - - | - - - - | A3+B3+E4 - - - | - - - - |
```

La basse en pédale : le La, en 3-3-2 tenu, seize mesures sans bouger.

```pattern notes "Bass Ped" bars=1 grid=8 octave=1 key="A minor" role=bass
A1 - - A1 - - A1 -
```

Le contre-chant de la repousse (la ligne nouvelle), sur le son pincé : une cellule de deux mesures qui tient sur les quatre accords.

```pattern notes "Contre" bars=2 grid=8 octave=4 key="A minor" role=counter
. . A4 . E5 . G4 . | . . A4 . E5 . D5 . |
```

La batterie en demi-temps (repousse, puis dissolution) : le clap sur le troisième temps.

```pattern drums "Beat H" bars=1 grid=16
Kick |x.........x.....|
Clap |........x.......|
```

Le roulement de la mesure 40, le seul du morceau.

```pattern drums "Beat fill" bars=1 grid=16
Kick |x.........x.....|
Clap |........x...xxxx|
```

Génération 4, le second sommet (41–48) : le relatif majeur. Do add9, Sol, Ré m7, Fa maj7 ; les deux derniers sont gardés de la repousse. Le La du sus4 descend sur le Sol de Do add9 : la résolution attendue.

```pattern notes "Pad B" bars=4 grid=4 octave=4 key="A minor" role=pad
G3+D4+E4 - - - | G3+B3+D4 - - - | A3+C4+F4 - - - | A3+C4+E4 - - - |
```

```pattern notes "Bass B" bars=4 grid=8 octave=1 key="A minor" role=bass
C2 . C2 . . C2 . C3 | G1 . G1 . . G1 . G2 | D2 . D2 . . D2 . D3 | F1 . F1 . . F1 . F2 |
```

```pattern notes "Arp B" bars=4 grid=8 octave=4 key="A minor" role=arp
G4 D5 E5 D5 G4 D5 E5 D5 | G4 B4 D5 B4 G4 B4 D5 B4 | A4 C5 F5 C5 A4 C5 F5 C5 | A4 C5 E5 C5 A4 C5 E5 C5 |
```

Génération 5, la hausse (49–56) : le cycle du premier sommet un ton plus haut (Sol maj7, La 6, Si m7, Fa♯ m7), l'accroche aussi. Dans Faulk ce sont des copies transposées de deux demi-tons, pas des clips réécrits.

```pattern notes "Hook up" bars=8 grid=8 octave=5 key="B minor" role=hook
F#5 - - E5 - - D5 - | E5 - - - . . B4 D5 | F#5 - - E5 - - D5 - | A5 - - - - - . . |
F#5 - - E5 - - D5 - | E5 - - - . . B4 D5 | D5 - - E5 - - F#5 - | E5 - - - - - . . |
```

```pattern notes "Pad A up" bars=4 grid=4 octave=4 key="B minor" role=pad
B3+D4+F#4 - - - | C#4+E4+F#4 - - - | D4+F#4+A4 - - - | C#4+E4+A4 - - - |
```

```pattern notes "Bass A up" bars=4 grid=8 octave=1 key="B minor" role=bass
G1 . G1 . . G1 . G2 | A1 . A1 . . A1 . A2 | B1 . B1 . . B1 . B2 | F#1 . F#1 . . F#1 . F#2 |
```

```pattern notes "Arp A up" bars=4 grid=8 octave=4 key="B minor" role=arp
B4 D5 F#5 D5 B4 D5 F#5 D5 | C#5 E5 F#5 E5 C#5 E5 F#5 E5 | D5 F#5 A5 F#5 D5 F#5 A5 F#5 | C#5 E5 A5 E5 C#5 E5 A5 E5 |
```

La note tenue à travers la coupure : le Ré5 de la voix, de la mesure 48 à la fin de 49 (quinte de Sol maj7, sixte de Fa maj7).

```pattern notes "Voix D" bars=16 grid=1 octave=5 role=lead
. . . . . . . D5 - . . . . . . .
```

Génération 6, la dissolution (57–72) : l'harmonie ralentit encore, Mi m9 puis Sol maj7, deux mesures chacun ; Sol maj7 est gardé de la hausse.

```pattern notes "Pad D" bars=4 grid=4 octave=4 key="B minor" role=pad
G3+D4+F#4 - - - | - - - - | B3+D4+F#4 - - - | - - - - |
```

```pattern notes "Bass D" bars=4 grid=4 octave=2 key="B minor" role=bass
E2 - - - | - - - - | G1 - - - | - - - - |
```

La phrase longue (57–72), sur la voix sinus : seize mesures en notes longues, un seul sommet (Si5, mesure 7), une fin sur le Do♯ (la quarte augmentée de Sol maj7 : pas résolue).

```pattern notes "Chant" bars=16 grid=4 octave=5 key="B minor" role=lead
B4 - - - | - - D5 E5 | F#5 - - - | - - E5 D5 | E5 - - - | - - F#5 A5 | B5 - - - | - - A5 F#5 |
G5 - - - | - - F#5 E5 | F#5 - - - | - - D5 B4 | D5 - - - | - - - - | C#5 - - - | - - - - |
```

Génération 7, la dernière voix (73–80) : l'accroche haussée, sur la voix sinus, seule avec la nappe, un peu plus douce (vélocité 85, posée d'un seul geste par l'inspecteur de notes : −15 sur les vingt notes).

```pattern notes "Hook doux" bars=8 grid=8 octave=5 vel=85 key="B minor" role=hook
F#5 - - E5 - - D5 - | E5 - - - . . B4 D5 | F#5 - - E5 - - D5 - | A5 - - - - - . . |
F#5 - - E5 - - D5 - | E5 - - - . . B4 D5 | D5 - - E5 - - F#5 - | E5 - - - - - . . |
```

Vingt-quatre motifs, quatre de plus que la fourchette conseillée : quatre sont des copies transposées (la hausse), et le profil demande un cycle par section, donc une nappe par section (six).

## Arrangement

Form: F1 Arc inversé (ouverture à froid sur le sommet)

```arrangement tempo=108
section Sommet        1-16  : Beat A, Hat A, Bass A, Pad A, Arp A, Hook A
section Denude       17-24  : Pad S, Hook A, Hat A [from=23]
section Repousse     25-40  : Beat H [to=40], Beat fill [from=40], Hat A, Bass Ped, Pad P, Contre [from=27]
section Sommet2      41-56  : Beat A [mute=48 to=56.3], Hat A, Bass B [to=48], Bass A up [from=49 to=56.3], Pad B [to=49], Pad A up [from=49], Arp B [to=48], Arp A up [from=49 to=56.3], Hook A [to=49], Hook up [from=49], Voix D
section Dissolution  57-72  : Beat H [to=65], Hat A [to=69], Bass D [to=65], Pad D, Chant
section DerniereVoix 73-80  : Pad D, Hook doux
```

Cycles par section : 1–16 Fa maj7 – Sol 6 – La m7 – Mi m7 (une mesure chacun) ; 17–24 Ré m7 – Fa maj7 (deux mesures chacun) ; 25–40 La m7 – Fa maj7/La – Ré m7/La – Mi sus4/La (deux mesures chacun, pédale de La) ; 41–48 Do add9 – Sol – Ré m7 – Fa maj7 (une mesure chacun) ; 49–56 Sol maj7 – La 6 – Si m7 – Fa♯ m7 (une mesure chacun) ; 57–80 Mi m9 – Sol maj7 (deux mesures chacun). Harmonie rapide aux sommets, lente ailleurs.

Coutures :

- 16 → 17 : la batterie, la basse et l'arpège s'arrêtent net sur la barre ; l'accroche continue et son filtre commence à se fermer.
- 24 → 25 : le charley est entré deux mesures plus tôt (23, anticipation) ; à 25 la basse et la batterie en demi-temps reviennent, l'accroche se tait ; le contre-chant attend 27.
- 40 → 41 : le roulement de clap de la mesure 40 ; à 41 la basse quitte enfin le La (Do), le sus4 se résout, l'accroche revient.
- 48 → 49 : la mesure 48 est allégée (ni batterie, ni basse, ni arpège : il reste la nappe, l'accroche, le charley et le Ré5 de la voix, tenu jusqu'à la fin de 49) ; à 49 tout monte d'un ton.
- 56 → 57 : la batterie, la basse et l'arpège s'arrêtent deux temps avant la barre (56.3, hésitation) ; la nappe et l'accroche finissent seules.
- 64 → 65, 68 → 69 : la batterie et la basse sortent à 65, le charley à 69.
- 72 → 73 : la phrase longue finit sur son Do♯ ; l'accroche revient sur le même son.

Événements uniques :

1. **23.1** : le charley entre deux mesures avant sa section.
2. **40** : le roulement de clap (le seul du morceau).
3. **48** : la mesure allégée et la note tenue à travers la coupure (structurel : changement de tonalité à 49).
4. **56.3** : deux temps de vide sous la nappe et l'accroche.
5. **73.1** : l'accroche change d'instrument (la voix sinus), seule avec la nappe.

Arc : inversé. Le moment le plus dense est la première mesure ; le second sommet (41–56) est plus riche en harmonie, pas en parties ; la fin est l'accroche seule sur Sol maj7, non résolue.

## Automation

Chaque couloir vise un motif de sa piste ; dans Faulk le couloir appartient à la piste (tous les motifs d'un rôle sont sur la même piste).

```automation "Hook cutoff" part="Hook A" param=cutoff curve=linear
1.1 81, 17.1 81 ease-out, 24.4 68, 41.1 68 ease-in, 56.4 81
```

Le passe-bas de l'accroche : 1,6 kHz au sommet, refermé à 800 Hz sur 17–24 (rapide puis lente : il tombe puis se pose), tenu fermé, rouvert jusqu'à 1,6 kHz sur 41–56 (lente puis rapide : l'ouverture se garde pour la hausse). Une octave tout juste : la borne des règles du lead, donc pas de baisse de volume.

```automation "Arp cutoff tenu" part="Arp A" param=cutoff curve=step
1.1 89
```

```automation "Arp cutoff" part="Contre" param=cutoff curve=ease-in
25.1 59, 40.4 89
```

Le passe-bas de la couche pincée (un seul couloir dans Faulk, trois points) : 2,5 kHz au sommet (palier), 500 Hz à l'entrée de la repousse, rouvert jusqu'à 2,5 kHz à la fin de 40 (lente puis rapide) : c'est la montée qui remplace le bruit filtré du profil.

```automation "Pad volume" part="Pad S" param=volume curve=step
1.1 90, 17.1 90 linear, 24.4 104 step, 25.1 90 step, 65.1 104 step, 73.1 104 linear
```

Le volume de la nappe : −12 dB au sommet, monte à −8 dB sur 17–24 où elle porte seule le dénudé, retombe d'un coup à −12 dB à 25, revient à −8 dB à 65, quand la basse et la batterie sortent (point ajouté après le premier rendu : la voix s'y lisait 5,7 dB au-dessus du reste), et y reste pour la dernière voix.

```automation "Voix volume" part="Chant" param=volume curve=step
57.1 108, 65.1 104 linear
```

Le volume de la voix (ajouté après le premier rendu) : −8 dB partout, −7 dB sur 57–64 seulement, là où la phrase longue chante sur la batterie, la basse et le charley (elle s'y lisait à 1,01 dB, au bord de l'enterré). Dans Faulk le couloir a un troisième point, −8 dB à la mesure 1 en palier, pour tenir le niveau de base.

## Notes de finition

Sons (Faulk), chacun parti d'un preset d'usine de l'Oscillator puis tordu :

- **Accroche** : Square Lead (carré) ; Filter passe-bas automatisé (1,6 kHz, 800 Hz, 1,6 kHz) ; Bloom Chorus (phase stéréo 90, mélange 25 %) ; Reverb « Piece » (taille 40 %, amortissement 50 %, pré-délai 40 ms, mélange 20 %), enregistrée comme preset du projet et reprise par la voix.
- **Voix** : Oscillator sinus (Glass Pluck, maintien remonté à 60 %, déclin 400 ms) ; Echo noire (retour 25 %, mélange 20 %) ; Reverb « Piece ».
- **Arp** : Glass Pluck, forme d'onde changée en dent de scie ; Filter passe-bas automatisé (2,5 kHz, 500 Hz, 2,5 kHz) ; Echo 1/8 pointé (retour 30 %, mélange 20 %).
- **Nappe** : Soft Pad (dent de scie), attaque 300 ms ; Compressor à l'écoute de la batterie (seuil −30 dB, ratio 4 : le pompage) ; Bloom Ensemble (phase stéréo 150, tonalité 300 Hz, mélange 45 %) ; Reverb (taille 80 %, amortissement 70 %, mélange 45 %).
- **Basse** : Round Bass (triangle), tel quel.
- **Batterie** : Drums d'usine. **Charley** : Drums sur sa piste, Swing (grille 1/16, 58 %) avant l'instrument.
- **Master** : Compressor (seuil −12 dB, ratio 2, compensation 10 dB), Ceiling −0,3 dB.

Mix: Batterie: −10 dB, C, avant (pas de Reverb), pas de largeur, 40–100 Hz et le claquement du clap
Mix: Basse: −6 dB, C, avant (pas de Reverb), pas de largeur, 40–250 Hz (Mi1 à Ré3)
Mix: Charley: −18 dB, L25 (sa piste Drums), milieu (pas de Reverb), pas de largeur, au-dessus de 5 kHz
Mix: Nappe: −12 dB (couloir : −8 dB sur 17–24 et 65–80), C, arrière (Reverb taille 0,8 amortissement 0,7 mélange 0,45), Bloom ensemble stereo_phase 150 mélange 0,45 tonalité 300 Hz, 200 Hz–4 kHz (Sol3 à La4)
Mix: Arp: −13 dB, R35 (à l'opposé du charley), milieu (Echo 1/8 pointé retour 0,3 mélange 0,2, Filter passe-bas 500 Hz à 2,5 kHz), pas de largeur, 400 Hz–3 kHz
Mix: Accroche: −9 dB, C, bord avant de la pièce (Reverb « Piece » taille 0,4 amortissement 0,5 mélange 0,2 pré-délai 0,04 ; Filter passe-bas 800 Hz à 1,6 kHz mesures 41–56, une octave, sans baisse de volume), Bloom chorus stereo_phase 90 mélange 0,25, 400 Hz–2 kHz (La4 à La5)
Mix: Voix: −8 dB (couloir : −7 dB sur 57–64), C, bord avant de la pièce (Reverb « Piece », Echo noire retour 0,25 mélange 0,2, filtre ouvert : sinus), pas de largeur, 500 Hz–1 kHz (Si4 à Si5)
Mono check: 1, 3 et 4 par lecture (grosse caisse, basse et leads à C ; Bloom seulement sur la nappe, tonalité 300 Hz, mélange 0,45, et sur l'accroche à 0,25 ; aucune piste à fond d'un côté) ; 2 sans objet (pas de paire en miroir) ; l'oreille reste à faire
Lead check: Accroche, sommet, mesures 1–16 (filtre à 1,6 kHz) : −15,8 dBFS RMS, −17,4 sans le lead : 1,7 dB ; filtre fermé, mesures 41–44 : −15,2, −17,3 sans : 2,2 dB ; fin de l'ouverture, mesures 53–56 : −16,1, −17,8 sans : 1,8 dB (ouverture bornée à une octave, 800 Hz à 1,6 kHz, sans baisse de volume ; fader 3 dB sous celui de la basse). Mesures 17–24 (6,9 dB) et 48 (11,4 dB) : la forme y laisse le lead seul avec la nappe, l'écart n'y a pas de sens.
Lead check: Voix, mesures 57–64 : −17,2 dBFS RMS, −18,4 sans le lead : 1,2 dB (1,0 dB au premier rendu, à −8 dB) ; mesures 65–72 : −21,4, −24,4 sans : 3,1 dB (5,7 dB au premier rendu, nappe à −12 dB) ; mesures 73–80 : −21,8, −24,5 sans : 2,7 dB (la voix seule avec la nappe). Mesures 48–49, les deux leads ensemble : −14,9, −19,9 sans : 5,0 dB (la mesure 48 est la mesure allégée). Un seul export sans les deux leads (ils ne jouent ensemble qu'en 48–49).

Humanisation : le Swing du charley (58 %) ; rien d'autre, les notes sont droites.

Laissé à l'oreille : la profondeur du pompage de la nappe, le niveau du charley, la couleur des deux leads.

Version suivante : une vraie source de bruit pour la montée de 33–40 ; le lead empilé et désaccordé du profil ; la hausse à 53 plutôt qu'à 49.

## Contrôle

Sortie de `sheet_tool.py check fiche-estran.md` :

```

[notes] 'Hook A'  bars=8 grid=8 notes=20
  OK     all 20 notes are in A minor
  INFO   contour: range 10 semitones, highest note occurs 1x, steps 11 / leaps 7, up 25 / down 27 semitones, 2.5 notes per bar

[notes] 'Pad A'  bars=4 grid=4 notes=12
  OK     all 12 notes are in A minor

[notes] 'Bass A'  bars=4 grid=8 notes=16
  OK     all 16 notes are in A minor
  INFO   contour: range 17 semitones, highest note occurs 1x, steps 0 / leaps 7, up 48 / down 37 semitones, 4.0 notes per bar
  INFO   contour: all steps or all leaps; strong lines balance the two

[drums] 'Beat A'  bars=1 grid=16 notes=6

[drums] 'Hat A'  bars=1 grid=16 notes=12
  NOTE   no kick in this pattern: fine if another part carries the pulse

[notes] 'Arp A'  bars=4 grid=8 notes=32
  OK     all 32 notes are in A minor
  INFO   contour: range 10 semitones, highest note occurs 4x, steps 6 / leaps 25, up 54 / down 49 semitones, 8.0 notes per bar

[notes] 'Pad S'  bars=4 grid=4 notes=6
  OK     all 6 notes are in A minor

[notes] 'Pad P'  bars=8 grid=4 notes=12
  OK     all 12 notes are in A minor

[notes] 'Bass Ped'  bars=1 grid=8 notes=3
  OK     all 3 notes are in A minor
  INFO   contour: range 0 semitones, highest note occurs 3x, steps 0 / leaps 0, up 0 / down 0 semitones, 3.0 notes per bar

[notes] 'Contre'  bars=2 grid=8 notes=6
  OK     all 6 notes are in A minor
  INFO   contour: range 9 semitones, highest note occurs 2x, steps 2 / leaps 3, up 16 / down 11 semitones, 3.0 notes per bar

[drums] 'Beat H'  bars=1 grid=16 notes=3

[drums] 'Beat fill'  bars=1 grid=16 notes=7

[notes] 'Pad B'  bars=4 grid=4 notes=12
  OK     all 12 notes are in A minor

[notes] 'Bass B'  bars=4 grid=8 notes=16
  OK     all 16 notes are in A minor
  INFO   contour: range 21 semitones, highest note occurs 1x, steps 0 / leaps 7, up 48 / down 43 semitones, 4.0 notes per bar
  INFO   contour: all steps or all leaps; strong lines balance the two

[notes] 'Arp B'  bars=4 grid=8 notes=32
  OK     all 32 notes are in A minor
  INFO   contour: range 10 semitones, highest note occurs 2x, steps 5 / leaps 26, up 62 / down 57 semitones, 8.0 notes per bar

[notes] 'Hook up'  bars=8 grid=8 notes=20
  OK     all 20 notes are in B minor
  INFO   contour: range 10 semitones, highest note occurs 1x, steps 11 / leaps 7, up 25 / down 27 semitones, 2.5 notes per bar

[notes] 'Pad A up'  bars=4 grid=4 notes=12
  OK     all 12 notes are in B minor

[notes] 'Bass A up'  bars=4 grid=8 notes=16
  OK     all 16 notes are in B minor
  INFO   contour: range 17 semitones, highest note occurs 1x, steps 0 / leaps 7, up 48 / down 37 semitones, 4.0 notes per bar
  INFO   contour: all steps or all leaps; strong lines balance the two

[notes] 'Arp A up'  bars=4 grid=8 notes=32
  OK     all 32 notes are in B minor
  INFO   contour: range 10 semitones, highest note occurs 4x, steps 6 / leaps 25, up 54 / down 49 semitones, 8.0 notes per bar

[notes] 'Voix D'  bars=16 grid=1 notes=1

[notes] 'Pad D'  bars=4 grid=4 notes=6
  OK     all 6 notes are in B minor

[notes] 'Bass D'  bars=4 grid=4 notes=2
  OK     all 2 notes are in B minor

[notes] 'Chant'  bars=16 grid=4 notes=20
  OK     all 20 notes are in B minor
  INFO   contour: range 12 semitones, highest note occurs 1x, steps 13 / leaps 6, up 22 / down 20 semitones, 1.2 notes per bar

[notes] 'Hook doux'  bars=8 grid=8 notes=20
  OK     all 20 notes are in B minor
  INFO   contour: range 10 semitones, highest note occurs 1x, steps 11 / leaps 7, up 25 / down 27 semitones, 2.5 notes per bar

[arrangement] tempo=108
  Sommet         bars   1-16  (16) 6 parts
  Denude         bars  17-24  ( 8) 3 parts
                 edits: Hat A [from=23]
  Repousse       bars  25-40  (16) 6 parts
                 edits: Beat H [to=40]; Beat fill [from=40]; Contre [from=27]
  Sommet2        bars  41-56  (16) 11 parts
                 edits: Beat A [mute=48 to=56.3]; Bass B [to=48]; Bass A up [from=49 to=56.3]; Pad B [to=49]; Pad A up [from=49]; Arp B [to=48]; Arp A up [from=49 to=56.3]; Hook A [to=49]; Hook up [from=49]
  Dissolution    bars  57-72  (16) 5 parts
                 edits: Beat H [to=65]; Hat A [to=69]; Bass D [to=65]
  DerniereVoix   bars  73-80  ( 8) 2 parts
  total 80 bars

[automation] 'Hook cutoff'  part='Hook A' cc=74 (cutoff) curve=linear points=5

[automation] 'Arp cutoff tenu'  part='Arp A' cc=74 (cutoff) curve=step points=1
  NOTE   a single point is a constant value, not a move

[automation] 'Arp cutoff'  part='Contre' cc=74 (cutoff) curve=ease-in points=2

[automation] 'Pad volume'  part='Pad S' cc=7 (volume) curve=step points=6

[automation] 'Voix volume'  part='Chant' cc=7 (volume) curve=step points=2

RESULT ok
```

Contrôle du projet enregistré (`check_notes.py`, dans `check.txt`) : 19 clips mélodiques sur 20 identiques à la fiche, mesure par mesure ; « Voix D » est un écart de notation (la fiche l'écrit comme un motif de seize mesures pour l'aligner sur la section, le projet a un clip de deux mesures posé à la mesure 48 : la même note, au même endroit).
