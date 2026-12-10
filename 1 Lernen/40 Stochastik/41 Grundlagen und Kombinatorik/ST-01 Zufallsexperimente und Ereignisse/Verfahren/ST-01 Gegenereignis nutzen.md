---
typ: verfahren
id: ST-01
titel: "Gegenereignis nutzen"
aliases: [ST-01]
thema: "[[ST-01 Zufallsexperimente und Ereignisse]]"
braucht: ["[[ST-02 Verkürztes Baumdiagramm]]"]
pdf: "[[ST-01 Gegenereignis nutzen.pdf]]"
tags: [verfahren/stochastik]
---

# ST-01 Gegenereignis nutzen

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[ST-01 Zufallsexperimente und Ereignisse]] · A4-Blatt: [[ST-01 Gegenereignis nutzen.pdf|PDF]]

**braucht:** [[ST-02 Verkürztes Baumdiagramm]]

![[graph-baum-sechs.svg|300]]

> [!abstract] Brauchst du überall
> | Was | So sieht's aus | → | Ergebnis |
> | --- | --- | --- | --- |
> | Ergebnismenge $\Omega$ | alle möglichen Ergebnisse | Würfel: $\{1,2,3,4,5,6\}$ | $\vert\Omega\vert=6$ |
> | Ereignis | Teilmenge von $\Omega$ | „gerade Zahl“ $=\{2,4,6\}$ | |
> | Gegenereignis | $\bar E$: $E$ tritt **nicht** ein | $P(\bar E)=1-P(E)$ | $P(\text{keine }6)=\frac56$ ([[Merkteil#Seite 37]]) |

> [!important] Grundbegriffe
> | Begriff | Bedeutung | Beispiel (zweimal Würfeln) |
> | --- | --- | --- |
> | Zufallsexperiment | Ausgang nicht vorhersagbar | zweimal würfeln |
> | Ergebnis | ein möglicher Ausgang | $(6,6)$ |
> | Ergebnismenge $\Omega$ | alle Ergebnisse | $36$ Paare |
> | Ereignis $E$ | Menge von Ergebnissen | „mindestens eine 6“ |
> | Gegenereignis $\bar E$ | alle anderen Ergebnisse | „keine 6“ |
> | $P(\Omega)=1$, $P(\emptyset)=0$ | sicheres / unmögliches Ereignis | |

## 1 · Gegenereignis nutzen

**anwenden →** $P(E)=1-P(\bar E)$, wenn $\bar E$ leichter ist („mindestens eins“).
**machen ↓**

| # | Schritt | Beispiel ([[Merkteil#Seite 37]]) |
| --- | --- | --- |
| 1 | Ereignis | $E$: „mindestens eine 6“ bei zweimal Würfeln |
| 2 | Gegenereignis | $\bar E$: „keine 6“ |
| 3 | $P(\bar E)$ | $\frac56\cdot\frac56=\frac{25}{36}$ |
| 4 | $P(E)=1-P(\bar E)$ | $\frac{11}{36}\approx0{,}31$ |
| 5 | **Probe:** direkt über Pfade | $\frac56\cdot\frac16+\frac16\cdot\frac16+\frac16\cdot\frac56=\frac{11}{36}$ ✓ |

> [!warning] Sonderfälle
> - Gegenereignis von „mindestens eine 6“ ist „**keine** 6“, nicht „genau eine 6“.
> - Laplace nur bei gleich wahrscheinlichen Ergebnissen (Augensumme 2 und 7 sind **nicht** gleich wahrscheinlich).

> [!warning] Aufpassen
> ❌ „mindestens eine 6“ $=\frac16+\frac16=\frac26$
> ✅ $1-\left(\frac56\right)^2=\frac{11}{36}$
>
> ❌ Augensummen 2 bis 12 als gleich wahrscheinlich gezählt ($P=\frac1{11}$)
> ✅ Mit den 36 Paaren zählen
>
> ❌ Gegenereignis falsch gebildet
> ✅ $\bar E$ = alles, was **nicht** $E$ ist

## A4-Blatt
![[ST-01 Gegenereignis nutzen.pdf]]

<!-- quellen:start -->
## Quellen
Woher das kommt: Transkript-Seite und deine Originalseite.

| Transkript | Original |
| --- | --- |
| [[Merkteil#Seite 37\|Merkteil S. 37]] | [[Merkteil.pdf#page=37\|Seite 37 ansehen]] |
<!-- quellen:end -->
