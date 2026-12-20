# Acheter malin à Paris

Site : https://acheter-malin-paris.vercel.app/ (publié automatiquement par Vercel à chaque modification sur GitHub ; copie de secours : https://acheter-malin.github.io/bons-plans-paris/)

## Modifier les adresses

Toutes les enseignes sont dans le fichier `enseignes.csv`. Le site le relit à chaque visite : une modification est en ligne 1 à 2 minutes après l'enregistrement.

1. Ouvre `enseignes.csv` sur GitHub, puis clique sur le crayon (Edit).
2. Modifie, ajoute ou supprime une ligne. Une ligne = une enseigne.
3. Clique sur **Commit changes**.

Mets entre guillemets toute valeur qui contient une virgule, par exemple `"Femme, Homme"`.

| Colonne | Contenu | Exemple |
| --- | --- | --- |
| nom | Nom affiché | Kiabi |
| categorie | Une des catégories du site | Vêtements |
| pour | Femme, Homme, Enfant, Bébé (séparés par des virgules) | "Femme, Homme" |
| canal | En ligne, En magasin ou En ligne + magasin | En ligne + magasin |
| prix | € , €€ ou €€€ | € |
| pepite | oui pour le badge Pépite, sinon vide | oui |
| lien | Adresse du site | https://www.kiabi.com |
| adresse | Adresse d'un lieu unique (sinon vide) | 48 avenue d'Ivry, 75013 Paris |
| recherche_maps | Texte exact à chercher dans Google Maps pour un lieu unique | Tang Frères, 48 avenue d'Ivry, 75013 Paris |
| produits | Mots-clés des produits vendus, séparés par des espaces | pull jean manteau |
| description | Ce qui distingue l'enseigne | Prix très bas pour tous les âges. |
| astuce | Conseil pratique | Prends la carte fidélité gratuite. |
| lien_recherche | Adresse de la page de résultats de l'enseigne, avec {q} à la place du mot cherché. Laisser vide si inconnue : le site passe alors par Google | https://www.vinted.fr/catalog?search_text={q} |
| prix_min | Prix indicatif d'un article bon marché dans l'enseigne, en euros (nombre seul). Vide = toujours affichée | 3 |
| prix_max | Prix indicatif d'un article cher dans l'enseigne, en euros. Sert au filtre Budget min / max | 60 |

Catégories possibles : Vêtements, Chaussures, Bébé, Jouets & cadeaux, Maison, Courses & hygiène, Seconde main, Outlets & ventes privées, Applis & astuces.
