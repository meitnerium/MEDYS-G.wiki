Pour l'analyse des résultats, je suggère d'utiliser Jupyter. La méthode est un peu complexe, mais cette méthode est très efficace. Elle permet d'analyser les résultats directement sur les serveurs, sans transfert de données, avec interface graphique. Aussi, les résultats peuvent être exporté sirectement en notebook jupyter sur github. Voici un exemple de résultats présenté avec jupyter sur github :

https://github.com/meitnerium/MEDYS-G/blob/observable/input_exemple/CO2/pdt_100_nper_2/11_MO/Analyse.ipynb

Voici la description sur le site de l'alliance: 

https://docs.alliancecan.ca/wiki/JupyterNotebook

Par contre, la documentation est désuète. Je recopie la méthodologie que j'ai utilisé ici dans le cas ou un autre utilisateur aimerait la suivre. Dans le répertoire input_exemple, j'ai lancé la commande suivante :

    --> salloc --time=8:0:0 --ntasks=1 --cpus-per-task=2 --mem-per-cpu=1024M --account=def-fdion srun $VIRTUAL_ENV/bin/notebook.sh

Dont la sortie est :

    salloc: Pending job allocation 40961334
    salloc: job 40961334 queued and waiting for resources
    salloc: job 40961334 has been allocated resources
    salloc: Granted job allocation 40961334
    [I 07:09:52.986 NotebookApp] Serving notebooks from local directory: /scratch/dion/MEDYS-G-observable/input_exemple
    [I 07:09:52.986 NotebookApp] Jupyter Notebook 6.4.12 is running at:
    [I 07:09:52.986 NotebookApp] http://cdr767.int.cedar.computecanada.ca:8888/?token=d242a7d13fd9fb1d08e6479f494ae1d8f5664821cca5d637
    [I 07:09:52.986 NotebookApp]  or http://127.0.0.1:8888/?token=d242a7d13fd9fb1d08e6479f494ae1d8f5664821cca5d637
    [I 07:09:52.986 NotebookApp] Use Control-C to stop this server and shut down all kernels (twice to skip confirmation).
    [C 07:09:53.028 NotebookApp]

    To access the notebook, open this file in a browser:
        file:///home/dion/.local/share/jupyter/runtime/nbserver-2250-open.html
    Or copy and paste one of these URLs:
        http://cdr767.int.cedar.computecanada.ca:8888/?token=d242a7d13fd9fb1d08e6479f494ae1d8f5664821cca5d637
     or http://127.0.0.1:8888/?token=d242a7d13fd9fb1d08e6479f494ae1d8f5664821cca5d637

La commande demande un nœud de calcul pour 8 heures, avec 2 cœurs et 2Go de RAM (1Go par cœur). Une fois cette tâche lancé, il faut créer un tunnel SSH. Sur un ordinateur local, il faut lancer la commande suivante en Linux ou dans un terminal local en utilisant mobaxterm sous windows :

    --> ssh -L 8888:[cdr767.int.cedar.computecanada.ca:8888](http://cdr767.int.cedar.computecanada.ca:8888/) [fdion@cedar.computecanada.ca] 
   (mailto:fdion@cedar.computecanada.ca)

L'information en rouge provient de la sortie de la commande précédente. On peut maintenant lancer un surfeur web (par exemple google chrome) en utilisant l'adresse :

    http://127.0.0.1:8888/?token=d242a7d13fd9fb1d08e6479f494ae1d8f5664821cca5d637

L'information en bleu provient de la sortie de la commande salloc. 

Voici un exemple d'analyse effectué dans le répertoire input_exemple/H2/H2_2D/E0_test_ttnd_R05 :

image.png