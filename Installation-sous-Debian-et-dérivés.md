Pour installer le programme, clonez le dépôt dans un dossier local. Vérifiez que vous avez Python 3.4 d'installé puis récupérez les modules via la commande :

`sudo pip3 install clize networkx pydot2`

Installez ensuite les dépendances externes :

`sudo apt-get install graphviz`

Et enfin `opdis` si vous souhaitez l'utiliser ; pour ce faire, allez sur [leur dépôt](https://github.com/mkfs/opdis), clonez le et suivez leurs instructions :

    sudo apt-get install binutils binutils-dev libtool
    ./bootstrap
    ./configure
    make

Pour l'installer localement :
`make dist`

Pour l'installer sur le système :
`sudo make install`
