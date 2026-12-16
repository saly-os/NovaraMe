<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0D9488&height=180&section=header&text=NovaraMe&fontSize=48&fontColor=FFFFFF&fontAlignY=38&desc=Smart%20Academic%20Planner&descSize=18&descAlignY=65" width="100%"/>

### ✦ Organiser son temps, trouver son équilibre ✦

![Status](https://img.shields.io/badge/Statut-Prototype-A78BFA?style=flat-square)
![Version](https://img.shields.io/badge/Version-0.0.0-14B8A6?style=flat-square)

![React](https://img.shields.io/badge/React-0D9488?style=for-the-badge&logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-A78BFA?style=for-the-badge&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-FB7185?style=for-the-badge&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-0D9488?style=for-the-badge&logo=tailwindcss&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini_AI-A78BFA?style=for-the-badge&logo=googlegemini&logoColor=white)

</div>

## ✦ Présentation

NovaraMe est un prototype d'application web de planification
académique et personnelle assistée par intelligence artificielle.

Le projet vise à faciliter l'organisation du quotidien des
étudiants en tenant compte de leurs obligations, de leurs
priorités, de leurs échéances et de leur rythme de vie.

L'objectif est de proposer une expérience de planification
personnalisée, intuitive et visuellement agréable, favorisant
un meilleur équilibre entre études et vie personnelle.

## ✦ Fonctionnalités

| Fonctionnalité | Description |
| --- | --- |
| Configuration personnalisée | Définition des horaires de sommeil et de la semaine à planifier |
| Engagements fixes | Prise en compte des cours et obligations récurrentes |
| Organisation académique | Gestion des matières, priorités et objectifs horaires |
| Gestion des échéances | Saisie des devoirs, projets et dates limites |
| Organisation personnelle | Intégration des tâches et obligations quotidiennes |
| Planification intelligente | Génération d'un planning hebdomadaire via Gemini |
| Vue calendrier | Visualisation des activités planifiées |
| Tableau de bord | Synthèse des indicateurs de planification |

## ✦ Principes de planification

La génération du planning repose sur plusieurs contraintes :

- Respect des horaires de sommeil.
- Priorisation des échéances et des tâches importantes.
- Répartition des sessions de travail.
- Intégration de pauses régulières.
- Équilibre entre obligations académiques et personnelles.

## ✦ Environnement technique

| Technologie | Utilisation |
| --- | --- |
| React | Interface utilisateur et composants |
| TypeScript | Typage et structuration du code |
| Vite | Environnement de développement |
| Tailwind CSS | Mise en forme et identité visuelle |
| Lucide React | Bibliothèque d'icônes |
| Recharts | Visualisation des données |
| Google Gemini | Génération intelligente des plannings |

## ✦ Architecture

```text
NovaraMe/
├── app/
├── components/
│   ├── InputForm.tsx
│   ├── ScheduleView.tsx
│   └── Dashboard.tsx
├── services/
│   └── geminiService.ts
├── App.tsx
├── index.tsx
├── index.html
├── types.ts
├── package.json
└── vite.config.ts
```

L'application adopte une organisation modulaire séparant
les composants d'interface, les modèles de données et
le service de génération intelligente.

## ✦ Installation locale

### Prérequis

- Node.js
- npm
- Git

### Installation

```bash
git clone https://github.com/saly-os/NovaraMe.git
cd NovaraMe
npm install
npm run dev
```

L'interface peut être consultée sans clé API Gemini.

La génération intelligente nécessite toutefois une
configuration supplémentaire du service Gemini.

## ✦ État du projet

NovaraMe est actuellement un prototype en développement.

- [x] Structure de l'application React et TypeScript
- [x] Interface de configuration en plusieurs étapes
- [x] Modèles de données
- [x] Affichage de l'interface sans clé API
- [ ] Validation complète du parcours utilisateur
- [ ] Tests de génération des plannings
- [ ] Sécurisation des appels à l'API côté serveur
- [ ] Persistance des données utilisateur
- [ ] Tests automatisés
- [ ] Déploiement public

**Note de sécurité :** la configuration actuelle de Gemini
est destinée au prototypage. Une architecture côté serveur
est nécessaire avant tout déploiement public utilisant
une clé API privée.

## ✦ Contexte de développement

Ce projet a été initialement prototypé avec l'assistance
de Google AI Studio, puis repris dans un environnement
de développement local pour sa maintenance et son évolution.

Il s'inscrit dans une démarche d'apprentissage du
développement web, de la conception logicielle et de
l'intégration de services d'intelligence artificielle.

## ✦ Auteure

**Sokhna Salimata Ogo Seck**

Étudiante en Génie Logiciel et Systèmes d'Information  
École Supérieure Polytechnique de Dakar

[Profil GitHub](https://github.com/saly-os)

---

<div align="center">

*Make time for what matters.*

<img src="https://capsule-render.vercel.app/api?type=waving&color=0D9488&height=100&section=footer" width="100%"/>

</div>
