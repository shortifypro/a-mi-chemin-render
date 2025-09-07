# Guide de Déploiement - A mi chemin

## ✅ Checklist avant déploiement

### 1. Configuration obligatoire

- [ ] Remplacer `[PHONE_NUMBER]` par le vrai numéro (format international recommandé : +41...)
- [ ] Remplacer `[EMAIL]` par l'adresse email réelle
- [ ] Vérifier le domaine dans `index.html` et `SEOHead.jsx`
- [ ] Tester tous les liens de contact (WhatsApp, téléphone, email)

### 2. Fichiers à vérifier

**Fichiers contenant des placeholders :**
- `src/components/common/WhatsAppFloat.jsx`
- `src/components/layout/Header.jsx`
- `src/components/layout/Footer.jsx`
- `src/components/pages/HomePage.jsx`
- `src/components/pages/ContactPage.jsx`
- `src/components/pages/ServicesPage.jsx`
- `src/components/pages/PricingPage.jsx`
- `index.html` (JSON-LD)

### 3. Tests finaux

- [ ] Navigation entre toutes les pages
- [ ] Changement de langue FR/EN
- [ ] Formulaire de contact
- [ ] Boutons WhatsApp/téléphone/email
- [ ] Responsive design (mobile/tablette/desktop)
- [ ] Performance (build optimisé)

## 🚀 Options de déploiement

### Option A : Hébergement Web Suisse (Recommandé)

**Hébergeurs suisses recommandés :**
- Infomaniak
- Hostpoint
- cyon.ch

**Étapes :**
1. Commandez l'hébergement avec le domaine `a-mi-chemin-therapie.ch`
2. Buildez le projet : `npm run build`
3. Uploadez le contenu du dossier `dist/` via FTP/SFTP
4. Configurez les redirections si nécessaire

### Option B : Netlify (Simple et gratuit)

1. Créez un compte sur [netlify.com](https://netlify.com)
2. Glissez-déposez le dossier `dist/` sur Netlify
3. Configurez le domaine personnalisé
4. Activez HTTPS automatique

### Option C : Vercel

1. Créez un compte sur [vercel.com](https://vercel.com)
2. Importez le projet depuis Git ou uploadez les fichiers
3. Configuration automatique pour React
4. Configurez le domaine personnalisé

## ⚙️ Configuration serveur

### Apache (.htaccess)

Créez un fichier `.htaccess` dans le dossier `dist/` :

```apache
# Redirection pour SPA
RewriteEngine On
RewriteBase /
RewriteRule ^index\.html$ - [L]
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule . /index.html [L]

# Compression
<IfModule mod_deflate.c>
    AddOutputFilterByType DEFLATE text/plain
    AddOutputFilterByType DEFLATE text/html
    AddOutputFilterByType DEFLATE text/xml
    AddOutputFilterByType DEFLATE text/css
    AddOutputFilterByType DEFLATE application/xml
    AddOutputFilterByType DEFLATE application/xhtml+xml
    AddOutputFilterByType DEFLATE application/rss+xml
    AddOutputFilterByType DEFLATE application/javascript
    AddOutputFilterByType DEFLATE application/x-javascript
</IfModule>

# Cache
<IfModule mod_expires.c>
    ExpiresActive on
    ExpiresByType text/css "access plus 1 year"
    ExpiresByType application/javascript "access plus 1 year"
    ExpiresByType image/png "access plus 1 year"
    ExpiresByType image/jpg "access plus 1 year"
    ExpiresByType image/jpeg "access plus 1 year"
</IfModule>
```

### Nginx

Configuration pour Nginx :

```nginx
server {
    listen 80;
    server_name a-mi-chemin-therapie.ch www.a-mi-chemin-therapie.ch;
    root /var/www/a-mi-chemin-site;
    index index.html;

    # Gestion SPA
    location / {
        try_files $uri $uri/ /index.html;
    }

    # Cache statique
    location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }

    # Compression
    gzip on;
    gzip_types text/plain text/css application/json application/javascript text/xml application/xml application/xml+rss text/javascript;
}
```

## 🔧 Configuration DNS

### Enregistrements DNS requis

```
Type    Nom                          Valeur
A       a-mi-chemin-therapie.ch      [IP_SERVEUR]
CNAME   www                          a-mi-chemin-therapie.ch
```

### Redirection www vers non-www (optionnel)

Configurez une redirection 301 de `www.a-mi-chemin-therapie.ch` vers `a-mi-chemin-therapie.ch`

## 📊 Monitoring et Analytics

### Google Analytics (optionnel)

Ajoutez le code de suivi dans `index.html` avant `</head>` :

```html
<!-- Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=GA_MEASUREMENT_ID"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'GA_MEASUREMENT_ID');
</script>
```

### Google Search Console

1. Ajoutez le site dans Google Search Console
2. Soumettez le sitemap (généré automatiquement par le SEO)
3. Vérifiez l'indexation des pages

## 🛡️ Sécurité

### HTTPS

- Activez HTTPS (Let's Encrypt gratuit)
- Forcez la redirection HTTP → HTTPS
- Configurez HSTS si possible

### Headers de sécurité

Ajoutez ces headers pour améliorer la sécurité :

```
X-Frame-Options: DENY
X-Content-Type-Options: nosniff
X-XSS-Protection: 1; mode=block
Referrer-Policy: strict-origin-when-cross-origin
```

## 📈 Performance

### Optimisations appliquées

- ✅ Images optimisées (WebP/JPEG)
- ✅ CSS et JS minifiés
- ✅ Lazy loading des images
- ✅ Fonts préchargées
- ✅ Bundle splitting automatique

### Tests de performance

Testez avec :
- [PageSpeed Insights](https://pagespeed.web.dev/)
- [GTmetrix](https://gtmetrix.com/)
- [WebPageTest](https://www.webpagetest.org/)

## 🎯 SEO Post-déploiement

### Actions recommandées

1. **Google My Business** : Créez une fiche pour "A mi chemin" à Lutry
2. **Annuaires locaux** : Inscrivez-vous dans les annuaires suisses
3. **Réseaux sociaux** : Créez les profils Facebook/Instagram
4. **Backlinks** : Demandez des liens depuis des sites de thérapie/bien-être

### Suivi SEO

- Installez Google Search Console
- Surveillez les positions sur les mots-clés cibles
- Analysez le trafic avec Google Analytics

## 📞 Support technique

### En cas de problème

1. Vérifiez les logs du serveur
2. Testez en mode incognito
3. Vérifiez la console développeur du navigateur
4. Contactez le support de votre hébergeur

### Maintenance

- Mettez à jour les dépendances régulièrement
- Sauvegardez le site avant toute modification
- Surveillez les performances et la sécurité

---

**🎉 Félicitations ! Votre site "A mi chemin" est prêt pour le déploiement !**

