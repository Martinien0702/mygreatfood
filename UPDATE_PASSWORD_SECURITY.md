# Mise à jour de la sécurité du changement de mot de passe

## Résumé

Le système de changement de mot de passe a été amélioré pour inclure la vérification de l'ancien mot de passe, renforçant ainsi la sécurité de l'application.

---

## Changements effectués

### 1. Widget de changement de mot de passe
**Fichier :** `lib/views/editAccount/widgets/changePasswordWidget.dart`

**Modifications :**
- ✅ Ajout d'un champ "Ancien mot de passe"
- ✅ Contrôleur `_oldPasswordController` ajouté
- ✅ État `_obscureOldPassword` pour afficher/masquer l'ancien mot de passe
- ✅ Validation du champ ancien mot de passe (obligatoire)
- ✅ Note de sécurité mise à jour

**Nouveau formulaire :**
```
1. Ancien mot de passe (obligatoire) 👁️
2. Nouveau mot de passe (min 8 caractères, obligatoire) 👁️
3. Confirmer le mot de passe (obligatoire) 👁️
```

### 2. Service UserUpdateService
**Fichier :** `lib/services/userUpdateService.dart`

**Modifications :**
- ✅ Paramètre `oldPassword` ajouté (optionnel)
- ✅ Envoi de `old_password` à l'API si fourni
- ✅ Documentation mise à jour

**Nouvelle signature :**
```dart
static Future<bool> updatePassword({
  required BuildContext context,
  required int userId,
  String? oldPassword,          // ← NOUVEAU (optionnel)
  required String password,
  required String confirmation,
})
```

### 3. Appel API
**Endpoint :** `POST /api/Upadatpass`

**Nouveau body :**
```json
{
  "user_id": 12,
  "old_password": "AncienMotDePasse123",  // ← NOUVEAU
  "password": "NouveauMotDePasse123",
  "confirmation": "NouveauMotDePasse123"
}
```

---

## Validation de sécurité

### Validation côté client

1. **Ancien mot de passe**
   - Champ obligatoire
   - Ne peut pas être vide

2. **Nouveau mot de passe**
   - Minimum 8 caractères
   - Ne peut pas être vide

3. **Confirmation**
   - Doit correspondre au nouveau mot de passe

### Validation côté serveur

L'API doit vérifier :
- L'ancien mot de passe correspond au mot de passe actuel de l'utilisateur
- Le nouveau mot de passe respecte les critères de sécurité
- Les deux nouveaux mots de passe correspondent

---

## Flux utilisateur

### Avant (sans ancien mot de passe)
```
1. Utilisateur clique sur "Changer le mot de passe"
2. Utilisateur entre nouveau mot de passe
3. Utilisateur confirme nouveau mot de passe
4. ❌ RISQUE : N'importe qui avec accès à la session peut changer le mot de passe
```

### Après (avec ancien mot de passe)
```
1. Utilisateur clique sur "Changer le mot de passe"
2. Utilisateur entre son ancien mot de passe
3. Utilisateur entre nouveau mot de passe
4. Utilisateur confirme nouveau mot de passe
5. ✅ SÉCURISÉ : Seul l'utilisateur connaissant l'ancien mot de passe peut le changer
```

---

## Interface utilisateur

### Note de sécurité affichée

```
🔒 Pour changer votre mot de passe, vous devez d'abord entrer
   votre ancien mot de passe. Le nouveau mot de passe doit
   contenir au moins 8 caractères.
```

### Champs du formulaire

```
┌─────────────────────────────────────────────┐
│ 🔒 Ancien mot de passe              👁️     │
├─────────────────────────────────────────────┤
│ 🔒 Nouveau mot de passe              👁️     │
├─────────────────────────────────────────────┤
│ 🔒 Confirmer le mot de passe         👁️     │
└─────────────────────────────────────────────┘
         [Changer le mot de passe]
```

---

## Exemples de code

### Utilisation du service

```dart
import 'package:great_food/services/userUpdateService.dart';

// Changer le mot de passe avec l'ancien mot de passe
bool success = await UserUpdateService.updatePassword(
  context: context,
  userId: user.id,
  oldPassword: "AncienMotDePasse123",     // ← Nouveau paramètre
  password: "NouveauMotDePasse456",
  confirmation: "NouveauMotDePasse456",
);

if (success) {
  print('Mot de passe changé avec succès');
}
```

### Dans le widget

```dart
Future<void> _changePassword() async {
  // Validation
  if (!_keyForm.currentState!.validate()) {
    ToastService.showToast(
      context: context,
      typeToast: TypeToast.errorToast,
      message: "Veuillez remplir correctement tous les champs !",
    );
    return;
  }

  // Appel du service avec l'ancien mot de passe
  bool success = await UserUpdateService.updatePassword(
    context: context,
    userId: widget.user.id,
    oldPassword: _oldPasswordController.text,    // ← Ancien mot de passe
    password: _newPasswordController.text,
    confirmation: _confirmPasswordController.text,
  );

  if (success) {
    // Effacer tous les champs
    _oldPasswordController.clear();
    _newPasswordController.clear();
    _confirmPasswordController.clear();
  }
}
```

---

## Avantages de sécurité

### Protection contre les attaques

1. **Protection de session compromise**
   - Si quelqu'un accède à la session de l'utilisateur
   - Il ne peut pas changer le mot de passe sans connaître l'ancien
   - L'utilisateur conserve le contrôle de son compte

2. **Authentification à deux facteurs**
   - L'ancien mot de passe agit comme un deuxième facteur
   - Renforce la sécurité du processus de changement

3. **Détection d'accès non autorisé**
   - Si l'ancien mot de passe est incorrect
   - L'utilisateur sait que son compte a été compromis
   - Il peut prendre des mesures immédiates

4. **Conformité aux bonnes pratiques**
   - Suit les standards de sécurité web
   - Conforme aux recommandations OWASP
   - Protège les données utilisateur

---

## Messages d'erreur

### Erreurs possibles

1. **Champ vide**
   ```
   "Veuillez entrer votre ancien mot de passe"
   ```

2. **Mots de passe ne correspondent pas**
   ```
   "Les mots de passe ne correspondent pas !"
   ```

3. **Nouveau mot de passe trop court**
   ```
   "Le mot de passe doit contenir au moins 8 caractères"
   ```

4. **Ancien mot de passe incorrect (API)**
   ```
   "L'ancien mot de passe est incorrect"
   ```

---

## Tests recommandés

### Scénarios de test

1. **Test de validation**
   - [ ] Tenter de soumettre sans ancien mot de passe
   - [ ] Tenter avec un nouveau mot de passe < 8 caractères
   - [ ] Tenter avec des mots de passe non correspondants

2. **Test de sécurité**
   - [ ] Entrer un ancien mot de passe incorrect
   - [ ] Vérifier que l'API rejette la demande
   - [ ] Vérifier le message d'erreur approprié

3. **Test de succès**
   - [ ] Changer le mot de passe avec toutes les informations correctes
   - [ ] Vérifier que les champs sont vidés après succès
   - [ ] Vérifier le message de succès

4. **Test d'affichage/masquage**
   - [ ] Tester le bouton œil pour l'ancien mot de passe
   - [ ] Tester le bouton œil pour le nouveau mot de passe
   - [ ] Tester le bouton œil pour la confirmation

---

## Compatibilité

### Rétrocompatibilité

Le paramètre `oldPassword` est **optionnel** pour maintenir la compatibilité :

```dart
// Avec ancien mot de passe (recommandé)
await UserUpdateService.updatePassword(
  context: context,
  userId: userId,
  oldPassword: "ancien",
  password: "nouveau",
  confirmation: "nouveau",
);

// Sans ancien mot de passe (déprécié mais fonctionnel)
await UserUpdateService.updatePassword(
  context: context,
  userId: userId,
  password: "nouveau",
  confirmation: "nouveau",
);
```

---

## Documentation mise à jour

### Fichiers modifiés

1. ✅ `lib/services/README_SERVICES.md` - Documentation du service
2. ✅ `lib/examples/serviceUsageExample.dart` - Exemples mis à jour
3. ✅ `lib/views/editAccount/widgets/changePasswordWidget.dart` - Widget modifié
4. ✅ `lib/services/userUpdateService.dart` - Service modifié

---

## Configuration API requise

### Côté serveur

L'API doit être mise à jour pour :

1. **Accepter le champ `old_password`**
   ```php
   $oldPassword = $request->input('old_password');
   $password = $request->input('password');
   $confirmation = $request->input('confirmation');
   ```

2. **Vérifier l'ancien mot de passe**
   ```php
   if (!Hash::check($oldPassword, $user->password)) {
       return response()->json([
           'status' => 'error',
           'message' => 'L\'ancien mot de passe est incorrect'
       ], 400);
   }
   ```

3. **Mettre à jour le mot de passe**
   ```php
   if ($password === $confirmation) {
       $user->password = Hash::make($password);
       $user->save();

       return response()->json([
           'status' => 'success',
           'message' => 'Mot de passe mis à jour avec succès'
       ]);
   }
   ```

---

## Checklist de déploiement

- [x] Widget mis à jour avec champ ancien mot de passe
- [x] Service mis à jour pour envoyer ancien mot de passe
- [x] Documentation mise à jour
- [x] Exemples mis à jour
- [ ] API backend mise à jour pour vérifier l'ancien mot de passe
- [ ] Tests effectués
- [ ] Déploiement en production

---

**Date de modification :** 2025-12-03
**Version :** 2.1.0
**Statut :** ✅ Implémenté côté client - En attente de mise à jour API
**Priorité :** 🔴 Haute (Sécurité)
