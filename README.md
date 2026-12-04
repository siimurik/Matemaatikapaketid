# Matemaatikapaketid

Siit leiad GNU Octave’i/MATLABi numbriliste meetodite harjutused, Mathematica töövihikud ning kodutööde lahendused PDF-ina. Teise kodutöö põhjal saab sama ülesannet uurida kolmel kujul: lugeda mahuti ruumala valemite tuletust, jälgida arvutust Mathematicas ja katsetada tulemust Pythonis.

## Kodutööd

| Töö | Teema | Materjalid |
| --- | --- | --- |
| 1 | Polaarkoordinaatides antud punktide teisendamine Descartes’i koordinaatidesse | [Lahendus PDF-ina](Matemaatikapaketid/Kodutoo_nr1_Pugal.pdf) |
| 2 | Vedeliku ruumala horisontaalses mahutis, mille silindrilise keskosa otstes on koonused | [Valemite tuletus](LaTeX%20failid/kodutoo2_tuletused.pdf) · [Mathematica töövihik](Matemaatikapaketid/Kodutoo_nr_2.nb) · [Pythoni skript](Matemaatikapaketid/MinyPytt_tank_final.py) |
| 3 | Parabooli fookust läbiva sirge lõikepunktid parabooliga ja nende abil määratud ringjoon | [Mathematica töövihik](Matemaatikapaketid/Kodutoo_nr_3.nb) · [Lahendus PDF-ina](Matemaatikapaketid/Kodutoo_nr3_Pugal.pdf) |
| Kontrolltöö | Muu hulgas tükiti määratud funktsiooni graafiku koostamine | [Mathematica töövihik](Matemaatikapaketid/KT.nb) · [Lahendus PDF-ina](Matemaatikapaketid/KT_Pugal.pdf) |

Töövihiku (`.nb`) arvutuste kordamiseks ava see Wolfram Mathematicas ja käivita lahtrid algusest peale klahvidega **Shift + Enter**. PDF-ist saab jälgida ka varem arvutatud tulemusi. Esimese kodutöö sisendandmeid loetakse veebifailist `vruut.txt`, mille aadress on lahenduse esimeses lahtris.

## Numbrilised meetodid GNU Octave’is

[GNU Octave’i harjutuste kaustas](GNU%20Octave%20failid/) tähistab failinimes `yl_C_3.m` täht ülesanderühma ja arv ülesande numbrit.

| Rühm | Näide |
| --- | --- |
| A | [Lineaarvõrrandisüsteemi iteratiivne lahendamine](GNU%20Octave%20failid/yl_A_1.m) |
| B | [Funktsiooni miinimumi leidmine gradientmeetodiga](GNU%20Octave%20failid/yl_B_1.m) |
| C | [Newtoni interpolatsioonipolünoomi joonistamine](GNU%20Octave%20failid/yl_C_3.m) |
| D | [Neljanda astme polünoomi sobitamine kaalutud vähimruutude meetodil](GNU%20Octave%20failid/yl_D_3.m) |
| E | [Määratud integraali arvutamine Simpsoni valemiga](GNU%20Octave%20failid/yl_E_5.m) |
| F | [Diferentsiaalvõrrandi algväärtusülesande lahendamine trapetsmeetodiga](GNU%20Octave%20failid/yl_F_2.m) |

Esimeseks katsetuseks ava GNU Octave kursuse juurkaustas ja sisesta käsuaknasse

```octave
cd("GNU Octave failid")
yl_E_5
```

Skript kuvab integraali lähendi muutujas `simpson`. Muuda skriptis osavahemike arv `n = 100` väärtuseks `200` ja käivita skript uuesti, et võrrelda lähendeid. Simpsoni valemi puhul vali paarisarv osavahemikke. Käivita ka teised harjutused nende enda kaustast, et Octave leiaks samas kaustas olevad abifunktsioonid, näiteks `pol.m`.

## Mahuti ruumala arvutamine Pythonis

Funktsioon `MinuPytt(R, L, l, H)` arvutab vedeliku ruumala. Siin on `R` silindri raadius, `L` silindrilise keskosa pikkus, `l` ühe koonilise otsa pikkus ja `H` vedeliku kõrgus mahuti põhjast. Kasuta kõigi mõõtmete jaoks sama pikkusühikut.

Käivita kursuse juurkaustas Python 3-ga

```sh
python -m pip install numpy matplotlib
python Matemaatikapaketid/MinyPytt_tank_final.py
```

Näites on raadius 4 ja vedeliku kõrgus samuti 4, seega on mahuti täpselt pooltäis. Skript väljastab `MinuPytt = 226.1946710584651` ja joonistab graafiku, mis näitab vedeliku ruumala sõltuvust täitekõrgusest.

## Lisamaterjalid

- [LaTeX-i failid](LaTeX%20failid/) sisaldavad muu hulgas mahutiülesande tuletuste lähtekoodi ning silindri ja koonuse jooniseid.
- [Octave_failid](Octave_failid/) sisaldab täiendavaid skripte, sealhulgas näiteid `n48a.m` ja `n48b.m`. Osa failinimesid kordub põhilises harjutuste kaustas.
- [Computational Physics using MATLAB](CompPhys%20in%20MATLAB/) sisaldab arvutusfüüsika õppematerjali ja skripti `uranium_decay.m`, millega modelleeritakse uraani radioaktiivset lagunemist.
