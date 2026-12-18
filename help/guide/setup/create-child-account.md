---
title: Comptes parents et enfants
description: Créez un compte enfant dans Real-Time CDP Collaboration en sélectionnant un parent lors de la configuration.
badgeBeta: label="Beta" type="Informative"
hide: true
source-git-commit: a4472f168be02d0206a0ccf650eb5f550d17dfaf
workflow-type: tm+mt
source-wordcount: '551'
ht-degree: 1%
---

# Comptes parents et enfants {#parent-and-child-accounts}

Connectez un nouveau compte à un compte existant dans Real-Time CDP Collaboration en sélectionnant un parent lors de la configuration.

## Relations de compte {#account-relationship-concepts}

Lorsque vous créez un compte enfant, Collaboration le connecte automatiquement au compte parent que vous avez sélectionné. Le parent et l’enfant décrivent la relation entre les comptes, et non leurs rôles d’annonceurs ou d’éditeurs.

Dans une configuration réseau de médias de vente au détail type, le réseau utilise un compte d’éditeur comme parent. Les marques utilisent des comptes d’annonceurs comme enfants.

## Conditions préalables {#prerequisites}

Vérifiez que votre organisation a accès à la création de compte enfant. Cette fonctionnalité est disponible uniquement pour les organisations sélectionnées.

Vérifiez que vous pouvez ouvrir le workflow de configuration du compte dans Collaboration. Pour obtenir des conseils généraux sur l&#39;accès, consultez la [présentation du contrôle d&#39;accès](/help/guide/permissions/overview.md).

Identifiez un compte Collaboration existant au sein de votre organisation à utiliser comme parent. Vous pouvez sélectionner n’importe quel type de collaborateur, sous réserve des [limitations connues](#known-limitations).

## Créer un compte enfant {#create-a-child-account}

Ouvrez le workflow de configuration du compte [&#128279;](/help/guide/setup/onboard-account.md#set-up-account). Dans **[!UICONTROL Détails]**, saisissez un **[!UICONTROL nom de compte]** et sélectionnez le **[!UICONTROL rôle]** et le **[!UICONTROL secteur]**.

Sélectionnez ensuite le compte que vous avez identifié dans **[!UICONTROL Compte parent]**.

![L’étape Détails de la Configuration du compte affiche un compte existant sélectionné dans le champ Compte parent.](../../assets/setup/create-child-account/select-parent-account.png)

Vous n’avez pas besoin de configurer les clés de correspondance. L’étape **[!UICONTROL Clés de correspondance]** disparaît après la sélection d’un parent. Lorsque vous créez le compte enfant, ce dernier hérite des clés de correspondance et des cas d’utilisation du parent.

Complétez les détails de compte obligatoires restants, puis sélectionnez **[!UICONTROL Terminer]**. Une boîte de dialogue de confirmation confirme la création réussie du compte enfant.

![L&#39;onglet Mon compte affiche le nouveau profil de compte enfant et la notification Compte créé avec succès.](../../assets/setup/create-child-account/child-account-created.png)

## Rechercher la connexion parente {#find-the-account-connection}

Pour trouver la connexion au parent, passez d’abord au compte enfant.

Ouvrez ensuite **[!UICONTROL Connexion]** et sélectionnez **[!UICONTROL Mes connexions]**. Recherchez le parent par le nom de compte que vous avez sélectionné lors de la configuration.

![L&#39;onglet Mes connexions du compte enfant affiche la carte du compte parent avec un statut Actif et l&#39;action Afficher la connexion.](../../assets/setup/create-child-account/parent-account-in-my-connections.png)

Select **[!UICONTROL Afficher la connexion]** pour ouvrir les détails de la connexion. Pour plus d&#39;informations, voir [Afficher une connexion](/help/guide/connect/manage-connections.md#view-connection).

## Trouver un compte enfant {#view-and-filter-accounts}

Pour rechercher un compte enfant par nom, passez d’abord à son compte parent.

Ouvrez ensuite **[!UICONTROL Connexion]** et sélectionnez **[!UICONTROL Mes connexions]**. Sous **[!UICONTROL Connexions existantes]**, recherchez le compte enfant.

![La section Connexions existantes dans le compte parent affiche la carte de compte enfant avec un statut Actif et l&#39;action Afficher la connexion.](../../assets/setup/create-child-account/child-account-in-existing-connections.png)

Select **[!UICONTROL Afficher la connexion]** pour ouvrir les détails de la connexion.

## Limites connues {#known-limitations}

Les limites suivantes s’appliquent lorsque vous créez un compte enfant ou gérez sa relation :

* Vous ne pouvez pas utiliser un compte enfant comme parent d’un autre compte enfant.
* Chaque compte enfant ne peut avoir qu’un seul compte parent.
* Vous ne pouvez pas convertir un compte existant en compte enfant en l’affectant à un compte parent.
* Vous ne pouvez pas supprimer la relation parent d’un compte enfant.

## Étapes suivantes {#next-steps}

Après avoir créé un compte enfant, vous pouvez accorder l’accès aux audiences du compte parent par le biais d’une connexion éligible. Si la subvention permet la création d’audiences, vous pouvez également utiliser les audiences partagées pour créer de nouvelles audiences dans le compte enfant. Si votre organisation a accès à l’activation directe, vous pouvez la configurer séparément.

* [Accorder l’accès aux audiences du compte parent](/help/guide/setup/virtual-audience-access.md#share-an-audience)
* [Rechercher et utiliser des audiences partagées](/help/guide/setup/virtual-audience-access.md#find-and-use-shared-audiences)
* [Vérifier les conditions préalables à l’activation directe](/help/guide/destinations/direct-audience-activation.md#prerequisites)
* [Configuration et gestion des destinations](/help/guide/destinations/manage-destinations.md)
