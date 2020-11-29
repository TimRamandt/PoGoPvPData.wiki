# data format

## summary
```
indexes of the day inits
indexes of when the user switched teams
indexes of when the user switched the league
the data
```

### example
```
0 3;11
1 4;8;12;18
2 17
3 - HC 2020-10-29
4 ~ts: scolipede, al_ninetales, crustle
5 W:Azumaril, Beedrill, Haunter
6 L:toxicroak, azumaril, al marowak
7 W:wormadame, fortress, azumaril
8 ~ts: beedrill, al_ninetales, scolipede
9 W:Azumaril, scolipede, herracross
10 L:Scolipede, al ninetales, crustle
11 - HC 2020-10-30
12 ~ts: haunter, al_ninetales, crustle
13 W:Azumaril, al marowak, Haunter
14 D:Gengar, crustle, wigglytuff
15 W:Skuntank, azumaril, clefabble
16 L:Azumaril, beedrill, umbreon
17 ~ls: GL
18 ~ts: gl_stunfisk, altaria, castform(rainy)
19 W:azumaril, skarmory, sh_machamp
```
The incremental number should **not** be registered on the datafile. As they are the index number and gain a better understanding on the indexes. at the top of the file. 

If there is no league switch or team switch. The start of that line should be an x 
In this example, the user didn't do a league switch
```
0 3
1 4
2 x
3 - CC 2020-11-29
4 ~ts: al_raichu, hypno, whiscash
5 L: skarmory, obstagoon, whishcost
```