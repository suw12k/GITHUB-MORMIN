# 🎓 GitHub Pédagogique

> Support de cours progressif et participatif pour apprendre GitHub et le déploiement web.

## 📖 Description

**GitHub Pédagogique** est un site web interactif conçu pour les élèves de Bac Pro CIEL, BTS CIEL et BTS SIO de La Salle Saint-Nicolas. Il accompagne pas à pas la découverte et la maîtrise de GitHub à travers :

- 📚 **Cours progressif** — Un parcours structuré adapté à tous les niveaux
- ✍️ **Exercices pratiques** — Des exercices intégrés pour mettre en pratique
- ✅ **QCM final** — 20 questions pour valider les connaissances
- 💾 **Sauvegarde automatique** — Les réponses sont enregistrées dans le navigateur

## 🚀 Lien Netlify (site en ligne)

👉 [Voir le site déployé sur Netlify](https://github-mormin.netlify.app)

## 🛠️ Technologies utilisées

| Technologie | Rôle |
|---|---|
| [Astro](https://astro.build/) | Framework web statique |
| [TailwindCSS](https://tailwindcss.com/) | Framework CSS utilitaire |
| [Netlify](https://www.netlify.com/) | Hébergement et déploiement automatique |
| Git / GitHub | Gestion de version et dépôt distant |

## 📦 Installation locale

```bash
# Cloner le dépôt
git clone https://github.com/suw12k/GITHUB-MORMIN.git

# Aller dans le dossier
cd GITHUB-MORMIN

# Installer les dépendances
npm install

# Lancer le serveur de développement
npm run dev
```

Le site sera accessible sur [http://localhost:4321](http://localhost:4321).

## 🏗️ Structure du projet

```
src/
├── pages/
│   ├── index.astro      # Page d'accueil
│   ├── cours.astro      # Cours progressif
│   ├── exercices.astro  # Exercices pratiques
│   └── qcm.astro        # QCM final
├── layouts/             # Mise en page globale
└── styles/              # Styles CSS globaux
```

## 👨‍🎓 Auteur

**Chomel Laszlo** — Bac Pro CIEL, La Salle Saint-Nicolas