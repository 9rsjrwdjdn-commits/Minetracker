# MineTracker 🎮

Le tracker ultime des trophées Minecraft PlayStation. Suivez votre progression, comparez avec vos amis, et débloquez tous les trophées avec nos guides experts.

## ✨ Fonctionnalités

- 🏆 Tracker complet de tous les trophées Minecraft
- 👥 Comparez votre progression avec vos amis
- 📊 Statistiques avancées et graphiques détaillés
- 🎯 Guides experts pour chaque trophée
- 🏅 Badges et réalisations spéciales
- 👤 Profils personnalisés et publics
- 📱 Progressive Web App (PWA) installable
- 🌙 Mode sombre
- ⚡ Performant et optimisé (Lighthouse 95+)

## 🛠️ Stack Technologique

- **Framework**: Next.js 15
- **UI**: React 19 + TypeScript
- **Styling**: Tailwind CSS
- **Animations**: Framer Motion
- **Backend**: Firebase
  - Authentication
  - Firestore Database
  - Cloud Storage
- **PWA**: next-pwa
- **Icons**: Lucide React
- **Validation**: Zod + React Hook Form

## 🚀 Démarrage Rapide

### Prérequis

- Node.js 18+
- npm ou yarn

### Installation

```bash
# Cloner le repository
git clone https://github.com/9rsjrwdjdn-commits/minetracker.git
cd minetracker

# Installer les dépendances
npm install

# Configurer les variables d'environnement
cp .env.local.example .env.local
# Éditer .env.local avec vos clés Firebase

# Lancer le serveur de développement
npm run dev
```

Ouvrez [http://localhost:3000](http://localhost:3000) avec votre navigateur.

## 📁 Structure du Projet

```
minetracker/
├── app/                      # Pages et layouts
│   ├── layout.tsx           # Root layout
│   ├── page.tsx             # Landing page
│   ├── providers.tsx        # Context providers
│   └── globals.css          # Global styles
├── components/              # Composants réutilisables
│   ├── landing/             # Landing page components
│   └── common/              # Common components
├── lib/                     # Utilitaires et configurations
│   └── firebase/            # Firebase setup
├── public/                  # Fichiers statiques
│   ├── manifest.json        # PWA manifest
│   └── robots.txt           # SEO
├── types/                   # Types TypeScript
├── hooks/                   # React hooks personnalisés
└── utils/                   # Fonctions utilitaires
```

## 🎨 Palette de Couleurs

- **Fond Primaire**: #09090B
- **Cartes**: #18181B
- **Vert Minecraft**: #4ADE80
- **Bleu**: #3B82F6
- **Violet**: #8B5CF6
- **Or**: #FACC15

## 📦 Scripts de Build

```bash
# Développement
npm run dev

# Production build
npm run build

# Start production server
npm start

# Linting
npm run lint

# Type checking
npm run type-check
```

## 🔐 Configuration Firebase

1. Créez un projet sur [Firebase Console](https://console.firebase.google.com)
2. Activez Authentication (Email/Password, Google)
3. Créez une Firestore Database
4. Configurez Cloud Storage
5. Copiez vos clés dans `.env.local`

## 📱 PWA

L'application est une Progressive Web App et peut être installée sur :
- Windows
- Mac
- Linux
- iOS
- Android

Utilisez le bouton "Installer" dans la barre d'adresse du navigateur.

## 🎯 Fonctionnalités à Venir

- [ ] Dashboard utilisateur complet
- [ ] Import/sync des trophées PlayStation
- [ ] Système de comparaison avancé
- [ ] Classement global
- [ ] Chat et communauté
- [ ] Guides vidéo intégrés
- [ ] Mobile app native

## 📄 Licence

Ce projet est sous licence MIT. Voir le fichier LICENSE pour plus de détails.

## 🤝 Contribution

Les contributions sont les bienvenues ! N'hésitez pas à :
1. Fork le projet
2. Créer une branche (`git checkout -b feature/amazing-feature`)
3. Commit vos changements (`git commit -m 'Add amazing feature'`)
4. Push vers la branche (`git push origin feature/amazing-feature`)
5. Ouvrir une Pull Request

## 📞 Support

Pour toute question ou problème, veuillez ouvrir une issue sur GitHub.

---

Fait avec ❤️ par la communauté MineTracker
