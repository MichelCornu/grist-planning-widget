# Gestion du parking — document Grist

Le fichier **`gestion-parking.grist`** est un document Grist autonome pour gérer les places **76, 109 et 121**, les attributions mensuelles, les absences et les cartes de stationnement extérieur.

## Télécharger et importer le document

1. Dans GitHub, ouvrez le fichier `parking/gestion-parking.grist` sur la branche de la pull request.
2. Utilisez le bouton **Download raw file** pour télécharger le document.
3. Dans Grist, ouvrez l’accueil puis choisissez **Ajouter > Importer un document** et sélectionnez le fichier `.grist` téléchargé. Vous pouvez aussi utiliser la fonction d’import par glisser-déposer proposée par votre installation Grist.
4. Ouvrez le document importé. La table **Mode_emploi** contient également ce guide dans Grist.

Le fichier est un document Grist natif au format SQLite : il ne faut pas le renommer en `.sqlite` ni l’ouvrir avec un tableur.

## Tables incluses

- **Mode_emploi** : règles et mode opératoire directement dans le document.
- **Places** : les trois places 76, 109 et 121, déjà enregistrées.
- **Personnes** : coordonnées des titulaires et remplaçants ; le nom complet est calculé automatiquement.
- **Vehicules** : immatriculations et propriétaires.
- **Attributions** : attributions mensuelles, remplacements pendant les vacances et attributions temporaires.
- **Cartes** : cartes de stationnement extérieur avec un titulaire et jusqu’à deux véhicules.
- **Absences** : périodes d’absence, place habituelle, remplaçant et carte éventuelle.

Aucune personne, aucun véhicule, aucune attribution et aucune carte fictive ne sont préenregistrés.

## Utilisation courante

### Attribuer une place pour un mois

1. Créez la personne dans **Personnes**, puis son véhicule dans **Vehicules**.
2. Dans **Attributions**, ajoutez une ligne avec la place, la personne, le véhicule éventuel, les dates de début et de fin.
3. Choisissez le type **Mensuelle** et le statut **Prévue** ou **En cours**.
4. En règle générale, utilisez le premier et le dernier jour du mois calendaire.

### Gérer une absence d’une ou deux semaines

1. Enregistrez l’absence dans **Absences** avec la personne, sa place habituelle et les dates.
2. Passez son attribution habituelle au statut **Suspendue**.
3. Dans **Attributions**, créez une ligne de type **Remplacement vacances** pour le remplaçant, avec les dates d’absence et le statut **Prévue** ou **En cours**.
4. Si une carte extérieur est nécessaire, créez-la dans **Cartes** avec le motif **Vacances**, puis reliez-la à l’absence.
5. Au retour, passez l’attribution temporaire au statut **Terminée**, puis réactivez l’attribution habituelle.

### Attribuer une carte lorsqu’il n’y a plus de place

Dans **Cartes**, renseignez :

- un numéro de carte ;
- le titulaire ;
- **Véhicule 1** et, si nécessaire, **Véhicule 2** ;
- les dates de validité, normalement sur un mois ;
- le motif **Plus de place disponible** ;
- le lieu de stationnement extérieur ;
- le statut **Active**.

Une carte accepte **au maximum deux véhicules différents**. Elle ne réserve pas de place numérotée.

## Contrôles automatiques

Les colonnes **Contrôle** doivent rester vides :

- **Attributions** : dates incohérentes et chevauchement avec une autre attribution **Prévue** ou **En cours** sur la même place.
- **Cartes** : dates incohérentes, absence de véhicule ou même véhicule saisi deux fois.
- **Absences** : dates incohérentes ou personne/place habituelle manquante.

Les attributions **Suspendue**, **Terminée** et **Annulée** ne bloquent pas une autre attribution. Vérifiez toujours le contrôle après chaque modification.

## Confidentialité et fonctionnement

Le document ne contient ni macro, ni connexion externe, ni historique de modifications hérité d’un autre document. Seules les trois places et les instructions sont préenregistrées.
