Ce projet reproduit, à plus petite échelle, la méthode d'un article de Y. Du et al.[1] dont l'objectif est de planifier la prise de photos de différents points sur la Terre par six satellites d'observation. C'est un projet du cours Data-driven optimization, que j'ai suivi pendant mon semestre à Xidian University. Le [rapport](/projects/ddo/rapport.pdf) (en anglais) donne tous les détails.

![Les orbites des six satellites autour de la Terre et les 1000 points d'un scénario, rendues avec Aurora](/projects/ddo/couverture.webp)

### Point de départ

Le cours demandait un rapport sur un article. J'ai choisi celui-ci parce qu'il parle de satellites, comme [OrbitML](/projects/orbitml/), et j'espérais relier les deux projets. Le sujet se prête aussi bien aux visualisations avec [Aurora](/projects/aurora/).

### Le problème

Un satellite peut tourner sa caméra vers l'avant, l'arrière ou sur le côté. Mais il ne voit chaque point que quelques minutes, à chaque passage.

![Un passage du satellite au-dessus d'un point, avec sa ligne de visée au début, au milieu et à la fin](/projects/ddo/visee.fr.webp "Pendant un passage, le satellite voit le point devant lui, à côté, puis derrière.")

Chaque photo demandée, qu'on appelle une tâche, a une priorité. On cherche à prendre les photos qui rapportent le plus. Un satellite ne prend qu'une photo à la fois, et il lui faut du temps pour tourner sa caméra entre deux photos. Quand les demandes sont nombreuses, il doit donc en laisser beaucoup.

![Les 217 points visibles par le satellite 1 pendant ses 3 minutes les plus chargées, classés selon qui les photographie](/projects/ddo/chronologie.fr.webp "Pendant ses 3 minutes les plus chargées, ce satellite voit 217 points, mais n'en photographie que 4.")

### La méthode de l'article

Avec plusieurs satellites, les choix dépendent les uns des autres : une photo qu'un satellite laisse peut être prise par un autre. Du et al. découpent donc le problème en deux.

D'abord, un réseau de neurones choisit quel satellite prend chaque tâche. Il a appris sur des plannings calculés auparavant, et il est construit avec C-NEAT, un algorithme qui fait évoluer une population de réseaux[2]. Ensuite, on planifie chaque satellite seul, et les six calculs tournent en même temps.

Ils comparent cette approche à une seule recherche qui planifie les six satellites ensemble, la recherche globale. Sur leur plus grand scénario, le découpage fait 55 % de mieux.

### Les paramètres manquants

L'article ne donne ni ses points, ni certains paramètres, comme la durée d'une photo. On tire donc les points au hasard dans la même région, autour de la Chine, et on choisit le reste.

Pour vérifier ces scénarios, on compte combien de fois un point est visible dans la journée : 14,2 fois en moyenne chez moi, 13,9 dans l'article. Ce compte montre aussi que les satellites de l'article photographient probablement de nuit, ce qu'il ne précise pas : avec des photos de jour seulement, on tomberait à 7,9.

### Résultats

Avec 1000 tâches et le même temps de calcul que l'article, le découpage fait environ 5 % de mieux que la recherche globale. Jusqu'à 600 tâches, la recherche globale prend déjà toutes les photos, et rien ne peut faire mieux. Répartir les tâches au hasard, en revanche, fait perdre environ 5 %.

![Chaque méthode en pourcentage de la recherche globale, de 200 à 1000 tâches](/projects/ddo/resultats.fr.webp "Le découpage avec C-NEAT ne passe nettement devant qu'à 1000 tâches.")

En laissant tourner plus longtemps, la recherche globale finit par passer devant, après environ une heure. L'article observe la même chose, après 84 minutes. Le gain dépend donc surtout du moment où on compare.

![Les courbes des deux études sur une même échelle, de 100 s à 4 h](/projects/ddo/etudes.fr.webp "Les deux études ont la même forme, mais à 517 s, la recherche globale de l'article est encore loin de sa valeur finale.")

### Le choix du modèle

Une régression logistique, un modèle bien plus simple, répartit les tâches aussi bien que C-NEAT, et s'entraîne en une seconde.

On essaie aussi une règle sans aucun apprentissage, l'affectation gloutonne : on fait un planning rapide des six satellites, et chaque tâche va au satellite qui la prend dans ce planning. Cette règle fait déjà les deux tiers du chemin entre une répartition au hasard et C-NEAT.

### OrbitML

J'espérais que des orbites mieux prédites par OrbitML donneraient de meilleurs plannings. Mais un planning se prépare environ un jour à l'avance, et à un jour, l'erreur d'orbite ne décale les passages que de quelques centièmes de seconde. OrbitML sert surtout à prédire à deux semaines.

Les deux projets se ressemblent quand même : ils gardent une méthode classique et n'apprennent qu'une partie du problème. OrbitML corrige l'erreur de SGP4, et Du et al. choisissent seulement quel satellite prend chaque photo.

### Limites

Ces résultats ont leurs limites : cinq scénarios par taille, le plus souvent une seule exécution par méthode, et 30 minutes d'entraînement au lieu de 24 heures. Certains paramètres, comme la durée des photos, sont mes choix, et d'autres valeurs pourraient changer les écarts.

### Bibliographie

[1] Y. Du, T. Wang, B. Xin, L. Wang, Y. Chen et L. Xing, *A Data-Driven Parallel Scheduling Approach for Multiple Agile Earth Observation Satellites*, IEEE Transactions on Evolutionary Computation, 24(4), 2020.

[2] K. O. Stanley et R. Miikkulainen, *Evolving Neural Networks through Augmenting Topologies*, Evolutionary Computation, 10(2), 2002.
