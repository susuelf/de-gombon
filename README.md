# P-K12 · DE a gömbön

Differenciális evolúció (DE/rand/1/bin, F = 0,5, CR = 0,9) a 10 dimenziós gömbfüggvényen, épség-ellenőrző tesztfeladatként.

**Elvárt:** 2·10⁴ kiértékelésen belül a medián költség < 10⁻⁶ (optimum: 0 az origóban).
**Kapott:** medián 6,7·10⁻²⁷, minden futás 5200–5800 kiértékelés alatt eléri a 10⁻⁶-ot. ✅

## Tartalom

| Fájl | Mi ez |
|---|---|
| [`de_gombon.ipynb`](de_gombon.ipynb) | a leadandó Colab-notebook (kidolgozott TODO-k, Markdown-magyarázatok, kimenetekkel együtt mentve) |
| [`REPORT.md`](REPORT.md) | rövid jelentés + elvárt–kapott táblázat |
| [`figures/tanulasi_gorbe.png`](figures/tanulasi_gorbe.png) | tanulási görbe (a notebook generálja) |

## Futtatás

**Colab:** File → Upload notebook → `de_gombon.ipynb`, majd Runtime → Run all (Futtatás mind). Csak `numpy`, `matplotlib`, `pandas` kell, ezek a Colabban alapból elérhetők.

**Helyben:**

```powershell
pip install numpy matplotlib pandas jupyter
```

```powershell
jupyter notebook de_gombon.ipynb
```

Seedek: 42…51 (10 futás). A teljes futás kb. 1–2 másodperc.
