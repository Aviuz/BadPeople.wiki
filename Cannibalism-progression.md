# Cannibalism progression
Pawn will randomly gain Cannibal trait if eat human corpse, human meat, or eat a meal with human meat ingredient. Chance is improved with every meal mentioned above.

### Chance of gaining cannibal trait formula
```
ChanceBasic = 5% + Average(CorpseCount, FullCorpseEaten) * 2,2%
    or
ChanceBasic = 5% + CorpseCount * 1,1% + FullCorpseEaten * 2,2%

If ChanceBasic is greater than 90%
    Chance = 90%
else
    Chance = ChanceBasic
```

### Probability table
Table below is displaying chance of gaining trait for each full human meal. Full human meal means that pawn will eat a meal mentioned above that will give pawn full nutrition (whole 1 point).

First chance is probability of becoming cannibal at specific moment. Second chance is probability that pawn will become cannibal counting from very beginning (for more information [read about conditional probability](https://en.wikipedia.org/wiki/Conditional_probability)).

Full human meals | Chance of becoming cannibal | Chance of being cannibal at this point
---------------- | --------------------------- | -----------------------------------
0 | 0,05 | 0,05
1 | 0,072 | 0,1184
2 | 0,094 | 0,2012704
3 | 0,116 | 0,293923034
4 | 0,138 | 0,391361655
5 | 0,16 | 0,48874379
6 | 0,182 | 0,58179242
7 | 0,204 | 0,667106767
8 | 0,226 | 0,742340637
9 | 0,248 | 0,806240159
10 | 0,27 | 0,858555316
11 | 0,292 | 0,899857164
12 | 0,314 | 0,931302014
13 | 0,336 | 0,954384538
14 | 0,358 | 0,970714873
15 | 0,38 | 0,981843221
16 | 0,402 | 0,989142246
17 | 0,424 | 0,993745934
18 | 0,446 | 0,996535247
19 | 0,468 | 0,998156752
20 | 0,49 | 0,999059943
21 | 0,512 | 0,999541252
22 | 0,534 | 0,999786224
23 | 0,556 | 0,999905083
24 | 0,578 | 0,999959945
25 | 0,6 | 0,999983978
26 | 0,622 | 0,999993944
27 | 0,644 | 0,999997844
28 | 0,666 | 0,99999928
29 | 0,688 | 0,999999775
30 | 0,71 | 0,999999935
31 | 0,732 | 0,999999983
32 | 0,754 | 0,999999996
33 | 0,776 | 0,999999999
34 | 0,798 | 0,999999999+
35 | 0,82 | 0,999999999+
36 | 0,842 | 0,999999999+
37 | 0,864 | 0,999999999+
38 | 0,886 | 0,999999999+
39 | 0,900 | 0,999999999+