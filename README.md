# deep learning

Textbook: S.Prince, "Understanding Deep Learning" (sur [eprel](https://eprel.u-pec.fr), module [Apprentissage profond](https://eprel.u-pec.fr/course/view.php?id=22010)), chapitres 3 à 8.



NN: neural network

## Emploi du temps

* jour 1: 
   * cours (1h30): "shallow" (chap. 3), "deep" (chap. 4).
   * exercices (1h30): 3.2,3.3,3.4,3.8(i),3.11; 4.1,4.2,4.4,4.5,(shallow)
      * extra: 3.9,3.12,3.14,3.16,4.8  
   * *pause*
   * cours 1h: "loss" (chap. 5)
   * exercices 1h: 5.3, 5.4, 5.7
      * extra: 5.1-5.10
   * notebooks 1h: 3_1, 4_2, 4_3, 5_1, 5_2, 10_neural_nets (jusqu'à 'implementing a regression MLP' non inclus)
* jour 2: attention, pour les notebooks, voir [Installation]() ci-dessous.
   * cours: "fitting" (chap. 6), "gradient+init" (chap. 7). 
   * exercices: 
      * sans NN: 6.1,6.3,6.4 (pour iv, écrire le code python sur feuille), 6.6,6.7, 6.9
      * avec NN shallow: 6.5 (uniquement $\phi_0,\phi_1,\theta_{10},\theta_{11}$)
      * avec NN deep: 
   * notebooks: 
      * sans NN: 6_2_grad, 6_3_stoch, (6_5_adam), 7_1; 7_3 (initialization)
   * *pause*
   * cours 1h: "performance" (chap. 8)
   * notebooks 1h: 
      * sans torch: 8_2_bias 
      * avec torch:  8_1, 8_3 (lent sans gpu); finir  10_neural_nets
   * **QCM** 1h

Installation
------------

Si vous ne souhaitez pas exécuter les notebook en local sur votre machine, vous pouvez les copier et les exécuter avec cocalc, google colab, ou autre environnement cloud.

* récupérer les fichiers de ce repository: 
   * avec `git`:
      * installer git
      * cloner le dépot dans un répertoire `git clone https://gitlab.com/hazaa/deep_learning.git`
   * sans `git`: 
      * aller sur la page `https://gitlab.com/hazaa/deep_learning`, cliquer sur 'Code' puis 'Download source code', et décompacter sur votre disque.

* Préparer votre environnement Python **avant le cours**:
  * installer [mamba/conda](https://conda-forge.org/download/)
     * créer un environnement virtuel, et l'activer.
  * y installer les modules python: numpy, matplotlib 
  * pour certains notebooks (jour 2, après-midi): `mnist1d`, `scikit-learn`, [pytorch](https://pytorch.org/get-started/locally/)(en version cpu si vous n'avez pas de carte graphique), 
     * check: `import torch`

