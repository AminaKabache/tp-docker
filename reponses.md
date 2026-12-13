# Réponses – TP N°4 Docker

## Exercice 2 : Volumes Docker

**Q1.** Le fichier disparaît après la suppression du conteneur, car il était stocké dans son système de fichiers interne.

**Q2.** Le fichier reste disponible grâce au volume Docker, qui conserve les données indépendamment du cycle de vie du conteneur.

**Q3.** Un volume permet de partager des données entre plusieurs conteneurs, par exemple pour traiter ou sauvegarder des fichiers.

**Q4.** Le bind mount permet de partager directement un dossier de la machine hôte avec le conteneur. Les modifications sont visibles directement.

**Q5.** L'écriture échoue parce que le volume est monté en lecture seule (`:ro`).

**Q6.**
- **Volume nommé :** géré par Docker, utilisé pour conserver les données.
- **Bind mount :** lié à un chemin précis de la machine hôte, utilisé notamment en développement.

**Q7.** Les données PostgreSQL sont conservées grâce au volume nommé `pgdata`, qui reste disponible après la suppression du conteneur.

**Q8.** Pour connaître le chemin physique du volume, on utilise :

```bash
docker volume inspect pgdata
```

On récupère le chemin indiqué dans `Mountpoint`.

**Commande de sauvegarde du volume :**

```bash
docker run --rm \
  -v pgdata:/data \
  -v "$(pwd)":/backup \
  alpine \
  tar czf /backup/pgdata-backup.tgz -C /data .
```

---

## Exercice 3 : Réseaux Docker

**Q1.** Les principaux modes réseau sont :
- `bridge` : permet la communication entre conteneurs.
- `host` : utilise directement le réseau de la machine hôte.
- `none` : désactive la connectivité réseau externe.

**Q2.** Le réseau bridge par défaut ne permet pas la résolution automatique des noms des conteneurs comme un réseau personnalisé.

**Q3.** Un réseau personnalisé permet aux conteneurs de communiquer en utilisant leurs noms grâce au DNS intégré de Docker.

**Q4.** Le client et le serveur Nginx étant sur le même réseau `tp-net`, le client peut accéder au serveur avec `http://web`.

**Q5.** Le serveur n'est pas accessible depuis la machine hôte sur le port 8082 si aucun port n'a été publié avec `ports`.

**Q6.**
- Le nom du conteneur permet la communication interne entre conteneurs.
- La publication de port permet l'accès depuis la machine hôte ou l'extérieur.

**Q7.** L'isolation des réseaux améliore la sécurité en limitant les communications aux conteneurs qui doivent réellement échanger des données.

### Schéma de la partie E
![alt text](<shema devops1 partie E.jpeg>)
---

## Exercice 4 : Docker Compose

**Q1.** Copier `requirements.txt` avant les autres fichiers permet d'optimiser le cache Docker. Les dépendances ne sont réinstallées que lorsque ce fichier change.

**Q2.** Le compteur Redis est conservé après `docker compose down` puis `docker compose up`, grâce au volume nommé `redis-data`.

**Q3.** La commande `docker compose down -v` supprime également les volumes. Les données Redis sont donc perdues et le compteur est réinitialisé.

**Q4.** Docker Compose utilise le nom du service comme nom d'hôte. L'application se connecte donc à Redis avec `REDIS_HOST=redis`.

**Q5.** Le lancement de plusieurs instances de `web` provoque un conflit si elles essaient toutes de publier le même port de la machine hôte (`5000`).

---

## Exercice 5 : Architecture multi-services

**Q1.** Seul le proxy Nginx expose un port vers l'extérieur. L'API et la base de données restent accessibles uniquement sur les réseaux internes.

**Q2.** `depends_on` seul garantit l'ordre de démarrage, mais pas que la base de données soit prête. `condition: service_healthy` attend que le contrôle de santé réussisse.

**Q3.** Les données sont conservées après `docker compose down` grâce au volume `pgdata`. En revanche, `docker compose down -v` supprime ce volume. Le fichier `init.sql` est exécuté lors de la première initialisation d'une base de données vide.

**Q4.**
- Le ping de `api` depuis le réseau `tp5_frontend` fonctionne, car les deux services partagent ce réseau.
- Le ping de `db` depuis le frontend ne fonctionne pas, car la base de données n'est pas connectée à ce réseau.
- Le ping de `proxy` depuis le backend ne fonctionne pas, car le proxy n'est pas connecté à ce réseau.

**Q5.** Dans Adminer, le nom du serveur doit être `db` et non `localhost`, car la base de données est un autre conteneur Docker.

**Q6.** Lorsque la base de données est arrêtée, l'API renvoie une erreur HTTP 503 avec un message indiquant que la base de données est indisponible. Après son redémarrage, l'API peut de nouveau fonctionner.

**Q7.** Le fichier `.env` permet de séparer les paramètres de configuration et les identifiants du fichier `docker-compose.yml`. Il faut l'ajouter au fichier `.gitignore` pour éviter de publier les informations sensibles.