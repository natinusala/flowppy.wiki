Des fichiers binaires d'exemples sont fournis dans le dossier `testbinaries` et peuvent être compilés via le script fourni à cet effet (nécessite `gcc`).

    #Générer un graphe simple du binaire acc au format PNG
    ./flowppy -i testbinaries/acc -o graph.png 
    
    #Générer un graphe condensé du binaire acc au format GIF et avec le moteur neato
    ./flowppy -i testbinaries/acc -o graph.gif -t condensed -r neato
    
    #Récupérer le graphe au format DOT dans la sortie standard (pas de -o)
    ./flowppy -i testbinaries/acc -f dot
