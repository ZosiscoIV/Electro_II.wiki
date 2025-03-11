# Projet Electronique Digitale II - Documentation

**Dernière mise à jour** : 11/3

---

## 📋 Table des matières
1. [Objectifs du projet](#objectifs-du-projet)
2. [Répartition du travail](#répartition-du-travail)
3. [Schéma électronique](#schéma-électronique)
4. [État d'avancement](#état-davancement)
5. [Simulation](#simulation)
6. [Programmation](#programmation)
7. [Prochaines étapes](#prochaines-étapes)
8. [Documents annexes](#documents-annexes)

---

## 🎯 Objectifs du Projet
- **Objectif principal** : 
  - Concevoir un système électronique intelligent capable de mesurer avec précision le poids d'objets (jusqu'à 25 kg) à l'aide d'un capteur de force (cellule de charge et module HX711), d'afficher le résultat en temps réel sur un afficheur 7 segments multiplexé, et de déclencher une alarme visuelle (LED) et sonore (buzzer) en cas de surcharge. Le système intègre également une interface web (via Raspberry Pi Pico) pour visualiser et enregistrer les données dans une base de données, offrant une solution complète pour la gestion de poids dans des contextes logistiques, industriels ou domestiques.
- **Objecctifs Personelles** :
  - *Antoine*
    - Mon objectif personnel pour ce projet d’électronique est d’apprendre à intégrer et utiliser efficacement les différentes matières requises, telles que l’électronique, la programmation et la conception de circuits, afin de concevoir un système fonctionnel et optimisé. Ce qui m'intéressait le plus c'était d'avoir l'occasion d'essayer des nouvelles choses avec un microcontrôleur que je ne ferais pas hors du cadre de ce projet.
  - *Jiale* 
    - Mon objectif personnel est de créer un site web pour le projet et d’essayer de récupérer les données calculées par le Raspberry Pi. Pour Fusion, je 
      souhaite comprendre comment utiliser ce logiciel correctement et, peut-être, créer d'autres projets électroniques à l'avenir grâce à cette 
      application. À la fin de ce projet, j’espère acquérir des connaissances qui me seront utiles dans le futur, probablement pour mon métier.
  - *Ann-Lore*  
    - Mon objectif est de concrétiser une idée de projet et de la transformer en un projet concret et fonctionnel. En travaillant avec Fusion 360, je veux mieux comprendre la conception électronique et apprendre à passer d’un schéma à un circuit imprimé prêt à être fabriqué. Cela me permettra d’avoir aussi une vision plus concrète du projet avant sa fabrication.
    - Un autre point important pour moi est de réussir à récupérer et traiter les données du capteur de poids, les stocker dans une base de données, puis les afficher sur un site web. Ça me permettra d’explorer comment faire communiquer l’électronique avec une application web et de mieux comprendre l’interaction entre ces deux domaines.

  - *Theo*
    - Mon objectif personnel est d'apprendre à concevoir et à créer un circuit électronique capable de connecter plusieurs composants afin de réaliser un objet fonctionnel. Cela me permettrait de prendre une avance significative sur d'autres projets personnels que j'ai en tête et de développer des compétences supplémentaires. Maîtriser cette technologie serait un véritable atout pour mes projets futurs.
  - *Thomas*
    - Mon objectif personnel est d’apprendre à concevoir et réaliser un circuit imprimé (PCB) de A à Z. Pour cela, je souhaite voir comment ce fait la conception schématique à l’aide de logiciels spécialisés comme Fusion. Cet apprentissage me permettrait de concrétiser des projets électroniques personnels, de prototyper des idées innovantes, et de gagner en autonomie dans la matérialisation de mes conceptions électroniques.



---

## 👥 Répartition du Travail
| Tâche                | Responsable   | Échéance   |  Statut      |
|----------------------|--------------|------------|---------------|
| Conception schéma    | Anne-Lore/Jiale    | 12/03      | ✅ Terminé    |
| Simulation           | Antoine      | 12/03      | ✅ Terminé    |
| Code firmware        | Théo/Thomas/Antoine  | 10/05       |  🚧 En Cours  |
| Rapport              | Thomas/Jiale | 12/03      | ✅ Terminé    |
| Site-Web             | Jiale        | 10/05      | 🚧 En Cours   |


https://app.asana.com/0/1209622047589382/1209621968369577

---

## 🔌 Schéma Électronique
**Fichier Fusion 360** :  
- Composants clés :  
  - Microcontrôleur : Raspberry Pico.  
  - Capteurs : [Liste].  
  - Afficheur 7 segements

![Schéma électronique](lien_vers_image.png)  
![Capture d'écran 2025-03-11 211232](https://github.com/user-attachments/assets/d538e6d6-8aee-404e-b8f6-76cd4e51a356)
*Schéma finalisé sous Fusion 360.*
![Capture d'écran 2025-03-11 211258](https://github.com/user-attachments/assets/5c31aeca-ad79-44b9-8c4b-ad3a63b346ae)


---

## 📊 État d'Avancement
### **État d'Avancement de la Simulation**
-On a vite finis la simulation qui a été delegué a Antoine. 
### **État d'Avancement du montage**
-Le montage complet n'est pas encore fini.
### **État d'Avancement de la Programation**
-La programmation a été fini par Antoine mais pas encore vérifier avec le montage.

-Le site web a déjà un HTML et CSS de créer mais la récupération des données est à faire et des changement sur le site web sont encore possible.

---

## ⚙️ Simulation
- **Outils** : 
  - wokwi. 
- **Liens vers simulations** : 
  - https://wokwi.com/projects/424594435232370689 

- **Schéma de la simulation** : 
![Capture d'écran 2025-03-11 211121](https://github.com/user-attachments/assets/6a3e3a47-dd6a-47c8-bb7e-90de6bce7856)


---


## 💻 Programmation
Le poids est affiché en temps réel sur un écran à 2 chiffres et 7 segments, qui fournit des chiffres clairs et faciles à lire. L'écran utilise une technique appelée multiplexage, qui consiste à passer rapidement d'un chiffre à l'autre pour créer l'illusion qu'ils sont tous deux allumés simultanément. Le poids est ainsi toujours visible et mis à jour en permanence. En outre, le système comprend une fonction d'alarme qui s'active lorsque le poids dépasse 25 kg. L'alarme se compose d'un avertisseur sonore et d'une LED rouge pour l'indication visuelle, fournissant des alertes immédiates à des fins de sécurité ou d'exploitation.

---
## ➡️ Prochaines Étapes
* Le branchement sur le breadboard
* Vérification de la programmation
* Le site web
* Récupération des données
---
## 📂 Documents Annexes
![Screenshot 2025-03-09 174849](https://github.com/user-attachments/assets/e406ebef-c8a9-4732-9a10-38aea4e8657f)
[DataSheet du Microcontroler](https://datasheets.raspberrypi.com/pico/pico-datasheet.pdf)


