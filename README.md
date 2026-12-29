# Motion Lab — version GitHub avec aperçus

Site statique Motion Lab pour les apprenants. Aucun système de paiement.

## Contenu du paquet

- `index.html` : interface Motion Lab avec la galerie des aperçus vidéo et image, les packs, la recherche, les filtres et la pagination.
- `catalog.json.gz` : catalogue complet de **110 131 références**, compressé en gzip.
- `LICENSES.md` : licences et liens des sources officielles.
- `README.md` : cette notice.

## Aperçus

La galerie et les cartes de packs utilisent les aperçus vidéo et image intégrés au fichier `index.html`, comme dans la version jointe. Les six ressources « Les plus utilisés » conservent leurs aperçus après le chargement du catalogue complet. Les médias originaux, les packs et les exports internes ne sont pas inclus.

## Organisation

- **63 ressources** dans « Les plus utilisés ».
- **110 068 références** dans « Autres ressources ».
- Les packs originaux locaux sont remplacés par leurs liens GitHub officiels. Les liens ZIP externes restent accessibles depuis le site.

## Lancer le site

Servir le dossier avec un petit serveur local :

```bash
python3 -m http.server 8080
```

Puis ouvrir `http://localhost:8080`. Pour charger les 110 131 références, le navigateur doit prendre en charge `DecompressionStream` (navigateurs modernes). Sans ce chargement, l'échantillon embarqué et tous les aperçus restent disponibles.

## Contrôles automatisés

- Intégrité du catalogue, des comptes de sections et du ZIP.
- Présence des médias vidéo et image intégrés et des six aperçus de la galerie.
- Recherche, filtres, pagination, liens sources et absence de téléchargements vers les anciens fichiers locaux.
