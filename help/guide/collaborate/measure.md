---
title: Mesurer les performances
description: Mesurez les performances de vos campagnes sur différents canaux. Découvrez comment utiliser et interpréter divers rapports.
audience: admin, publisher, advertiser
badgelimitedavailability: label="Disponibilité limitée" type="Informative" url="https://helpx.adobe.com/fr/legal/product-descriptions/real-time-customer-data-platform-collaboration.html newtab=true"
exl-id: c92b263e-1f96-49f1-841a-ef2e97a4cb9a
TQID: https://experienceleague.adobe.com/pr-qF4sd-NHd55kxh1dCstHRnVCUEhIvtv-47-ljiu4
product_v2:
  - id: fdddec33-c9cb-4459-b8b6-2664395a6f10
    internal-label: Real-Time Customer Data Platform
feature_v2:
  - id: ba929a52-9339-4154-9487-317dc875a3c7
    internal-label: Use cases
topic_v2:
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: ab26b139fe8ea3d22e38b234b55862c4d83b5c54
workflow-type: tm+mt
source-wordcount: '2776'
ht-degree: 5%
---
# Mesurer les performances

{{limited-availability-release-note}}

>[!IMPORTANT]
>
>L’espace de travail **[!UICONTROL Mesure]** n’est disponible que si le cas d’utilisation **Mesure** a été activé [&#x200B; pendant le processus de connexion](../connect/establishing-connections.md#connection-settings). Pour plus d’informations sur les cas d’utilisation, consultez le guide de [gestion des projets](./manage-projects.md#project-use-cases).

Découvrez les rapports disponibles dans Adobe Real-Time CDP Collaboration et comment mesurer et analyser les performances de vos campagnes marketing sur différents canaux.

## Conditions préalables {#prerequisites}

Avant de pouvoir accéder aux rapports de mesure dans Collaboration, vous devez :

* [Se connecter](/help/guide/connect/establishing-connections.md) à un collaborateur avec le cas d’utilisation **Measurement** activé
* Collaborez à au moins un projet avec votre collaborateur. Découvrez comment [créer un projet](/help/guide/collaborate/manage-projects.md#create-project).
* Exécutez votre campagne et assurez-vous qu’un [identifiant de campagne est fourni pour la campagne](../collaborate/manage-projects.md#manage-campaign-id) :
  * Si vous êtes un éditeur, saisissez l’identifiant de campagne associé à la campagne de votre annonceur.
  * Si vous êtes un annonceur, demandez à votre collaborateur (éditeur) de fournir l’identifiant de la campagne. Cela est nécessaire pour [générer des rapports dans l&#39;espace de travail Mesure](#create-measurement-report).
* [Chargez les données de mesure](/help/guide/setup/onboard-measurement-data.md) dans Collaboration si vous souhaitez [créer des rapports d’attribution](#create-attribution-report).

## Afficher les rapports {#view-reports}

>[!CONTEXTUALHELP]
>id="rtcdp_collaboration_measurement_create_report_campaignID"
>title="Identifiants de campagne"
>abstract="Espace réservé pour ajouter des informations pertinentes dans l’interface d’utilisation sur les identifiants de campagne."

>[!CONTEXTUALHELP]
>id="rtcdp_collaboration_measurement_create_report"
>title="Identifiants de campagne"
>abstract="Espace réservé pour ajouter des informations pertinentes dans l’interface d’utilisation sur les identifiants de campagne."

Pour visualiser les rapports disponibles dans l&#39;onglet Mesure :

1. Accédez à **[!UICONTROL Collaborer]** > **[!UICONTROL Mes projets]**.
2. Pour le projet souhaité, sélectionnez **[!UICONTROL Afficher]**.
3. Dans le projet, sélectionnez l’onglet **[!UICONTROL Mesure]**.

Select **[!UICONTROL Affichez le rapport complet]** pour accéder aux différents rapports disponibles, détaillés ci-dessous.

![Comment accéder à l&#39;onglet Mesure dans un projet.](/help/assets/collaborate/measure/measurement.gif)

### Vue récapitulative

L’affichage du haut de la page dans l’onglet Mesure affiche un résumé de la campagne avec des chiffres généraux à titre de référence :

**[!UICONTROL Impressions]** : nombre total d’affichages de la création.
**[!UICONTROL Portée unique]** : nombre d’identités individuelles ayant vu le contenu créatif.
**[!UICONTROL Fréquence moyenne totale]** : nombre d’impressions divisé par les identités uniques atteintes. Cette figure indique la fréquence à laquelle chaque identité a été présentée dans la création.

![Vue récapitulative de la campagne](/help/assets/collaborate/measure/campaign-summary.png)

### Mesures au fil du temps {#metrics-over-time}

>[!CONTEXTUALHELP]
>id="rtcdp_collaboration_measure_metricsovertime"
>title="Mesures au fil du temps"
>abstract="Utilisez la vue Mesures au fil du temps pour comprendre le nombre total d’impressions affichées pour votre contenu créatif tout au long de la campagne. Vous pouvez sélectionner deux dimensions au maximum à afficher dans le rapport."

Utilisez la vue Mesures au fil du temps pour comprendre le nombre total d’impressions affichées pour votre contenu créatif tout au long de la campagne. Notez que vous pouvez sélectionner un maximum de deux mesures à afficher et à analyser dans le rapport.

![Vue des mesures au fil du temps.](/help/assets/collaborate/measure/metrics-over-time.png)

### Répartition des fréquences {#frequency-distribution}

Utilisez le mode Distribution de fréquence pour comprendre la répartition du nombre d’impressions présentées à chaque utilisateur unique. Cette vue peut vous aider dans les futures campagnes à décider à partir de quel point vous souhaitez commencer à supprimer des audiences. Par exemple, vous pouvez supprimer des profils qui ont déjà vu un contenu créatif trois fois.

![Vue de la répartition de la fréquence.](/help/assets/collaborate/measure/frequency-distribution.gif)

### Mesure par dimension {#metric-by-dimension}

Analysez différentes mesures telles que les impressions, les impressions visibles, la portée unique, le coût, etc. dans le contexte du support d’emplacement. Analysez les médias (par exemple, diffusion en continu mobile, CTV programmatique ou autres) qui génèrent les meilleurs résultats pour vos campagnes.

![Mesure par dimension.](/help/assets/collaborate/measure/metric-by-dimension.png)

### Courbe de portée cumulée {#cumulative-reach-curve}

Au fur et à mesure que la campagne avançait et que le nombre d’impressions augmentait, comprenez si le nombre d’utilisateurs que vous avez pu atteindre a également augmenté. Une tendance courante dans les campagnes est qu&#39;après un certain point, un plateau est atteint où la création est présentée aux mêmes personnes encore et encore. Cette vue peut vous aider à ajuster la durée des futures campagnes, en fonction du moment où de nouvelles personnes n’ont plus été atteintes.

![Courbe de portée cumulée.](/help/assets/collaborate/measure/cumulative-reach-curve.png)

### Impressions par placement {#impressions-by-placement}

Identifiez le support qui génère des impressions pour votre contenu créatif. Cela peut vous aider à décider où investir vos dépenses publicitaires dans les campagnes futures.

![Impressions par emplacement.](/help/assets/collaborate/measure/impressions-by-placement.png)

### Conversions cumulées {#cumulative-conversions}

Cette vue fournit une répartition détaillée des événements de conversion que vous choisissez de mesurer sous la forme d’un tableau. Les résultats sont calculés au niveau de l’**identifiant de campagne**. Le tableau comprend :

* **Événement de conversion** : nom de chaque événement de conversion dont vous effectuez le suivi.
* **Nombre de conversions** : nombre total de conversions qui se sont produites pour chaque événement, pour l’identifiant de campagne.
* **Valeur(s) de conversion** : valeur attribuée à chaque événement de conversion, pour l’identifiant de campagne.

Consultez ce tableau pour évaluer l’efficacité de votre campagne à générer les actions souhaitées.

![Conversions cumulées.](/help/assets/collaborate/measure/cumulative-conversions.png)

### Conversions par jour {#conversions-by-day}

Ce graphique fournit une répartition quotidienne des conversions pour chaque événement configuré lors de la création d’un rapport d’attribution. Utilisez cette vue pour découvrir des modèles quotidiens, identifier les périodes d’activité de conversion élevée ou faible, et comparer l’exécution de différents événements de conversion sur la chronologie de votre campagne.

![Conversions par jour.](/help/assets/collaborate/measure/conversions-by-day.gif)

### Conversions par emplacement {#conversions-by-placement}

Ce tableau fournit une **répartition au niveau de l’identifiant d’emplacement** des événements de conversion sélectionnés pour le rapport Attribution. Un seul identifiant de campagne peut inclure plusieurs identifiants d’emplacement. Utilisez donc cette vue pour voir la répartition des conversions au sein d’une campagne. Pour chaque événement de conversion sélectionné, le tableau affiche les conversions attribuées à chaque emplacement et la valeur de conversion correspondante. Le tableau comprend :

* **Nom ou ID de l’emplacement** : identifiant de l’emplacement où le contenu créatif s’est exécuté.
* **Nombre de conversions** : nombre de conversions attribuées à cet emplacement, pour chaque événement de conversion sélectionné lors de la création du rapport. Un emplacement peut afficher jusqu’à trois événements de conversion, correspondant au nombre maximal d’événements de conversion autorisé par rapport.
* **Valeur de conversion** : valeur attribuée à chaque événement de conversion, pour cet emplacement spécifique.

![Conversions par emplacement.](/help/assets/collaborate/measure/conversions-by-placement.png)

## Créer un rapport de mesure {#create-measurement-report}

Dans Collaboration, vous pouvez créer deux principaux types de rapports de mesure :

* **Résumé de la campagne** : fournit des mesures de haut niveau telles que la portée, les impressions, la fréquence moyenne et la diffusion par canal, ce qui donne un aperçu rapide des performances globales de la campagne.
* **Attribution** : mesure la manière dont les expositions de campagne génèrent des actions en aval telles que des conversions ou des achats, ce qui vous aide à comprendre l’efficacité des campagnes.

Vous pouvez exécuter le rapport de synthèse de la campagne seul, tandis que le rapport d&#39;attribution nécessite que les deux types de rapports soient sélectionnés ensemble.

### Créer un rapport de synthèse de campagne {#create-campaign-summary-report}

Les éditeurs et les annonceurs peuvent générer des rapports de **résumé de la campagne** pour évaluer les performances de la campagne. Utilisez ces rapports pour obtenir des informations sur les mesures clés telles que [portée](#cumulative-reach-curve), [fréquence](#frequency-distribution) et [impressions](#impressions-by-placement), et comprendre comment votre campagne a été diffusée et son impact global.

Pour générer un rapport **Résumé de campagne**, accédez à l’espace de travail du projet à partir de l’espace de travail **[!UICONTROL Collaborateur]**. Dans l’onglet **[!UICONTROL Mesure]**, sélectionnez l’icône d’ajout (![Ajouter une icône.](/help/assets/icons/plus.png)) puis sélectionnez **[!UICONTROL Mesure]**.

S&#39;il s&#39;agit de votre premier rapport, vous pouvez également sélectionner l&#39;option **[!UICONTROL Exécuter le rapport]**.

![Onglet Mesure mettant en surbrillance les options Exécuter le rapport et Mesure.](/help/assets/collaborate/measure/run-measure-report.png)

L’écran **[!UICONTROL Créer un rapport de mesure]** s’affiche avec des informations et des champs de saisie regroupés sous les sections **[!UICONTROL Détails de facturation]**, **[!UICONTROL Détails de la campagne]** et **[!UICONTROL Détails du rapport]**.

#### Détails de facturation {#billing-details}

Cette section explique comment les crédits sont utilisés lors de la génération des rapports de mesure. La responsabilité de crédit est établie pendant la [configuration de la connexion](../connect/establishing-connections.md#credit-split). Avant d’exécuter des rapports, vérifiez et confirmez les paramètres de répartition du crédit et les rôles de reporting avec votre collaborateur.

#### Détails de la campagne {#campaign-details}

Dans la section **[!UICONTROL Détails de la campagne]**, sélectionnez l’**ID publicitaire** approprié à associer à votre rapport. Ces noms ou ID d&#39;annonceurs ont été ajoutés lors de la [configuration de la connexion](../connect/establishing-connections.md#advertiser-names). Si un seul nom a été configuré, il s’affiche par défaut. Si aucun nom n’a été configuré, le champ **[!UICONTROL ID de l’annonceur (nom)]** est désactivé et prérempli avec le nom du compte de l’annonceur.

![L&#39;écran Créer un rapport de mesure affichant l&#39;option ID publicitaire (nom) désactivée.](/help/assets/collaborate/measure/advertiser-id.png)

Sélectionnez ensuite la campagne souhaitée dans le menu déroulant **[!UICONTROL Identifiant de campagne]**. Ce menu répertorie tous les identifiants de campagne saisis par l’éditeur pour votre projet. Si la campagne dont vous avez besoin n’est pas disponible, [ajoutez-la dans l’interface utilisateur](./manage-projects.md#manage-campaign-id) avant de générer le rapport.

![L’écran Créer un rapport de mesure affichant le menu déroulant de l’identifiant de campagne a été développé.](/help/assets/collaborate/measure/campaign-id.png)

Indiquez ensuite la période sur laquelle vous souhaitez que le rapport porte. Select **[!UICONTROL Période du rapport]**, puis utilisez le calendrier pour choisir les dates de début et de fin.

![Écran Créer un rapport de mesure affichant le calendrier de la période du rapport.](/help/assets/collaborate/measure/report-date-range.png)

#### Détails du rapport {#report-details}

**Date d&#39;exécution du rapport**

Dans la section **[!UICONTROL Détails du rapport]**, choisissez la date d&#39;exécution du rapport. Select **[!UICONTROL Date d&#39;exécution du rapport]** et choisissez la date souhaitée dans le calendrier.

* Si vous choisissez la date d’aujourd’hui ou une date dans le passé, le rapport **Résumé de la campagne** s’exécute immédiatement.
* Si vous choisissez une date ultérieure, le rapport **Résumé de la campagne** est planifié pour s’exécuter ce jour-là.

![Écran Créer un rapport de mesure affichant le calendrier de la date d&#39;exécution du rapport.](/help/assets/collaborate/measure/report-run-date.png)

**Type de rapport**

* Si vous êtes un annonceur, vous pouvez sélectionner le type de rapport **[!UICONTROL Résumé de la campagne]** parmi les options disponibles. Seuls les annonceurs peuvent générer des rapports d’attribution.
* Si vous êtes un éditeur, le type de rapport **[!UICONTROL Résumé de la campagne]** est présélectionné et ne peut pas être modifié. Actuellement, les éditeurs ne peuvent pas exécuter de rapports d’attribution.

![L&#39;écran Créer un rapport de mesure affiche l&#39;option de synthèse de la campagne comme un type de rapport présélectionné et non modifiable.](/help/assets/collaborate/measure/cs-report-type.png)

Enfin, vérifiez vos paramètres et sélectionnez **[!UICONTROL Créer]**. Le rapport de synthèse de la campagne est généré immédiatement si la date d&#39;exécution est aujourd&#39;hui ou antérieure, ou à la date future choisie. Vous pouvez modifier le rapport planifié avant sa date d’exécution. Pour obtenir des instructions détaillées, reportez-vous à la section [Modifier le rapport de mesure].

Une fois disponible, vous pouvez afficher votre rapport à tout moment dans l’onglet **[!UICONTROL Mesure]** de l’espace de travail de votre projet.

![L&#39;écran Créer un rapport de mesure affiche les informations et l&#39;option Créer mise en surbrillance.](/help/assets/collaborate/measure/cs-review.png)

### Créer un rapport d’attribution {#create-attribution-report}

En tant qu’annonceur, vous pouvez générer des rapports d’**attribution** pour évaluer la manière dont les expositions de votre campagne contribuent aux résultats clés, tels que les inscriptions ou les achats. Utilisez ces rapports pour comprendre les interactions des utilisateurs avec votre campagne, identifier les points de contact qui génèrent le plus d’impact et éclairer des stratégies marketing plus efficaces.

>[!IMPORTANT]
>
> Vous devez [générer vos données de mesure](../setup/onboard-measurement-data.md#add-measurement-data) dans Collaboration avant de générer des rapports d’attribution.
>![L&#39;onglet Mesure avec les exigences pour les données de mesure et l&#39;option Mesure désactivée.](/help/assets/collaborate/measure/require-measurement-data.png)

Pour générer un rapport **Attribution**, accédez à l’espace de travail du projet à partir de l’espace de travail **[!UICONTROL Collaborateur]**. Dans l’onglet **[!UICONTROL Mesure]**, sélectionnez l’icône d’ajout (![Ajouter une icône.](/help/assets/icons/plus.png)) puis sélectionnez **[!UICONTROL Mesure]**.

S&#39;il s&#39;agit de votre premier rapport, vous pouvez également sélectionner l&#39;option **[!UICONTROL Exécuter le rapport]**.

![Onglet Mesure mettant en surbrillance les options Exécuter le rapport et Mesure.](/help/assets/collaborate/measure/run-measure-report-attribution.png)

L’écran **[!UICONTROL Créer un rapport de mesure]** s’affiche avec des informations et des champs de saisie regroupés sous les sections **[!UICONTROL Détails de facturation]**, **[!UICONTROL Détails de la campagne]** et **[!UICONTROL Détails du rapport]**.

Lisez et suivez les étapes de la section [Créer un rapport de synthèse de campagne](#create-campaign-summary-report) pour configurer les paramètres suivants :

* [Détails de facturation](#billing-details)
* [Détails de la campagne](#campaign-details)

#### Détails des rapports pour les rapports d’attribution {#report-details-attribution}

**Date d&#39;exécution du rapport**

>[!IMPORTANT]
>
> Pour les rapports d’attribution, la date d’exécution du rapport doit être une date ultérieure et doit se produire au moins un jour après la date de fin de votre période de rapport, plus la durée complète de l’intervalle de recherche en amont défini.
> **Date d’exécution du rapport ≥ date de fin du rapport + intervalle de recherche en amont + 1**
> 
> Par exemple, si votre période de rapport se termine le 15 juin et que l’intervalle de recherche en amont est de 14 jours, la date d’exécution du rapport est le 30 juin ou une date ultérieure.

Dans la section **[!UICONTROL Détails du rapport]**, choisissez la date d&#39;exécution du rapport. Select **[!UICONTROL Date d&#39;exécution du rapport]** et choisissez la date souhaitée dans le calendrier.

**Type de rapport**

En tant qu’annonceur, vous pouvez sélectionner **[!UICONTROL Attribution]** comme type de rapport en plus du **[!UICONTROL résumé de la campagne]**. Lorsque vous choisissez le rapport d’attribution, vos résultats incluent les mesures standard de résumé de la campagne et l’analyse d’attribution détaillée, fournissant ainsi une vue complète des performances de la campagne.

![Écran Créer un rapport de mesure mettant en surbrillance les types de rapports Synthèse de la campagne et Attribution sélectionnés.](/help/assets/collaborate/measure/attribution-report-type.png)

Lorsque vous sélectionnez **[!UICONTROL Attribution]** comme type de rapport, une section de configuration **[!UICONTROL Attribution]** s’affiche avec les paramètres supplémentaires requis :

* **Intervalle de recherche en amont en jours** : définit la durée pendant laquelle le rapport prend en compte les impressions de campagne avant chaque conversion. Seules les impressions au cours de cette période sont éligibles au crédit d’attribution.
* **Événements de conversion** : indique les actions de conversion que vous souhaitez mesurer, par exemple les achats ou les inscriptions. Ces événements doivent être configurés à l’avance lorsque vous [générez vos données de mesure](../setup/onboard-measurement-data.md#add-conversion-event) dans Collaboration.

Tout d’abord, saisissez une valeur pour le champ **[!UICONTROL Intervalle de recherche en amont en jours]** ou ajustez-le avec les options d’incrémentation/décrémentation.

![Écran Créer un rapport de mesure mettant en surbrillance la valeur de l&#39;intervalle de recherche en amont en jours.](/help/assets/collaborate/measure/lookback-window-in-days.png)

Ensuite, choisissez jusqu’à **3** événements de conversion dans la liste disponible. Pour plus d’informations sur un événement particulier, sélectionnez l’icône **[!UICONTROL i]** pour en afficher les détails.

![Écran Créer un rapport de mesure mettant en surbrillance les événements de conversion sélectionnés et les informations de l&#39;événement d&#39;achat.](/help/assets/collaborate/measure/attribution-conversion-events.png)

Enfin, vérifiez vos paramètres et sélectionnez **[!UICONTROL Créer]** pour planifier le rapport. Votre rapport d’attribution sera généré à la date d’exécution spécifiée. Vous pouvez modifier le rapport planifié avant sa date d’exécution. Pour obtenir des instructions détaillées, reportez-vous à la section [Modifier le rapport de mesure].

Une fois disponible, vous pouvez afficher votre rapport à tout moment dans l’onglet **[!UICONTROL Mesure]** de l’espace de travail de votre projet.

![L&#39;écran Créer un rapport de mesure affiche les informations et l&#39;option Créer mise en surbrillance.](/help/assets/collaborate/measure/attribution-review.png)

## Modifier le rapport de mesure {#edit-measurement-report}

>[!IMPORTANT]
>
>Vous ne pouvez modifier les paramètres d&#39;un rapport de mesure que s&#39;il est planifié pour une exécution ultérieure. Pour les rapports qui ont déjà été exécutés, les paramètres ne peuvent pas être modifiés.

Mettez à jour les paramètres d’un rapport de mesure pour vous assurer qu’il fournit une analyse correcte de votre campagne au cours d’une période spécifique et s’exécute à une date souhaitée.

Pour commencer, accédez à l’espace de travail du rapport de mesure à mettre à jour. Select de l’icône de modification (![icône de modification](/help/assets/icons/edit.png)) en regard de l’icône de suppression.

![Espace de travail du rapport de mesure avec l&#39;icône Modifier mise en surbrillance.](/help/assets/collaborate/measure/edit-report.png)

>[!TIP]
>
>Dans l’onglet **[!UICONTROL Mesure]**, accédez à la section du rapport que vous souhaitez modifier. Select l’icône de modification (![icône Modifier](/help/assets/icons/edit.png)) à côté de **[!UICONTROL Afficher le rapport complet]** pour mettre à jour ses paramètres.
>![Onglet Mesure mettant en surbrillance l&#39;icône Modifier dans une section de rapport.](/help/assets/collaborate/measure/measure-tab-edit-report.png)

La boîte de dialogue **[!UICONTROL Modifier le rapport de mesure]** s’affiche avec les paramètres actuels du rapport dans les sections suivantes :

* [**Détails de facturation**](#billing-details) : affiche des informations sur les crédits lors de l’exécution des rapports de mesure. Aucune configuration n’est requise.
* [**Détails de la campagne**](#campaign-details) : affiche les paramètres de l’annonceur, l’identifiant de la campagne, la période de création de rapports et un nom de rapport convivial.
* [**Détails du rapport**](#report-details) : affiche les paramètres du type de rapport, la date d’exécution du rapport et les options de configuration, en particulier pour les rapports d’attribution.

![La boîte de dialogue Modifier le rapport de mesure affiche les paramètres actuels sous les sections Détails de facturation, Détails de la campagne et Détails du rapport.](/help/assets/collaborate/measure/edit-measurement-report-dialog.png)

### Modifier les détails de la campagne {#edit-campaign-details}

Dans la boîte de dialogue **[!UICONTROL Modifier le rapport de mesure]**, utilisez les menus déroulants **[!UICONTROL ID de l’annonceur (nom)]** et **[!UICONTROL ID de campagne]** pour modifier l’annonceur et l’ID de campagne de votre rapport.

![La boîte de dialogue Modifier le rapport de mesure mettant en surbrillance le menu déroulant Identifiant de campagne s’ouvre.](/help/assets/collaborate/measure/edit-campaign-id.png)

Ensuite, sélectionnez **[!UICONTROL Période du rapport]** et utilisez le calendrier pour modifier les dates de début et de fin du rapport.

![La boîte de dialogue Modifier le rapport de mesure mettant en surbrillance le calendrier Période du rapport ouvert.](/help/assets/collaborate/measure/edit-report-date-range.png)

Saisissez un nom de rapport convivial mis à jour pour capturer vos modifications récentes. Cela vous aidera à reconnaître et à trouver ce rapport à l’avenir.

![Boîte de dialogue Modifier le rapport de mesure mettant en surbrillance le nom convivial du rapport mis à jour.](/help/assets/collaborate/measure/edit-friendly-report-name.png)

### Modifier les détails du rapport {#edit-report-details}

Pour planifier le rapport à une autre date, accédez à la section **[!UICONTROL Détails du rapport]**. Select l’option date d’exécution actuelle , puis utilisez le calendrier pour choisir la date souhaitée.

![Boîte de dialogue Modifier le rapport de mesure mettant en surbrillance le calendrier de la date d&#39;exécution du rapport.](/help/assets/collaborate/measure/edit-report-run-date.png)

En tant qu’annonceur, vous avez la possibilité de sélectionner ou de supprimer le type de rapport **[!UICONTROL Attribution]** en plus du **[!UICONTROL résumé de la campagne]**. Si vous choisissez **[!UICONTROL Attribution]**, votre rapport d’attribution comprend à la fois les mesures standard de résumé de la campagne et des informations détaillées sur l’attribution. Pour plus d’informations sur les types de rapports **Résumé de campagne** et **Attribution**, reportez-vous à la section [Créer un rapport de mesure](#create-measurement-report).

>[!IMPORTANT]
>
>Si vous êtes un **éditeur**, le type de rapport par défaut est **[!UICONTROL Résumé de la campagne]** et ne peut pas être modifié pour le moment.

* Si vous choisissez **[!UICONTROL Attribution]** comme type de rapport, vous devez remplir les champs obligatoires dans la section **[!UICONTROL Attribution]**. Pour obtenir des instructions de configuration, consultez la section [détails du rapport d’attribution](#report-details-attribution).
* Si vous avez précédemment configuré les paramètres d’attribution lors de la création du rapport, vous pouvez choisir de modifier l’intervalle de recherche en amont (exprimé en jours) et sélectionner les événements de conversion sur lesquels créer le rapport.

Pour mettre à jour l’intervalle de recherche en amont de **[!UICONTROL jours]**, saisissez une valeur numérique ou ajustez-la à l’aide des options d’incrémentation/décrémentation. Sélectionnez ensuite les événements de conversion sur lesquels vous souhaitez créer un rapport. Vous pouvez choisir jusqu&#39;à **3** conversions dans la liste disponible.

![Boîte de dialogue Modifier le rapport de mesure mettant en surbrillance les événements de conversion mis à jour.](/help/assets/collaborate/measure/edit-conversion-events.png)

Une fois que vous avez terminé, passez en revue les mises à jour et sélectionnez **[!UICONTROL Modifier]** pour appliquer vos modifications.

![La boîte de dialogue Modifier le rapport de mesure avec l&#39;option Modifier mise en surbrillance.](/help/assets/collaborate/measure/edit-report-confirm.png)

Une boîte de dialogue de confirmation confirme que votre rapport a bien été enregistré.

## Supprimer le rapport de mesure {#delete-measurement-report}

La suppression d’un rapport de mesure dans Collaboration le supprime définitivement du système. Cette action ne peut pas être annulée. Pour ce faire, sélectionnez le rapport que vous souhaitez supprimer dans l&#39;onglet **[!UICONTROL Mesure]**.

Dans l’espace de travail du rapport de mesure, sélectionnez l’icône Supprimer (![Icône Supprimer](/help/assets/common/delete.svg)).

![Espace de travail du rapport de mesure avec l&#39;icône Supprimer mise en surbrillance.](/help/assets/collaborate/measure/delete-report.png)

La boîte de dialogue **[!UICONTROL Supprimer le rapport]** s’affiche, vous invitant à confirmer la suppression. Sélectionnez **[!UICONTROL Supprimer]**.

![La boîte de dialogue Supprimer le rapport avec l&#39;option Supprimer mise en surbrillance.](/help/assets/collaborate/measure/delete-report-confirm.png)

Une boîte de dialogue de confirmation confirme la suppression réussie du rapport.
