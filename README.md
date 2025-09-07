# A mi chemin - Site Vitrine Bilingue

Site vitrine professionnel pour "A mi chemin", spécialisé en thérapie énergétique et conseils juridiques à Lutry, Suisse.

## 🌟 Caractéristiques

- **Bilingue** : Français et Anglais avec changement dynamique
- **Design spirituel** : Palette indigo/violet, typographie moderne
- **Responsive** : Optimisé pour mobile, tablette et desktop
- **SEO optimisé** : Métadonnées, JSON-LD, hreflang
- **Accessibilité** : Conforme aux standards WCAG
- **Performance** : Build optimisé avec Vite

## 🛠 Technologies

- **Framework** : React 18 avec Vite
- **Styling** : Tailwind CSS + CSS personnalisé
- **Composants** : shadcn/ui
- **Icônes** : Lucide React
- **Typographie** : Inter + Manrope (Google Fonts)

## 📁 Structure du projet

```
src/
├── components/
│   ├── layout/          # Header, Footer
│   ├── pages/           # Pages principales
│   ├── common/          # Composants réutilisables
│   └── ui/              # Composants UI (shadcn)
├── hooks/               # Hooks React personnalisés
├── data/                # Contenu bilingue
├── assets/              # Images et assets
└── App.css              # Styles globaux
```

## 🚀 Installation et développement

### Prérequis
- Node.js 18+
- npm ou pnpm

### Installation
```bash
cd a-mi-chemin-site
npm install
```

### Développement
```bash
npm run dev
```
Le site sera accessible sur `http://localhost:5173`

### Build de production
```bash
npm run build
```
Les fichiers optimisés seront dans le dossier `dist/`

## 📝 Configuration requise

### 1. Remplacer les placeholders

Avant la mise en ligne, remplacez dans tous les fichiers :
- `[PHONE_NUMBER]` par le vrai numéro de téléphone
- `[EMAIL]` par l'adresse email réelle

### 2. Domaine et hébergement

Le site est conçu pour le domaine `a-mi-chemin-therapie.ch`. 
Mettez à jour les URLs dans :
- `index.html` (Open Graph, JSON-LD)
- `src/components/common/SEOHead.jsx`

### 3. Assets personnalisés

Les images générées sont prêtes à l'emploi :
- `src/assets/logo.png` - Logo avec éléments spirituels
- `src/assets/hero-image.jpg` - Image hero avec femme en méditation

Pour remplacer par vos propres images :
1. Gardez les mêmes noms de fichiers
2. Respectez les formats (PNG pour logo, JPG pour hero)
3. Optimisez les images pour le web

## 🎨 Personnalisation

### Couleurs spirituelles
Les couleurs principales sont définies dans `src/App.css` :
- Indigo spirituel : `#4c1d95`
- Violet spirituel : `#7c3aed`
- Violet clair : `#a855f7`

### Contenu bilingue
Tout le contenu est centralisé dans `src/data/content.js` pour faciliter les modifications.

## 📱 Fonctionnalités

### Navigation
- Header sticky avec logo
- Menu responsive (mobile/desktop)
- Sélecteur de langue FR/EN

### Pages
1. **Accueil** - Hero, services, témoignages
2. **Présentation** - Approche unique, valeurs
3. **Soins** - Services détaillés avec icônes
4. **Tarifs** - Grille de prix, FAQ
5. **Contact** - Formulaire, coordonnées, horaires

### Interactions
- Bouton WhatsApp flottant
- Liens click-to-call et mailto
- Formulaire de contact avec validation
- Animations douces et transitions

## 🔍 SEO et Accessibilité

### SEO
- Métadonnées dynamiques par page/langue
- JSON-LD pour le référencement local
- Balises hreflang pour le multilingue
- Open Graph et Twitter Cards

### Accessibilité
- Contrastes conformes WCAG AA
- Navigation au clavier
- Textes alternatifs pour images
- Focus visible sur tous les éléments interactifs

## 🚀 Déploiement

### Option 1 : Hébergement statique
1. Buildez le projet : `npm run build`
2. Uploadez le contenu du dossier `dist/` sur votre hébergeur
3. Configurez le domaine `a-mi-chemin-therapie.ch`

### Option 2 : Netlify/Vercel
1. Connectez votre repository Git
2. Configuration build : `npm run build`
3. Dossier de publication : `dist`

### Option 3 : Serveur traditionnel
1. Uploadez les fichiers du dossier `dist/`
2. Configurez Apache/Nginx pour servir les fichiers statiques
3. Activez la compression gzip

## 📞 Support

Pour toute question technique ou modification :
- Vérifiez d'abord la documentation React/Vite
- Les composants UI utilisent shadcn/ui
- Le styling utilise Tailwind CSS

## 📄 Licence

Site développé spécifiquement pour "A mi chemin" - Tous droits réservés.

---

**Note importante** : N'oubliez pas de remplacer les placeholders `[PHONE_NUMBER]` et `[EMAIL]` avant la mise en ligne !

