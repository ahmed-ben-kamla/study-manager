# Study Manager 📚

Application mobile pour organiser ses études : matières, tâches, planning et suivi de la régularité.
Réalisée en **React Native** avec **Firebase** dans le cadre du module de développement mobile (ISIMA).

## Fonctionnalités

- **Authentification Firebase** : inscription, connexion, mot de passe oublié
- **Onboarding** au premier lancement
- **Accueil** : salutation, échéances à venir, calendrier avec les jours qui ont des tâches
- **Matières** : ajout, modification et suppression (nom, couleur, icône), contrôle des doublons
- **Tâches** : ajout avec matière et date limite (date picker), marquer comme faite
- **Planning** : tâches regroupées par date, en temps réel (Firestore `onSnapshot`)
- **Série (streak)** : nombre de jours de suite avec au moins une tâche terminée, et paliers (milestones)
- **Paramètres** : nom affiché, changement de mot de passe, **mode sombre / clair**
- Pages Conditions d'utilisation et Politique de confidentialité

## Technologies

| Rôle | Outil |
|---|---|
| Framework | React Native 0.84 (CLI) |
| Navigation | React Navigation (native-stack + bottom-tabs) |
| Backend | Firebase Authentication + Cloud Firestore |
| Thème | Context API (`ThemeContext.js`) |
| Icônes | react-native-svg |
| Dates | @react-native-community/datetimepicker |

## Structure

```
App.tsx                 # navigation : écrans d'auth / onglets principaux
firebaseConfig.js       # initialisation Firebase (auth + db)
ThemeContext.js         # couleurs mode clair / sombre
components/
└── DatePickerModal.js
screens/
├── WelcomeScreen.js  LoginScreen.js  RegisterScreen.js  ForgotPasswordScreen.js
├── OnboardingScreen.js
├── HomeScreen.js  SubjectsScreen.js  TasksScreen.js  PlanningScreen.js
├── SettingsScreen.js
└── TermsScreen.js  PrivacyPolicyScreen.js
utils/
└── streak.js           # série de jours, paramètres et onboarding (Firestore)
```

## Lancer le projet (Android)

```bash
npm install
npm start          # démarre Metro
npm run android    # dans un 2e terminal, avec un émulateur ou un téléphone branché
```

## Auteur

Ahmed Ben Kamla — étudiant en L3 Génie Logiciel et Systèmes d'Information, ISIMA (Mahdia)
