---
tags:
  - ds
  - ISO
  - math
  - theory
created: 2026-01-03 00:23
---
> [!note] Переходник
> [[]]

> [!summary] Краткое резюме  
> Здесь в 2–3 предложениях — главное по теме.

---

## 1. Основные понятия
- The **sample space Ω** — is the set of possible outcomes of an experiment.
- Points **ω** in Ω — are called **sample outcomes**, **realizations**, or **elements**.
- **Subsets of Ω** — are called **Events**.

Summary of Terminology
Ω sample space
ω outcome (point or element)
A event (subset of Ω)
Ac complement of A (not A)
A ⋃ B union (A or B)
A ⋂ B or AB intersection (A and B)
A − B set difference (ω in A but not in B)
A ⊂ B set inclusion
∅ null event (always false)
Ω true event (always true)

|         |                                            |
| :-----: | ------------------------------------------ |
|   $Ω$   | sample space                               |
|   $ω$   | outcome (point or element                  |
|   $A$   | event (subset of $Ω$)                      |
|  $A^c$  | complement of $A$ (not $A$)                |
| $A ⋃ B$ | union ($A$ or $B$)                         |
| $A ⋂ B$ | or AB intersection ($A$ and $B$)           |
| $A − B$ | set difference ($ω$ in $A$ but not in $B$) |
| $A ⊂ B$ | set inclusion                              |
|   $∅$   | null event (always false)                  |
|   $Ω$   | true event (always true)                   |


---

## 2. Объяснение темы
### 2.1. Суть
Короткое объяснение.

### 2.2. Механика / Алгоритм
1. Шаг 1  
2. Шаг 2  
3. Шаг 3  

> [!note] Главное  
> Ключевая идея темы.

---

## 3. Формулы
$y = (Wx + b) / 2$
---
## 4. Примеры

### 1.1 Example.
If we toss a coin twice then $Ω = {HH, HT, T H, T T }$. The event that the first toss is heads is $A = {HH, HT }$.

---

### 1.2 Example.
Let $ω$ be the outcome of a measurement of some physical quantity, for example, temperature. Then $Ω = R = (−∞, ∞)$. One could argue that
taking $Ω = R$ is not accurate since temperature has a lower bound. But there
is usually no harm in taking the sample space to be larger than needed. The
event that the measurement is larger than 10 but less than or equal to 23 is
$A = (10, 23]$.

---
### 1.3 Example. 
If we toss a coin forever, then the sample space is the infinite
set
$$Ω =
{
ω = (ω1, ω2, ω3, . . . , ) : ωi ∈ {H, T }
}$$
Let E be the event that the first head appears on the third toss. Then
$$E =
{
(ω1, ω2, ω3, . . . , ) : ω1 = T, ω2 = T, ω3 = H, ωi ∈ {H, T } for i > 3
}$$
Given an event A, let Ac = {ω ∈ Ω : ω /∈ A} denote the complement of
A. Informally, Ac can be read as “not A.” The complement of Ω is the empty
set ∅. The union of events A and B is defined
A ⋃ B = {ω ∈ Ω : ω ∈ A or ω ∈ B or ω ∈ both}
which can be thought of as “A or B.” If A1, A2, . . . is a sequence of sets then
$$⋃_{i=1}^{∞} 
Ai =
{
ω ∈ Ω : ω ∈ Ai for at least one i
}$$
The intersection of A and B is
A ⋂ B = {ω ∈ Ω : ω ∈ A and ω ∈ B}
read “A and B.” Sometimes we write A ⋂ B as AB or (A, B). If A1, A2, . . . is
a sequence of sets then
$$⋂_{i=1}^{∞}
Ai =
{
ω ∈ Ω : ω ∈ A_{i}  for  all  i
}$$
The set difference is defined by $A − B = {ω : ω ∈ A, ω /∈ B}$. If every element
of $A$ is also contained in $B$ we write $A ⊂ B$ or, equivalently, $B ⊃ A$. If $A$ is a
finite set, let $|A|$ denote the number of elements in $A$.

---

## 5. Плюсы и минусы

### Плюсы

- пункт

### Минусы

- пункт

---

## 6. Практика

1. Задание
2. Вопрос

> [!tip] Подсказка  
> Совет.

---

## 7. Связанные темы

- [[Название другой заметки]]