# Second souffle

## Brief et contraintes

Instrumental électronique mélodique, clair puis plus clair encore, 122 bpm, **Ré majeur** puis **Mi majeur** à partir de la mesure 61, 88 mesures (2 min 53). Le titre : un morceau qui s'éteint sur une seule note, et que cette note fait repartir, plus lentement d'abord, puis un ton plus haut.

Form: F9 Fausse fin, puis une seconde vie

Profil : drifting-cycles

- **Tempo** : 122 bpm, 4/4, la lecture « danse » du profil (118–126), avec une relance en demi-temps de 45 à 60 (la batterie seule passe en demi-temps, le tempo ne change pas).
- **Tonalité** : Ré majeur (1–60), Mi majeur (61–88) : la levée tardive d'un ton du profil, à 69 % du morceau.
- **Palette par rôles** (sept pistes) : pouls = batterie (grosse caisse, clap) ; charley sur sa piste, balancé ; basse = un sub propre, capable de tenir une pédale ; arpège = une voix pincée, des accords tenus qu'un arpégiateur déroule ; harmonie = nappe douce et large, qui pompe sous la grosse caisse ; lead 1 = l'accroche, un carré adouci et légèrement désaccordé ; lead 2 = la voix, un sinus, qui tient la note de la fausse fin puis chante la longue phrase du dernier tiers.
- **Longueur** : 88 mesures (352 temps, 2 min 53 à 122 bpm).
- **Forme** : F9. Le brief écarte F6, F7, F1, F3 et F8 ; le profil nomme F4, F9, F10 et F1 : F1 écartée, F10 a servi il y a six fiches, F9 jamais. F9 est celle dont l'idée sert le mieux le profil : sa « dernière note en pédale » est la pédale du profil, son « vrai sommet dans une nouvelle tonalité » est la levée tardive. Carte de `forms.md` : échelle courte 1–40 (sommet vers 28, dissoute en une note à 40), queue 41–44, relance en demi-temps 45–60 (batterie d'abord, basse ensuite), vrai sommet 61–84 dans une nouvelle tonalité avec la première mélodie à la basse, coupure 85–88. Écart avec la carte : la nouvelle tonalité est un ton plus haut (le profil : un ton ou une tierce mineure), pas une quarte.

Trois contraintes (deux gestes du profil, une de moi) :

1. *(profil, geste 3)* **Une pédale sous des accords qui bougent, et la basse ne bouge que sur le premier temps du sommet** : la note La tient de 37 à 60 (la voix seule, puis l'arpège en octaves, puis la basse à partir de 53) sous Ré – Fa♯ m7 – Si m7 – Mi sus4 ; la basse quitte le La à 61.1.
2. *(profil, geste 2)* **Une levée tardive de deux demi-tons**, à la mesure 61 (69 %), avec la mesure 60 amincie (ni batterie, ni charley, ni arpège) et une note tenue à travers la coupure (le Si4 de la voix, de 59 à 62 : sixte de Ré, quinte de Mi).
3. *(moi)* **L'accroche ne change jamais de notes** : huit notes sur cinq hauteurs (Ré, Mi, Fa♯, La, Si), les mêmes à chaque énoncé ; seuls changent les accords dessous, sa hauteur d'un ton à la levée, et sa place (à la basse à partir de 61).

Signature du profil, posée exprès : (a) la basse qui tient une note sous des accords qui bougent pendant une section (53–60), puis bouge au premier accord de la suivante (61.1) ; (b) la même mélodie avec d'autres accords dessous : l'accroche sur le cycle lent (17–24), sur le cycle rapide (25–36), sur la pédale (53–60), puis à la basse sous le cycle de Mi (61–84).

Ce que je garde du profil : un cycle par section avec un accord d'ancrage (Sol maj7 puis Si m7), accords étendus (add9, maj7, m7, sus4), la pédale, la levée d'un ton, l'accord sus tenu et résolu au sommet (Mi sus4 sur 51–52 et 59–60, résolu en Mi à 61 : le La descend au Sol♯), l'intro sans accords (arpège et basse seuls), un roulement seulement avant un changement de section (mesure 24), le balancement sur le charley seul, la nappe qui pompe, la longue phrase chantée dans le dernier tiers (69–84), basse et leads au centre, nappe large. Ce que je plie : le lead « empilé et désaccordé » est un carré avec un chorus léger. Ce que je laisse : les montées de bruit filtré (Faulk n'a pas de source de bruit), les voix découpées.

## Catalogue d'attributs (profil drifting-cycles, adapté)

- **Tempo** : 122 bpm, lecture danse ; demi-temps de la batterie sur 45–60.
- **Mode et harmonie** : Ré majeur, puis Mi majeur ; quatre cycles de quatre accords, deux mesures par accord (lent) ou une (rapide) ; add9, maj7, m7, sus4 ; une section en pédale ; une levée d'un ton.
- **Son** : un carré désaccordé pour l'accroche, une couche arpégée, une nappe chaude et large, un sub propre, le pompage par sidechain.
- **Rythme** : quatre temps au sol, demi-temps au milieu ; un roulement avant le premier sommet ; balancement sur le charley seulement.
- **Mélodie** : une accroche de huit notes énoncée tôt (mesure 17), ré-harmonisée et jamais réécrite ; une longue phrase chantée dans le dernier tiers.
- **Forme** : par sections, intro sans accords ; F9.
- **Mix** : bas-médiums pleins, sub propre, nappe large, basse et leads au centre.

## Boucle de départ

Le pouls d'abord, puis l'arpège et la basse (ce sont eux qui ouvrent le morceau), puis la nappe et l'accroche.

```pattern drums "Beat A" bars=1 grid=16
Kick  |x...x...x...x...|
Clap  |....x.......x...|
```

Quatre temps au sol, le clap sur 2 et 4.

```pattern drums "Hat A" bars=1 grid=16
CHat  |o.xoo.xoo.xoo.xo|
```

Le charley en doubles croches avec un trou : le contretemps fort, les voisines fantômes. C'est la seule partie balancée (Swing en 1/16 sur sa piste) : la dernière double croche de chaque temps arrive en retard.

```pattern notes "Arp A" bars=8 grid=4 octave=4 key="D major" role=arp
D4+A4+E5 - - - | - - - - | D4+B4+F#5 - - - | - - - - | D4+B4+F#5 - - - | - - - - | E4+A4+D5 - - - | - - - - |
```

Les accords tenus que l'arpégiateur (Cascade, ordre montant) déroule, en croches dans l'intro puis en doubles croches : Ré add9, Si m, Sol maj7 (les mêmes trois notes que Si m, la basse fait la différence), La sus4. Deux mesures par accord.

```pattern notes "Bass A" bars=8 grid=8 octave=2 key="D major" role=bass
D2 - - D2 - . D3 . | D2 - - D2 - . A2 . | B1 - - B1 - . B2 . | B1 - - B1 - . F#2 . | G1 - - G1 - . G2 . | G1 - - G1 - . D2 . | A1 - - A1 - . A2 . | A1 - - A1 - . E2 . |
```

La fondamentale posée deux fois par mesure, puis l'octave ou la quinte sur le quatrième temps. Cycle lent : Ré, Si, Sol, La.

```pattern notes "Pad A" bars=8 grid=4 octave=3 key="D major" role=pad
F#3+A3+E4 - - - | - - - - | F#3+A3+D4 - - - | - - - - | F#3+B3+D4 - - - | - - - - | E3+A3+D4 - - - | - - - - |
```

La nappe du cycle lent, sans les fondamentales : une voix bouge à chaque accord, les deux autres restent.

```pattern notes "Hook A" bars=4 grid=8 octave=4 key="D major" role=hook
F#4 - . A4 . B4 - - | D5 - - - - - . . | B4 - . D5 . E5 - - | A4 - - - - - . . |
```

L'accroche : huit notes, cinq hauteurs, un seul sommet (Mi5, mesure 3). Chaque mesure commence sur une note qui tient sous les quatre cycles (Fa♯, Ré, Si, La).

## Variations

Générations, une chose changée à chaque fois :

1. **Beat roll** (rythme) : la mesure 24, le roulement du clap avant le premier sommet, deux fantômes puis deux coups.

```pattern drums "Beat roll" bars=1 grid=16
Kick  |x...x...x...x.x.|
Clap  |....x.......ooxx|
```

2. **Bass B** (rythme, harmonie) : la basse du premier sommet, à contretemps, sur le cycle rapide Sol – La – Si m – Fa♯ m.

```pattern notes "Bass B" bars=4 grid=16 octave=1 key="D major" role=bass
. . G1 . . . G1 . . . G1 . . . G2 . | . . A1 . . . A1 . . . A1 . . . A2 . | . . B1 . . . B1 . . . B1 . . . B2 . | . . F#1 . . . F#1 . . . F#1 . . . F#2 . |
```

3. **Arp B** (harmonie) : les accords du cycle rapide pour l'arpégiateur, une mesure chacun : Sol maj7, La, Si m, Fa♯ m7.

```pattern notes "Arp B" bars=4 grid=4 octave=4 key="D major" role=arp
D4+B4+F#5 - - - | E4+A4+C#5 - - - | D4+B4+F#5 - - - | C#4+A4+E5 - - - |
```

4. **Pad B** (harmonie) : la nappe du cycle rapide.

```pattern notes "Pad B" bars=4 grid=4 octave=3 key="D major" role=pad
F#3+B3+D4 - - - | E3+A3+C#4 - - - | F#3+A3+D4 - - - | E3+A3+C#4 - - - |
```

5. **Voix N** (forme) : la note seule, La4, sur laquelle le morceau « finit » (37–40).

```pattern notes "Voix N" bars=4 grid=4 octave=4 key="D major" role=lead
A4 - - - | - - - - | - - - - | - - - - |
```

6. **Beat H** (rythme) : la batterie de la relance, en demi-temps : le clap sur le troisième temps.

```pattern drums "Beat H" bars=1 grid=16
Kick  |x.........x.....|
Clap  |........x.......|
```

7. **Arp P** (harmonie) : la pédale. Deux La à l'octave, que l'arpégiateur fait battre en croches.

```pattern notes "Arp P" bars=2 grid=4 octave=3 key="D major" role=arp
A3+A4 - - - | - - - - |
```

8. **Pad C** (harmonie) : le cycle de la pédale, deux mesures par accord : Ré, Fa♯ m7, Si m7, Mi sus4. Le Mi sus4 n'est pas dans Ré majeur par hasard : c'est la porte vers Mi.

```pattern notes "Pad C" bars=8 grid=4 octave=3 key="D major" role=pad
F#3+A3+D4 - - - | - - - - | E3+A3+C#4 - - - | - - - - | F#3+B3+D4 - - - | - - - - | A3+B3+E4 - - - | - - - - |
```

9. **Bass P** (harmonie) : la pédale de la basse, La1 tenu deux mesures.

```pattern notes "Bass P" bars=2 grid=4 octave=1 key="D major" role=bass
A1 - - - | - - - - |
```

10. **Voix T** (forme) : la note tenue à travers la coupure, Si4. Dans Faulk c'est une seule note de quatre mesures, de 59 à 62 ; la notation ne sait pas tenir une note d'une section à l'autre, elle l'écrit en deux fois deux mesures (ré-attaquée à 61).

```pattern notes "Voix T" bars=2 grid=4 octave=4 role=lead
B4 - - - | - - - - |
```

11. **Pad E** (harmonie) : le cycle du vrai sommet, en Mi, une mesure par accord : Mi maj7, Do♯ m7, La maj7, Si. Le Sol♯3 du premier accord est la résolution du La3 du Mi sus4.

```pattern notes "Pad E" bars=4 grid=4 octave=3 key="E major" role=pad
G#3+B3+D#4 - - - | G#3+B3+E4 - - - | G#3+C#4+E4 - - - | F#3+B3+D#4 - - - |
```

12. **Arp E** (harmonie) : les accords de Arp A un ton plus haut et deux fois plus vite : Mi add9, Do♯ m, La maj7, Si sus4.

```pattern notes "Arp E" bars=4 grid=4 octave=4 key="E major" role=arp
E4+B4+F#5 - - - | E4+C#5+G#5 - - - | E4+C#5+G#5 - - - | F#4+B4+E5 - - - |
```

13. **Bass C** (forme) : la première mélodie à la basse. L'accroche un ton plus haut et deux octaves plus bas ; chaque début de mesure est une note de l'accord (tierce de Mi, tierce de Do♯ m, tierce de La, fondamentale de Si). Dans Faulk : les notes de Hook A copiées dans un clip de la basse, `-22` dans Hauteur.

```pattern notes "Bass C" bars=4 grid=8 octave=2 key="E major" role=bass
G#2 - . B2 . C#3 - - | E3 - - - - - . . | C#3 - . E3 . F#3 - - | B2 - - - - - . . |
```

14. **Voix L** (mélodie) : la longue phrase chantée du dernier tiers, huit mesures, un seul sommet (Si5, mesure 6).

```pattern notes "Voix L" bars=8 grid=8 octave=5 key="E major" role=lead
B4 - - - - - E5 - | G#5 - - - - - E5 - | F#5 - - - E5 - C#5 - | D#5 - - - - - . . | E5 - - - - - G#5 - | B5 - - - - - G#5 - | A5 - - - G#5 - E5 - | F#5 - - - - - - - |
```

15. **Hook E** (registre) : l'accroche un ton plus haut, pour 77–84, par-dessus sa propre copie à la basse. Dans Faulk : une copie du clip, `+2` dans Hauteur.

```pattern notes "Hook E" bars=4 grid=8 octave=4 key="E major" role=hook
G#4 - . B4 . C#5 - - | E5 - - - - - . . | C#5 - . E5 . F#5 - - | B4 - - - - - . . |
```

Procédé de structure (« Progressing ») : la décision sur le silence (41–44, quatre mesures où il ne reste que des queues d'écho), et l'harmonie parallèle de la levée (tout le matériau du sommet est celui du début un ton plus haut, sauf la voix).

## Arrangement

Form: F9 Fausse fin, puis une seconde vie

```arrangement tempo=122
section Intro         1-8   : Arp A, Bass A [from=5]
section MonteeI       9-16  : Beat A, Bass A, Arp A, Pad A
section MonteeII     17-24  : Beat A [mute=24], Beat roll [from=24], Hat A, Bass A, Arp A, Pad A, Hook A
section SommetI      25-36  : Beat A, Hat A, Bass B, Arp B, Pad B, Hook A
section Dissolution  37-40  : Hat A [to=38], Arp B [to=38], Pad B [to=39], Voix N
section FausseFin    41-44  :
section RelanceI     45-52  : Beat H, Arp P, Pad C
section RelanceII    53-60  : Beat H [mute=60], Hat A [mute=60], Arp P [mute=60], Pad C, Bass P, Hook A, Voix T [from=59]
section SommetIIa    61-68  : Beat A, Hat A, Bass C, Arp E, Pad E, Voix T [to=63]
section SommetIIb    69-76  : Beat A, Hat A, Bass C, Arp E, Pad E, Voix L
section SommetIIc    77-84  : Beat A, Hat A, Bass C, Arp E, Pad E, Voix L, Hook E
section Coupure      85-88  : Beat A [to=85.2], Bass C [to=86], Arp E [to=86], Pad E [to=86]
```

Cycles d'accords par section :

- **Intro, Montée I, Montée II** (1–24) : Ré add9 – Si m7 – Sol maj7 – La sus4, deux mesures chacun (I – vi – IV – V sus), trois fois ; l'intro n'a pas d'accords plaqués (arpège, puis basse à 5).
- **Sommet I** (25–36) : Sol maj7 – La – Si m7 – Fa♯ m7, une mesure chacun (IV – V – vi – iii), trois fois. Ancre : Sol maj7.
- **Dissolution** (37–40) : Sol maj7, La, puis la note La seule.
- **Fausse fin** (41–44) : rien que des queues.
- **Relance I et II** (45–60) : Ré – Fa♯ m7 – Si m7 – Mi sus4 sur la pédale de La, deux mesures chacun, deux fois. Ancre : Si m7.
- **Sommet II** (61–84) : Mi maj7 – Do♯ m7 – La maj7 – Si (I – vi – IV – V en Mi), une mesure chacun, six fois.
- **Coupure** (85–88) : Mi maj7 une mesure, puis plus rien.

Coutures :

- 4 → 5 : la basse entre au milieu de l'intro (hésitation : quatre mesures d'arpège seul).
- 16 → 17 : l'arpège passe des croches aux doubles croches (couloir Division), le charley et l'accroche entrent.
- 24 → 25 : le roulement du clap (mesure 24) ; l'harmonie se met à changer à chaque mesure.
- 36 → 37 : la batterie et la basse sortent d'un coup ; le charley et l'arpège tiennent une mesure de plus, la nappe deux ; la voix pose le La.
- 40 → 41 : la voix s'éteint (couloir de volume) ; quatre mesures de queue.
- 44 → 45 : la batterie revient seule en demi-temps avec la pédale en octaves et la nappe.
- 52 → 53 : la basse entre sur la pédale, l'accroche revient sur les nouveaux accords.
- 60 → 61 : **la levée**. Mesure 60 amincie (nappe, pédale de basse, accroche et le Si4 tenu) ; à 61.1 tout revient un ton plus haut, la basse quitte le La pour le Sol♯, le Mi sus4 se résout.
- 84 → 85 : un dernier accord d'une mesure ; coupure nette à 86.

Événements uniques :

1. **24** : le roulement du clap, le seul du morceau.
2. **37–40** : le morceau dissous en une seule note.
3. **41–44** (structurel) : la fausse fin, quatre mesures sans aucune partie.
4. **45** (structurel) : la batterie relit le tempo en demi-temps.
5. **59–62** : le Si4 tenu à travers la levée.
6. **61.1** : la levée d'un ton, la basse bouge, l'accroche passe à la basse (échange de rôles).
7. **86** : la coupure.

Arc : une échelle courte (sommet à 25–36), dissoute, « finie » à 41 ; puis la seconde vie : demi-temps sur une pédale, et le vrai sommet à 61–84 (69 à 95 % du morceau), plus haut par la tonalité et par la voix, pas par le nombre de parties (six, comme au premier).

## Automation

```automation "Arp division" part="Arp A" cc=20 curve=step
1.1 48, 17.1 64, 37.1 48, 61.1 64
```

La Division de l'arpégiateur, en paliers : croches (48) dans l'intro et la première montée, doubles croches (64) à partir de 17, croches à nouveau de la dissolution à la fin de la pédale, doubles croches au vrai sommet.

```automation "Arp cutoff" part="Arp A" param=cutoff curve=ease-in
1.1 40, 24.4 95 step, 25.1 100 linear, 37.1 100 linear, 40.4 50 step, 45.1 50 ease-in, 60.4 90 step, 61.1 110
```

Le passe-bas de l'arpège : 500 Hz à 2,5 kHz sur toute la montée, lent puis rapide ; 3 kHz au premier sommet ; il se referme à 700 Hz pendant la dissolution ; il se rouvre de 700 Hz à 2 kHz sous la pédale ; 4 kHz au vrai sommet. 40 = 500 Hz, 50 = 700 Hz, 90 = 2 kHz, 95 = 2,5 kHz, 100 = 3 kHz, 110 = 4 kHz.

```automation "Accroche cutoff" part="Hook A" param=cutoff curve=ease-in
17.1 64, 25.1 64, 36.4 90 step, 53.1 64 step, 77.1 64, 84.4 90
```

Le passe-bas de l'accroche : 900 Hz, ouvert jusqu'à 1,8 kHz sur le premier sommet (une octave, sans baisse de volume), refermé pour la relance, rouvert sur 77–84. 64 = 900 Hz, 90 = 1,8 kHz.

```automation "Voix volume" part="Voix N" param=volume curve=step
37.1 100 linear, 39.1 100 ease-out, 40.4 30 step, 59.1 104
```

Le volume de la voix : −8 dB tenu deux mesures, puis une chute rapide puis lente de 39 jusqu'à −30 dB à la fin de la mesure 40 (la fausse fin) ; −6,5 dB à partir de la note tenue de 59 et pour toute la longue phrase. 100 = −8 dB, 104 = −6,5 dB, 30 = −30 dB. Corrigé après la première lecture au panneau Niveau : la chute partait de 37 et la voix se lisait 0,9 dB sur sa propre section ; à −8 dB la longue phrase se lisait 0,6 dB.

```automation "Accroche volume" part="Hook A" param=volume curve=step
17.1 96, 77.1 100
```

Ajouté après la lecture au panneau Niveau : l'accroche à −9 dB, −8 dB sur 77–84 où elle joue sous la voix (elle s'y lisait 0,9 à 1,0 dB). 96 = −9 dB, 100 = −8 dB.

```automation "Nappe volume" part="Pad A" param=volume curve=step
1.1 90, 45.1 100, 53.1 90
```

Le volume de la nappe en paliers : −12 dB, −9,5 dB quand elle porte l'harmonie seule avec la batterie (45–52), −12 dB ensuite. 90 = −12 dB, 100 = −9,5 dB.

## Notes de finition

Sons (Faulk), chacun parti d'un preset d'usine de l'Oscillator puis tordu :

- **Basse** : Round Bass tel quel (un sub propre).
- **Arp** : Cascade (ordre Montant, Division automatisée 1/8 – 1/16, durée 80 %) devant Glass Pluck passé en dent de scie ; Filter passe-bas automatisé (500 Hz à 4 kHz) ; Echo 1/8 pointé (retour 30 %, mélange 20 %) ; Reverb « Piece » (taille 40 %, amortissement 50 %, mélange 20 %).
- **Nappe** : Soft Pad, attaque 300 ms ; Compressor à l'écoute de la batterie (seuil −30 dB, ratio 4) pour le pompage ; Bloom Ensemble (phase stéréo 150, tonalité 300 Hz, mélange 45 %) ; Reverb (taille 80 %, amortissement 70 %, mélange 45 %).
- **Accroche** (lead 1) : Square Lead ; Filter passe-bas automatisé (900 Hz à 1,8 kHz) ; Bloom Chorus (phase stéréo 90, mélange 25 %) pour le désaccord ; Reverb « Piece » (pré-délai 40 ms, mélange 20 %).
- **Voix** (lead 2) : Oscillator en sinus, attaque 30 ms, maintien 100 % (70 % au premier tour : les notes longues retombaient de 3 dB), relâchement 600 ms ; Echo 1/4 (retour 50 %, mélange 30 %) pour la queue de la fausse fin ; Reverb « Piece » (mélange 25 %).
- **Batterie** : Drums d'usine. **Charley** : Drums sur sa piste, derrière Swing (grille 1/16, quantité 58 %).
- **Master** : Compressor (seuil −12 dB, ratio 2, compensation 10 dB), Ceiling −0,3 dB.

Mix: Batterie: −10 dB, C, avant (pas de Reverb), pas de largeur, 40–100 Hz et le claquement du clap
Mix: Basse: −6 dB, C, avant (pas de Reverb, pas de Filter : Round Bass, un triangle), pas de largeur, 40–250 Hz (Fa♯1 à Fa♯3)
Mix: Charley: −18 dB, L25 (sa piste Drums, derrière Swing 1/16 à 58 %), milieu (pas de Reverb), pas de largeur, au-dessus de 5 kHz
Mix: Arp: −13 dB, R20 (à l'opposé du charley), milieu (Echo 1/8 pointé retour 0,3 mélange 0,2 ; Reverb « Piece » taille 0,4 amortissement 0,5 mélange 0,2 ; Filter passe-bas 500 Hz à 4 kHz par couloir), pas de largeur, 220 Hz–4 kHz (La3 à Sol♯5)
Mix: Nappe: −12 dB (couloir en paliers : −9,5 dB sur 45–52), C, arrière (Reverb taille 0,8 amortissement 0,7 mélange 0,45), Bloom ensemble stereo_phase 150 mélange 0,45 tonalité 300 Hz, Compressor à l'écoute de la batterie (seuil −30 dB, ratio 4), 165 Hz–2 kHz (Mi3 à Mi4)
Mix: Accroche: −9 dB par un couloir de volume en paliers (3 dB sous le fader de la basse ; −8 dB sur 77–84), C, bord avant de la pièce (Reverb « Piece » taille 0,4 amortissement 0,5 mélange 0,2 pré-délai 0,04 ; Filter passe-bas 900 Hz à 1,8 kHz sur 25–36 et 77–84, une octave, sans baisse de volume), Bloom chorus stereo_phase 90 mélange 0,25, 370 Hz–2 kHz (Fa♯4 à Fa♯5)
Mix: Voix: −8 dB puis −6,5 dB à partir de 59 par un couloir de volume (0,5 dB sous le fader de la basse, jamais au-dessus ; chute à −30 dB sur 39–40), C, bord avant de la pièce (Echo 1/4 retour 0,5 mélange 0,3 ; Reverb « Piece » taille 0,4 amortissement 0,5 mélange 0,25), pas de largeur, 440 Hz–1 kHz (La4 à Si5), filtre ouvert (sinus)
Mono check: 1, 3 et 4 par lecture (batterie, basse et les deux leads à C ; Bloom sur la nappe, tonalité 300 Hz, mélange 0,45, et sur l'accroche, mélange 0,25 ; aucune piste à fond d'un côté) ; 2 sans objet (pas de paire en miroir). Balance lue sur le rendu : gauche −16,62, droite −16,57 dBFS RMS sur tout le morceau (droite 0,06 dB plus forte) ; sections denses 0,0 à 0,2 dB ; intro 0,3 dB à droite (l'arpège à R20) ; dissolution 1,1 dB à gauche ; queue 1,9 dB à gauche ; l'oreille reste à faire
Lead check: Accroche, filtre fermé, mesures 17–24 : −14,9 dBFS RMS, −16,3 sans le lead : 1,4 dB (panneau Niveau ; les deux exports : −14,86, −16,30 : 1,44 dB) ; début de l'ouverture, mesures 25–28 : −15,4, −17,1 sans : 1,6 dB (exports : 1,60) ; fin de l'ouverture, mesures 33–36 : −15,7, −17,1 sans : 1,4 dB (exports : 1,37) ; filtre fermé sur la pédale, mesures 53–59 : −15,6, −17,7 sans : 2,1 dB ; sous la voix, mesures 77–80 : −13,8, −15,0 sans : 1,2 dB ; fin de la seconde ouverture, mesures 81–84 : −14,2, −15,3 sans : 1,1 dB (ouvertures bornées à une octave, 900 Hz à 1,8 kHz, sans baisse de volume ; 1,0 et 0,9 dB avant le palier à −8 dB)
Lead check: Voix, la longue phrase seule, mesures 69–76 : −15,1 dBFS RMS, −16,6 sans le lead : 1,5 dB (panneau Niveau ; les deux exports : −15,11, −16,61 : 1,50 dB) ; avec l'accroche, mesures 77–84 : −14,2, −15,3 sans : 1,1 dB (les deux leads coupés ensemble, exports : −13,98, −16,61 : 2,6 dB) ; la note tenue à travers la levée, mesures 59–62 : −14,4, −16,6 sans : 2,2 dB ; là où la forme la laisse presque seule, dissolution 37–40 : −24,8, −28,6 sans : 3,8 dB (exports : −24,65, −28,25 : 3,6 dB), sans objet. Trois tours au panneau, sans export : au premier (−8 dB partout, maintien 70 %, chute dès 37) 0,9 dB sur 37–40, 0,9 sur 59–62, 0,6 sur 69–76, 0,4 sur 77–84 (enterrée) ; au deuxième (−6,5 dB dès 59, chute à 39) 2,4 / 1,2 / 0,8 / 0,6 ; au troisième (maintien 100 %) les chiffres ci-dessus

Humanisation : le balancement du charley (Swing 1/16, 58 %) ; rien d'autre, les notes sont droites.

Laissé à l'oreille : la couleur de l'accroche et son chorus, le niveau du charley, les quatre mesures de la fausse fin (−63,8 dBFS RMS : presque le silence, la queue de l'écho de la voix ne porte pas huit secondes), la dissolution (−24,6 dBFS RMS), le pompage de la nappe.

Master mesuré : crête −0,3 dBFS, −16,6 dBFS RMS, facteur de crête 16,3 dB. RMS par section : intro −22,3 ; montée I −16,8 ; montée II −14,9 ; sommet I −15,5 ; dissolution −24,6 ; fausse fin −63,8 ; relance I −20,6 ; relance II −15,4 ; sommet II −15,9 puis −15,1 puis −14,0 ; coupure −17,4 dBFS. Le vrai sommet (77–84) se lit 1,5 dB au-dessus du premier.

Version suivante : une montée de bruit filtré avant 61 (pas de source de bruit dans Faulk aujourd'hui) ; une queue qui tient vraiment les quatre mesures de la fausse fin (retour d'écho plus long, ou une nappe très basse) ; un cycle plus riche pour 77–84.

## Contrôle

`python sheet_tool.py check fiche-second-souffle.md` :

```
[drums] 'Beat A'  bars=1 grid=16 notes=6

[drums] 'Hat A'  bars=1 grid=16 notes=12
  NOTE   no kick in this pattern: fine if another part carries the pulse

[notes] 'Arp A'  bars=8 grid=4 notes=12
  OK     all 12 notes are in D major

[notes] 'Bass A'  bars=8 grid=8 notes=24
  OK     all 24 notes are in D major
  INFO   contour: range 19 semitones, highest note occurs 1x, steps 0 / leaps 15, up 76 / down 74 semitones, 3.0 notes per bar
  INFO   contour: all steps or all leaps; strong lines balance the two

[notes] 'Pad A'  bars=8 grid=4 notes=12
  OK     all 12 notes are in D major

[notes] 'Hook A'  bars=4 grid=8 notes=8
  OK     all 8 notes are in D major
  INFO   contour: range 10 semitones, highest note occurs 1x, steps 2 / leaps 5, up 13 / down 10 semitones, 2.0 notes per bar

[drums] 'Beat roll'  bars=1 grid=16 notes=10

[notes] 'Bass B'  bars=4 grid=16 notes=16
  OK     all 16 notes are in D major
  INFO   contour: range 17 semitones, highest note occurs 1x, steps 0 / leaps 7, up 48 / down 37 semitones, 4.0 notes per bar
  INFO   contour: all steps or all leaps; strong lines balance the two

[notes] 'Arp B'  bars=4 grid=4 notes=12
  OK     all 12 notes are in D major

[notes] 'Pad B'  bars=4 grid=4 notes=12
  OK     all 12 notes are in D major

[notes] 'Voix N'  bars=4 grid=4 notes=1
  OK     all 1 notes are in D major

[drums] 'Beat H'  bars=1 grid=16 notes=3

[notes] 'Arp P'  bars=2 grid=4 notes=2
  OK     all 2 notes are in D major

[notes] 'Pad C'  bars=8 grid=4 notes=12
  OK     all 12 notes are in D major

[notes] 'Bass P'  bars=2 grid=4 notes=1
  OK     all 1 notes are in D major

[notes] 'Voix T'  bars=2 grid=4 notes=1

[notes] 'Pad E'  bars=4 grid=4 notes=12
  OK     all 12 notes are in E major

[notes] 'Arp E'  bars=4 grid=4 notes=12
  OK     all 12 notes are in E major

[notes] 'Bass C'  bars=4 grid=8 notes=8
  OK     all 8 notes are in E major
  INFO   contour: range 10 semitones, highest note occurs 1x, steps 2 / leaps 5, up 13 / down 10 semitones, 2.0 notes per bar

[notes] 'Voix L'  bars=8 grid=8 notes=16
  OK     all 16 notes are in E major
  INFO   contour: range 12 semitones, highest note occurs 1x, steps 7 / leaps 8, up 24 / down 17 semitones, 2.0 notes per bar

[notes] 'Hook E'  bars=4 grid=8 notes=8
  OK     all 8 notes are in E major
  INFO   contour: range 10 semitones, highest note occurs 1x, steps 2 / leaps 5, up 13 / down 10 semitones, 2.0 notes per bar

[arrangement] tempo=122
  Intro          bars   1-8   ( 8) 2 parts
                 edits: Bass A [from=5]
  MonteeI        bars   9-16  ( 8) 4 parts
  MonteeII       bars  17-24  ( 8) 7 parts
                 edits: Beat A [mute=24]; Beat roll [from=24]
  SommetI        bars  25-36  (12) 6 parts
  Dissolution    bars  37-40  ( 4) 4 parts
                 edits: Hat A [to=38]; Arp B [to=38]; Pad B [to=39]
  FausseFin      bars  41-44  ( 4) 0 parts
  RelanceI       bars  45-52  ( 8) 3 parts
  RelanceII      bars  53-60  ( 8) 7 parts
                 edits: Beat H [mute=60]; Hat A [mute=60]; Arp P [mute=60]; Voix T [from=59]
  SommetIIa      bars  61-68  ( 8) 6 parts
                 edits: Voix T [to=63]
  SommetIIb      bars  69-76  ( 8) 6 parts
  SommetIIc      bars  77-84  ( 8) 7 parts
  Coupure        bars  85-88  ( 4) 4 parts
                 edits: Beat A [to=85.2]; Bass C [to=86]; Arp E [to=86]; Pad E [to=86]
  total 88 bars

[automation] 'Arp division'  part='Arp A' cc=20 (cc20) curve=step points=4

[automation] 'Arp cutoff'  part='Arp A' cc=74 (cutoff) curve=ease-in points=8

[automation] 'Accroche cutoff'  part='Hook A' cc=74 (cutoff) curve=ease-in points=6

[automation] 'Voix volume'  part='Voix N' cc=7 (volume) curve=step points=4

[automation] 'Accroche volume'  part='Hook A' cc=7 (volume) curve=step points=2

[automation] 'Nappe volume'  part='Pad A' cc=7 (volume) curve=step points=3

RESULT ok
```

Notes du projet Faulk relues contre la fiche (`check_notes.py`) : 16 clips mélodiques sur 16 identiques, mesure par mesure (hauteurs, positions, longueurs), sauf Voix T, écrit en une note de quatre mesures (59–62) là où la notation la coupe en deux ; les quatre clips de batterie relus dans `notes.tsv` (Beat A 6 notes, Beat roll 10, Beat H 3, Hat A 12).
