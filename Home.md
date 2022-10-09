<p align="center">
  <img src="http://vision.gel.ulaval.ca/skin/fr/images/interface/logo_lvsn.gif" />
</p>
<br/>
<br/>


# Stage de recherche en segmentation sémantique d'images panoramiques.
<br/>
<br/>


<p align='center'>
  <a href="https://github.com/isabelleysseric/Computer-Vision-Research-Project">Computer-Vision-Research-Project</a> (GitHub)
  &nbsp; • &nbsp;<a href="https://github.com/isabelleysseric/Computer-Vision-Research-Project/wiki">Computer-Vision-Research-Project</a> (Wiki)
  &nbsp; • &nbsp;<a href="http://vision.gel.ulaval.ca/fr/about/index.php">LVSN</a> (Laboratoire de recherche)
  &nbsp; • &nbsp;<a href="https://iid.ulaval.ca/">Institut intelligence et données (IID)</a> (Institut de recherche)
  &nbsp; • &nbsp;<a href="https://sentinellenord.ulaval.ca/projets-de-recherche/design-biophilique-dans-larctique-co-creation-communautaire">Sentinelle Nord</a> (Projet)
  &nbsp; • &nbsp;<a href="http://vision.gel.ulaval.ca/~jflalonde/students/">Groupe J-F Lalonde</a> (Equipe)
  &nbsp; • &nbsp;<a href="https://iid-ulaval.slack.com/archives/C0141TJKPH7">iid-ulaval</a> (Slack)
  &nbsp; • &nbsp;<a href="http://wcours.gel.ulaval.ca/GIF4105/index.html">Photographie Algorithmique</a> (Cours)<br/><br/>
  <a href="https://github.com/isabelleysseric">isabelleysseric</a> (GitHub)
  &nbsp; • &nbsp;<a href="https://isabelleysseric.com/">isabelleysseric.com</a> (Portfolio)
  &nbsp; • &nbsp;<a href="https://www.linkedin.com/in/isabelle-eysseric/">isabelle-eysseric</a> (LinkedIn)<br/>
</p>
<br/>
<br/>


*Author: Isabelle Eysseric*
<br/>
<br/>


## Introduction
<p align='justify'>Les travaux de recherche de l’étudiant gradué consistait à capturer le plus d’information durant la prise de photos panoramiques afin d’entraîner un modèle à détecter l’information manquante.</p>
<br/>
<br/>


## Revue de litterature
<p align='justify'>Plusieurs articles scientifiques et articles de blogs ont été lu dans le domaine de la vision par ordinateur et plus précisément sur la tâche de segmentation sémantique afin de mieux comprendre les attentes du projet. Pour se faire, il a été nécessaire de se renseigner sur les types de segmentation sémantique et les techniques utilisées afin d’y parvenir. La segmentation sémantique étant une tâche de prédiction dense, c’est-à-dire que l’étiquette de chaque pixel est prédite dans l’image en sortie, l’usage de l’apprentissage en profondeur fut donc nécessaire. L’architecture des réseaux de neurones en U est couramment utilisée pour ce genre de problème.</p>
<br/>

<p align='center'>
  <img src="https://github.com/isabelleysseric/Computer-Vision-Research-Project/blob/master/images/type_segmantation.png" /><br/>
  Figure – Les types de segmentation.<br/>
</p>
<br/>
<br/>


## Recherche d’algorithmes
<p align='justify'>Les différents réseaux de neurones pour le traitement des images ont été étudiés comme les Réseaux de Neurones Convolutifs (CNN) et ses variantes pour la segmentation, les R-CNN, Fast R-CNN, Mask R-CNN et Mesh R-CNN mais aussi les modèles Deeplab et HoHoNet.</p><br/>
<p align='justify'>À la suite de ça, deux modèles ont été retenus : Deeplab[23] qui est actuellement l’état de l’art pour la segmentation sémantique d’instance et le modèle HoHoNet[24] qui traite également les images de panoramas 360 degrés. La force du modèle Deeplab de Google est pour ses performances au niveau de la segmentation sur les images panoramiques tandis que celle pour le modèle HoHoNet est sur l’estimation de profondeur en plus de faire la segmentation sémantique sur les images panoramiques à haute résolution.</p>
<br/>

<p align='center'>
  <img src="https://github.com/isabelleysseric/Computer-Vision-Research-Project/blob/master/images/architechture_reseau_segmantation.png" /><br/>
  Figure – Architecture d’un réseau pour la segmentation sémantique.<br/>
</p>
<br/>
<br/>


## Collecter des données
<p align='justify'>Pour commencer, le jeu de données de COCO Détection[25] fut téléchargé afin de tester le modèle Deeplab puis éventuellement celui de Matterport3D. Pour se faire, il a fallu se connecter au serveur du laboratoire et télécharger localement les données nécessaires à la tâche de segmentation puisque le jeu de données au complet était bien trop gros (1 TB). Le jeu de données de Stanford2D3D[26] est celui utilisé par le modèle HoHoNet. Éventuellement les données panoramiques du laboratoire LVSN ont été téléchargées afin de produire les résultats de segmentation et d’estimation de profondeur et de position.</p>
<br/>

<p align='center'>
  <img src="https://github.com/isabelleysseric/Computer-Vision-Research-Project/blob/master/images/dataset_matterport3d_and_coco_detection.png" /><br/>
  Figure – Jeu de données de Matterport3D et COCO Détection.<br/>
</p>
<br/>
<br/>


## Tester des algorithmes
<p align='justify'>Tout d’abord, l’étudiante testa le modèle Deeplab de Pytorch sur quelques images, puis sur le jeu de données COCO Détection. Pour se faire elle dû installer l’application de COCO afin de pouvoir lire les images avec leur annotations et les manipuler.</p><br/>
<p align='justify'>Par la suite, elle essaya de tester le jeu de données de Matterport3D mais la génération des masques pour chaque image ne put fonctionner. Elle rencontra quelques problèmes, essaya de les résoudre, de changer de stratégie pour finalement réaliser qu’il n’était pas possible de remplir cette tâche. Le manque de support pour Matterport3D et le langage obsolète utilisé (Lua[27]) par l’application ne permettait pas de réaliser en temps cette tâche.</p><br/>
<p align='justify'>N’ayant plus beaucoup de temps pour finir le mandat, il fut décidé de changer de jeu de données et de modèle afin de réaliser les tests sur les données du laboratoire. Le modèle HoHoNet avec le jeu de données Stanford2D3D fut sélectionné. Le modèle fut testé sur un échantillon de 50 images panoramiques du laboratoire LVSN puis finalement sur le jeu de données au complet, c’est-à-dire sur 2280 images panoramiques. Trois résultats pour chaque images furent produits, la segmentation sémantique, l’estimation de profondeur et celle de la position.</p>
<br/>

<p align='center'>
  <img src="https://github.com/isabelleysseric/Computer-Vision-Research-Project/blob/master/images/modeles_deeplabv3_and_hohonet.png" /><br/>
  Figure – Les modèles DeeplabV3 de Pytorch et HoHoNet.<br/>
</p>
<br/>
<br/>


## Résultats
<p align='justify'>Finalement il a été possible de trouver, tester et segmenter l’ensemble de données de panoramas du laboratoire de recherche LVSN. Ces résultats vont permettre de pouvoir décrire le contenu des scènes du jeu de données et de comprendre l’impact de chaque élément sur l’aspect photopique et mélanopique de la lumière et éventuellement créer de meilleurs espaces de vie pour les gens qui travaillent et habitent dans le grand nord. Ultimement, le jeu de données calibré permettra d’apprendre à prédire ces mesures à partir d’une seule image.</p>
<br/>

<p align='center'>
  <img src="https://github.com/isabelleysseric/Computer-Vision-Research-Project/blob/master/images/image_originale_avec_trois_resultats.png" /><br/>
  Figure – Image originale avec les trois résultats.<br/>
</p>
<br/>
<br/>






