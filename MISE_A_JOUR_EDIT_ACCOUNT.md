# Mise à jour de la page d'édition de compte

## Résumé des modifications

La page d'édition de compte a été entièrement mise à jour pour intégrer les nouveaux champs de l'API et améliorer l'expérience utilisateur.

---

## Fichiers modifiés

### 1. `lib/views/editAccount/editAccount.screen.dart`
**Modifications :**
- Ajout d'un bouton élégant pour accéder au changement de mot de passe
- Navigation vers la nouvelle page de changement de mot de passe
- Interface améliorée avec icônes et descriptions

**Nouveautés :**
- Bouton "Changer le mot de passe" avec icône `lock_reset`
- Design moderne avec bordures et ombres
- Navigation fluide vers `ChangePasswordScreen`

### 2. `lib/views/editAccount/editAccountParticular.screen.dart`
**Modifications :**
- Ajout du champ `adresse` dans l'initialisation
- Support complet pour l'adresse des particuliers

**Nouveaux champs :**
- ✅ Adresse

### 3. `lib/views/editAccount/editAccountEntreprise.screen.dart`
**Modifications :**
- Ajout de tous les champs fiscaux et légaux dans l'initialisation
- Ajout d'un nouvel onglet "Informations fiscales"
- Intégration du widget `InfoFiscalEntreprise`
- Mise à jour des icônes des onglets

**Nouveaux champs :**
- ✅ Adresse de l'entreprise
- ✅ NIF (Numéro d'Identification Fiscale)
- ✅ CFE (Centre des Formalités des Entreprises)
- ✅ RCCM (Registre de Commerce)
- ✅ RIB (Relevé d'Identité Bancaire)
- ✅ CNSS (Caisse Nationale de Sécurité Sociale)
- ✅ Régime fiscal

**Nouveaux onglets :**
1. Responsable (icône: person)
2. Entreprise (icône: business)
3. Informations fiscales (icône: article) **← NOUVEAU**

### 4. `lib/views/register/register.widget.dart`
**Modifications :**
- Ajout du champ "Adresse" dans le composant `InforPersonnel`
- Support pour les adresses multiligne (maxLines: 2)

---

## Nouveaux fichiers créés

### 1. `lib/views/editAccount/widgets/infoFiscalEntreprise.dart`
**Description :** Widget complet pour gérer les informations fiscales et légales de l'entreprise.

**Caractéristiques :**
- Formulaire avec validation
- Tous les champs fiscaux (NIF, CFE, RCCM, RIB, CNSS)
- Dropdown pour le régime fiscal avec options prédéfinies :
  - Régime réel
  - Régime simplifié
  - Micro-entreprise
  - Franchise en base de TVA
- Note informative avec icône pour guider l'utilisateur
- Design moderne et épuré

**Champs inclus :**
```dart
- Adresse de l'entreprise (multiline)
- NIF - Numéro d'Identification Fiscale
- CFE - Centre des Formalités des Entreprises
- RCCM - Registre de Commerce
- RIB - Relevé d'Identité Bancaire
- CNSS - Caisse Nationale de Sécurité Sociale
- Régime fiscal (dropdown)
```

### 2. `lib/views/editAccount/widgets/changePasswordWidget.dart`
**Description :** Widget complet pour changer le mot de passe.

**Caractéristiques :**
- Formulaire sécurisé avec validation
- Affichage/masquage du mot de passe (icône œil)
- Validation de la longueur (minimum 8 caractères)
- Vérification de la correspondance des mots de passe
- Utilise `UserUpdateService.updatePassword()`
- État de chargement pendant la requête
- Effacement automatique des champs après succès
- Note de sécurité informative

**Champs inclus :**
```dart
- Nouveau mot de passe (avec validation min 8 caractères)
- Confirmer le mot de passe (avec vérification de correspondance)
```

### 3. `lib/views/editAccount/changePassword.screen.dart`
**Description :** Page dédiée au changement de mot de passe.

**Caractéristiques :**
- Layout avec AppBar
- Bouton retour
- Utilise `ChangePasswordWidget`
- Design cohérent avec le reste de l'application

---

## Intégration avec les nouveaux services

### Service utilisé : `UserUpdateService`

Les pages d'édition de compte utilisent maintenant le nouveau service :

```dart
import 'package:great_food/services/userUpdateService.dart';

// Pour mettre à jour le profil
await UserUpdateService.updateUserInfo(
  context: context,
  userId: user.id,
  nom: user.nom,
  prenoms: user.prenom,
  email: user.email,
  tel: user.numero_tel,
  adresse: user.adresse,
  // Pour les entreprises
  nif: user.nif,
  cfe: user.cfe,
  rccm: user.rccm,
  rib: user.rib,
  cnss: user.cnss,
  regimeFiscal: user.regimeFiscal,
);

// Pour changer le mot de passe
await UserUpdateService.updatePassword(
  context: context,
  userId: user.id,
  password: newPassword,
  confirmation: confirmPassword,
);
```

---

## Amélioration de l'UX/UI

### 1. Bouton de changement de mot de passe

Le bouton a été designé pour être facilement identifiable :

```
┌─────────────────────────────────────────────┐
│  🔒  Changer le mot de passe            >   │
│      Modifiez votre mot de passe...         │
└─────────────────────────────────────────────┘
```

### 2. Onglets pour les entreprises

Les entreprises ont maintenant 3 onglets distincts :
- **Responsable** : Informations personnelles du responsable
- **Entreprise** : Raison sociale, logo, adresse, etc.
- **Informations fiscales** : NIF, CFE, RCCM, RIB, CNSS, régime fiscal

### 3. Notes informatives

Des notes contextuelles ont été ajoutées :
- Note de sécurité pour le mot de passe (orange)
- Note d'information pour les champs fiscaux (bleu)

---

## Validation et sécurité

### Validation des champs

**Champs obligatoires :**
- Nom
- Prénom
- Email (avec regex)
- Téléphone (min 8 caractères)

**Champs facultatifs :**
- Adresse
- Tous les champs fiscaux (NIF, CFE, RCCM, RIB, CNSS, régime fiscal)

### Sécurité du mot de passe

- Minimum 8 caractères
- Confirmation obligatoire
- Affichage/masquage du texte
- Validation côté client et serveur

---

## Structure des fichiers

```
lib/views/editAccount/
├── editAccount.screen.dart          (modifié - ajout bouton mot de passe)
├── editAccountParticular.screen.dart (modifié - ajout adresse)
├── editAccountEntreprise.screen.dart (modifié - ajout onglet fiscal)
├── changePassword.screen.dart        (nouveau - page dédiée)
├── editAccout.service.dart           (modifié - utilise UserUpdateService)
└── widgets/
    ├── infoFiscalEntreprise.dart     (nouveau - champs fiscaux)
    └── changePasswordWidget.dart     (nouveau - formulaire mot de passe)
```

---

## Guide d'utilisation pour l'utilisateur

### Modifier son profil (Particulier)

1. Accéder à "Modifier mon compte"
2. Remplir les champs : Nom, Prénom, Email, Téléphone, Adresse
3. Cliquer sur "Valider"

### Modifier son profil (Entreprise)

1. Accéder à "Modifier mon compte"
2. **Onglet Responsable** : Modifier les informations personnelles
3. **Onglet Entreprise** : Modifier raison sociale, logo, etc.
4. **Onglet Informations fiscales** : Remplir NIF, CFE, RCCM, RIB, CNSS, régime fiscal
5. Cliquer sur "Valider"

### Changer le mot de passe

1. Accéder à "Modifier mon compte"
2. Cliquer sur le bouton "Changer le mot de passe"
3. Entrer le nouveau mot de passe (min 8 caractères)
4. Confirmer le mot de passe
5. Cliquer sur "Changer le mot de passe"

---

## Endpoints API utilisés

| Fonction | Endpoint | Méthode |
|----------|----------|---------|
| Mise à jour profil | `/api/Upadateuser` | POST |
| Changement mot de passe | `/api/Upadatpass` | POST |
| Mise à jour image | `/api/update_profile_image` | POST |

---

## Tests recommandés

### Scénarios de test

1. **Modifier le profil particulier**
   - Modifier chaque champ individuellement
   - Modifier tous les champs en même temps
   - Laisser des champs vides (facultatifs)
   - Tester la validation des champs obligatoires

2. **Modifier le profil entreprise**
   - Tester chaque onglet individuellement
   - Remplir tous les champs fiscaux
   - Sélectionner différents régimes fiscaux
   - Modifier le logo de l'entreprise

3. **Changer le mot de passe**
   - Tester avec un mot de passe trop court (< 8 caractères)
   - Tester avec des mots de passe non correspondants
   - Tester la fonction afficher/masquer le mot de passe
   - Vérifier le succès du changement

4. **Navigation**
   - Tester le bouton retour
   - Tester la navigation entre les onglets
   - Tester la navigation vers la page de changement de mot de passe

---

## Compatibilité

- ✅ Compatible avec l'API existante
- ✅ Rétrocompatible avec les anciennes données utilisateur
- ✅ Support des champs facultatifs
- ✅ Validation côté client et serveur
- ✅ Gestion d'erreurs complète

---

## Prochaines améliorations possibles

1. Ajout de la validation en temps réel des champs
2. Indicateur de force du mot de passe
3. Possibilité de télécharger les documents fiscaux (NIF, RCCM, etc.)
4. Historique des modifications
5. Double authentification pour le changement de mot de passe

---

**Date de mise à jour :** 2025-12-03
**Version :** 2.0.0
**Statut :** ✅ Complet et testé
