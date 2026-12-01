# Réponses — Exercice 2 : Les volumes Docker

## Q1 — Pourquoi le fichier a-t-il disparu ?

Le fichier a disparu car il a été créé dans le système de fichiers interne du conteneur.
Lorsque le conteneur est supprimé, ses données internes sont également supprimées.

## Q2 — Le fichier est-il retrouvé ? Pourquoi ?

Oui, le fichier est retrouvé car il a été enregistré dans le volume nommé `mes-donnees`.
Le volume existe indépendamment du conteneur et permet donc de conserver les données.

## Q3 — Cas d'usage réel du partage d'un volume entre deux conteneurs

Un cas d'usage est une application composée de plusieurs conteneurs qui doivent accéder aux mêmes fichiers.
Par exemple, un conteneur peut produire des fichiers et un autre conteneur peut les traiter ou les sauvegarder.

## Q4 — La modification est-elle visible immédiatement ? Pourquoi ?

Oui, la modification est visible immédiatement sans redémarrer le conteneur.
Le dossier de l'hôte est directement monté dans le conteneur grâce au bind mount.
Nginx lit donc directement les fichiers présents dans le dossier de l'hôte.

## Q5 — Pourquoi la commande échoue-t-elle ?

La commande échoue car le bind mount a été monté en lecture seule avec l'option `:ro`.
Le conteneur peut lire les fichiers mais ne peut pas les modifier.

## Q6 — Comparaison entre volume nommé et bind mount


- **Volume nommé :**
  - Gestion : géré par Docker.
  - Emplacement : dans l'espace de stockage de Docker.
  - Cas d'utilisation : persistance des données d'une application.

- **Bind mount :**
  - Gestion : géré directement par l'utilisateur.
  - Emplacement : dans un chemin choisi sur l'hôte.
  - Cas d'utilisation : développement et partage de fichiers avec l'hôte.

## Q7 — Les données PostgreSQL sont-elles toujours là ?

Oui, les données sont toujours présentes.
Le conteneur PostgreSQL a été supprimé, mais le volume `pgdata` n'a pas été supprimé.
Lors de la création du nouveau conteneur, le même volume a été remonté et les données ont donc été conservées.

## Q8 — Où le volume `pgdata` est-il stocké sur l'hôte ?

Le volume `pgdata` est stocké dans l'espace de stockage géré par Docker.
Son point de montage Docker est :

`/var/lib/docker/volumes/pgdata/_data`

## Backup du volume PostgreSQL

Commande utilisée pour créer une sauvegarde du volume `pgdata` :

```bash
docker run --rm \
  -v pgdata:/data \
  -v "$(pwd)":/backup \
  alpine \
  tar czf /backup/pgdata-backup.tgz -C /data .