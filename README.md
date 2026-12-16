# KinéAPP bêta : guide d'installation

Aide à la rédaction des bilans de kinésithérapie, entièrement sur le Mac : aucune donnée de patient ne le quitte.
**Version bêta expérimentale** : elle ne pose aucun diagnostic et ne remplace pas le jugement clinique. Relisez et
validez chaque document.

Dernière version : **1.0.2**

## Avant de commencer

Il faut :

- un Mac avec **puce Apple M3 ou plus récente** (M1 et M2 ne sont pas pris en charge) ;
- **macOS 27 ou plus récent** (menu Pomme → « À propos de ce Mac ») ;
- **16 Go de mémoire au moins** ;
- le mot de passe administrateur du Mac ;
- une bonne connexion Internet et de la place sur le disque :

| Mode de rédaction | Mémoire | À télécharger | Place libre à prévoir |
|---|---|---|---|
| Rapide | 16 Go | environ 36 Go | 40 Go |
| Qualité | 24 Go | environ 20 Go | 25 Go |
| Très haute qualité (lent) | 24 Go | environ 94 Go | 100 Go |

## 1. Installer l'app

1. Téléchargez **[KineAPP-1.0.2.pkg](https://github.com/leodelaX91/KineAPP-versions/raw/main/v1/1.0.2/KineAPP-1.0.2.pkg)**.
2. Dans le dossier Téléchargements, double-cliquez sur le fichier.
3. macOS le bloque, c'est normal (l'app n'est pas enregistrée auprès d'Apple) : cliquez sur **Terminé**, surtout pas
   sur « Placer dans la corbeille ».
4. Ouvrez **Réglages Système → Confidentialité et sécurité** et descendez jusqu'à « Sécurité ».
5. En face du message sur KinéAPP, cliquez sur **Ouvrir quand même**, puis confirmez.
6. Suivez l'installateur et donnez le mot de passe du Mac.
7. Ouvrez le dossier **Applications**, puis **KinéAPP bêta**.

Si macOS annonce un élément ajouté en arrière-plan, laissez-le activé : c'est le coffre qui protège les données.

## 2. Première ouverture

Un assistant vous guide.

1. Cliquez sur **Créer ou ouvrir le coffre**, puis choisissez un mot de passe.
2. **Notez le code de secours sur papier.** Sans le mot de passe ni ce code, les données sont perdues.
3. Lisez l'avertissement « version bêta ».
4. Choisissez le mode de rédaction (celui marqué « conseillé » convient).
5. Cochez **Autoriser les téléchargements**, puis cliquez sur **Tout télécharger**. C'est long : laissez le Mac
   branché et l'app ouverte.
6. Quand tout est « sur ce Mac », cliquez sur **Continuer**, puis **Commencer**.

Au premier enregistrement, autorisez l'accès au micro.

Pour la **bibliothèque** (vos cours et articles), ouvrez la rubrique « Bibliothèque » et téléchargez son modèle
(environ 1,3 Go).

## 3. Mettre à jour

Depuis la version 1.0.2, l'app cherche une nouvelle version à chaque ouverture et vous la propose, si « Mises à jour
automatiques » est coché. Sinon :

1. Ouvrez **Réglages → Mises à jour → Rechercher les mises à jour**, puis cliquez sur **Installer…**
2. Quand l'installateur s'ouvre, **quittez KinéAPP** (⌘Q) avant de continuer.
3. Terminez l'installation, puis rouvrez l'app.

Vos patients et vos modèles sont conservés. Il n'y a rien à retélécharger sur cette page.

## 4. Sauvegarder

Ouvrez **Réglages → Sauvegarde → Sauvegarder maintenant**, régulièrement, vers un disque externe.

## En cas de problème

- **L'installateur refuse de continuer** : il indique la raison. Les causes possibles sont macOS plus ancien que 27, puce M1 ou
  M2 (ou processeur Intel), moins de 16 Go de mémoire. Ces limites ne se contournent pas. Cette vérification est ajoutée
  aux installateurs publiés à partir de la prochaine version ; la 1.0.1 refuse déjà macOS plus ancien que 27 et les Mac Intel,
  mais sans message précis.
- **Un téléchargement s'est arrêté, ou vous avez cliqué sur « Plus tard »** : cochez « Autoriser les
  téléchargements » dans **Réglages → Réseau**, puis cliquez sur « Télécharger » pour chaque élément manquant dans
  **Réglages → Modes et modèles**.
- **L'app demande de coller une commande dans le Terminal** : ne collez rien, quittez l'app et relancez le fichier
  d'installation.
- **Autre chose** : notez le message affiché et envoyez-le à Léo, sans aucune information sur un patient.

## Désinstaller

Collez cette ligne dans le Terminal (les données chiffrées restent sur le Mac) :

```bash
sudo "/Library/Application Support/KineAPP V1 (essai)/Installation/desinstaller_kineapp_v1.sh"
```

## Sécurité

Chaque mise à jour est signée par la clé de publication de l'éditeur ; l'app installée refuse toute version non
signée par elle. Empreinte de la clé, à confirmer avec Léo par un autre moyen que GitHub :

    SHA256:0EN4ibYyYAsBokFh9gnYZaJd48TFKGVuPqyhVoOf45Q

Usage personnel et expérimental entre confrères.
