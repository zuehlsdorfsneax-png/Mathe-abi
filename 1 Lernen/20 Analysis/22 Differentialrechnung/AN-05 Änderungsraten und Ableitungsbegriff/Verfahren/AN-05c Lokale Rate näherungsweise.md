---
typ: verfahren
id: AN-05c
titel: "Lokale Rate näherungsweise"
aliases: [AN-05c]
thema: "[[AN-05 Änderungsraten und Ableitungsbegriff]]"
braucht: ["[[AN-05a Mittlere Änderungsrate]]"]
pdf: "[[AN-05c Lokale Rate näherungsweise.pdf]]"
tags: [verfahren/analysis]
---

# AN-05c Lokale Rate näherungsweise

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[AN-05 Änderungsraten und Ableitungsbegriff]] · A4-Blatt: [[AN-05c Lokale Rate näherungsweise.pdf|PDF]]

**braucht:** [[AN-05a Mittlere Änderungsrate]]

![[graph-2hochx.svg|300]]

> [!abstract] Brauchst du überall
> | Was | So sieht's aus | → | Ergebnis |
> | --- | --- | --- | --- |
> | Steigung einer Geraden | zwei Punkte | $m=\frac{y_2-y_1}{x_2-x_1}$ | Sekantensteigung |
> | Binomische Formel | $(x_0+h)^2$ | $x_0^2+2x_0h+h^2$ | für die h-Methode |
> | $h$ kürzen | $\frac{h+h^2}{h}$ | $h$ ausklammern, kürzen | $1+h$ ([[Aufgaben#Seite 34]]) |
> | Grenzwert | $h\to0$ | $h$ durch $0$ ersetzen (erst nach dem Kürzen!) | $1$ |

> [!important] Zwei Änderungsraten ([[Aufgaben#Seite 33]])
> | | Formel | Bedeutung |
> | --- | --- | --- |
> | **mittlere** Änderungsrate | $m=\dfrac{f(b)-f(a)}{b-a}$ | Steigung der Sekante, Durchschnitt auf $[a;b]$ |
> | **lokale** (momentane) Änderungsrate | $f'(x_0)=\lim\limits_{h\to0}\dfrac{f(x_0+h)-f(x_0)}{h}$ | Steigung der Tangente an einer Stelle |
> 
> Bei Weg–Zeit: mittlere Rate = Durchschnittsgeschwindigkeit, lokale Rate = Momentangeschwindigkeit.

## 1 · Lokale Rate näherungsweise (Tabelle)

**machen ↓**

| # | Schritt | Beispiel ([[Aufgaben#Seite 28]]) |
| --- | --- | --- |
| 1 | Kleine $h$ wählen | $f(x)=2^x$, $x_0=0$: $h=0{,}1;\ 0{,}01;\ 0{,}001$ |
| 2 | Differenzenquotienten | $\frac{2^{0{,}1}-1}{0{,}1}\approx0{,}718$, $\frac{2^{0{,}01}-1}{0{,}01}\approx0{,}696$, $\approx0{,}693$ |
| 3 | Wert, dem sie sich nähern | $f'(0)\approx0{,}693=\ln2$ |
| 4 | **Probe** mit Regel | $(2^x)'=\ln2\cdot2^x$, bei $0$: $\ln2$ ✓ |

> [!warning] Sonderfälle
> - Mittlere Rate $=0$: gleiche Werte an beiden Enden, die Funktion kann dazwischen trotzdem steigen und fallen.
> - $h$ erst gegen $0$ gehen lassen, **nachdem** gekürzt wurde (sonst $\frac00$).
> - Bei Wachstum $N(t)=200\cdot1{,}08^t$ wachsen die Zuwächse: $16$; $17{,}28$; $18{,}66$ ([[Aufgaben#Seite 26]]).

> [!warning] Aufpassen
> ❌ Bei $s(t)=0{,}8t^2$ im Zähler $-t_0$ statt $-0{,}8t_0^2$ abgezogen ([[Aufgaben#Seite 31]]) → falsches Ergebnis $1{,}4$
> ✅ Immer den **ganzen** Funktionswert $f(x_0)$ abziehen: $s'(1)=1{,}6$
>
> ❌ $h=0$ sofort eingesetzt → $\frac00$
> ✅ Erst kürzen
>
> ❌ Mittlere und lokale Rate verwechselt
> ✅ „durchschnittlich, im Zeitraum“ → mittlere; „im Moment, zum Zeitpunkt“ → lokale

## A4-Blatt
![[AN-05c Lokale Rate näherungsweise.pdf]]

<!-- quellen:start -->
## Quellen
Woher das kommt: Transkript-Seite und deine Originalseite.

| Transkript | Original |
| --- | --- |
| [[Aufgaben#Seite 26\|Aufgaben S. 26]] | [[Aufgaben.pdf#page=26\|Seite 26 ansehen]] |
| [[Aufgaben#Seite 28\|Aufgaben S. 28]] | [[Aufgaben.pdf#page=28\|Seite 28 ansehen]] |
| [[Aufgaben#Seite 31\|Aufgaben S. 31]] | [[Aufgaben.pdf#page=31\|Seite 31 ansehen]] |
| [[Aufgaben#Seite 33\|Aufgaben S. 33]] | [[Aufgaben.pdf#page=33\|Seite 33 ansehen]] |
| [[Aufgaben#Seite 34\|Aufgaben S. 34]] | [[Aufgaben.pdf#page=34\|Seite 34 ansehen]] |
<!-- quellen:end -->
