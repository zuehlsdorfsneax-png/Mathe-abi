---
typ: verfahren
id: AG-07b
titel: "Schar – Parameter für eine Eigenschaft"
aliases: [AG-07b]
thema: "[[AG-07 Geraden- und Ebenenscharen]]"
braucht: ["[[AG-07a Geradenschar und Ebene – Lage je nach Parameter]]"]
pdf: "[[AG-07b Schar – Parameter für eine Eigenschaft.pdf]]"
tags: [verfahren/geometrie]
---

# AG-07b Schar – Parameter für eine Eigenschaft

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[AG-07 Geraden- und Ebenenscharen]] · A4-Blatt: [[AG-07b Schar – Parameter für eine Eigenschaft.pdf|PDF]]

**braucht:** [[AG-07a Geradenschar und Ebene – Lage je nach Parameter]]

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

## 1 · Bestimmte Eigenschaft: Parameter ausrechnen

**anwenden →** Bedingung als Gleichung in $a$ aufschreiben und lösen.
**brauchen →** Was „senkrecht“, „parallel“, „Punkt liegt auf“ als Rechnung heißt.
**machen ↓**

| # | Schritt | Beispiel |
| --- | --- | --- |
| 1 | Bedingung in Rechnung übersetzen | „$g_a$ senkrecht zu $E$“ → $\vec w=k\cdot\vec n$ |
| 2 | Gleichung(en) aufstellen | $g_a:\vec x=\begin{pmatrix}0\\1\\2\end{pmatrix}+t\begin{pmatrix}1\\a\\1\end{pmatrix}$, $E:2x_1+4x_2+2x_3=1$: $\begin{pmatrix}1\\a\\1\end{pmatrix}=k\begin{pmatrix}2\\4\\2\end{pmatrix}$ |
| 3 | Lösen | 1. Zeile: $k=\frac12$, 2. Zeile: $a=2$ |
| 4 | **Probe** | $\begin{pmatrix}1\\2\\1\end{pmatrix}=\frac12\begin{pmatrix}2\\4\\2\end{pmatrix}$ ✓ |

> [!tip] Übersetzungshilfe
> | Eigenschaft | Rechnung |
> | --- | --- |
> | Punkt $P_a$ liegt in $E$ | $P_a$ in Koordinatengleichung einsetzen |
> | $g_a\parallel E$ | $\vec n\cdot\vec w=0$ (+ Stützpunkt nicht in $E$) |
> | $g_a\perp E$ | $\vec w=k\cdot\vec n$ |
> | Ebenenschar $E_a\parallel g$ | $\vec n_a\cdot\vec u=0$ |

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

## A4-Blatt
![[AG-07b Schar – Parameter für eine Eigenschaft.pdf]]

<!-- quellen:start -->
## Quellen
Woher das kommt: Transkript-Seite und deine Originalseite.

| Transkript | Original |
| --- | --- |
| [[Merk#Seite 31\|Merk S. 31]] | [[Merk.pdf#page=31\|Seite 31 ansehen]] |
| [[Unbenannt#Seite 2\|Unbenannt S. 2]] | [[Unbenannt.pdf#page=2\|Seite 2 ansehen]] |
<!-- quellen:end -->
