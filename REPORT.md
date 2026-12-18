# Jelentés – P-K12 · DE a gömbön

## Beállítások

| Paraméter | Érték |
|---|---|
| Feladat | gömbfüggvény, $f(x)=\sum x_i^2$, n = 10, $x_i \in [-5{,}12;\ 5{,}12]$ |
| Algoritmus | DE/rand/1/bin, mohó (≤) csere, vágás a határra |
| NP, F, CR | 40, 0,5, 0,9 |
| Generációk | 499 (= `(MAX_EVALS − NP) // NP`) |
| Kiértékelés / futás | 40 + 499 · 40 = **20 000** |
| Futások | 10 független futás, seed **42…51** |

A csonkban szereplő `GENS = 500` 20 040 kiértékelést jelentett volna, ami túllépi a 2·10⁴-es keretet, ezért a generációszámot a keretből számolom.

## Elvárt–kapott táblázat

| Elvárt | Kapott | Teljesül-e | Magyarázat |
|---|---|---|---|
| medián végső költség < 10⁻⁶ | 6,697·10⁻²⁷ | igen | a 10 futás végső legjobb költségének mediánja (legjobb 8,0·10⁻²⁸, legrosszabb 1,8·10⁻²⁶) |
| legfeljebb 2·10⁴ kiértékelés | 20 000 / futás | igen | NP + GENS·NP = 40 + 499·40 |
| minden futás eléri a < 10⁻⁶ szintet a kereten belül | 5200–5800 kiértékelés (medián 5580) | igen | szigorúbb a mediánnál: egyetlen futás sem marad le |
| optimum: f = 0 az origóban | max ‖x_best‖ = 1,36·10⁻¹³ | igen | minden futás legjobb pontja az origó közvetlen közelébe konvergált |

## Futásonkénti eredmények

| seed | végső legjobb költség | ‖x_best‖ | kiértékelés a < 10⁻⁶ eléréséig |
|---|---|---|---|
| 42 | 1,168·10⁻²⁶ | 1,081·10⁻¹³ | 5400 |
| 43 | 1,397·10⁻²⁷ | 3,738·10⁻¹⁴ | 5200 |
| 44 | 1,724·10⁻²⁷ | 4,153·10⁻¹⁴ | 5720 |
| 45 | 7,088·10⁻²⁷ | 8,419·10⁻¹⁴ | 5600 |
| 46 | 8,017·10⁻²⁸ | 2,831·10⁻¹⁴ | 5240 |
| 47 | 1,836·10⁻²⁶ | 1,355·10⁻¹³ | 5800 |
| 48 | 8,589·10⁻²⁷ | 9,268·10⁻¹⁴ | 5680 |
| 49 | 6,306·10⁻²⁷ | 7,941·10⁻¹⁴ | 5760 |
| 50 | 1,403·10⁻²⁶ | 1,185·10⁻¹³ | 5560 |
| 51 | 5,878·10⁻²⁷ | 7,667·10⁻¹⁴ | 5520 |

## Tanulási görbe

![Tanulási görbék](figures/tanulasi_gorbe.png)

Logaritmikus skálán mind a 10 görbe közel egyenes, vagyis a legjobb költség a kiértékelések számával exponenciálisan csökken: nagyjából 700 kiértékelésenként (≈ 18 generáció) egy nagyságrendet esik. A 10⁻⁶-os küszöböt minden futás 5200–5800 kiértékelés körül átlépi, így a 2·10⁴-es keretnek kb. az első harmada elég, a keret végére pedig a költség 10⁻²⁶–10⁻²⁸ közé jut. A futások szinte egymást fedik: a különbségvektoros mutáció a populáció összehúzódásával magától kisebb lépésekre vált, ezért nem akad el és nem is „ugrál”. Mivel a görbe végig monoton csökken és sehol nem lapul el, a minimalizálás iránya (≤ csere) helyes.

## Következtetés

Az elvárt eredmény teljesül, nagy tartalékkal: a medián költség kb. 20 nagyságrenddel a küszöb alatt van. A DE/rand/1/bin implementáció átment az épség-ellenőrzésen.
