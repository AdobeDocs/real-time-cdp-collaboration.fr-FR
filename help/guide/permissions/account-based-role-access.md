---
title: Configurer L’Accès Aux Rôles Basés Sur Les Comptes
description: Découvrez comment créer un rôle pour un compte spécifique dans Adobe Real-Time CDP Collaboration. Affectez des utilisateurs au rôle afin que chaque équipe puisse accéder au compte approprié.
hide: true
source-git-commit: c618aa226a03333f2480b3c403069b2e3c4b5c64
workflow-type: tm+mt
source-wordcount: '309'
ht-degree: 2%
---

# Configurer l’accès aux rôles basé sur les comptes

Utilisez l’accès aux rôles basés sur des comptes dans Adobe Real-Time CDP Collaboration pour restreindre les utilisateurs à des comptes spécifiques. Créez un rôle personnalisé, associez-le à un ou plusieurs comptes Collaboration et affectez des utilisateurs au rôle.

## Avant de commencer

Vous avez besoin du rôle **[!UICONTROL Collaboration Manager]** pour créer des comptes et gérer les autorisations. Le rôle accorde l’accès à tous les comptes Collaboration existants et futurs de l’organisation. Cet accès inclut les données, les audiences, les connexions et les workflows associés à ces comptes.

## Création d’un rôle spécifique au compte

Créez un compte Collaboration distinct lorsqu’une équipe ou une marque doit gérer son travail séparément. Créez ensuite un rôle pour le compte.

1. Créez un compte Collaboration pour l’équipe.
1. Ouvrez l’espace de travail **[!UICONTROL Autorisations]**.
1. Select **[!UICONTROL Créer un rôle]**.
1. Saisissez le nom d’un rôle.
1. Select **[!UICONTROL Collaboration]** dans la liste déroulante des produits.
1. Select compte Collaboration auquel les utilisateurs doivent accéder.
1. Attribuez les autorisations de ressources Collaboration dont l’équipe a besoin.
1. Enregistrez le rôle.

## Affectation d’utilisateurs au rôle

Ajoutez les personnes qui doivent accéder au compte.

1. Ouvrez le nouveau rôle.
1. Select **[!UICONTROL Ajouter des utilisateurs]**.
1. Recherchez et sélectionnez les utilisateurs que vous souhaitez ajouter.
1. Sélectionnez **[!UICONTROL Enregistrer]**.

Le rôle personnalisé n’accorde l’accès qu’aux comptes Collaboration associés à ce rôle.

## Exemple : Restreindre l&#39;accès par équipe

Une ligue sportive gère trois équipes dans une seule organisation Collaboration. Créez un compte distinct et un rôle personnalisé pour chaque équipe :

| Compte Collaboration | Rôle personnalisé |
| --- | --- |
| Équipe 1 | Utilisateurs de l’équipe 1 |
| Équipe 2 | Utilisateurs de l’équipe 2 |
| Équipe 3 | Utilisateurs de l’équipe 3 |

Affectez des utilisateurs au rôle pour leur équipe. Par exemple, le rôle Utilisateurs de l’équipe 1 accorde l’accès au compte de l’équipe 1, et non à l’équipe 2 ou à l’équipe 3.
