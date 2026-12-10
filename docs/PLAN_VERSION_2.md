# Qasida Cayniya — feuille de route version 2.0

## Objectif

Faire évoluer l'application Flutter Android existante en une bibliothèque spirituelle numérique consacrée à la Qasida Cayniya, sans réécrire le projet et sans perdre les ressources déjà intégrées.

## État de départ vérifié

- Dépôt : `djama77/Qasida-Cayniya-`
- Branche de travail : `feat/qasida-spiritual-library`
- Branche stable : `main` (à préserver)
- Framework : Flutter / Dart
- Version déclarée : `1.3.1+5`
- Document embarqué : `qasida.pdf`
- Récitations embarquées : `cayniya cheikh bache parti 1.mp3` et `cayniya cheikh bache parti 2.mp3`
- Fonctions existantes dans le code : lecteur PDF, mémorisation de la page, favoris par page et lecture des deux pistes audio.

Les ressources PDF et MP3 sont déclarées dans `pubspec.yaml`. Elles doivent être conservées et testées dans l'APK final.

## Principes non négociables

1. Ne pas modifier directement `main`.
2. Ne supprimer, remplacer ou recomprimer aucun fichier source PDF/MP3 sans validation.
3. Ne pas inventer de traduction, de texte arabe, d'attribution, de hadith ou de référence religieuse.
4. Distinguer clairement le texte original, la traduction, la translittération et le commentaire.
5. Pour chaque contenu éditorial ajouté, conserver la source, l'auteur/traducteur si connu et le statut de vérification.
6. Les contenus embarqués doivent rester consultables sans connexion.
7. Aucune API payante ne doit être nécessaire au fonctionnement principal.
8. Toute évolution doit être testée avant proposition de fusion.

## Modules fonctionnels visés

### A. Accueil et navigation
- Accès direct à Lire, Écouter, Traduction, Explication, Favoris et Bibliothèque.
- Affichage de la progression de lecture.
- Interface lisible en arabe et en français.

### B. Lecture
- Préserver le lecteur PDF actuel, le zoom et la navigation.
- Conserver la dernière page consultée.
- Conserver les favoris par page.
- Prévoir à terme une lecture structurée vers par vers, seulement après validation du corpus arabe.

### C. Audio
- Préserver les deux enregistrements de Cheikh Bache.
- Ajouter durée, position, barre de progression et commandes de navigation.
- Étudier la lecture en arrière-plan et les commandes de notification/écran verrouillé.
- Enregistrer la position audio si la solution technique le permet de façon fiable.
- Tester interruption, reprise, changement de piste et fermeture de l'application.

### D. Texte arabe et traduction française
- Associer chaque vers à un identifiant stable.
- Stocker séparément le texte arabe vocalisé et la traduction française.
- Afficher les deux langues ensemble ou séparément.
- Ne publier aucun texte reconstitué automatiquement sans contrôle humain.
- Documenter l'origine et le statut de validation de chaque traduction.

### E. Explications et références
- Commentaire linguistique et spirituel clairement distingué du texte de la Qasida.
- Références coraniques et prophétiques uniquement si elles sont exactes et vérifiées.
- Afficher les références et leurs sources ; signaler explicitement les éléments non vérifiés.
- Ne pas présenter une interprétation comme un consensus religieux.

### F. Recherche et bibliothèque
- Recherche locale dans les contenus textuels validés.
- Favoris par vers et par page.
- Historique et reprise de lecture.
- Architecture extensible à d'autres Qasidas, sans importer de contenu protégé sans autorisation.

## Architecture cible indicative

```text
lib/
  app/
    app.dart
    theme.dart
  screens/
    home_screen.dart
    reader_screen.dart
    audio_screen.dart
    translation_screen.dart
    explanation_screen.dart
    library_screen.dart
  services/
    audio_service.dart
    pdf_service.dart
    progress_service.dart
    search_service.dart
  models/
    verse.dart
    qasida.dart
  data/
    cayniya_ar.json
    cayniya_fr.json
```

Cette architecture est une cible progressive, pas une obligation de déplacer tout le code en une seule opération. Chaque extraction devra préserver le comportement existant et être accompagnée de tests.

## Modèle éditorial minimal proposé

Un vers pourra comporter :
- `id` : identifiant stable ;
- `arabic` : texte arabe original vocalisé ;
- `french` : traduction française validée ;
- `transliteration` : facultative ;
- `explanation` : commentaire facultatif ;
- `sources` : références documentaires ;
- `verification_status` : brouillon, à vérifier ou validé.

Aucun vers ne sera ajouté sur la seule base d'une génération automatique.

## Phasage

| Phase | Livrable | Critère d'acceptation |
|---|---|---|
| 0 | Sauvegarde et branche de travail | `main` inchangée, branche dédiée créée |
| 1 | Fiabilisation CI et audit | analyse Dart bloquante, APK construit |
| 2 | Accueil et navigation | accès aux fonctions existantes sans régression |
| 3 | Audio amélioré | progression, reprise et tests des deux pistes |
| 4 | Corpus arabe/français | contenu sourcé et validé vers par vers |
| 5 | Explications et recherche | références vérifiables, recherche hors ligne |
| 6 | Bibliothèque étendue | ajout contrôlé d'autres Qasidas |
| 7 | Livraison Android | tests sur appareils et APK release vérifié |

## Contrôles avant fusion

- `flutter pub get`
- `flutter analyze` sans erreur
- `flutter test` dès que les tests automatisés sont ajoutés
- `flutter build apk --release`
- Vérification manuelle du PDF, des favoris, de la reprise de page et des deux MP3
- Vérification hors connexion
- Vérification des droits d'utilisation des contenus ajoutés

## État de cette première intervention

La branche `feat/qasida-spiritual-library` est créée depuis `main`. Cette feuille de route constitue le premier livrable de cadrage. La refonte des écrans et les changements fonctionnels restent à réaliser et à tester dans les phases suivantes.
