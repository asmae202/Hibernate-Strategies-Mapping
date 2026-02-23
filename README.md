## TP Hibernate Héritage

## Objectif du TP

Ce TP a pour but de :

-Créer un projet Maven avec Hibernate et H2

-Implémenter les 3 stratégies d’héritage JPA

-Comprendre la différence entre ces stratégies

-Tester les opérations CRUD et les requêtes polymorphiques

## Étape 1: Création du projet Maven

-Création d’un projet Maven

-Configuration du groupId, artifactId

-Organisation des packages

## Étape 2: Ajout des dépendances

Ajout dans pom.xml : -permettre la persistance des entités et les tests.

## Étape 3: Configuration JPA

Création du fichier persistence.xml :

Déclaration des entités

Configuration de la base H2

Définition du provider Hibernate

Type de transaction : RESOURCE_LOCAL

## Étape 4: Stratégie SINGLE_TABLE

Hiérarchie :

-Vehicule (classe mère abstraite)

-Voiture

-Moto

Annotation utilisée :
@Inheritance(strategy = InheritanceType.SINGLE_TABLE)


-Fonctionnement :

Une seule table pour toute la hiérarchie

Colonne discriminante pour différencier les types

-Avantage :

Requêtes rapides

-Inconvénient :

Colonnes NULL possibles

## Diagramme de classe correspondant a Stratégie SINGLE_TABLE:

![HIBERNATE LAB4 SINGLE_TABLE](https://github.com/user-attachments/assets/0bb8d69d-65ec-46a4-922a-71553b2ea05d)

## Étape 5: Stratégie JOINED


-Hiérarchie :

Employe (classe mère abstraite)

Developpeur

Manager

-Annotation utilisée :
@Inheritance(strategy = InheritanceType.JOINED)
Fonctionnement :

Une table pour la classe mère

Une table pour chaque sous-classe

Relations par clé étrangère

-Avantage :

Base bien normalisée

-Inconvénient :

Jointures nécessaires (plus lent)

## Diagramme de classe correspondant a Stratégie JOINED:

![HIBERNATE LAB4 JOINED ](https://github.com/user-attachments/assets/6911e818-6f88-4df7-9b8d-8fb2d8e0d259)

## Étape 6: Stratégie TABLE_PER_CLASS
-Hiérarchie :

Produit (classe mère abstraite)

Livre

Electronique

-Annotation utilisée :
@Inheritance(strategy = InheritanceType.TABLE_PER_CLASS)
Fonctionnement :

Une table par sous-classe

Pas de table pour la classe abstraite

Champs communs dupliqués

-Avantage :

Pas de colonnes NULL

-Inconvénient :

Duplication des données

# Diagramme de classe correspondant a Stratégie TABLE_PER_CLASS:

![HIBERNATE LAB4 ABLE_PER_CLASS](https://github.com/user-attachments/assets/ca6542d3-48b2-480d-b42e-45fdee892514)


## Étape 7:Classe principale (App.java)

-Création de l’EntityManager

-Persistance des objets

-Exécution des requêtes polymorphiques 

Objectif : comparer le comportement SQL des 3 stratégies.


## Conclusion

Ce TP nous a permis de comprendre :

-Comment fonctionne l’héritage en JPA

-Comment Hibernate génère les tables

-L’impact des stratégies sur la structure de la base

-Les différences de performance et d’organisation

-Le choix de la stratégie dépend du besoin :

Performance → SINGLE_TABLE

Structure propre → JOINED

Indépendance totale → TABLE_PER_CLASS

## Resultat d'execution:



![lab4 Hibernate sc1](https://github.com/user-attachments/assets/b757e3c4-0f12-4669-86d6-7b858ec06d73)
![lab4 Hibernate sc2](https://github.com/user-attachments/assets/6d6a7322-39cd-41c8-b95d-9241d7790711)
![lab4 Hibernate sc3](https://github.com/user-attachments/assets/4249acc9-c655-4a0f-aaa2-45dccc38fd2c)
![lab4 Hibernate sc4](https://github.com/user-attachments/assets/162ca076-3f10-4043-b737-18bff6e00056)
   
![lab4 Hibernate sc5](https://github.com/user-attachments/assets/77a911d4-014c-4054-a025-4f874368f5ae)
![lab4 Hibernate sc6](https://github.com/user-attachments/assets/b903db97-0286-4681-a9b1-09d9472b47f6)
![lab4 Hibernate sc7](https://github.com/user-attachments/assets/adb52010-3df7-4684-b20f-9189349d1e62)
![lab4 Hibernate sc8](https://github.com/user-attachments/assets/acd05e0d-8986-467b-97f4-ea6ad45ce1c5)
![lab4 Hibernate sc9](https://github.com/user-attachments/assets/fb4f8b0e-7223-4ab2-84bb-a7aaffa70ad0)
![lab4 Hibernate sc10](https://github.com/user-attachments/assets/036aa649-7ebe-42ef-ad4b-cb4bb8149220)
![lab4 Hibernate sc11](https://github.com/user-attachments/assets/d00e10be-8fb4-4f2b-bc19-b80f519224c0)
![lab4 Hibernate sc12](https://github.com/user-attachments/assets/06b2cdd2-c76f-4c9a-8c4c-57a6ea683685)
![lab4 Hibernate sc13](https://github.com/user-attachments/assets/0aa5ef25-e714-4a48-b5e5-cb80f074bffe)
![lab4 Hibernate sc14](https://github.com/user-attachments/assets/f11a88e6-9805-46ca-8a16-7c7d0e4c40f5)
![lab4 Hibernate sc15](https://github.com/user-attachments/assets/daf31e12-401b-4983-83c9-7422cd38975f)
![lab4 Hibernate sc16](https://github.com/user-attachments/assets/ce1a06f6-7ae9-4e48-a79c-6ab2c054fafb)
![lab4 Hibernate sc17](https://github.com/user-attachments/assets/af578a91-506b-4970-bbf0-ce87a5779d1c)
![lab4 Hibernate sc18](https://github.com/user-attachments/assets/953c3e78-7829-407e-badb-cbca0b7b4732)
![lab4 Hibernate sc19](https://github.com/user-attachments/assets/ba0c0ee0-4b05-49c3-a6fb-56d38bfa3f57)
![lab4 Hibernate sc20](https://github.com/user-attachments/assets/4dd6d7a4-bbc6-4bf0-8942-6c64106ed0d4)
![lab4 Hibernate sc21](https://github.com/user-attachments/assets/39a08a98-c4a6-49b7-8f2c-29331d208a8c)
![lab4 Hibernate sc22](https://github.com/user-attachments/assets/abafc4a3-09f0-4e23-95cb-a76e4e55df61)
![lab4 Hibernate sc23](https://github.com/user-attachments/assets/0dbfced5-39ef-44a6-b53e-028645d1abbb)
![lab4 Hibernate sc24](https://github.com/user-attachments/assets/c0b6ccae-6a1a-41d5-b236-2797d0a1f382)
![lab4 Hibernate sc25](https://github.com/user-attachments/assets/42d621d6-aebe-452a-ae3f-54437560b323)
<img width="293" height="400" alt="lab4 Hibernate architechture" src="https://github.com/user-attachments/assets/4af1c0a8-6838-46ce-9d8e-af8ebda40c0b" />


