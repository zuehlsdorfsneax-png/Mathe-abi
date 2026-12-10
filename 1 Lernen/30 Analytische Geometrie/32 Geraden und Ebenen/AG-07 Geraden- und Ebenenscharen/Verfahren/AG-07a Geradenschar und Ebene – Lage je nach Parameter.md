---
typ: verfahren
id: AG-07a
titel: "Geradenschar und Ebene – Lage je nach Parameter"
aliases: [AG-07a]
thema: "[[AG-07 Geraden- und Ebenenscharen]]"
braucht: ["[[AG-06b Durchstoßpunkt Gerade–Ebene]]", "[[AG-05c Parameterform in Koordinatenform]]"]
pdf: "[[AG-07a Geradenschar und Ebene – Lage je nach Parameter.pdf]]"
tags: [verfahren/geometrie]
---

# AG-07a Geradenschar und Ebene – Lage je nach Parameter

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[AG-07 Geraden- und Ebenenscharen]] · A4-Blatt: [[AG-07a Geradenschar und Ebene – Lage je nach Parameter.pdf|PDF]]

**braucht:** [[AG-06b Durchstoßpunkt Gerade–Ebene]] · [[AG-05c Parameterform in Koordinatenform]]

> [!abstract] Brauchst du überall
> | Was | So sieht's aus | → | Ergebnis |
> | --- | --- | --- | --- |
> | Schar | $g_a$: Gerade, in der ein Parameter $a$ steckt | für jedes $a$ eine andere Gerade | ganze „Familie“ |
> | $\vec n$ der Ebene | $E:3x_1-x_2+x_3=5$ | Zahlen vor $x_1,x_2,x_3$ | $\vec n=\begin{pmatrix}3\\-1\\1\end{pmatrix}$ |
> | Parameterform → Koordinatenform | $\vec u\times\vec v$, Punkt einsetzen | siehe [[AG-05 Ebenen und Ebenenformen]] | $E$ in $x_1,x_2,x_3$ |
> | $a$ wie eine Zahl behandeln | $(4-a)\cdot3$ | ausmultiplizieren, $a$ bleibt stehen | Ergebnis „in Abhängigkeit von $a$“ |

> [!important] Die Idee ([[Merk#Seite 31]], [[Unbenannt#Seite 2]])
> Gerade $g_a$ mit Richtungsvektor $\vec w$ und Ebene $E$ – drei Fälle:
> | Fall | Bedingung | Gleichung $g_a=E$ hat … |
> | --- | --- | --- |
> | ① schneiden sich | $\vec w$ ist **keine** Linearkombination von $\vec u,\vec v$ (gleichwertig: $\vec n\cdot\vec w\neq0$) | genau eine Lösung |
> | ② $g_a$ liegt in $E$ | $\vec n\cdot\vec w=0$ **und** Stützpunkt liegt in $E$ | unendlich viele Lösungen |
> | ③ parallel | $\vec n\cdot\vec w=0$, Stützpunkt **nicht** in $E$ | keine Lösung |

## 1 · Geradenschar und Ebene: welches $a$ für welche Lage?

**anwenden →** $\vec n\cdot\vec w$ in Abhängigkeit von $a$, dann Stützpunkt prüfen.
**brauchen →** $E$ in Koordinatenform (sonst erst umrechnen), $g_a$ mit Stützpunkt und $\vec w$.
**machen ↓**

| # | Schritt | Beispiel ([[Merk#Seite 31]]) |
| --- | --- | --- |
| 1 | $E$ in Koordinatenform | $E:\vec x=\begin{pmatrix}-3\\-6\\8\end{pmatrix}+r\begin{pmatrix}1\\1\\-2\end{pmatrix}+s\begin{pmatrix}4\\6\\-6\end{pmatrix}$ → $\vec u\times\vec v=\begin{pmatrix}6\\-2\\2\end{pmatrix}$ → $E:3x_1-x_2+x_3=5$ |
| 2 | $\vec n\cdot\vec w$ ausrechnen | $\vec w=\begin{pmatrix}4-a\\1-3a\\-10-a^2\end{pmatrix}$: $12-3a-1+3a-10-a^2=1-a^2$ |
| 3 | $=0$ setzen → kritische $a$ | $1-a^2=0$ → $a=1$ oder $a=-1$ |
| 4 | Stützpunkt für diese $a$ einsetzen | $P_a(6\vert9\vert a-5)$: $18-9+a-5=4+a$; $a=1$: $5=5$ ✓, $a=-1$: $3\neq5$ |
| 5 | Ergebnis | $a=1$: ② in $E$; $a=-1$: ③ parallel; sonst ① Schnitt |
| 6 | Schnittpunkt allgemein | $g_a$ in $E$ einsetzen: $(4+a)+t(1-a^2)=5$ → $t=\frac{1}{a+1}$ |
| 7 | **Probe** mit einem $a$ | $a=0$: $t=1$, $S(10\vert10\vert-15)$; $30-10-15=5$ ✓ |

> [!warning] Sonderfälle
> - $\vec n\cdot\vec w$ ist für **kein** $a$ null (z. B. $a^2+1$): alle Geraden der Schar schneiden $E$.
> - $\vec n\cdot\vec w$ ist für **alle** $a$ null: alle Geraden parallel oder in $E$, nur noch Stützpunkt prüfen.
> - Beim Teilen durch einen Term mit $a$ (hier $a+1$): vorher ausschließen, dass er $0$ ist.

> [!warning] Aufpassen
> ❌ Nur $\vec n\cdot\vec w=0$ geprüft und „liegt in $E$“ geschrieben
> ✅ Immer noch den Stützpunkt einsetzen: unterscheidet ② und ③
>
> ❌ Durch $a+1$ geteilt, ohne $a=-1$ auszuschließen
> ✅ Fall $a=-1$ extra betrachten (hier: parallel, kein Schnittpunkt)
>
> ❌ Klammer mit $a$ falsch ausmultipliziert: $-1\cdot(1-3a)=-1-3a$
> ✅ $-1\cdot(1-3a)=-1+3a$

## Weiter mit
- [[AG-07b Schar – Parameter für eine Eigenschaft]]

## A4-Blatt
![[AG-07a Geradenschar und Ebene – Lage je nach Parameter.pdf]]

<!-- quellen:start -->
## Quellen
Woher das kommt: Transkript-Seite und deine Originalseite.

| Transkript | Original |
| --- | --- |
| [[Merk#Seite 31\|Merk S. 31]] | [[Merk.pdf#page=31\|Seite 31 ansehen]] |
| [[Unbenannt#Seite 2\|Unbenannt S. 2]] | [[Unbenannt.pdf#page=2\|Seite 2 ansehen]] |
<!-- quellen:end -->
