#  Good Food – Application de commande de nourriture en ligne

**Good Food** est une application mobile multiplateforme développée avec **.NET MAUI** qui permet aux utilisateurs de **commander leurs repas en ligne facilement et rapidement**.  
Elle offre une expérience moderne pour parcourir les menus, sélectionner des plats, passer commande et suivre l’état des commandes.

---

##  Présentation de l’application

L’application permet aux utilisateurs de :

- Parcourir les menus de différents restaurants
- Rechercher des plats par catégorie
- Consulter les détails des plats (prix, description, images)
- Ajouter des plats au panier
- Passer des commandes en ligne
- Suivre l’état de leurs commandes

---

## Fonctionnalités principales

###  Page d’accueil
- Barre de recherche pour trouver un plat ou un restaurant
- Mise en avant des plats populaires et des promotions
- Catégories de repas (Plats principaux, Fast food, Salades, Fruits, Desserts)
- Navigation fluide entre les différentes sections

###  Onboarding
- Écran d’introduction pour les nouveaux utilisateurs
- Présentation des principales fonctionnalités
- Affichage uniquement lors de la première utilisation

###  Détails des plats
- Images du plat
- Description détaillée
- Prix
- Options ou accompagnements (si disponibles)
- Bouton d’ajout au panier

###  Catégories
- Classement des plats par catégorie
- Liste des plats disponibles dans chaque catégorie
- Accès rapide aux détails d’un plat

###  Exploration
- Recherche de plats par mot-clé
- Filtrage par catégorie
- Consultation de l’ensemble des plats proposés

###  Panier et commande
- Ajout et suppression de plats
- Modification des quantités
- Calcul automatique du montant total
- Validation et confirmation de la commande

### ℹ À propos
- Informations sur l’application
- Contact et support
- Mentions légales

---

##  Captures d’écran

### Page de chargement
<img src="docs/screenshots/Launch.jpg" width="300" alt="Page d'accueil Good Food">
<img src="docs/screenshots/ONBOARDIN.jpg" width="300" alt="Page d'accueil Good Food">

### Page de connexion
<img src="docs/screenshots/SIGN IN.jpg" width="300" alt="Page d'accueil Good Food">
<img src="docs/screenshots/SIGN UP.jpg" width="300" alt="Page d'accueil Good Food">

### Page d’accueil
<img src="docs/screenshots/Home.jpg" width="300" alt="Page d'accueil Good Food">

### Catalogue des plats
<img src="docs/screenshots/What_we_offer.jpg" width="300" alt="Catalogue des plats">

### Détails d’un plat
<img src="docs/screenshots/Chicken burger.jpg" width="300" alt="Détails d’un plat">

### Panier
<img src="docs/screenshots/Cart.jpg" width="300" alt="Panier de commande">

### Page recherche
<img src="docs/screenshots/search.jpg" width="300" alt="Suivi de commande">

### Notification
<img src="docs/screenshots/Notification.jpg" width="300" alt="Suivi de commande">

---

## 🛠️ Technologies utilisées

- **.NET MAUI** – Développement multiplateforme
- **C#** – Langage de programmation
- **XAML** – Interface utilisateur
- **MVVM** – Architecture Model-View-ViewModel
- **Dependency Injection** – Gestion des dépendances

---

##  Structure du projet
```
GoodFood/
├── Models/                         # Modèles de données
│   ├── FoodItem.cs                 # Plat / repas
│   ├── Category.cs                 # Catégories (Fast-food, Africain, Dessert…)
│   ├── Restaurant.cs               # Restaurants partenaires
│   ├── CartItem.cs                 # Articles du panier
│   ├── Order.cs                    # Commandes
│   ├── User.cs                     # Utilisateur
│   └── OnboardingItem.cs           # Écrans d’introduction
│
├── ViewModels/                     # ViewModels (MVVM)
│   ├── BaseViewModel.cs
│   ├── HomeViewModel.cs             # Accueil (plats populaires, promos)
│   ├── FoodDetailViewModel.cs       # Détails d’un plat
│   ├── CategoryViewModel.cs         # Liste par catégorie
│   ├── RestaurantViewModel.cs       # Restaurants
│   ├── CartViewModel.cs             # Panier
│   ├── OrderViewModel.cs            # Commandes
│   ├── ProfileViewModel.cs          # Profil utilisateur
│   ├── OnboardingViewModel.cs
│   └── SplashViewModel.cs
│
├── Views/                          # Pages XAML
│   ├── HomePage.xaml
│   ├── FoodDetailPage.xaml
│   ├── CategoryPage.xaml
│   ├── RestaurantPage.xaml
│   ├── CartPage.xaml
│   ├── OrderPage.xaml
│   ├── ProfilePage.xaml
│   ├── OnboardingPage.xaml
│   └── SplashPage.xaml
│
├── Services/                       # Services métier
│   ├── INavigationService.cs
│   ├── NavigationService.cs
│   ├── IStorageService.cs           # Stockage local
│   ├── StorageService.cs
│   ├── IFoodService.cs              # Gestion des plats
│   ├── FoodService.cs
│   ├── IOrderService.cs             # Gestion des commandes
│   └── OrderService.cs
│
├── Resources/                      # Ressources globales
│   ├── Images/                      # Images des plats, logos
│   ├── Fonts/                       # Polices
│   └── Styles/                      # Styles XAML
│
├── Platforms/                      # Code spécifique aux plateformes
│   ├── Android/
│   ├── iOS/
│   ├── MacCatalyst/
│   └── Windows/
│
└── README.md                       # Documentation du projet


## Prérequis

- .NET 10.0 SDK ou supérieur
- Visual Studio 2022 (17.8 ou supérieur) avec la charge de travail .NET MAUI
- Ou Visual Studio Code avec les extensions C# et .NET MAUI
- Pour Android : Android SDK
- Pour iOS : Xcode (sur macOS uniquement)
- Pour Windows : Windows 10/11 SDK

## Installation

1. Cloner le dépôt :
```bash
git clone <url-du-repo>
cd maui/TP
```

2. Restaurer les packages NuGet :
```bash
dotnet restore
```

3. Construire le projet :
```bash
dotnet build
```

## Exécution

### Android
```bash
dotnet build -t:Run -f net10.0-android
```

### iOS (macOS uniquement)
```bash
dotnet build -t:Run -f net10.0-ios
```

### Mac Catalyst (macOS uniquement)
```bash
dotnet build -t:Run -f net10.0-maccatalyst
```

### Windows
```bash
dotnet build -t:Run -f net10.0-windows10.0.19041.0
```

## Architecture

L'application suit le pattern **MVVM (Model-View-ViewModel)** :

- **Models** : Représentent les données de l'application
- **Views** : Interface utilisateur définie en XAML
- **ViewModels** : Logique métier et état de l'interface
- **Services** : Services réutilisables (navigation, stockage, données)

### Services principaux

- **NavigationService** : Gère la navigation entre les pages
- **StorageService** : Gère le stockage local (préférences utilisateur)
- **ProcedureService** : Fournit les données des procédures administratives

## Fonctionnalités techniques

- Navigation avec Shell
- Stockage local des préférences utilisateur
- Architecture modulaire et extensible
- Interface utilisateur responsive
- Support multi-plateforme (Android, iOS, macOS, Windows)

## Contribution

Les contributions sont les bienvenues. Pour contribuer :

1. Fork le projet
2. Créer une branche pour votre fonctionnalité (`git checkout -b feature/AmazingFeature`)
3. Commit vos changements (`git commit -m 'Add some AmazingFeature'`)
4. Push vers la branche (`git push origin feature/AmazingFeature`)
5. Ouvrir une Pull Request

## Avertissement

Cette application est un guide informatif et ne remplace pas les conseils juridiques ou administratifs officiels. Les informations peuvent changer et doivent être vérifiées auprès des autorités compétentes.

## Contact

Pour toute question ou suggestion :
- Email : ndongmbende@gmail.com
- Téléphone : +237 656 586 188

## Auteur

**Ndong Mbende**

Développé dans le cadre d'un projet académique.

---



