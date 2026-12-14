## Codebuch
Der Datensatz basiert auf dem Film Dune (Teil 1) von 2021. Die Daten basieren auf moviegalaxies, dune fandom und imdb.

### Edgelist
Die Edgelist besteht aus den Szenen bzw. Dialogen zwischen Akteuren in den gleichen Szenen. Eine Szene ist als Abschnitt im Drehbuch bzw. Film interpretiert.

**from**:  ID des Knotens bzw. der Figur.  
**to**: ID des Knotens bzw. der Figur.  
**interactions**: Anzahl der Szenen, in denen beide Figuren gemeinsam vorkommen.   

### Nodelist
Die Nodelist beschreibt die Eigenschaften der jeweiligen Figuren aus dem Film.

**id**: ID zur Identifikation mit der Edgelist.  
**name**: voller Name, z.B. als label für die Visualisierung.  
**scenes**: Summe der Szenen/Abschnitte, in der der Charakter gespielt hat.  
**origin**: Herkunft des Charakters, z.B. das jeweilige Adelsgeschlecht oder die entsprechende planetarische Herkunft.  
**sex**: Geschlecht sofern ersichtlich im Film.       

