---
title: Ajouter et gérer des données de mesure
description: Découvrez comment ajouter des données de mesure à Adobe Real-Time CDP Collaboration.
audience: admin, publisher, advertiser
badgelimitedavailability: label="Disponibilité limitée" type="Informative" url="https://helpx.adobe.com/fr/legal/product-descriptions/real-time-customer-data-platform-collaboration.html newtab=true"
exl-id: 739d31b9-3f00-477d-b6be-995c7767c6ca
TQID: https://experienceleague.adobe.com/uJgTdRoA4K-Y-Me287MRvI5-jmuW2glaigB8JMAtME4
product_v2:
  - id: fdddec33-c9cb-4459-b8b6-2664395a6f10
    internal-label: Real-Time Customer Data Platform
topic_v2:
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 3ce7e66b31332836fd6cc6137c94622436505cc9
workflow-type: tm+mt
source-wordcount: '2720'
ht-degree: 4%
---
# Ajouter et gérer des données de mesure {#add-and-manage-measurement-data}

>[!CONTEXTUALHELP]
>id="rtcdp_collaboration_onboard_measurement_data"
>title="En savoir plus"
>abstract=""

>[!CONTEXTUALHELP]
>id="rtcdp_collaboration_measurement_data_target_fields"
>title="Champs cibles"
>abstract="Espace réservé pour les champs cibles de mesure."

>[!CONTEXTUALHELP]
>id="rtcdp_collaboration_measurement_data_source_fields"
>title="Champs sources"
>abstract="Espace réservé pour les champs sources de mesure."

>[!CONTEXTUALHELP]
>id="rtcdp_collaboration_import_measurement_mapping_source_fields"
>title="Champs sources de mapping"
>abstract="Espace réservé pour les champs sources de mapping de mesure."

>[!CONTEXTUALHELP]
>id="rtcdp_collaboration_import_measurement_mapping_target_fields"
>title="Champs cibles de mapping"
>abstract="Espace réservé pour les champs cibles de mapping de mesure."

{{limited-availability-release-note}}

Ce document décrit les étapes à suivre pour ajouter des données de mesure de campagne à Adobe Real-Time CDP Collaboration. Les éditeurs peuvent collaborer avec les équipes d’Adobe pour charger les données de mesure des campagnes. Une fois les données chargées et traitées, l’éditeur et l’annonceur pourront afficher des [rapports de mesure de campagne détaillés](/help/guide/collaborate/measure.md).

## Ajouter des données de mesure {#add-measurement-data}

En tant qu’annonceur, vous pouvez charger vos données de mesure contenant des événements de conversion vers Collaboration pour les utiliser dans des rapports de mesure de campagne. Les données de conversion comprennent généralement des champs tels que les identifiants d’utilisateur (par exemple, des e-mails ou des identifiants d’appareil hachés), l’horodatage de l’événement de conversion et des détails spécifiques à l’événement de conversion, tels que l’achat ou l’inscription.

Pour générer des données de mesure, accédez à l’onglet **[!UICONTROL Mes données de mesure]** dans l’espace de travail **[!UICONTROL Configuration]**. Select l’icône d’ajout (![Icône d’ajout.](/help/assets/icons/plus.png)) puis sélectionnez **[!UICONTROL Données de mesure]**.

S&#39;il s&#39;agit de vos premières données de mesure, vous pouvez également sélectionner l&#39;option **[!UICONTROL Ajouter]**.

![Onglet Mes données de mesure avec l’option Ajouter et l’option Données de mesure en surbrillance.](../../assets/setup/add-manage-measurement-data/add-measurement-data.png){zoomable="yes"}

L’écran **[!UICONTROL Ajouter des données de mesure]** s’affiche, affichant un résumé des étapes pour générer les données de mesure. Select **[!UICONTROL Commencer l’intégration]**.

![L’écran Ajouter des données de mesure affichant un résumé des étapes pour générer les données de mesure et l’option d’intégration Démarrer mise en surbrillance.](../../assets/setup/add-manage-measurement-data/add-measurement-data-screen.png){zoomable="yes"}

### Détails et connexion de données {#data-connection-and-details}

Au cours de cette étape, vous devez configurer votre connexion de données et spécifier les détails de vos données de mesure.

#### Type de données de mesure Select {#select-measurement-data-type}

Le type de données de mesure définit le type d’événements que vous importez pour la mesure de la campagne. Actuellement, le type de données de conversion est pris en charge.

Select **[!UICONTROL Données de conversion]** comme type de données de mesure, suivi de **[!UICONTROL Suivant]**.

![L&#39;étape Connexion aux données et détails mettant en surbrillance le type de données de mesure et l&#39;option Suivant.](../../assets/setup/add-manage-measurement-data/select-measurement-data-type.png){zoomable="yes"}

#### Sélectionner la connexion de données {#select-data-connection}

Une connexion aux données est la source à partir de laquelle vous récupérez les données de mesure dans Collaboration. Une fois que vous avez établi votre connexion de données initiale et sourcé votre premier jeu de données de mesure, vous pouvez continuer à sourcer des données de mesure supplémentaires en utilisant la même connexion de données.

Pour ajouter une connexion de données, sélectionnez **[!UICONTROL Ajouter une nouvelle connexion de données]**, puis **[!UICONTROL Suivant]**.

![L&#39;étape Connexion de données et détails mettant en surbrillance l&#39;option Ajouter une nouvelle connexion de données et l&#39;option Suivant.](../../assets/setup/add-manage-measurement-data/select-measurement-data-connection.png){zoomable="yes"}

#### Sélectionner une source de données {#select-data-source}

Choisissez ensuite la source de votre connexion aux données. Actuellement, Adobe Experience Platform est la seule source de données prise en charge.

Select votre source de données, puis sélectionnez **[!UICONTROL Suivant]**.

![L&#39;étape Connexion aux données et détails mettant en surbrillance l&#39;option Adobe Experience Platform et l&#39;option Next.](../../assets/setup/add-manage-measurement-data/select-measurement-data-source.png){zoomable="yes"}

#### Sélectionner un sandbox {#select-sandbox}

Select sandbox qui inclut les données de mesure que vous souhaitez utiliser pour les rapports de mesure de Collaboration campaign. Sélectionnez le sandbox dans la liste des sandbox disponibles, puis sélectionnez **[!UICONTROL Suivant]**.

![L’étape Connexion aux données et détails mettant en surbrillance le sandbox Prod et l’option Suivant.](../../assets/setup/add-manage-measurement-data/select-sandbox.png){zoomable="yes"}

#### Jeu de données de mesure Select {#select-measurement-dataset}

Une liste de jeux de données dans le sandbox sélectionné s’affiche. Select un jeu de données comme données de mesure, puis sélectionnez **[!UICONTROL Suivant]**. Vous pouvez utiliser l’option Rechercher pour filtrer et trouver le jeu de données préféré.

![L’étape Connexion aux données et détails mettant en surbrillance l’option Rechercher , l’exemple de jeu de données d’événement et l’option Suivant .](../../assets/setup/add-manage-measurement-data/select-measurement-dataset.png){zoomable="yes"}

#### Indiquer le nom et les détails {#provide-name-and-details}

Indiquez ensuite un nom et une description pour votre connexion de données. Ces informations vous aideront à identifier la connexion de données ultérieurement.

![L’étape Connexion aux données et détails avec l’option permettant de fournir un nom et une description.](../../assets/setup/add-manage-measurement-data/data-connection-name-details.png){zoomable="yes"}

### Mappage {#mapping}

L’étape suivante consiste à mapper les champs de vos données de mesure aux champs cibles correspondants utilisés dans Collaboration. Vous pouvez également choisir d’enrichir votre jeu de données d’événement avec des attributs du profil client en temps réel en mappant les clés de jointure et en utilisant ces attributs pour ventiler les rapports de mesure.

#### Enrichissement des données d’événement {#enrich-event-data}

Pour enrichir vos données d’événement, sélectionnez l’option Clé de jointure de champ **[!UICONTROL Source]**.

![Écran Mappage avec l’option de clé de jointure de champ Source mise en surbrillance.](../../assets/setup/add-manage-measurement-data/select-source-field-join-key.png){zoomable="yes"}

Dans la boîte de dialogue **[!UICONTROL Clé de jointure de champ Source]**, choisissez le champ source, puis **[!UICONTROL Select]**.

![Boîte de dialogue de clé de jointure de champ Source mettant en surbrillance le champ Source et l&#39;option Suivant.](../../assets/setup/add-manage-measurement-data/source-field-join-key-dialog.png){zoomable="yes"}

Sélectionnez ensuite l’option **[!UICONTROL Clé de jointure du profil]**. Dans la boîte de dialogue **[!UICONTROL Clé de jointure de profil]**, sélectionnez le champ de profil dans la liste. Vous pouvez utiliser l’option Rechercher pour trouver le champ souhaité. Choisissez ensuite **[!UICONTROL Select]** pour confirmer.

![Boîte de dialogue Clé de jointure du profil mettant en surbrillance la clé de recherche, le champ de profil sélectionné et l&#39;option Suivant.](../../assets/setup/add-manage-measurement-data/profile-join-key-dialog.png){zoomable="yes"}

#### Champs de mappage {#mapping-fields}

Pour commencer à mapper les champs source de vos données de mesure aux champs cibles dans Collaboration, sélectionnez le champ source vide dans l’écran **[!UICONTROL Mappage]**.

![Écran de mappage avec le champ source vide mis en surbrillance.](../../assets/setup/add-manage-measurement-data/mapping-screen.png){zoomable="yes"}

La boîte de dialogue **[!UICONTROL Champ source Select]** s’affiche, affichant une liste des champs source disponibles regroupés sous des options telles que **[!UICONTROL Espace de noms d’identité]** et **[!UICONTROL Schéma d’événement]**. Vous pouvez utiliser l’option de recherche pour filtrer et trouver le champ source dans la liste.

Choisissez le champ source de votre choix, puis **[!UICONTROL Select]**.

![Boîte de dialogue du champ source Select mettant en surbrillance le champ source Emails et l’option Select.](../../assets/setup/add-manage-measurement-data/select-source-field-dialog.png){zoomable="yes"}

Utilisez ensuite le menu déroulant pour mapper le champ source sélectionné à un champ cible approprié. Tous les champs cibles disponibles sont les [clés de correspondance configurées pour votre compte de collaborateur](./onboard-account.md#set-up-match-keys).

![Le menu déroulant affichant tous les champs cibles disponibles à mapper avec le champ source sélectionné.](../../assets/setup/add-manage-measurement-data/select-target-field-dropdown.png){zoomable="yes"}

Vous pouvez ajouter ou supprimer des lignes de mappage, si nécessaire. Si vous devez mapper un champ source non haché à un champ cible haché (par exemple, mapper un e-mail en texte brut à [!UICONTROL Un e-mail haché]), utilisez l’option **[!UICONTROL Appliquer la transformation]** pour appliquer le hachage requis.

Une fois que vous avez terminé, passez en revue les champs mappés et les clés de jointure si l’enrichissement est activé. Sélectionnez ensuite **[!UICONTROL Suivant]**.

![Écran Mappage affichant les champs mappés, les clés de jointure (lorsque l&#39;enrichissement est activé) et l&#39;option Suivant mise en surbrillance.](../../assets/setup/add-manage-measurement-data/review-mapping.png){zoomable="yes"}

### Gérer le consentement {#manage-consent}

Avant de poursuivre, vous devez reconnaître que l’utilisation des données dans Collaboration est conforme à vos politiques de gouvernance des données de Real-Time CDP. Toutes les données doivent être préfiltrées en fonction des exigences de consentement ou des politiques de consentement personnalisées applicables, de sorte qu’aucun traitement supplémentaire n’est nécessaire.

Pour confirmer votre accusé de réception, sélectionnez **[!UICONTROL Suivant]**.

![L’écran Gérer le consentement nécessite une confirmation avec l’option Suivant mise en surbrillance.](../../assets/setup/add-manage-measurement-data/manage-consent.png){zoomable="yes"}

Si vous [activez l’enrichissement du profil lors de l’étape de mappage](#enrich-event-data), vous pouvez configurer des politiques de consentement à partir d’une liste d’options prédéfinies. Cela inclut :

* **Actions marketing** : utilisez ces actions marketing pour contrôler les données d’audience à importer dans Collaboration à partir d’Experience Platform.
* **Règles de consentement** : Select les règles de consentement à appliquer aux données provenant de Collaboration.
* **Audience** : utilisez le filtre d’audience pour inclure ou exclure des profils d’audience pour le consentement.

>[!NOTE]
>
>**[!UICONTROL Data Collaboration]** prend en charge les libellés d’utilisation des données C4, C5 et C9, tandis que **[!UICONTROL Data Science]** prend uniquement en charge C9. Consultez la documentation d’Experience Platform pour en savoir plus sur les libellés d’utilisation des données :
>
>* [Présentation des libellés d’utilisation des données](https://experienceleague.adobe.com/fr/docs/experience-platform/data-governance/labels/overview){target="_blank"}
>* [Glossaire](https://experienceleague.adobe.com/fr/docs/experience-platform/data-governance/labels/reference){target="_blank"}

Select les paramètres favoris, puis sélectionnez **[!UICONTROL Suivant]**.

![L’écran Gérer le consentement affiche les options de configuration du consentement lorsque l’enrichissement du profil est activé, avec l’option Suivant en surbrillance.](../../assets/setup/add-manage-measurement-data/manage-consent-configuration-options.png){zoomable="yes"}

Avant de poursuivre, vous devez confirmer et accepter les termes de la boîte de dialogue **[!UICONTROL Politique de gouvernance et mesures d’application]**. Select la case à cocher, suivie de **[!UICONTROL OK]**.

![La boîte de dialogue Politique de gouvernance et actions d&#39;application affiche la case à cocher et l&#39;option OK en surbrillance.](../../assets/setup/add-manage-measurement-data/governance-policy-enforcement-actions-dialog.png){zoomable="yes"}

#### Filtre d’audience {#audience-filter}

Pour inclure ou exclure certains profils d’audience pour le consentement, utilisez le menu déroulant **[!UICONTROL Filtre d’audience]**. Une fois que vous avez sélectionné ce filtre, l’interface utilisateur se met à jour pour afficher l’option **[!UICONTROL Parcourir les audiences]**. Select **[!UICONTROL Parcourir les audiences]**.

![L’écran Gérer le consentement affiche l’option Parcourir les audiences une fois le filtre d’audience sélectionné.](../../assets/setup/add-manage-measurement-data/browse-audiences.png){zoomable="yes"}

La boîte de dialogue **[!UICONTROL Audiences Select]** s’affiche. Choisissez une audience dans la liste, puis **[!UICONTROL Select]**.

![Boîte de dialogue des audiences Select mettant en surbrillance l’audience sélectionnée et l’option Select.](../../assets/setup/add-manage-measurement-data/select-audiences-dialog.png){zoomable="yes"}

L’audience choisie s’affiche maintenant et vous avez la possibilité de la supprimer si nécessaire. Vérifiez vos paramètres de consentement, puis sélectionnez **[!UICONTROL Suivant]**.

![L’écran Gérer le consentement mettant en surbrillance l’audience sélectionnée pour le consentement et l’option Suivant.](../../assets/setup/add-manage-measurement-data/audience-for-consent.png){zoomable="yes"}

### Ajouter un évènement de conversion {#add-conversion-event}

Définissez ensuite les événements de conversion dont vous souhaitez mesurer l’impact de vos campagnes, par exemple, sur les visites de site, les inscriptions ou les achats terminés. Vous pouvez spécifier jusqu’à **3** événements de conversion distincts pour la mesure.

Indiquez le nom de l’événement de conversion, puis utilisez le menu déroulant pour sélectionner le type de conversion.

![L’écran Ajouter un événement de conversion mettant en surbrillance le menu déroulant du type de conversion a été développé.](../../assets/setup/add-manage-measurement-data/conversion-type-dropdown.png){zoomable="yes"}

Vous pouvez saisir une valeur pour la conversion ou la laisser vide si vous ne souhaitez pas attribuer de valeur pour le moment.

![Écran Ajouter un événement de conversion mettant en surbrillance l’option Valeur de conversion.](../../assets/setup/add-manage-measurement-data/conversion-value.png){zoomable="yes"}

Ensuite, vous devez spécifier la clé de duplication pour indiquer quelles lignes de votre jeu de données d’événement appartiennent au même événement de conversion sous-jacent (par exemple, le même horodatage pendant un processus d’inscription). Cela évite de compter la même conversion plusieurs fois dans les rapports de mesure. Pour ce faire, sélectionnez **[!UICONTROL Clé de duplication]**. Dans la boîte de dialogue **[!UICONTROL Clé de duplication]**, recherchez et choisissez la clé, suivie de **[!UICONTROL Select]**.

![Boîte de dialogue Clé de duplication affichant la clé sélectionnée et l&#39;option Select.](../../assets/setup/add-manage-measurement-data/duplication-key-dialog.png){zoomable="yes"}

Après avoir spécifié la clé de duplication, vous pouvez ajouter jusqu’à **5** conditions pour inclure uniquement les lignes pertinentes du jeu de données d’événement pour la conversion. Choisissez d’appliquer l’ensemble ou l’une de ces conditions.

Select **[!UICONTROL Ajoutez une condition]**, puis sélectionnez l’option de condition.

![L’écran Ajouter un événement de conversion mettant en surbrillance l’option de condition après avoir sélectionné l’option Ajouter une condition.](../../assets/setup/add-manage-measurement-data/add-condition.png){zoomable="yes"}

Dans la boîte de dialogue **[!UICONTROL Champ source Select]**, recherchez et choisissez un champ source pour la règle de condition, suivi de **[!UICONTROL Select]**.

![Boîte de dialogue du champ source Select mettant en surbrillance le champ Type d’événement et l’option Select.](../../assets/setup/add-manage-measurement-data/select-condition-field.png){zoomable="yes"}

Utilisez le menu déroulant pour sélectionner un opérateur logique, puis saisissez la valeur de la règle de configuration.

![Écran Ajouter un événement de conversion mettant en surbrillance la liste déroulante pour l’opérateur logique et l’option Valeur.](../../assets/setup/add-manage-measurement-data/logic-operator-dropdown.png){zoomable="yes"}

Pour ajouter un autre événement de conversion, sélectionnez **[!UICONTROL Ajouter une conversion]**. Vous pouvez inclure jusqu’à **3** événements de conversion au total. Une fois l’opération terminée, passez en revue les configurations de conversion et sélectionnez **[!UICONTROL Suivant]**.

![L’écran Ajouter un événement de conversion affichant les configurations d’événement de conversion et l’option Suivant mise en surbrillance.](../../assets/setup/add-manage-measurement-data/add-conversion-event.png){zoomable="yes"}

### Réviser {#review}

L’écran **[!UICONTROL Vérifier]** s’affiche avec un résumé des paramètres des données de mesure. Vérifiez que toutes les informations sont correctes. Si vous devez modifier une section, utilisez l&#39;option **[!UICONTROL Modifier]**.

Enfin, sélectionnez **[!UICONTROL Terminé]** pour terminer l’ajout de vos données de mesure.

![L&#39;écran Vérifier affichant un résumé des paramètres des données de mesure et l&#39;option Terminé mise en surbrillance.](../../assets/setup/add-manage-measurement-data/review-measurement-data.png){zoomable="yes"}

Une boîte de dialogue de confirmation confirme la création réussie de vos données de mesure. Vous pouvez voir les nouveaux événements de conversion configurés à partir de vos données de mesure dans l’espace de travail **[!UICONTROL Mes données de mesure]**.

![Mon espace de travail de données de mesure affichant une liste des événements de conversion configurés à partir de vos données de mesure.](../../assets/setup/add-manage-measurement-data/conversion-event-list.png){zoomable="yes"}

En mode Grille ou Tableau, sélectionnez un élément de ligne ou l’option **[!UICONTROL Afficher la conversion]** dans une carte d’événement pour afficher un aperçu d’un événement de conversion spécifique. Il affiche le statut de l’événement, la source et le nom de la connexion de données, ainsi que des panneaux détaillés pour :

* **[!UICONTROL Détails de la conversion]** : affiche des informations clés sur la conversion, y compris son type, la clé de duplication utilisée pour identifier les événements uniques et la valeur de conversion attribuée (si spécifiée).
* **[!UICONTROL Conditions]** : affiche les règles de condition appliquées à cet événement de conversion.

![Écran Aperçu affichant les détails d’un événement de conversion.](../../assets/setup/add-manage-measurement-data/conversion-event-overview.png){zoomable="yes"}

## Modifier les données de mesure {#edit-measurement-data}

Après avoir sourcé vos données de mesure, vous pouvez modifier les détails et les règles de condition d’un événement de conversion à tout moment.

Dans l’onglet **[!UICONTROL Mes données de mesure]**, sélectionnez l’option représentant des points de suspension (![Icône Plus](/help/assets/icons/more.png)) dans la vignette d’événement de conversion appropriée. Sélectionnez ensuite **[!UICONTROL Afficher la conversion]** dans le menu déroulant pour ouvrir la page détaillée de cet événement de conversion.

![Mon onglet de données de mesure avec le menu représentant des points de suspension ouvert et l&#39;option Afficher la conversion mise en surbrillance.](/help/assets/setup/add-manage-measurement-data/conversion-event-list.png){zoomable="yes"}

### Modifier le nom et la description {#edit-name-and-description}

Pour mettre à jour le nom et la description de l’événement, sélectionnez l’icône Modifier (![icône Modifier](/help/assets/icons/edit.png)) en haut à droite de la page.

![Page de l’événement de visite du site avec l’icône Modifier en haut à droite en surbrillance.](/help/assets/setup/add-manage-measurement-data/edit-name-description.png){zoomable="yes"}

Dans la boîte de dialogue **[!UICONTROL Modifier le nom et la description]**, mettez à jour les champs avec les valeurs souhaitées, puis sélectionnez **[!UICONTROL Enregistrer]** pour appliquer vos modifications.

![La boîte de dialogue Modifier le nom et la description avec l&#39;option Enregistrer mise en surbrillance.](/help/assets/setup/add-manage-measurement-data/edit-name-description-dialog.png){zoomable="yes"}

Une boîte de dialogue de confirmation s’affiche pour confirmer que les détails ont bien été mis à jour.

### Modifier les détails de la conversion {#edit-conversion-details}

Vous pouvez mettre à jour les détails de conversion suivants de l’événement :

| Champ | Description |
|-------------------|-------------|
| Type de conversion | La catégorie de l’événement de conversion, telle qu’une visite du site, un achat ou une inscription. |
| Clé de duplication | Identifiant des lignes du jeu de données d’événement appartenant au même événement de conversion (par exemple, même date et heure). Empêche les doublons. |
| Valeur de conversion | Valeur associée à chaque conversion. |

{style="table-layout:auto"}

Pour commencer la modification, sélectionnez **[!UICONTROL Modifier]** dans le panneau **[!UICONTROL Détails de la conversion]**.

![Page de l’événement Visite du site mettant en surbrillance l’option Modifier dans le panneau des détails de conversion.](/help/assets/setup/add-manage-measurement-data/edit-conversion-details.png){zoomable="yes"}

Dans la boîte de dialogue **[!UICONTROL Modifier les détails de conversion]**, utilisez le menu déroulant pour mettre à jour le type de conversion. Vous pouvez saisir une valeur pour la conversion ou la laisser vide si vous ne souhaitez pas lui attribuer de valeur. Pour modifier la clé de duplication, sélectionnez l’option Clé existante .

![La boîte de dialogue Modifier les détails de la conversion avec l’option Exemple d’ID de personne mise en surbrillance.](/help/assets/setup/add-manage-measurement-data/edit-conversion-details-dialog.png){zoomable="yes"}

La boîte de dialogue **[!UICONTROL Clé de duplication]** affiche une liste des champs disponibles regroupés sous des options telles que **[!UICONTROL Espace de noms d’identité]** et **[!UICONTROL Schéma d’événement]**. Recherchez et choisissez la clé souhaitée, puis **[!UICONTROL Select]**.

![Boîte de dialogue Clé de duplication affichant la clé choisie et l&#39;option Select.](../../assets/setup/add-manage-measurement-data/edit-duplication-key-dialog.png){zoomable="yes"}

Une fois l’opération terminée, passez en revue les mises à jour et sélectionnez **[!UICONTROL Enregistrer]** pour appliquer vos modifications.

![Boîte de dialogue Modifier les détails de la conversion avec l’option Enregistrer mise en surbrillance.](/help/assets/setup/add-manage-measurement-data/edit-conversion-details-save.png){zoomable="yes"}

Une boîte de dialogue de confirmation s’affiche pour confirmer que les détails ont bien été mis à jour.

### Modifier les conditions {#edit-conditions}

Les règles de condition spécifient les lignes de données de votre jeu de données d’événement incluses en tant que conversions. Mettez à jour ces règles selon les besoins pour vous assurer que votre mesure reflète uniquement les données les plus pertinentes pour votre analyse.

Pour modifier les conditions, sélectionnez **[!UICONTROL Modifier]** dans le panneau **[!UICONTROL Conditions]**.

![Page de l’événement de visite du site mettant en surbrillance l’option Modifier dans le panneau Conditions.](/help/assets/setup/add-manage-measurement-data/edit-conditions.png){zoomable="yes"}

Dans la boîte de dialogue **[!UICONTROL Modifier les règles de conversion]**, vous pouvez afficher les détails actuels de toutes les conditions. Select une option de condition existante pour mettre à jour ses détails, y compris le champ source, la règle logique et la valeur.

![Boîte de dialogue Modifier les règles de conversion mettant en surbrillance les options permettant de modifier le champ source, la règle logique et la valeur d’une condition existante.](/help/assets/setup/add-manage-measurement-data/edit-exisiting-condition.png){zoomable="yes"}

Pour inclure des règles de conversion supplémentaires, sélectionnez **[!UICONTROL Ajouter une condition]**. Sélectionnez ensuite l’option Nouvelle condition vide .

![La boîte de dialogue Modifier les règles de conversion affiche la nouvelle option de condition vide après avoir sélectionné l’option Ajouter une condition.](/help/assets/setup/add-manage-measurement-data/edit-conversion-rules-add-condition.png){zoomable="yes"}

Dans la boîte de dialogue **[!UICONTROL Champ source Select]**, les champs disponibles sont regroupés sous des options telles que **[!UICONTROL Espace de noms d’identité]** et **[!UICONTROL Schéma d’événement]**. Select le champ approprié à utiliser pour votre condition, puis choisissez **[!UICONTROL Select]**. Vous pouvez utiliser l’option **[!UICONTROL Rechercher]** pour trouver rapidement le champ de votre choix.

![Boîte de dialogue du champ source Select affichant le champ choisi et l&#39;option Select.](../../assets/setup/add-manage-measurement-data/edit-condition-source-key.png){zoomable="yes"}

Ensuite, utilisez le menu déroulant pour sélectionner un opérateur logique dans la liste disponible et saisissez une valeur pour la condition.

![Boîte de dialogue Modifier les règles de conversion mettant en surbrillance le menu déroulant logique.](../../assets/setup/add-manage-measurement-data/edit-condition-logic-dropdown.png){zoomable="yes"}

Utilisez **[!UICONTROL Inclure toutes les conditions]** si toutes les conditions spécifiées sont requises pour chaque conversion ou utilisez **[!UICONTROL Inclure l’une des conditions]** pour autoriser les conversions correspondant à au moins une condition. Une fois la mise à jour terminée, vérifiez et sélectionnez **[!UICONTROL Enregistrer]** pour appliquer les modifications.

![La boîte de dialogue Modifier les règles de conversion avec l’option Enregistrer mise en surbrillance.](/help/assets/setup/add-manage-measurement-data/edit-conversion-rules-save.png){zoomable="yes"}

Une boîte de dialogue de confirmation s’affiche pour confirmer que les détails ont bien été mis à jour.

## Suppression des données de mesure {#delete-measurement-data}

La suppression des données de mesure supprime définitivement de votre projet l’événement de conversion associé et tous les détails de mesure liés. Les rapports de mesure qui reposent sur cet événement perdront les mesures de conversion correspondantes et ne pourront plus être mis à jour. Cette action ne peut pas être annulée.

Pour supprimer un événement de conversion existant, accédez à l’onglet **[!UICONTROL Mes données de mesure]** dans l’espace de travail **[!UICONTROL Configuration]**. Dans la vue Grille, sélectionnez **[!UICONTROL Supprimer]** dans la carte d’événement appropriée. Dans la vue Tableau, sélectionnez l’icône de suppression (![Icône de suppression](/help/assets/common/delete.svg)) à côté du nom de l’événement.

![Mon onglet de données de mesure mettant en surbrillance l&#39;option Supprimer dans une ligne d&#39;événement de conversion.](/help/assets/setup/add-manage-measurement-data/delete-measurement-data.png){zoomable="yes"}

La boîte de dialogue **[!UICONTROL Supprimer la mesure]** s’affiche, vous invitant à confirmer la suppression de l’événement. Sélectionnez **[!UICONTROL Supprimer]**.

![La boîte de dialogue Supprimer la mesure avec l’option Supprimer mise en surbrillance.](/help/assets/setup/add-manage-measurement-data/delete-measurement-dialog.png){zoomable="yes"}

Une boîte de dialogue de confirmation s’affiche pour confirmer que l’événement de conversion a bien été supprimé.

## Étapes suivantes {#next-steps}

Vous avez terminé l’approvisionnement de vos données de mesure dans Collaboration. En tant qu’annonceur, vous pouvez désormais créer des rapports d’attribution pour découvrir comment vos campagnes génèrent des conversions et mesurent l’impact global. Si vous êtes un éditeur, demandez à votre collaborateur de générer un rapport d’attribution pour vos campagnes. Pour obtenir des instructions détaillées, consultez le guide [Créer un rapport d’attribution](../collaborate/measure.md#create-attribution-report).
