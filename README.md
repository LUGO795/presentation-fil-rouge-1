<div align="center">

# Budget Plus · Projet fil rouge n° 1

**Concevoir une application web de budget personnel, accessible, responsive et 100 % hors ligne.**
Ce projet sert, à lui seul, de cours complet de HTML5, de CSS3 et de JavaScript interactif.

![HTML5](https://img.shields.io/badge/HTML5-sémantique-e34f26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-thèmes_clair_%26_sombre-1572b6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-sans_framework-f7df1e?style=for-the-badge&logo=javascript&logoColor=black)
![Accessibilité](https://img.shields.io/badge/Accessibilité-A−%2FA%2B_jusqu'à_135_%25-b8923a?style=for-the-badge)

**[Voir la page en ligne](https://lugo795.github.io/budget-plus-fil-rouge-1/)**

*MODE 83 · Draguignan · Titre professionnel DWWM (RNCP 37674), partie front-end*

</div>

---

## Aperçu

<table>
  <tr>
    <th>Mode clair</th>
    <th>Mode sombre</th>
  </tr>
  <tr>
    <td><img src="images/couverture-clair.webp" alt="Couverture de la page Budget Plus en mode clair : titre, quatre cartes de présentation et barres dorées du planning de 455 heures"></td>
    <td><img src="images/couverture-sombre.webp" alt="Couverture de la page Budget Plus en mode sombre, obsidienne et or"></td>
  </tr>
  <tr>
    <td><img src="images/chapitre-cours-clair.webp" alt="Chapitre 3, Un projet qui est aussi le cours, en mode clair"></td>
    <td><img src="images/chapitre-cours-sombre.webp" alt="Chapitre 3, Un projet qui est aussi le cours, en mode sombre"></td>
  </tr>
  <tr>
    <td><img src="images/planning-clair.webp" alt="Tableau du planning conseillé, 8 phases pour 455 heures, en mode clair"></td>
    <td><img src="images/planning-sombre.webp" alt="Tableau du planning conseillé en mode sombre"></td>
  </tr>
</table>

### Sur mobile

<p align="center">
  <img src="images/mobile-couverture-clair.webp" width="200" alt="Couverture sur téléphone en mode clair">
  <img src="images/mobile-couverture-sombre.webp" width="200" alt="Couverture sur téléphone en mode sombre">
  <img src="images/mobile-planning-clair.webp" width="200" alt="Planning sur téléphone : le tableau devient une liste de fiches lisibles">
  <img src="images/mobile-planning-sombre.webp" width="200" alt="Planning sur téléphone en mode sombre">
</p>

### Texte agrandi à 135 % et ascenseur de retour en haut

<table>
  <tr>
    <td><img src="images/texte-135.webp" alt="La page avec les textes agrandis à 135 % grâce au bouton A+"></td>
    <td><img src="images/ascenseur.webp" alt="L'ascenseur en pleine montée : l'écran indique l'étage 3, Un projet qui est aussi le cours"></td>
  </tr>
</table>

---

## Ce que contient la page

| Chapitre | Contenu |
|---|---|
| **1. Le titre** | Le titre du projet et trois autres propositions, selon le ton souhaité |
| **2. Ce que l'on construit** | Environ 9 600 lignes de code réparties en 44 fichiers (HTML, CSS, JavaScript) |
| **3. Le cours** | Les notions apprises à chaque étape du projet, sans cours en parallèle |
| **4. La durée** | Environ 455 heures, soit 13 semaines à 35 h, phase par phase |
| **5. Le CRM** | Ce que Budget Plus prépare pour le fil rouge n° 2 |
| **6. Les montants à prévoir** | La fonctionnalité en plus : prévoir les sommes à payer et voir ce qu'il restera vraiment |

## Fonctionnalités de la page

- **Lisible pour tous** : mode clair et mode sombre (bouton lune / soleil, ou réglage du système), contrastes renforcés pour les personnes malvoyantes.
- **Taille des textes réglable** : boutons **A−** et **A+**, de 85 % à **135 %**. Le choix est gardé pour la visite suivante.
- **Responsive** : du grand écran au téléphone ; sur mobile, les tableaux deviennent des fiches.
- **Navigation fixe** : le chapitre en cours est mis en valeur, avec une barre de progression de lecture.
- **L'ascenseur** : le bouton de retour en haut remonte la page étage par étage, chapitre par chapitre.
- **Heure française et météo en direct** sur la couverture (météo de la position du visiteur, ou de Draguignan si la position est refusée).
- **Impression et PDF** : bouton imprimante, mise en page A4 toujours en mode clair, un chapitre par page, numéros de page.
- **Accessibilité** : lien « Aller au contenu », repères ARIA, navigation au clavier, respect du réglage « réduire les animations ».

## Mise en ligne sur GitHub Pages

1. Créez un dépôt sur GitHub, par exemple `budget-plus-fil-rouge-1`.
2. Déposez à la racine du dépôt :
   ```
   index.html
   README.md
   images/
   ```
3. Dans le dépôt : **Settings → Pages**, puis **Source : Deploy from a branch**, branche **main**, dossier **/ (root)**, et **Save**.
4. Après une à deux minutes, la page est en ligne à l'adresse :
   `https://lugo795.github.io/budget-plus-fil-rouge-1/`

En ligne de commande :

```bash
git init
git add index.html README.md images
git commit -m "Budget Plus, projet fil rouge n° 1"
git branch -M main
git remote add origin https://github.com/lugo795/budget-plus-fil-rouge-1.git
git push -u origin main
```

> **À vérifier avant la mise en ligne**
> - La balise `<link rel="canonical">` pointe encore vers `https://votre-domaine.fr/...` : remplacez-la par `https://lugo795.github.io/budget-plus-fil-rouge-1/`.
> - La clé OpenWeather est écrite dans le code, donc visible par tous sur un dépôt public. Limitez-la dans votre compte OpenWeather, ou utilisez une clé réservée à cette page.

## Technologies

- HTML5, CSS3 et JavaScript, **sans framework ni dépendance**, dans un seul fichier `index.html`
- Polices Google Fonts : Playfair Display, Atkinson Hyperlegible, JetBrains Mono
- API OpenWeather pour la météo, `Intl.DateTimeFormat` pour l'heure de Paris
- Design system **Obsidienne & Or** d'Ondea Web Studio

## Auteur

**Jean-Claude Lugo** · Formateur expert au centre MODE 83, Draguignan
Ondea Web Studio · [GitHub](https://github.com/lugo795)
