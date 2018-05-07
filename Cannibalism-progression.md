# Cannibalism progression
Pawn will randomly gain Cannibal trait if eat human corpse, human meat, or eat a meal with human meat ingredient. Chance is improved with every meal mentioned above.

### Chance of gaining cannibal trait formula
```
ChanceBasic = 1% + Average(CorpseCount, FullCorpseEaten) * 0,5%
    or
ChanceBasic = 1% + CorpseCount * 0,25% + FullCorpseEaten * 0,25%

If ChanceBasic is greater than 20%
    Chance = 20%
else
    Chance = ChanceBasic
```

### Probability table
Table below is displaying chance of gaining trait for each full human meal. Full human meal means that pawn will eat a meal mentioned above that will give pawn full nutrition (whole 1 point).

First chance is probability of becoming cannibal at specific moment. Second chance is probability that pawn will become cannibal counting from very beginning (for more information [read about conditional probability](https://en.wikipedia.org/wiki/Conditional_probability)).

Full human meals | Chance of becoming cannibal | Chance of being cannibal at this point
---------------- | --------------------------- | --------------------------------------
1 | 1,50% | 2,49%
2 | 2,00% | 4,44%
3 | 2,50% | 6,82%
4 | 3,00% | 9,62%
5 | 3,50% | 12,78%
6 | 4,00% | 16,27%
7 | 4,50% | 20,04%
8 | 5,00% | 24,04%
9 | 5,50% | 28,22%
10 | 6,00% | 32,52%
11 | 6,50% | 36,91%
12 | 7,00% | 41,32%
13 | 7,50% | 45,73%
14 | 8,00% | 50,07%
15 | 8,50% | 54,31%
16 | 9,00% | 58,42%
17 | 9,50% | 62,37%
18 | 10,00% | 66,14%
19 | 10,50% | 69,69%
20 | 11,00% | 73,03%
21 | 11,50% | 76,13%
22 | 12,00% | 78,99%
23 | 12,50% | 81,62%
24 | 13,00% | 84,01%
25 | 13,50% | 86,17%
26 | 14,00% | 88,10%
27 | 14,50% | 89,83%
28 | 15,00% | 91,35%
29 | 15,50% | 92,69%
30 | 16,00% | 93,86%
31 | 16,50% | 94,88%
32 | 17,00% | 95,75%
33 | 17,50% | 96,49%
34 | 18,00% | 97,12%
35 | 18,50% | 97,66%
36 | 19,00% | 98,10%
37 | 19,50% | 98,47%
38 | 20,00% | 98,78%
39 | 20,00% | 99,02%
40 | 20,00% | 99,22%
41 | 20,00% | 99,37%
42 | 20,00% | 99,50%
43 | 20,00% | 99,60%

### Density of becoming cannibal
This graph is showing how common are numbers of full human meals after pawn is becoming cannibal. Higher value for X number mean that more pawns will become cannibal after X meals.
![](https://raw.githubusercontent.com/Aviuz/BadPeople/master/Images/Density.png "Density of becoming cannibal")