---
typ: verfahren
id: AN-05a
titel: "Mittlere Änderungsrate"
aliases: [AN-05a]
thema: "[[AN-05 Änderungsraten und Ableitungsbegriff]]"
braucht: []
pdf: "[[AN-05a Mittlere Änderungsrate.pdf]]"
tags: [verfahren/analysis]
---

# AN-05a Mittlere Änderungsrate

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[AN-05 Änderungsraten und Ableitungsbegriff]] · A4-Blatt: [[AN-05a Mittlere Änderungsrate.pdf|PDF]]

![[graph-mittlere-rate.svg|300]]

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

## 1 · Mittlere Änderungsrate

**anwenden →** Differenzenquotient.
**machen ↓**

| # | Schritt | Beispiel ([[Aufgaben#Seite 26]]) |
| --- | --- | --- |
| 1 | Intervall $[a;b]$ festlegen | $s(t)=0{,}8t^2$, $[0;1]$ |
| 2 | Funktionswerte | $s(0)=0$, $s(1)=0{,}8$ |
| 3 | Differenzenquotient | $\frac{0{,}8-0}{1-0}=0{,}8$ |
| 4 | Mit Einheit deuten | mittlere Geschwindigkeit $0{,}8\ \frac{\text m}{\text s}$ |
| 5 | **Probe:** Vorzeichen passt zum Graphen | steigend → positiv ✓ |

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

## Weiter mit
- [[AN-05b Lokale Änderungsrate mit der h-Methode]]
- [[AN-05c Lokale Rate näherungsweise]]

## A4-Blatt
![[AN-05a Mittlere Änderungsrate.pdf]]

<!-- quellen:start -->
## Quellen
Woher das kommt: Transkript-Seite und deine Originalseite.

| Transkript | Original |
| --- | --- |
| [[Aufgaben#Seite 26\|Aufgaben S. 26]] | [[Aufgaben.pdf#page=26\|Seite 26 ansehen]] |
| [[Aufgaben#Seite 31\|Aufgaben S. 31]] | [[Aufgaben.pdf#page=31\|Seite 31 ansehen]] |
| [[Aufgaben#Seite 33\|Aufgaben S. 33]] | [[Aufgaben.pdf#page=33\|Seite 33 ansehen]] |
| [[Aufgaben#Seite 34\|Aufgaben S. 34]] | [[Aufgaben.pdf#page=34\|Seite 34 ansehen]] |
<!-- quellen:end -->
