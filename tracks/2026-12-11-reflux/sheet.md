# Reflux

Instrumental électronique mélodique, lumineux puis nostalgique, 122 bpm, La majeur puis Si majeur, 80 mesures de 4/4 (2 min 37). Le morceau commence par son sommet : tout est là à la première mesure, l'accroche comprise. Le reste le commente : on le dépouille, on le laisse repousser sur une pédale de basse, on redit l'accroche sur d'autres accords, puis tout monte d'un ton et se défait, jusqu'à l'accroche seule sur une voix douce et un accord suspendu qui ne se résout pas.

## Brief et contraintes

Form: F1 Reverse arc (ouverture à froid sur le sommet)

Profil : drifting-cycles

- **Brief** : passage du 2026-12-11, profil de style **drifting-cycles**, forme imposée par le brief (**F1**, 80 mesures) ; rester en 4/4 (#1167) ; essayer le LFO de Ripple calé sur « 1 mesure » ; chaque lead doit se fondre dans le morceau (`mix.md` › Levels).
- **Tempo** : 122 bpm, lecture « danse » du profil (118–126), grosse caisse sur tous les temps.
- **Tonalité** : La majeur (1–56), avec un cycle vu depuis le relatif (Fa♯ mineur) au second sommet, sans changer d'armure ; **Si majeur** (57–80) après une montée d'un ton, le seul changement de tonalité.
- **Palette** (cinq rôles, sept pistes) : pouls (boîte à rythmes : grosse caisse et clap) ; charley sur sa piste, le seul à balancer ; basse (ronde, capable de tenir une pédale) ; nappe (dent de scie lente, large, pompée par la grosse caisse) ; arpège (les accords de la nappe arpégés par Cascade, son pincé) ; accroche (carré derrière un passe-bas), le lead du sommet ; chant (sinus), contre-chant du regain, longue phrase de la dissolution et dernière voix.
- **Longueur** : 80 mesures.
- **Contraintes** :
  1. (profil, geste 1) **Un cycle par section, avec un accord d'ancrage** : Ré (maj9 ou add9) est dans les trois cycles de La majeur ; le cycle 1 revient transposé après la montée.
  2. (profil, geste 2) **Une montée tardive d'un ton** à la mesure 57 (70 %), après une mesure allégée (56 : ni batterie ni basse) et une note commune, Mi, posée par le chant à 55 et redite à 57.
  3. (la mienne) **L'accroche a six notes et ne joue jamais rien d'autre** : même rythme, même contour partout ; seuls les accords dessous, le filtre et, à la montée, la hauteur changent.
- **Signatures du profil** : la même mélodie deux fois sur des accords différents (l'accroche sur le cycle 1 puis sur le cycle 3, mesures 1 et 41) ; une basse qui tient une note sous des accords qui bougent pendant une section (La, 25–40) et ne bouge qu'au premier temps de la suivante (Fa♯ à 41).
- **Hypothèses** : pas de voix, pas d'échantillons ; sons d'usine de Faulk tordus (Oscillator, Drums, Cascade, Swing, Filter, Ripple, Echo, Reverb, Bloom, Compressor, Ceiling).
- **Écarts au profil** : pas d'intro sans accords (la forme F1 ouvre sur le sommet : brief) ; pas de lead empilé désaccordé ni de montée de bruit filtré.

## Catalogue d'attributs (profil drifting-cycles, adapté)

- **Tempo** : 122 bpm, lecture « danse ».
- **Mode et harmonie** : La majeur, le relatif visité au milieu ; cycles de quatre accords, deux mesures par accord (cycles 1 et 3) ou une (cycle 2) ; accords étendus et suspendus (maj9 sans fondamentale, add9, sus2, sus4, m7) ; une section de pédale ; une montée d'un ton.
- **Son** : nappe chaude et large, couche arpégée, basse propre, pompage par la grosse caisse.
- **Rythme** : grosse caisse sur tous les temps ; un seul roulement, avant un changement de section (mesure 40) ; balancement sur le charley seul.
- **Mélodie** : une accroche de six notes dès la première mesure, variée par les accords ; une longue phrase chantée dans le dernier tiers.
- **Forme** : F1, par sections.
- **Mix** : bas-médiums pleins, basse et leads au centre, nappe large.

## Boucle de départ

L'accroche d'abord (la forme commence par elle), puis ce qui la porte.

```pattern notes "Accroche" bars=2 grid=8 octave=5 key="A major" role=hook
C#5 - E5 B4 - - A4 - | F#5 - - E5 - - . .
```

Six notes : une tierce qui monte, une retombée vers La, puis le saut à Fa♯5, le sommet, une fois par passe. Elle tient sur Ré, La, Mi et Fa♯ m comme sur Si m : c'est ce qui permet de changer les accords sans la toucher.

```pattern drums "Beat A" bars=1 grid=16
Kick  |x...x...x...x...|
Clap  |....x.......x...|
```

```pattern drums "Hat A" bars=1 grid=16
CHat  |o.xoo.xoo.xoo.xo|
```

Le contretemps plein, des doubles croches fantômes autour ; le device Swing (1/16) le fait balancer, lui seul.

```pattern notes "Basse A" bars=8 grid=8 octave=2 key="A major" role=bass
D2 . . D2 . D3 . D2 | D2 . . D2 . D3 A2 . | A1 . . A1 . A2 . A1 | A1 . . A1 . A2 E2 . | E2 . . E2 . E3 . E2 | E2 . . E2 . E3 B2 . | F#2 . . F#2 . F#3 . F#2 | F#2 . . F#2 . E2 C#2 .
```

Cycle 1 : Ré – La – Mi – Fa♯ m, deux mesures chacun. La basse rebondit à l'octave et marque la quinte avant chaque changement.

```pattern notes "Nappe 1" bars=8 grid=1 octave=3 key="A major" role=pad
F#3+A3+C#4+E4 - E3+A3+B3+C#4 - E3+A3+B3+E4 - F#3+A3+C#4+E4 -
```

Ré maj9 sans fondamentale, La add9, Mi sus4, Fa♯ m7 : le La du milieu ne bouge pas, les autres voix d'un degré.

## Variations

```pattern notes "Arp 1" bars=8 grid=1 octave=3 key="A major" role=chords
F#3+A3+C#4+E4 - E3+A3+B3+C#4 - E3+A3+B3+E4 - F#3+A3+C#4+E4 -
```

Génération 1 (son) : les accords de la nappe, tenus, sur la piste de l'arpège ; Cascade en fait l'arpège (montant-descendant, doubles croches). Les blocs « Arp » de cette fiche sont tous des accords tenus : ce que Cascade joue n'est pas noté.

```pattern notes "Nappe 1 trou" bars=8 grid=2 octave=3 key="A major" role=pad
F#3+A3+C#4+E4 - - - E3+A3+B3+C#4 - - - E3+A3+B3+E4 - - - F#3+A3+C#4+E4 - - .
```

Génération 2 (forme) : pour la dépouille, le dernier accord s'arrête deux temps avant la barre : un trou d'une blanche avant le retour de la grosse caisse.

```pattern notes "Basse pédale" bars=4 grid=8 octave=1 key="A major" role=bass
A1 - - - - - - - | - - - - - - A1 - | A1 - - - - - - - | - - - - A1 - A2 -
```

Génération 3 (harmonie) : la basse tient La pendant tout le regain.

```pattern notes "Nappe 2" bars=4 grid=1 octave=3 key="A major" role=pad
E3+A3+B3+E4 F#3+A3+D4+E4 E3+G#3+B3+E4 F#3+A3+C#4+E4
```

```pattern notes "Arp 2" bars=4 grid=1 octave=3 key="A major" role=chords
E3+A3+B3+E4 F#3+A3+D4+E4 E3+G#3+B3+E4 F#3+A3+C#4+E4
```

Génération 4 (harmonie) : cycle 2, un accord par mesure au-dessus de la pédale : La sus2 – Ré add9 – Mi – Ré maj9. Le Mi4 du haut ne bouge pas ; Ré est l'accord d'ancrage.

```pattern notes "Contre" bars=4 grid=4 octave=5 key="A major" role=melody
C#6 - - - | - - A5 - | B5 - - - | - - F#5 -
```

Génération 5 (mélodie) : le contre-chant du regain, au sinus, au-dessus du registre de l'accroche : quatre notes longues qui descendent.

```pattern drums "Beat roulement" bars=1 grid=16
Kick  |x...x...........|
Clap  |....x...ooooxxxX|
```

Génération 6 (rythme) : le seul roulement du morceau, mesure 40.

```pattern notes "Basse C" bars=8 grid=8 octave=2 key="A major" role=bass
F#2 . . F#2 . F#3 . F#2 | F#2 . . F#2 . F#3 C#3 . | D2 . . D2 . D3 . D2 | D2 . . D2 . D3 A2 . | B1 . . B1 . B2 . B1 | B1 . . B1 . B2 F#2 . | E2 . . E2 . E3 . E2 | E2 . . E2 . E3 B2 .
```

```pattern notes "Nappe 3" bars=8 grid=1 octave=3 key="A major" role=pad
F#3+A3+C#4+E4 - F#3+A3+D4+E4 - F#3+A3+B3+D4 - E3+G#3+B3+E4 -
```

```pattern notes "Arp 3" bars=8 grid=1 octave=3 key="A major" role=chords
F#3+A3+C#4+E4 - F#3+A3+D4+E4 - F#3+A3+B3+D4 - E3+G#3+B3+E4 -
```

Génération 7 (harmonie) : cycle 3, vu depuis le relatif : Fa♯ m7 – Ré add9 – Si m7 – Mi. L'accroche n'a pas changé d'une note ; ce qu'elle dit a changé.

```pattern notes "Chant appel" bars=2 grid=1 octave=5 key="A major" role=melody
E5 -
```

Génération 8 (forme) : la note commune. Mi est dans La majeur et dans Si majeur ; le chant le pose à 55 et le redit à 57 (la notation ne lie pas une note d'une section à l'autre : elle est rejouée sur le premier temps de la nouvelle tonalité).

```pattern notes "Basse A montée" bars=8 grid=8 octave=2 key="B major" role=bass
E2 . . E2 . E3 . E2 | E2 . . E2 . E3 B2 . | B1 . . B1 . B2 . B1 | B1 . . B1 . B2 F#2 . | F#2 . . F#2 . F#3 . F#2 | F#2 . . F#2 . F#3 C#3 . | G#2 . . G#2 . G#3 . G#2 | G#2 . . G#2 . F#2 D#2 .
```

```pattern notes "Nappe 1 montée" bars=8 grid=1 octave=3 key="B major" role=pad
G#3+B3+D#4+F#4 - F#3+B3+C#4+D#4 - F#3+B3+C#4+F#4 - G#3+B3+D#4+F#4 -
```

```pattern notes "Arp 1 montée" bars=8 grid=1 octave=3 key="B major" role=chords
G#3+B3+D#4+F#4 - F#3+B3+C#4+D#4 - F#3+B3+C#4+F#4 - G#3+B3+D#4+F#4 -
```

```pattern notes "Accroche montée" bars=2 grid=8 octave=5 key="B major" role=hook
D#5 - F#5 C#5 - - B4 - | G#5 - - F#5 - - . .
```

Génération 9 (tonalité) : le cycle 1 et l'accroche un ton plus haut : Mi maj9 – Si add9 – Fa♯ sus4 – Sol♯ m7.

```pattern notes "Chant phrase" bars=16 grid=4 octave=5 key="B major" role=melody
E5 - - - | - - - - | D#5 - - F#5 | - - E5 D#5 | C#5 - - - | - - B4 C#5 | D#5 - - B4 | - - - . | G#5 - - B5 | - - A#5 G#5 | F#5 - - D#5 | - - - . | C#5 - - - | - - - - | . . . . | . . . .
```

Génération 10 (mélodie) : la longue phrase du dernier tiers. Elle part de la note commune, descend, puis monte une fois à Si5 (mesure 65) sur l'accord de Mi, dont le La♯ donne la couleur lydienne ; elle finit sur Do♯, la quinte de l'accord suspendu.

```pattern notes "Nappe fin" bars=8 grid=1 octave=3 key="B major" role=pad
G#3+B3+D#4+F#4 - - - F#3+B3+C#4+F#4 - - -
```

```pattern notes "Chant fin" bars=8 grid=8 octave=5 key="B major" role=hook
D#5 - F#5 C#5 - - B4 - | G#5 - - F#5 - - . . | D#5 - F#5 C#5 - - B4 - | G#5 - - F#5 - - . . | D#5 - F#5 C#5 - - B4 - | - - - - - - - - | - - - - - - - - | . . . . . . . .
```

Génération 11 (son, forme) : la dernière voix. L'accroche au sinus, deux fois entière, puis une troisième fois qui s'arrête sur Si, la quarte de Fa♯ sus4, tenue : la note qui voudrait descendre et ne descend pas. Le sommet Sol♯5 revient deux fois : c'est une accroche répétée, pas une phrase.

## Arrangement

Form: F1 Reverse arc (ouverture à froid sur le sommet)

```arrangement tempo=122
section Sommet       1-16  : Beat A, Hat A, Basse A, Nappe 1, Arp 1, Accroche
section Depouille   17-24  : Nappe 1 trou, Accroche
section Regain      25-40  : Beat A [to=40], Beat roulement [from=40], Hat A [from=29], Basse pédale, Nappe 2, Contre [from=29], Arp 2 [from=33], Accroche [from=33]
section Sommet2     41-56  : Beat A [mute=49,56], Hat A [mute=56], Basse C [mute=56], Nappe 3, Arp 3, Accroche, Chant appel [from=55]
section Dissolution 57-72  : Beat A [to=65], Hat A, Basse A montée [to=69], Nappe 1 montée, Arp 1 montée [to=61], Accroche montée [to=61], Chant phrase
section Voix        73-80  : Nappe fin, Chant fin
```

**Cycles** : Sommet (1–16) cycle 1, Ré maj9 – La add9 – Mi sus4 – Fa♯ m7, deux mesures chacun. Dépouille (17–24) cycle 1, une passe. Regain (25–40) cycle 2 sur pédale de La : La sus2 – Ré add9 – Mi – Ré maj9, une mesure chacun (harmonie rapide sur basse immobile). Second sommet (41–56) cycle 3 : Fa♯ m7 – Ré add9 – Si m7 – Mi, deux mesures chacun. Dissolution (57–72) cycle 1 en Si majeur : Mi maj9 – Si add9 – Fa♯ sus4 – Sol♯ m7. Dernière voix (73–80) : Mi maj9 quatre mesures, Fa♯ sus4 quatre mesures, sans résolution.

**Coutures** :
- 16 → 17 : coupe franche voulue (tout sauf la nappe et l'accroche disparaît d'un coup : la forme demande ce dépouillement).
- 24 → 25 : la nappe s'arrête deux temps avant la barre (« Nappe 1 trou ») ; l'accroche passe la ligne par sa queue d'écho ; la grosse caisse et la basse reprennent seules, le charley attend 29, l'arpège et l'accroche 33.
- 40 → 41 : le roulement de clap sur les deux derniers temps de 40 ; la basse quitte sa pédale sur le premier temps de 41.
- 56 → 57 : mesure 56 sans batterie ni basse ; le Mi du chant posé à 55 et redit à 57 ; la nappe, l'arpège et l'accroche passent la ligne.
- 72 → 73 : le charley, dernier à partir, s'arrête à la barre ; la nappe tient.

**Sorties de la dissolution** (dans un autre ordre que les entrées du regain, qui étaient pouls et basse, charley et contre-chant, arpège et accroche) : arpège et accroche à 61, batterie à 65, basse à 69, charley à 73.

**Événements uniques** :
1. Mesure 24, temps 3 et 4 : la nappe se tait, il ne reste que les queues.
2. Mesure 40, temps 3 et 4 : le roulement de clap, le seul du morceau.
3. Mesure 49 : la batterie se tait une mesure au milieu du second sommet.
4. (structurel) Mesures 55–57 : la note commune, la mesure allégée, puis tout le morceau un ton plus haut.
5. Mesures 17–24 : Ripple (phaser, LFO « 1 mesure ») sur la nappe, pour la dépouille seulement.

## Automation

```automation "Accroche coupure" part="Accroche" param=cutoff curve=linear
1.1 90 step, 17.1 90 ease-out, 24.4 45 step, 33.1 64 ease-in, 40.4 90
```

La coupure du passe-bas de l'accroche : 1,4 kHz au sommet ; elle se ferme vite puis lentement jusqu'à 500 Hz pendant la dépouille (17–24) ; l'accroche revient à 33 derrière 700 Hz et s'ouvre lentement puis vite jusqu'à 1,4 kHz à la fin de 40 : une octave, sans baisse de volume (ouverture bornée).

```automation "Arp division" part="Arp 1" cc=20 curve=step
1.1 100, 33.1 60, 41.1 100
```

La Division de Cascade, en paliers : doubles croches au sommet, croches au regain (33–40), doubles croches à partir de 41 (relu sur un export de l'arpège seul, mesures 40–41 : attaques à la croche, puis à la double croche).

```automation "Nappe Ripple" part="Nappe 1 trou" cc=21 curve=step
17.1 0 linear, 21.1 100 step, 24.4 100
```

Le Mélange de Ripple sur la nappe : nul au sommet (dans Faulk : un point à 0 % à la mesure 1 et un autre à 0 % à 25, en paliers), il monte pendant les quatre premières mesures de la dépouille et reste plein de 21 à 24.

Les quatre couloirs de volume ci-dessous sont en paliers. Échelle de la fiche : 100 = −6 dB, quatre unités par décibel (dans Faulk les points sont en dB).

```automation "Nappe volume" part="Nappe 1" param=volume curve=step
1.1 76, 17.1 100, 25.1 68, 41.1 76, 57.1 70, 73.1 92
```

La nappe : −12 dB au sommet, −6 dB quand elle porte la dépouille, −14 dB sous le regain, −12 dB au second sommet, −13,5 dB pendant la dissolution, −8 dB pour la dernière voix.

```automation "Basse volume" part="Basse A" param=volume curve=step
1.1 100, 25.1 76, 41.1 100, 57.1 92
```

La basse : −6 dB ; −12 dB pendant la pédale (25–40 : une note tenue pèse plus que le même fader en notes brèves) ; −8 dB après la montée.

```automation "Accroche volume" part="Accroche" param=volume curve=step
1.1 94, 17.1 76, 25.1 94
```

L'accroche : −7,5 dB ; −12 dB pendant la dépouille, où elle n'a que la nappe sous elle.

```automation "Chant volume" part="Contre" param=volume curve=step
1.1 84, 55.1 96, 57.1 84, 65.1 78, 69.1 64, 73.1 80
```

Le chant : −10 dB ; −7 dB pour la note commune de 55–56 ; −11,5 dB quand la batterie sort (65), −15 dB sur sa dernière note (69), −11 dB pour la dernière voix.

## Notes de finition

- **Sons** : Basse = Round Bass (triangle) ; Nappe = Soft Pad, attaque 300 ms, Filter passe-bas 2,5 kHz, Ripple (phaser, LFO au tempo, « 1 mesure », sinus), Compressor à l'écoute de la batterie (seuil −28 dB), Bloom Ensemble, Reverb ; Arp = Glass Pluck en dent de scie derrière un passe-bas à 3 kHz, Cascade montant-descendant ; Accroche = Square Lead derrière un passe-bas à 1,4 kHz, Echo 1/8 pointé, Reverb ; Chant = sinus, maintien 100 %, Reverb ; Charley = Drums, Swing 1/16 à 58 % ; master : Compressor −12 dB, ratio 2, compensation 10 dB, puis Ceiling −0,3 dB.

```
Mix: Batterie: −10 dB, C, front (sec), no width, 40–100 Hz et claquement
Mix: Charley: −18 dB, L20 (own Drums track), front (sec), no width, au-dessus de 5 kHz
Mix: Basse: −6 dB (−12 dB mesures 25–40, −8 dB à partir de 57), C, front (no Reverb), no width, 40–250 Hz
Mix: Nappe: −12 dB (−6 dB 17–24, −14 dB 25–40, −13,5 dB 57–72, −8 dB 73–80), C, back (Reverb size 0.7 damping 0.6 mix 0.4, Filter lowpass 2.5 kHz), Bloom ensemble stereo_phase 150 mix 0.45 tone 300 Hz, 200 Hz–3 kHz
Mix: Arp: −14,5 dB, R30, middle (Reverb size 0.5 damping 0.5 mix 0.2, Filter lowpass 3 kHz), no width, 300 Hz–3 kHz
Mix: Accroche: −7,5 dB (−12 dB 17–24), C, front edge of the room (Reverb size 0.5 damping 0.5 mix 0.2 predelay 0.04, Echo eighth_dotted feedback 0.25 mix 0.2, Filter lowpass 1.4 kHz), no width, 500 Hz–5 kHz ; cutoff 700 Hz à 1,4 kHz mesures 33–40 (une octave, bornée, sans baisse)
Mix: Chant: −10 dB (−7 dB 55–56, −11,5 dB 65–68, −15 dB 69–72, −11 dB 73–80), R30 (pour rattraper la Reverb qui penche à gauche, #1162), front edge of the room (Reverb size 0.5 damping 0.5 mix 0.2 predelay 0.04), no width, 500 Hz–2 kHz
Mono check: 1, 3 et 4 à la lecture, sauf le chant, à R30 au lieu de C (compensation de #1162) ; 2 sans objet (pas de paire en miroir)
Lead check: Accroche, mesures 1–16 (section la plus dense, filtre à 1,4 kHz), −15,36 dBFS RMS, −16,78 sans le lead : 1,42 dB
Lead check: Accroche, mesures 17–20 et 21–24 (dépouille, filtre qui se ferme), −19,64 / −21,72 : 2,07 dB ; −20,18 / −22,20 : 2,02 dB
Lead check: Accroche, mesures 33–36 (filtre fermé, 700 Hz), −14,60 / −16,41 : 1,81 dB ; mesures 37–40 (fin de l'ouverture), −14,96 / −16,54 : 1,58 dB
Lead check: Accroche, mesures 41–48, −15,22 / −16,61 : 1,39 dB ; 49–56, −15,49 / −16,92 : 1,43 dB ; 57–60 (un ton plus haut), −14,63 / −16,15 : 1,52 dB
Lead check: Chant, mesures 29–32 (contre-chant), −16,65 / −18,80 : 2,14 dB ; 33–40 (avec l'accroche), −14,78 / −15,95 : 1,17 dB
Lead check: Chant, mesure 55, −14,30 / −14,98 : 0,68 dB ; mesure 56, −17,38 / −18,29 : 0,91 dB (sous 1 dB : la note commune reste une voix de dessous, le fader déjà à 1 dB sous la basse ; laissée ainsi, à juger à l'oreille)
Lead check: Chant, mesures 59–64 (phrase, section la plus dense), −15,53 / −16,92 : 1,39 dB ; 65–68, −18,96 / −21,22 : 2,26 dB ; 69–70, −23,63 / −25,98 : 2,34 dB
Lead check: Chant, mesures 73–76 (dernière voix), −18,64 / −20,94 : 2,30 dB ; 77–80, −18,78 / −20,58 : 1,80 dB
```

- **Trois tours de mesure** : au premier, l'accroche à −9 dB se lisait 1,0 dB (enterrée) et le chant à −8 dB 2,9 dB au contre-chant et 4,0 dB en fin de phrase ; l'accroche est montée à −7,5 dB, l'arpège descendu à −14,5 dB, le chant à −10 dB. Au deuxième, l'accroche seule avec la nappe (dépouille) se lisait 5,5 dB et le chant 6,2 dB sur sa dernière note : d'où les couloirs de volume de l'accroche et du chant.
- **Niveaux par section** (dBFS RMS) : sommet −15,4 ; dépouille −19,9 ; regain −18,8 puis −16,7, −14,6 et −15,0 ; second sommet −15,2 et −15,5 ; dissolution −14,6, −16,4, −19,0, −24,7 ; dernière voix −18,6 et −18,8. Le regain (33–40) et le début de la dissolution (57–60) sortent 0,6 à 0,8 dB au-dessus du sommet d'ouverture : deux mélodies y sonnent ensemble. Laissé ainsi ; à reprendre à l'oreille.
- **Balance gauche / droite** : à 0,4 dB près jusqu'à la mesure 56 (0,4 dB à droite de 29 à 32) ; 0,3 à 0,5 dB à gauche de 57 à 64, 1,6 dB à gauche de 69 à 72 (passage à −24,7 dBFS), 1,0 dB à gauche de 77 à 80 : la Reverb de la nappe (mélange 40 %) penche sur ces accords (#1162).
- **Laissé à l'oreille** : le balancement du charley, le pompage de la nappe, la couleur du phaser, la présence du contre-chant.
- **Version suivante** : un lead empilé désaccordé pour l'accroche ; la note commune vraiment tenue à travers la montée ; une montée de bruit avant 41 ; le regain et la dissolution ramenés sous le sommet.

## Check

Sortie de `sheet_tool.py check` :

```
[notes] 'Accroche'  bars=2 grid=8 notes=6
  OK     all 6 notes are in A major
  INFO   contour: range 9 semitones, highest note occurs 1x, steps 2 / leaps 3, up 12 / down 9 semitones, 3.0 notes per bar

[drums] 'Beat A'  bars=1 grid=16 notes=6

[drums] 'Hat A'  bars=1 grid=16 notes=12
  NOTE   no kick in this pattern: fine if another part carries the pulse

[notes] 'Basse A'  bars=8 grid=8 notes=32
  OK     all 32 notes are in A major
  INFO   contour: range 21 semitones, highest note occurs 1x, steps 1 / leaps 17, up 84 / down 85 semitones, 4.0 notes per bar

[notes] 'Nappe 1'  bars=8 grid=1 notes=16
  OK     all 16 notes are in A major

[notes] 'Arp 1'  bars=8 grid=1 notes=16
  OK     all 16 notes are in A major

[notes] 'Nappe 1 trou'  bars=8 grid=2 notes=16
  OK     all 16 notes are in A major

[notes] 'Basse pédale'  bars=4 grid=8 notes=5
  OK     all 5 notes are in A major
  INFO   contour: range 12 semitones, highest note occurs 1x, steps 0 / leaps 1, up 12 / down 0 semitones, 1.2 notes per bar
  INFO   contour: all steps or all leaps; strong lines balance the two

[notes] 'Nappe 2'  bars=4 grid=1 notes=16
  OK     all 16 notes are in A major

[notes] 'Arp 2'  bars=4 grid=1 notes=16
  OK     all 16 notes are in A major

[notes] 'Contre'  bars=4 grid=4 notes=4
  OK     all 4 notes are in A major
  INFO   contour: range 7 semitones, highest note occurs 1x, steps 1 / leaps 2, up 2 / down 9 semitones, 1.0 notes per bar

[drums] 'Beat roulement'  bars=1 grid=16 notes=11

[notes] 'Basse C'  bars=8 grid=8 notes=32
  OK     all 32 notes are in A major
  INFO   contour: range 19 semitones, highest note occurs 2x, steps 1 / leaps 18, up 96 / down 91 semitones, 4.0 notes per bar

[notes] 'Nappe 3'  bars=8 grid=1 notes=16
  OK     all 16 notes are in A major

[notes] 'Arp 3'  bars=8 grid=1 notes=16
  OK     all 16 notes are in A major

[notes] 'Chant appel'  bars=2 grid=1 notes=1
  OK     all 1 notes are in A major

[notes] 'Basse A montée'  bars=8 grid=8 notes=32
  OK     all 32 notes are in B major
  INFO   contour: range 21 semitones, highest note occurs 1x, steps 1 / leaps 17, up 84 / down 85 semitones, 4.0 notes per bar

[notes] 'Nappe 1 montée'  bars=8 grid=1 notes=16
  OK     all 16 notes are in B major

[notes] 'Arp 1 montée'  bars=8 grid=1 notes=16
  OK     all 16 notes are in B major

[notes] 'Accroche montée'  bars=2 grid=8 notes=6
  OK     all 6 notes are in B major
  INFO   contour: range 9 semitones, highest note occurs 1x, steps 2 / leaps 3, up 12 / down 9 semitones, 3.0 notes per bar

[notes] 'Chant phrase'  bars=16 grid=4 notes=17
  OK     all 17 notes are in B major
  INFO   contour: range 12 semitones, highest note occurs 1x, steps 11 / leaps 5, up 19 / down 22 semitones, 1.1 notes per bar

[notes] 'Nappe fin'  bars=8 grid=1 notes=8
  OK     all 8 notes are in B major

[notes] 'Chant fin'  bars=8 grid=8 notes=16
  OK     all 16 notes are in B major
  INFO   contour: range 9 semitones, highest note occurs 2x, steps 5 / leaps 10, up 27 / down 31 semitones, 2.0 notes per bar
  INFO   contour: the highest note repeats; a memorable line usually has a single peak

[arrangement] tempo=122
  Sommet         bars   1-16  (16) 6 parts
  Depouille      bars  17-24  ( 8) 2 parts
  Regain         bars  25-40  (16) 8 parts
                 edits: Beat A [to=40]; Beat roulement [from=40]; Hat A [from=29]; Contre [from=29]; Arp 2 [from=33]; Accroche [from=33]
  Sommet2        bars  41-56  (16) 7 parts
                 edits: Beat A [mute=49,56]; Hat A [mute=56]; Basse C [mute=56]; Chant appel [from=55]
  Dissolution    bars  57-72  (16) 7 parts
                 edits: Beat A [to=65]; Basse A montée [to=69]; Arp 1 montée [to=61]; Accroche montée [to=61]
  Voix           bars  73-80  ( 8) 2 parts
  total 80 bars

[automation] 'Accroche coupure'  part='Accroche' cc=74 (cutoff) curve=linear points=5

[automation] 'Arp division'  part='Arp 1' cc=20 (cc20) curve=step points=3

[automation] 'Nappe Ripple'  part='Nappe 1 trou' cc=21 (cc21) curve=step points=3

[automation] 'Nappe volume'  part='Nappe 1' cc=7 (volume) curve=step points=6

[automation] 'Basse volume'  part='Basse A' cc=7 (volume) curve=step points=4

[automation] 'Accroche volume'  part='Accroche' cc=7 (volume) curve=step points=3

[automation] 'Chant volume'  part='Contre' cc=7 (volume) curve=step points=6

RESULT ok
```
