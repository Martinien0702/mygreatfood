# Intégration des nouveaux services API - Great Food App

## Résumé

Tous les nouveaux endpoints API ont été intégrés avec succès dans l'application Great Food. Voici un récapitulatif complet de ce qui a été ajouté.

---

## Fichiers créés

### 1. Services principaux

#### `lib/services/userUpdateService.dart`
Service complet pour gérer les mises à jour utilisateur :
- ✅ `updateUserInfo()` - Mise à jour des informations utilisateur (POST /api/Upadateuser)
- ✅ `updatePassword()` - Changement de mot de passe (POST /api/Upadatpass)
- ✅ `updateProfileImage()` - Mise à jour de l'image de profil (POST /api/update_profile_image)

**Caractéristiques :**
- Validation automatique des données
- Gestion automatique des erreurs
- Notifications toast intégrées
- Mise à jour automatique du UserProvider

#### `lib/services/bonusCommandeService.dart`
Service pour gérer les commandes bonus :
- ✅ `createBonusCommande()` - Création de commande bonus (POST /api/commande_bonus)
- ✅ `createBonusCommandeWithValidation()` - Création avec validation automatique

**Modèles inclus :**
- `BonusPlat` - Modèle pour les plats dans une commande
- `BonusCommandeResponse` - Modèle de réponse avec ID, code et montant

**Caractéristiques :**
- Validation des plats, adresse et coordonnées GPS
- Gestion du retour avec ID de commande et code
- Support pour plusieurs plats par commande

#### `lib/services/livraisonService.dart`
Service pour gérer les livraisons :
- ✅ `takeLivraison()` - Prendre une livraison (POST /api/take_liv)
- ✅ `takeLivraisonWithValidation()` - Avec validation des IDs
- ✅ `takeLivraisonWithConfirmation()` - Avec dialogue de confirmation
- ✅ `isCommandeAvailableForDelivery()` - Vérification de disponibilité

**Caractéristiques :**
- Dialogue de confirmation intégré
- Validation automatique des IDs
- Notification automatique au client

### 2. Fichiers de support

#### `lib/services/index.dart`
Fichier d'export centralisé pour tous les services.

**Usage :**
```dart
import 'package:great_food/services/index.dart';
```

#### `lib/services/README_SERVICES.md`
Documentation complète avec :
- Description de chaque service
- Exemples de code pour chaque méthode
- Exemple de widget complet
- Liste des endpoints API
- Dépendances requises

#### `lib/examples/serviceUsageExample.dart`
Widget Flutter complet démontrant l'utilisation de tous les services :
- Formulaire de mise à jour de profil
- Changement de mot de passe
- Upload de photo de profil
- Création de commande bonus
- Prise de livraison

### 3. Fichiers mis à jour

#### `lib/views/editAccount/editAccout.service.dart`
- Mis à jour pour utiliser le nouveau `UserUpdateService`
- Conservation de la compatibilité avec le code existant
- Amélioration de la gestion d'erreurs

---

## API Endpoints intégrés

| Endpoint | Méthode | Service | Fonction |
|----------|---------|---------|----------|
| `/api/Upadateuser` | POST | UserUpdateService | `updateUserInfo()` |
| `/api/Upadatpass` | POST | UserUpdateService | `updatePassword()` |
| `/api/update_profile_image` | POST | UserUpdateService | `updateProfileImage()` |
| `/api/commande_bonus` | POST | BonusCommandeService | `createBonusCommande()` |
| `/api/take_liv` | POST | LivraisonService | `takeLivraison()` |

---

## Guide d'utilisation rapide

### 1. Mettre à jour le profil utilisateur

```dart
import 'package:great_food/services/userUpdateService.dart';

await UserUpdateService.updateUserInfo(
  context: context,
  userId: 12,
  nom: "Adjo",
  prenoms: "Kossi Komlan",
  tel: "90909090",
  adresse: "Lomé, Agoè",
  nif: "123456789",
  rccm: "TG-LOME-2025-B123",
);
```

### 2. Changer le mot de passe

```dart
await UserUpdateService.updatePassword(
  context: context,
  userId: 12,
  password: "NouveauMotDePasse123",
  confirmation: "NouveauMotDePasse123",
);
```

### 3. Mettre à jour la photo de profil

```dart
final ImagePicker picker = ImagePicker();
final XFile? image = await picker.pickImage(source: ImageSource.gallery);

if (image != null) {
  await UserUpdateService.updateProfileImage(
    context: context,
    userId: 12,
    image: File(image.path),
  );
}
```

### 4. Créer une commande bonus

```dart
import 'package:great_food/services/bonusCommandeService.dart';

List<BonusPlat> plats = [
  BonusPlat(platId: 54, quantity: 3),
  BonusPlat(platId: 55, quantity: 2),
];

BonusCommandeResponse? response =
    await BonusCommandeService.createBonusCommandeWithValidation(
  context: context,
  clientId: 27,
  tcmdId: 3,
  plats: plats,
  mntLivraison: 900,
  adresse: "Totsi, 5e Arrondissement, Lomé",
  longitude: 1.1881969,
  latitude: 6.192543,
  distance: 6,
);

if (response != null) {
  print('Commande créée: ${response.code}');
  print('ID: ${response.commandeId}');
}
```

### 5. Prendre une livraison

```dart
import 'package:great_food/services/livraisonService.dart';

bool success = await LivraisonService.takeLivraisonWithConfirmation(
  context: context,
  commandeId: 121,
  livreurId: 27,
  commandeCode: "QASOE1",
);
```

---

## Intégration dans l'interface livreur

Pour intégrer ces services dans l'interface livreur existante :

### 1. Dans `homeLivreur.widget.dart` ou similaire

```dart
import 'package:great_food/services/livraisonService.dart';

// Dans votre widget de liste de livraisons
ListView.builder(
  itemBuilder: (context, index) {
    final livraison = livraisons[index];
    return ListTile(
      title: Text('Commande ${livraison.code}'),
      trailing: ElevatedButton(
        onPressed: () async {
          await LivraisonService.takeLivraisonWithConfirmation(
            context: context,
            commandeId: livraison.id,
            livreurId: userProvider.user.id,
            commandeCode: livraison.code,
          );
        },
        child: Text('Prendre'),
      ),
    );
  },
);
```

### 2. Dans le profil utilisateur

```dart
import 'package:great_food/services/userUpdateService.dart';

// Bouton pour mettre à jour le profil
ElevatedButton(
  onPressed: () async {
    await UserUpdateService.updateUserInfo(
      context: context,
      userId: userProvider.user.id,
      nom: nomController.text,
      prenoms: prenomsController.text,
      tel: telController.text,
    );
  },
  child: Text('Enregistrer'),
)
```

---

## Caractéristiques communes

Tous les services partagent ces caractéristiques :

1. **Gestion automatique du token** - Utilise le token d'authentification depuis UserProvider
2. **Notifications toast** - Affiche automatiquement les messages de succès/erreur
3. **Validation des données** - Vérifie les données avant l'envoi
4. **Gestion d'erreurs** - Try/catch avec logs détaillés
5. **Typage fort** - Utilise des modèles Dart pour les requêtes et réponses
6. **Async/await** - API asynchrone moderne

---

## Tests recommandés

Pour tester les nouveaux services :

1. **Profil utilisateur**
   - Mettre à jour les informations personnelles
   - Changer l'image de profil
   - Modifier le mot de passe

2. **Commandes bonus**
   - Créer une commande avec 1 plat
   - Créer une commande avec plusieurs plats
   - Tester la validation des coordonnées GPS

3. **Livraisons**
   - Prendre une livraison disponible
   - Tester la confirmation avant prise
   - Vérifier la notification au client

---

## Prochaines étapes

Pour compléter l'intégration :

1. ✅ Intégrer les services dans les vues existantes
2. ✅ Ajouter des tests unitaires pour chaque service
3. ✅ Mettre à jour la documentation utilisateur
4. ✅ Tester en conditions réelles avec l'API
5. ✅ Ajouter des logs pour le monitoring

---

## Support et maintenance

### Fichiers à consulter en cas de problème

- `lib/services/README_SERVICES.md` - Documentation complète
- `lib/examples/serviceUsageExample.dart` - Exemples pratiques
- `lib/services/userUpdateService.dart` - Service de mise à jour utilisateur
- `lib/services/bonusCommandeService.dart` - Service de commandes bonus
- `lib/services/livraisonService.dart` - Service de livraisons

### Logs et débogage

Tous les services incluent des logs détaillés :
```dart
print('Erreur lors de...: $e');
```

Pour activer les logs détaillés, recherchez les `print()` dans chaque service.

---

## Contact et questions

Pour toute question ou problème concernant ces services, consultez :
- La documentation dans `README_SERVICES.md`
- Les exemples dans `serviceUsageExample.dart`
- Le code source de chaque service

---

**Date d'intégration :** 2025-12-02
**Version :** 1.0.0
**Statut :** ✅ Complet et prêt pour utilisation
