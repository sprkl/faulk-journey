# Zénith

## Brief et contraintes

- **Brief** : un morceau qui commence au plus haut, sans introduction, puis regarde ce sommet s'éloigner ; lumineux, un peu nostalgique. Profil de style **drifting-cycles** ; forme imposée **F1** (arc inversé, 80 mesures) ; 4/4 d'un bout à l'autre.
- **Tempo** : 122 bpm (la lecture « danse » du profil, 118–126).
- **Tonalité** : Ré majeur pour les mesures 1–48, avec le relatif (Si mineur) visité au second pic (41–48) ; **Mi majeur** à partir de 49 (la montée tardive d'un ton). Le Mi est la note commune : neuvième de Ré, tonique de Mi.
- **Palette (rôles)** : pouls = grosse caisse et clap (boîte à rythmes), charley à part, balancé ; basse = sub rond (triangle) qui sait tenir une pédale ; harmonie = nappe chaude, pompée par la grosse caisse ; arpège = voix pincée, arpégée par un arpégiateur sur les accords de la nappe ; lead = l'accroche, carré adouci et épaissi ; seconde voix = une cloche (sinus) pour le contre-chant, la phrase longue et la dernière voix.
- **Longueur** : 80 mesures (2 min 37).
- **Contraintes** :
  1. (profil, signature) **l'accroche ne change jamais ses notes** dans une tonalité : cinq notes (Ré Mi Fa♯ La Si), entendues sur trois images d'accords (cycle A, cycle C, puis un ton plus haut) ;
  2. (profil, « Moves to try » 3) **la basse tient une pédale** pendant toute la repousse (Ré, mesures 25–40) et ne bouge que sur le premier temps du second pic (41.1) ;
  3. (la mienne) **un seul roulement dans tout le morceau**, mesure 48, avant la montée ; partout ailleurs la batterie ne varie pas.
- **Hypothèses** : pas de voix humaine, pas de bruit filtré (aucune source de bruit) ; tout se joue avec l'Oscillator et Drums ; l'arpège est fait par Cascade (doubles croches, montant-descendant, deux octaves) sur des accords tenus : la fiche écrit ces accords, pas les notes arpégées.
- **Profil utilisé** : drifting-cycles. Gardé : tonalité majeure avec le relatif visité au milieu, un cycle par section (quatre cycles), accords étendus et suspendus (maj7, m7, sus2, sus4, add9), une section en pédale, une montée tardive d'un ton avec une mesure éclaircie et une note tenue par-dessus la coupe, accroche courte ré-harmonisée, une longue phrase chantée dans le dernier tiers, balancement sur le charley seulement, roulement seulement avant un changement de section, pompage par sidechain. Plié : la montée tombe à 60 % (mesure 49) et non à 65–75 %, parce que F1 place le second pic à 41–56 et que la montée en est le milieu. Laissé : l'introduction sans accords (F1 ouvre au sommet), les montées de bruit filtré.

## Catalogue d'attributs

- **Son** : un lead carré adouci et épaissi (chorus), un arpège pincé, une nappe chaude et large qui pompe, un sub propre.
- **Harmonie** : majeur ; cycles de quatre accords étendus, une ou deux mesures chacun, un cycle par section ; une pédale ; un ton plus haut tard.
- **Mélodie** : une accroche de cinq notes, posée dès la première mesure, variée par les accords ; une phrase longue vers la fin.
- **Rythme** : grosse caisse sur tous les temps, clap sur 2 et 4, charley balancé en doubles croches.
- **Forme** : arc inversé ; le moment le plus fort est le premier.
- **Mix** : bas-médium plein, sub propre, haut présent, nappe large, basse et lead au centre.

## Boucle de départ

Le pouls : grosse caisse sur chaque temps, clap sur 2 et 4.

```pattern drums "Beat A" bars=1 grid=16
Kick  |x...x...x...x...|
Clap  |....x.......x...|
```

Le charley : deux coups par temps et un fantôme sur la dernière double croche (c'est lui que le Swing retarde).

```pattern drums "Charley A" bars=1 grid=16
CHat  |x.xox.xox.xox.xo|
```

L'accroche d'abord (c'est elle la thèse) : cinq notes, un seul sommet (La5, mesure 3), le Ré final est la quarte suspendue de l'accord.

```pattern notes "Accroche A" bars=4 grid=8 octave=5 key="D major pentatonic" role=hook
F#5 - - E5 - - A4 - |
B4 - - - . . D5 E5 |
F#5 - - A5 - - E5 - |
D5 - - - - - . . |
```

Cycle A : Ré maj7 – Si m7 – Sol maj7 – La sus4, une mesure chacun (harmonie rapide). La basse donne les fondamentales, la nappe trois voix sans la fondamentale.

```pattern notes "Pad A" bars=4 grid=1 octave=3 key="D major" role=pad
F#3+A3+C#4 | F#3+A3+D4 | F#3+B3+D4 | E3+A3+D4 |
```

```pattern notes "Bass A" bars=4 grid=8 octave=2 key="D major" role=bass
D2 . D2 D2 . D2 . A1 |
B1 . B1 B1 . B1 . F#2 |
G1 . G1 G1 . G1 . D2 |
A1 . A1 A1 . A1 E2 A1 |
```

L'arpège : les mêmes accords, tenus ; Cascade en fait des doubles croches sur deux octaves.

```pattern notes "Arp A" bars=4 grid=1 octave=3 key="D major" role=arp
F#3+A3+C#4 | F#3+A3+D4 | F#3+B3+D4 | E3+A3+D4 |
```

## Variations

Génération 2 (rythme) : le pouls seul, pour le retour après la dépouille.

```pattern drums "Beat pouls" bars=1 grid=16
Kick  |x...x...x...x...|
```

Génération 3 (harmonie, pédale) : cycle B, deux mesures par accord (harmonie lente), sur un Ré tenu à la basse : Sol sus2 – Ré maj7 – Mi m7 – La sus4. Le Ré maj7 et le La sus4 du cycle A restent comme ancres.

```pattern notes "Pad B" bars=8 grid=1 octave=3 key="D major" role=pad
G3+A3+D4 | - | F#3+A3+C#4 | - | G3+B3+E4 | - | A3+D4+E4 | - |
```

```pattern notes "Arp B" bars=8 grid=1 octave=3 key="D major" role=arp
G3+A3+D4 | - | F#3+A3+C#4 | - | G3+B3+E4 | - | A3+D4+E4 | - |
```

```pattern notes "Bass pédale" bars=2 grid=8 octave=2 key="D major" role=bass
D2 - . D2 . D2 . D2 | D2 - . D2 . D3 . D2 |
```

Génération 4 (mélodie) : le contre-chant de la cloche, dans les trous, notes longues ; un seul Sol5 (mesure 6 du motif).

```pattern notes "Contre-chant" bars=8 grid=8 octave=5 key="D major" role=melody
. . . . B4 - A4 - |
D5 - - - - - . . |
. . . . C#5 - D5 - |
A4 - - - - - . . |
. . . . B4 - D5 - |
E5 - - - G5 - F#5 - |
E5 - - - - - D5 - |
E5 - - - - - . . |
```

Génération 5 (harmonie, la ré-harmonisation) : cycle C, le relatif : Si m7 – Mi m7 – Sol maj7 – Ré add9/Fa♯. L'accroche A est rejouée telle quelle dessus : son Fa♯ devient la quinte de Si m, son Ré final la fondamentale de l'accord (la suspension du cycle A se résout ici, au pic). Ancre : Sol maj7, à la même place.

```pattern notes "Pad C" bars=4 grid=1 octave=3 key="D major" role=pad
F#3+A3+D4 | G3+B3+D4 | F#3+B3+D4 | A3+D4+E4 |
```

```pattern notes "Arp C" bars=4 grid=1 octave=3 key="D major" role=arp
F#3+A3+D4 | G3+B3+D4 | F#3+B3+D4 | A3+D4+E4 |
```

```pattern notes "Bass C" bars=4 grid=8 octave=2 key="D major" role=bass
B1 . B1 B1 . B1 . F#2 |
E2 . E2 E2 . E2 . B1 |
G1 . G1 G1 . G1 . D2 |
F#1 . F#1 F#1 . F#1 A1 F#1 |
```

Génération 6 (forme) : la mesure éclaircie avant la montée : la grosse caisse sur le premier temps seulement, le seul roulement du morceau, et un Mi5 de la cloche tenu par-dessus la coupe (48.1 à la fin de 49).

```pattern drums "Beat levée" bars=1 grid=16
Kick  |x...............|
Clap  |........x.x.xxxx|
```

```pattern notes "Note tenue" bars=16 grid=2 octave=5 role=melody
. . | . . | . . | . . | . . | . . | . . | E5 - | - - | . . | . . | . . | . . | . . | . . | . . |
```

(Sans `key=` : le Mi appartient aux deux tonalités, c'est la note commune.)

Génération 7 (tonalité) : le cycle A un ton plus haut, Mi maj7 – Do♯ m7 – La maj7 – Si sus4, et l'accroche avec lui.

```pattern notes "Pad E" bars=4 grid=1 octave=3 key="E major" role=pad
G#3+B3+D#4 | G#3+B3+E4 | G#3+C#4+E4 | F#3+B3+E4 |
```

```pattern notes "Arp E" bars=4 grid=1 octave=3 key="E major" role=arp
G#3+B3+D#4 | G#3+B3+E4 | G#3+C#4+E4 | F#3+B3+E4 |
```

```pattern notes "Bass E" bars=4 grid=8 octave=2 key="E major" role=bass
E2 . E2 E2 . E2 . B1 |
C#2 . C#2 C#2 . C#2 . G#2 |
A1 . A1 A1 . A1 . E2 |
B1 . B1 B1 . B1 F#2 B1 |
```

```pattern notes "Accroche E" bars=4 grid=8 octave=5 key="E major pentatonic" role=hook
G#5 - - F#5 - - B4 - |
C#5 - - - . . E5 F#5 |
G#5 - - B5 - - F#5 - |
E5 - - - - - . . |
```

Génération 8 (la dissolution) : le cycle B un ton plus haut (La sus2 – Mi maj7 – Fa♯ m7 – Si sus4) sur une pédale de Mi, et la longue phrase chantée de la cloche, un seul La5.

```pattern notes "Pad D" bars=8 grid=1 octave=3 key="E major" role=pad
A3+B3+E4 | - | G#3+B3+D#4 | - | A3+C#4+F#4 | - | B3+E4+F#4 | - |
```

```pattern notes "Arp D" bars=8 grid=1 octave=3 key="E major" role=arp
A3+B3+E4 | - | G#3+B3+D#4 | - | A3+C#4+F#4 | - | B3+E4+F#4 | - |
```

```pattern notes "Bass pédale E" bars=2 grid=8 octave=2 key="E major" role=bass
E2 - . E2 . E2 . E2 | E2 - . E2 . E3 . E2 |
```

```pattern notes "Chant long" bars=8 grid=8 octave=5 key="E major" role=lead
C#5 - - - B4 - C#5 - |
E5 - - - - - F#5 - |
G#5 - - - - - F#5 E5 |
D#5 - - - B4 - - - |
C#5 - - - E5 - F#5 - |
A5 - - - - - G#5 F#5 |
E5 - - - F#5 - - - |
B4 - - - - - - - |
```

Génération 9 (la dernière voix) : l'accroche passe à la cloche, puis se réduit à sa première cellule et se pose sur un Mi tenu, quarte suspendue de Si : l'accord ne se résout pas.

```pattern notes "Dernière voix" bars=8 grid=8 octave=5 key="E major pentatonic" role=hook
G#5 - - F#5 - - B4 - |
C#5 - - - . . E5 F#5 |
G#5 - - B5 - - F#5 - |
E5 - - - - - . . |
G#5 - - F#5 - - B4 - |
E5 - - - - - - - |
- - - - - - - - |
- - - - - - - - |
```

```pattern notes "Pad fin" bars=8 grid=1 octave=3 key="E major" role=pad
G#3+B3+D#4 | - | A3+B3+E4 | - | B3+E4+F#4 | - | - | - |
```

## Arrangement

Form: F1 Reverse arc (cold open at the peak)

```arrangement tempo=122
section Pic1       1-16  : Beat A [to=16.3], Charley A [to=16.3], Bass A [to=16.3], Pad A, Arp A, Accroche A
section Dépouille 17-24  : Pad A, Accroche A
section Repousse  25-40  : Beat pouls [to=33], Beat A [from=33], Charley A [from=33], Bass pédale, Pad B, Arp B [from=33], Contre-chant
section Pic2      41-56  : Beat A [mute=48], Beat levée [from=48 to=49], Charley A [mute=48], Bass C [to=49], Bass E [from=49], Pad C [to=49], Pad E [from=49], Arp C [to=49], Arp E [from=49], Accroche A [to=49], Accroche E [from=49], Note tenue
section Dissout   57-72  : Beat pouls [to=61], Charley A [to=65], Bass pédale E [to=69], Pad D, Arp D [to=65], Chant long [to=65]
section Voix      73-80  : Pad fin, Dernière voix
```

**Cycles par section**

- Pic 1 et Dépouille (1–24) : cycle A, Ré maj7 – Si m7 – Sol maj7 – La sus4, une mesure chacun.
- Repousse (25–40) : cycle B, Sol sus2 – Ré maj7 – Mi m7 – La sus4, deux mesures chacun, sur une pédale de Ré.
- Pic 2, première moitié (41–48) : cycle C, Si m7 – Mi m7 – Sol maj7 – Ré add9/Fa♯, une mesure chacun : la même accroche, ré-harmonisée.
- Pic 2, seconde moitié (49–56) : cycle A en Mi majeur, Mi maj7 – Do♯ m7 – La maj7 – Si sus4.
- Dissout (57–72) : cycle B en Mi majeur, La sus2 – Mi maj7 – Fa♯ m7 – Si sus4, deux mesures chacun, pédale de Mi jusqu'à 68.
- Voix (73–80) : Mi maj7 (2) – La sus2 (2) – Si sus4 (4), sans résolution.

**Coutures**

- 16→17 : batterie, charley et basse s'arrêtent deux temps avant la barre (`to=16.3`) ; l'accroche tient son Ré, la nappe et l'arpège continuent : hésitation.
- 24→25 : les filtres de l'accroche et de la nappe finissent de se fermer ; la basse revient sur le temps, en pédale, avec la grosse caisse seule.
- 32→33 : clap, charley et arpège entrent ensemble (montage brut).
- 40→41 : la basse quitte enfin le Ré (Si) ; l'accroche revient.
- 48→49 : mesure éclaircie (grosse caisse sur le 1, roulement de clap, pas de charley) ; le Mi5 de la cloche tient de 48.1 à la fin de 49 par-dessus le changement de tonalité.
- 56→57 : l'accroche et le clap sortent, la cloche prend la parole.
- 60→61, 64→65, 68→69 : sorties dans un ordre qui n'est pas celui des entrées (grosse caisse, puis charley, arpège et cloche, puis basse) ; la nappe reste seule de 69 à 72.

**Événements uniques**

1. 1.1 (structurel) : pas d'introduction, le morceau ouvre sur son sommet.
2. 16.3 : la rythmique lâche deux temps avant la barre.
3. 25.1 : la basse revient en pédale et la cloche apporte une ligne nouvelle.
4. 41.1 : la basse bouge pour la première fois depuis seize mesures ; l'accroche ré-harmonisée.
5. 48–49 (structurel) : mesure éclaircie, seul roulement du morceau, puis changement de tonalité, un ton plus haut, sous un Mi tenu.
6. 73.1 (structurel) : échange de rôles, l'accroche passe à la cloche ; fin sur Si sus4, non résolu.

## Automation

La coupure de l'accroche raconte l'éloignement : ouverte au sommet, elle se ferme pendant la dépouille (vite puis lentement), reste voilée, et se rouvre par paliers aux deux moitiés du second pic. Ouverture bornée à moins d'une octave (1,2 à 1,6 kHz), donc sans baisse de volume.

```automation "Accroche coupure" part="Accroche A" param=cutoff curve=step
1.1 80, 17.1 80 ease-out, 25.1 50, 41.1 70, 49.1 80
```

Dans Faulk : Filter de la piste Accroche, Fréquence de coupure ; 80 = 1,6 kHz, 70 = 1,2 kHz, 50 = 700 Hz.

La coupure de la nappe suit la forme : elle se ferme avec l'accroche pendant la dépouille, se rouvre lentement puis vite pendant toute la repousse, et se referme en S pendant la dissolution.

```automation "Nappe coupure" part="Pad A" param=cutoff curve=step
1.1 85, 17.1 85 ease-out, 25.1 45 ease-in, 41.1 85, 57.1 85 smooth, 73.1 50
```

Dans Faulk : Filter de la piste Nappe ; 85 = 2 kHz, 50 = 600 Hz, 45 = 500 Hz.

Le volume de la nappe en paliers : elle porte seule la dépouille et la fin.

```automation "Nappe volume" part="Pad A" param=volume curve=step
1.1 80, 17.1 105, 25.1 85, 41.1 80, 65.1 95
```

Dans Faulk : volume de la piste Nappe ; 80 = −12 dB, 85 = −11 dB, 95 = −9 dB, 105 = −7 dB (elle porte la dépouille avec l'accroche baissée).

Ajoutés après la première mesure du rendu (panneau Niveau) : seule avec la nappe, l'accroche se lisait 4,1 dB au-dessus (mesures 17–24) ; le contre-chant de la cloche était enterré (0,7 à 0,9 dB) ; le second pic sortait aussi fort que le premier, alors que la forme veut le premier plus fort.

```automation "Accroche volume" part="Accroche A" param=volume curve=step
1.1 100, 17.1 78, 41.1 100
```

Dans Faulk : volume de la piste Accroche ; 100 = −8 dB, 78 = −12,5 dB.

```automation "Cloche volume" part="Contre-chant" param=volume curve=step
25.1 108, 48.1 120, 50.1 108, 73.1 88
```

Dans Faulk : volume de la piste Cloche ; 108 = −6,5 dB, 120 = −4 dB (la note tenue par-dessus la coupe, deux mesures), 88 = −10,5 dB (la dernière voix, douce).

```automation "Batterie volume" part="Beat A" param=volume curve=step
1.1 90, 25.1 78
```

Dans Faulk : volume de la piste Batterie ; 90 = −10 dB, 78 = −12,5 dB (le premier pic reste le plus fort).

```automation "Arp volume" part="Arp A" param=volume curve=step
1.1 75, 33.1 65
```

Dans Faulk : volume de la piste Arp ; 75 = −13 dB, 65 = −15 dB.

## Notes de finition

**Sons**

- Batterie : Drums tel quel ; charley fermé sur sa propre piste, derrière un Swing (grille 1/16, 58 %) : seul le fantôme de la quatrième double croche est retardé.
- Basse : Oscillator, preset Round Bass (triangle), rien d'autre.
- Nappe : Soft Pad (attaque 300 ms, relâchement 600 ms), Filter passe-bas automatisé (500 Hz à 2 kHz), Compressor qui écoute la Batterie (seuil −26 dB, ratio 4 : la nappe plonge de 7 dB sur chaque temps et remonte en une noire), Reverb 35 %.
- Arp : Glass Pluck passé en dent de scie, derrière Cascade (montant-descendant, 1/16, deux octaves), Filter passe-bas 1,5 kHz, Echo au tempo (1/8 pointée, mélange 20 %).
- Accroche : Square Lead, Filter passe-bas automatisé (700 Hz à 1,6 kHz), Bloom (chorus, mélange 30 % : le lead « empilé et désaccordé » du profil), Reverb 20 % (les réglages de la pièce de la nappe).
- Cloche : Glass Pluck (sinus) avec déclin 600 ms et maintien 60 %, Reverb 25 % (même pièce).
- Master : Compressor (−12 dB, ratio 2, compensation 10 dB) puis Ceiling (−0,3 dB).

**Mix**

- Mix Batterie : −10 dB de 1 à 24, −12,5 dB ensuite (couloir en palier), centre, plan avant, mono, grave et médium.
- Mix Charley : −18 dB, R15, plan avant, mono, 5–10 kHz.
- Mix Basse : −6 dB, centre, plan avant, mono, 45–250 Hz ; pas de réverbération.
- Mix Nappe : −12 dB (−7 dB dans la dépouille, −11 dB dans la repousse, −9 dB de 65 à la fin ; couloir en paliers), L20, plan arrière (Reverb 35 %), large, 180 Hz–2 kHz selon la coupure.
- Mix Arp : −13 dB puis −15 dB à partir de 33, R20, plan médian (Echo 20 %), 180 Hz–1,5 kHz.
- Mix Accroche : −8 dB (2 dB sous la basse ; −12,5 dB dans la dépouille où elle est seule avec la nappe), centre, plan médian (Reverb 20 %), épaissie par Bloom, 440 Hz–1,6 kHz ; coupure 1,6 kHz au premier pic, fermée à 700 Hz de 17 à 25, 1,2 kHz à 41, 1,6 kHz à 49 (ouverture bornée à 0,4 octave, sans baisse de volume).
- Mix Cloche : −6,5 dB (0,5 dB sous la basse : un sinus, le contrôle sur le rendu l'emporte sur la fourchette ; à −8 dB le contre-chant se lisait 0,7 à 0,9 dB), −4 dB sur sa note tenue (48–49), −10,5 dB pour la dernière voix ; centre, plan médian (Reverb 25 %), mono, 440 Hz–1 kHz.
- **Contrôle mono** : basse, batterie, accroche et cloche au centre ; nappe et arpège se répondent à L20 / R20. Lu sur l'export : gauche et droite à 0,05 dB près sur le morceau entier (G −16,19 / D −16,14 dBFS) ; la dépouille (17–24) sort 1,1 dB plus fort à gauche (la nappe à L20 y porte presque seule). La Reverb à mélange partiel penche selon la note (limite connue) : la cloche en solo, au centre, mélange 25 %, sort 0,8 dB plus fort à droite sur 57–64 (jusqu'à 2,1 dB sur une note, 4,1 dB dans la queue) ; l'accroche en solo (mélange 20 %) oscille de −0,8 à +1,4 dB selon la note. La somme mono n'a pas été écoutée (agent).
- **Lead check** (deux leads, un export par lead coupé ; RMS avec / sans, écart) :
  - Accroche, 1–16, premier pic, section la plus dense, filtre ouvert (1,6 kHz) : −14,70 / −16,00 : **1,30 dB** ;
  - Accroche, 17–20, début de la fermeture : −18,30 / −19,70 : **1,41 dB** ;
  - Accroche, 21–24, fin de la fermeture (vers 700 Hz), seule avec la nappe : −17,77 / −19,33 : **1,56 dB** ;
  - Accroche, 41–48, coupure à 1,2 kHz : −14,90 / −16,59 : **1,69 dB** ;
  - Accroche, 49–56, coupure rouverte à 1,6 kHz (fin de l'ouverture) : −14,92 / −16,73 : **1,82 dB** ;
  - Cloche, 25–32, contre-chant : −16,35 / −17,90 : **1,55 dB** ; 33–40, repousse pleine : −15,96 / −17,24 : **1,28 dB** ;
  - Cloche, 48, la note tenue sur la mesure éclaircie : −14,62 / −16,01 : **1,39 dB** ; 49, la même note sous le pic complet : −13,83 / −14,62 : **0,79 dB** (une note tenue sous un sommet complet : enterrée d'après la règle, laissée à −4 dB pour ne pas dépasser davantage la basse) ;
  - Cloche, 57–64, la phrase longue : −15,90 / −17,67 : **1,77 dB** ;
  - Cloche, 73–76 et 77–80, la dernière voix seule avec la nappe : **2,15 dB** et **2,24 dB**.
  - Accroche et cloche ne jouent jamais ensemble, sauf la note tenue de 48–49.
  - Premier tour, au panneau Niveau (accroche à −9 dB, cloche à −8 dB, sans couloirs) : accroche 1,1 / 4,1 / 4,2 / 1,1 / 1,2 dB ; cloche 0,9 / 0,7 / 0,4 / 1,0 / 3,3 / 3,3 dB.

**Niveaux par section** (export) : 1–16 −14,7 ; 17–24 −18,0 ; 25–32 −16,3 ; 33–40 −16,0 ; 41–48 −14,9 ; 49–56 −14,9 ; 57–64 −15,9 ; 65–72 −19,4 ; 73–80 −19,7 dBFS RMS ; crête −0,3 dBFS, facteur de crête 15,9 dB. Le premier pic est le plus fort, de 0,2 dB seulement : le Compressor du master tient les deux pics au même niveau.

**Humaniser** : le Swing du charley ; rien d'autre.

**Laissé à l'oreille** : la force du pompage de la nappe ; le poids de la note tenue à 49 ; la longueur de la queue finale ; la différence de niveau entre les deux pics (0,2 dB mesuré, à juger à l'écoute).

**Version suivante** : un vrai bruit filtré avant la montée ; l'accroche doublée à l'octave au premier pic ; un arpège écrit note à note pour la dernière voix.

**Vérifié** : le contrôle de la fiche (ci-dessous), les notes du projet Faulk comparées à la fiche clip par clip (22 clips mélodiques, `check-notes.txt`), les niveaux et les écarts des leads sur les exports. **Non vérifié** : l'écoute (agent sans oreilles), la somme mono.

## Contrôle

```

[drums] 'Beat A'  bars=1 grid=16 notes=6

[drums] 'Charley A'  bars=1 grid=16 notes=12
  NOTE   no kick in this pattern: fine if another part carries the pulse

[notes] 'Accroche A'  bars=4 grid=8 notes=10
  OK     all 10 notes are in D major pentatonic
  INFO   contour: range 12 semitones, highest note occurs 1x, steps 5 / leaps 4, up 12 / down 16 semitones, 2.5 notes per bar

[notes] 'Pad A'  bars=4 grid=1 notes=12
  OK     all 12 notes are in D major

[notes] 'Bass A'  bars=4 grid=8 notes=21
  OK     all 21 notes are in D major
  INFO   contour: range 11 semitones, highest note occurs 1x, steps 1 / leaps 7, up 23 / down 28 semitones, 5.2 notes per bar

[notes] 'Arp A'  bars=4 grid=1 notes=12
  OK     all 12 notes are in D major

[drums] 'Beat pouls'  bars=1 grid=16 notes=4

[notes] 'Pad B'  bars=8 grid=1 notes=12
  OK     all 12 notes are in D major

[notes] 'Arp B'  bars=8 grid=1 notes=12
  OK     all 12 notes are in D major

[notes] 'Bass pédale'  bars=2 grid=8 notes=8
  OK     all 8 notes are in D major
  INFO   contour: range 12 semitones, highest note occurs 1x, steps 0 / leaps 2, up 12 / down 12 semitones, 4.0 notes per bar
  INFO   contour: all steps or all leaps; strong lines balance the two

[notes] 'Contre-chant'  bars=8 grid=8 notes=14
  OK     all 14 notes are in D major
  INFO   contour: range 10 semitones, highest note occurs 1x, steps 9 / leaps 4, up 18 / down 13 semitones, 1.8 notes per bar

[notes] 'Pad C'  bars=4 grid=1 notes=12
  OK     all 12 notes are in D major

[notes] 'Arp C'  bars=4 grid=1 notes=12
  OK     all 12 notes are in D major

[notes] 'Bass C'  bars=4 grid=8 notes=21
  OK     all 21 notes are in D major
  INFO   contour: range 12 semitones, highest note occurs 1x, steps 1 / leaps 7, up 17 / down 22 semitones, 5.2 notes per bar

[drums] 'Beat levée'  bars=1 grid=16 notes=7

[notes] 'Note tenue'  bars=16 grid=2 notes=1

[notes] 'Pad E'  bars=4 grid=1 notes=12
  OK     all 12 notes are in E major

[notes] 'Arp E'  bars=4 grid=1 notes=12
  OK     all 12 notes are in E major

[notes] 'Bass E'  bars=4 grid=8 notes=21
  OK     all 21 notes are in E major
  INFO   contour: range 11 semitones, highest note occurs 1x, steps 1 / leaps 7, up 23 / down 28 semitones, 5.2 notes per bar

[notes] 'Accroche E'  bars=4 grid=8 notes=10
  OK     all 10 notes are in E major pentatonic
  INFO   contour: range 12 semitones, highest note occurs 1x, steps 5 / leaps 4, up 12 / down 16 semitones, 2.5 notes per bar

[notes] 'Pad D'  bars=8 grid=1 notes=12
  OK     all 12 notes are in E major

[notes] 'Arp D'  bars=8 grid=1 notes=12
  OK     all 12 notes are in E major

[notes] 'Bass pédale E'  bars=2 grid=8 notes=8
  OK     all 8 notes are in E major
  INFO   contour: range 12 semitones, highest note occurs 1x, steps 0 / leaps 2, up 12 / down 12 semitones, 4.0 notes per bar
  INFO   contour: all steps or all leaps; strong lines balance the two

[notes] 'Chant long'  bars=8 grid=8 notes=19
  OK     all 19 notes are in E major
  INFO   contour: range 10 semitones, highest note occurs 1x, steps 13 / leaps 5, up 21 / down 23 semitones, 2.4 notes per bar

[notes] 'Dernière voix'  bars=8 grid=8 notes=14
  OK     all 14 notes are in E major pentatonic
  INFO   contour: range 12 semitones, highest note occurs 1x, steps 6 / leaps 7, up 21 / down 25 semitones, 1.8 notes per bar

[notes] 'Pad fin'  bars=8 grid=1 notes=9
  OK     all 9 notes are in E major

[arrangement] tempo=122
  Pic1           bars   1-16  (16) 6 parts
                 edits: Beat A [to=16.3]; Charley A [to=16.3]; Bass A [to=16.3]
  Dépouille      bars  17-24  ( 8) 2 parts
  Repousse       bars  25-40  (16) 7 parts
                 edits: Beat pouls [to=33]; Beat A [from=33]; Charley A [from=33]; Arp B [from=33]
  Pic2           bars  41-56  (16) 12 parts
                 edits: Beat A [mute=48]; Beat levée [from=48 to=49]; Charley A [mute=48]; Bass C [to=49]; Bass E [from=49]; Pad C [to=49]; Pad E [from=49]; Arp C [to=49]; Arp E [from=49]; Accroche A [to=49]; Accroche E [from=49]
  Dissout        bars  57-72  (16) 6 parts
                 edits: Beat pouls [to=61]; Charley A [to=65]; Bass pédale E [to=69]; Arp D [to=65]; Chant long [to=65]
  Voix           bars  73-80  ( 8) 2 parts
  total 80 bars

[automation] 'Accroche coupure'  part='Accroche A' cc=74 (cutoff) curve=step points=5

[automation] 'Nappe coupure'  part='Pad A' cc=74 (cutoff) curve=step points=6

[automation] 'Nappe volume'  part='Pad A' cc=7 (volume) curve=step points=5

[automation] 'Accroche volume'  part='Accroche A' cc=7 (volume) curve=step points=3

[automation] 'Cloche volume'  part='Contre-chant' cc=7 (volume) curve=step points=4

[automation] 'Batterie volume'  part='Beat A' cc=7 (volume) curve=step points=2
  NOTE   target is a drum pattern: the CC goes to MIDI channel 10

[automation] 'Arp volume'  part='Arp A' cc=7 (volume) curve=step points=2

RESULT ok
```
