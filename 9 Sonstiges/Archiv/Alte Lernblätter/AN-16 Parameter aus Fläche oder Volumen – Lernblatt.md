---
typ: lernblatt
id: AN-16
thema: "[[AN-16 Parameter aus Fläche oder Volumen]]"
quellen:
  - "[[Aufgaben#Seite 5]]"
  - "[[Aufgaben#Seite 8]]"
stand: 2026-12-10
---

# AN-16 Parameter aus Fläche oder Volumen – Lernblatt

*Ohne Herleitung: was du anwendest, was du dafür brauchst, was du machst.* · Thema: [[AN-16 Parameter aus Fläche oder Volumen]] · Übung: [[AN-16 Parameter aus Fläche oder Volumen – Übung]] · Karten: [[AN-16 Parameter aus Fläche oder Volumen – Karteikarten]]

> [!abstract] Brauchst du überall
> | Was | So sieht's aus | → | Ergebnis |
> | --- | --- | --- | --- |
> | Integral mit Parameter | $\int_0^8-kx(x-8)\,dx$ | $k$ wie eine Zahl behandeln | $\frac{256k}{3}$ |
> | Integral mit Variable als Grenze | $\int_0^bx^2\,dx$ | $b$ einsetzen wie eine Zahl | $\frac{b^3}{3}$ |
> | Gleichung lösen | $\frac{b^3}3=9$ | umstellen, Wurzel | $b=3$ |
> | Fläche | Beträge, Nullstellen | siehe [[AN-13 Flächenberechnung]] | |

> [!important] Grundidee ([[Aufgaben#Seite 5]])
> 1. Fläche (bzw. Volumen) **allgemein** mit dem Parameter ausrechnen.
> 2. Mit dem gegebenen Wert **gleichsetzen**.
> 3. Nach dem Parameter **auflösen** und prüfen, ob die Lösung passt (z. B. $k>0$, Grenze im Intervall).

## 1 · Parameter in der Funktion

**anwenden →** Fläche in Abhängigkeit von $k$, dann gleichsetzen.
**brauchen →** Nullstellen (meist unabhängig von $k$).
**machen ↓**

| # | Schritt | Beispiel ([[Aufgaben#Seite 8]]) |
| --- | --- | --- |
| 1 | Nullstellen | $f_k(x)=-kx(x-8)$, $k>0$: $0$ und $8$ |
| 2 | Fläche allgemein | $\int_0^8(-kx^2+8kx)\,dx=\left[-\frac k3x^3+4kx^2\right]_0^8=\frac{256k}3$ |
| 3 | Gleichsetzen | $\frac{256k}{3}=128$ |
| 4 | Auflösen | $k=\frac32$ |
| 5 | **Probe** | $\frac{256\cdot1{,}5}{3}=128$ ✓ |

## 2 · Grenze gesucht

**anwenden →** Integral mit Variable $b$ als Grenze.
**machen ↓**

| # | Schritt | Beispiel |
| --- | --- | --- |
| 1 | Integral mit Grenze $b$ | $\int_0^b(4-x)\,dx=4b-\frac{b^2}{2}$ |
| 2 | Gleichsetzen | $4b-\frac{b^2}{2}=6$ → $b^2-8b+12=0$ |
| 3 | Lösen | $b=2$ oder $b=6$ |
| 4 | Prüfen: Fläche oder Bilanz? | Nullstelle bei $4$ → nur $b=2$ liefert **Fläche** $6$; bei $b=6$ ist nur die Bilanz $6$ (Fläche $10$) |
| 5 | **Probe** | $\int_0^2(4-x)\,dx=8-2=6$ ✓ |

## 3 · Parameter aus dem Volumen

**machen ↓**

| # | Schritt | Beispiel *(Ergänzung)* |
| --- | --- | --- |
| 1 | Volumen allgemein | $f(x)=\sqrt x$ auf $[0;b]$: $V=\pi\int_0^bx\,dx=\frac{\pi b^2}{2}$ |
| 2 | Gleichsetzen | $\frac{\pi b^2}2=8\pi$ |
| 3 | Lösen | $b^2=16$ → $b=4$ ($b>0$) |
| 4 | **Probe** | $\frac{16\pi}{2}=8\pi$ ✓ |

```mermaid
flowchart LR
  A["Fläche / Volumen mit Parameter"] --> B["= gegebener Wert"]
  B --> C["nach Parameter auflösen"]
  C --> D{"Lösung zulässig?"}
  D -->|"ja"| E["Probe"]
  D -->|"nein (k ≤ 0, Grenze außerhalb)"| F["verwerfen"]
```

> [!warning] Sonderfälle
> - Mehrere Lösungen: Bedingungen prüfen ($k>0$, Grenze rechts von der unteren Grenze, Fläche statt Bilanz).
> - Gleichung 3. Grades in $b$: oft nur eine positive Lösung.
> - Parabelsegment-Formel $A=\frac23bh$ ([[Aufgaben#Seite 5]]) spart Rechnung.

## Bild dazu
$f_k(x)=-kx(x-8)$ für $k=0{,}5$, $k=1$ und $k=1{,}5$ (blau): Die Fläche $\frac{256k}{3}$ wächst proportional zu $k$.

```desmos-graph
left=-1; right=9; top=26; bottom=-3;
---
y=-0.5x(x-8)|#90b8f8
y=-x(x-8)|#3f7fe0
y=-1.5x(x-8)|#0b3a8c
0<y<-1.5x(x-8)|green|0<x<8
```

## Typische Fehler

> [!warning] Fehler
> ❌ Fläche $=$ Integral gesetzt, obwohl der Graph die Achse schneidet
> ✅ Erst Nullstellen im Intervall prüfen
>
> ❌ Negative Lösung für eine Länge übernommen
> ✅ Nur Lösungen, die zur Aufgabe passen
>
> ❌ $k$ beim Integrieren „mitintegriert“: $\int kx\,dx=\frac{k^2x^2}{2}$
> ✅ $k$ ist ein Faktor: $\frac{kx^2}{2}$

## Selbsttest

> [!question]- $\int_0^ax^2\,dx=9$. $a$?
> $\frac{a^3}{3}=9$ → $a=3$

> [!question]- Fläche $\frac{256k}{3}=64$. $k$?
> $k=0{,}75$

> [!question]- Warum zwei Lösungen bei $\int_0^b(4-x)\,dx=6$?
> Einmal echte Fläche ($b=2$), einmal Bilanz mit Fläche unter der Achse ($b=6$).

## Bezug zu anderen Themen
- [[AN-13 Flächenberechnung]]: Flächen berechnen.
- [[AN-15 Rotationskörper]]: Volumen.
- [[AN-04 Verknüpfte und verkettete Funktionen, Scharen]]: Scharen.

## Quelle
- Aufzeichnungen: [[Aufgaben#Seite 5]], [[Aufgaben#Seite 8]]
- Ergänzungen, die nicht aus den Aufzeichnungen stammen, sind mit *(Ergänzung)* markiert.
