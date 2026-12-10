---
typ: verfahren
id: AG-03b
titel: "Lineare Abhängigkeit dreier Vektoren"
aliases: [AG-03b]
thema: "[[AG-03 Lineare Abhängigkeit]]"
braucht: ["[[AG-03a Kollinearität und drei Punkte auf einer Geraden]]", "[[GR-04a LGS mit drei Variablen (Gauß)]]"]
pdf: "[[AG-03b Lineare Abhängigkeit dreier Vektoren.pdf]]"
tags: [verfahren/geometrie]
---

# AG-03b Lineare Abhängigkeit dreier Vektoren

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[AG-03 Lineare Abhängigkeit]] · A4-Blatt: [[AG-03b Lineare Abhängigkeit dreier Vektoren.pdf|PDF]]

**braucht:** [[AG-03a Kollinearität und drei Punkte auf einer Geraden]] · [[GR-04a LGS mit drei Variablen (Gauß)]]

> [!abstract] Brauchst du überall
> | Was | So sieht's aus | → | Ergebnis |
> | --- | --- | --- | --- |
> | Vielfaches | $\vec u=r\cdot\vec v$ | jede Zeile durch die passende Zeile teilen | überall dasselbe $r$? |
> | Linearkombination | $\vec w=r\vec u+s\vec v$ | Vektoren mal Zahlen, addiert | z. B. $\vec u+2\vec v$ |
> | Verbindungsvektor | $A$, $B$ | Ende minus Anfang | $\overrightarrow{AB}$ |

## 1 · Linearkombination und lineare Abhängigkeit (drei Vektoren)

**anwenden →** Ansatz $\vec w=r\vec u+s\vec v$ als LGS lösen.
**brauchen →** drei Vektoren, Gauß ([[GR-04 Lineare Gleichungssysteme (Gauß)]]).
**machen ↓**

| # | Schritt | Beispiel ([[Merk#Seite 13]]) |
| --- | --- | --- |
| 1 | Ansatz | $\begin{pmatrix}5\\4\\3\end{pmatrix}=r\begin{pmatrix}1\\2\\3\end{pmatrix}+s\begin{pmatrix}2\\1\\0\end{pmatrix}$ |
| 2 | Zeilen als Gleichungen | $r+2s=5$, $2r+s=4$, $3r=3$ |
| 3 | Lösen | $r=1$, $s=2$ |
| 4 | **Probe:** in alle 3 Zeilen | $1+4=5$ ✓, $2+2=4$ ✓, $3=3$ ✓ |
| 5 | Lösung da → $\vec w$ ist Linearkombination, die drei sind **linear abhängig** (komplanar, liegen in einer Ebene) | linear abhängig |

> [!important] Begriffe *(Komplanar/unabhängig: Ergänzung)*
> - **kollinear:** $\vec u=r\vec v$ (parallel)
> - **komplanar / linear abhängig:** einer ist Linearkombination der anderen
> - **linear unabhängig:** $r\vec u+s\vec v+t\vec w=\vec 0$ geht nur mit $r=s=t=0$; dann lässt sich jeder Vektor im Raum daraus kombinieren (wie aus $\begin{pmatrix}1\\0\\0\end{pmatrix},\begin{pmatrix}0\\1\\0\end{pmatrix},\begin{pmatrix}0\\0\\1\end{pmatrix}$)

> [!warning] Sonderfälle
> - Eine Zeile ist bei beiden 0 (z. B. $\begin{pmatrix}2\\0\\4\end{pmatrix}$, $\begin{pmatrix}1\\0\\2\end{pmatrix}$) → diese Zeile liefert kein $r$, nur die anderen vergleichen.
> - Nur bei einem Vektor ist die Zeile 0 → **nicht** kollinear.
> - Der Nullvektor ist zu jedem Vektor kollinear.

> [!warning] Aufpassen
> ❌ Nur eine Zeile geprüft und „kollinear“ geschrieben
> ✅ $r$ muss in **allen** Zeilen gleich sein
>
> ❌ Bei drei Vektoren nur paarweise Kollinearität geprüft
> ✅ Drei Vektoren können komplanar sein, obwohl keine zwei kollinear sind: LGS lösen

## A4-Blatt
![[AG-03b Lineare Abhängigkeit dreier Vektoren.pdf]]
