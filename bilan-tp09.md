# TP09 - Bilan

## Mesures (etapes 6 et 7)
| Mesure                          | req/s | mediane   | p95       |
|---------------------------------|-------|-----------|-----------|
| Modele charge une seule fois    | 30    | 30.6 ms   | 55.4 ms   |
| Modele recharge a chaque appel  | 13    | 76.0 ms   | 93.6 ms   |
| 1 processus, 20 clients *       | 9     | 2106.7 ms | 2250.5 ms |
| 2 processus, 20 clients *       | 9     | 2076.6 ms | 2303.7 ms |

*\* Note : les mesures à 20 clients ont été exécutées sur `localhost` sous Windows, où le délai de repli IPv6 (`::1`) vers IPv4 (`127.0.0.1`) d'environ 2000 ms domine la latence.*

## Securite (etapes 9 a 16)
| Pratique             | Attaque            | Brouillon                                      | Version securisee                                      |
|----------------------|--------------------|------------------------------------------------|--------------------------------------------------------|
| 1 HTTPS              | espion             | Clé `admin` et JSON lus en clair               | Octets chiffrés illisibles (TLS), `200 OK`             |
| 2 Cle d'API          | dictionnaire       | Clé `'admin'` trouvée en 11 essais (`200`)     | Échec sur les 14 essais (`401`)                        |
| 3 Secrets            | docker history     | `API_KEY=k3y-ex3mple-2026` visible dans l'image | Aucune clé dans l'image (fournie par `--env-file`)     |
| 4 Validation         | entrees piegees    | Accepte 3 absurdes (`200`), plante sur 3 (`500`) | Refuse les 6 requêtes avec `422`                       |
| 5 Limite de debit    | 100 requetes       | `100 × HTTP 200` (aucune limite)               | `54 × HTTP 200` puis `46 × HTTP 429`                   |
| 6 Erreurs discretes  | montant = abc      | `500` + traceback de 6650 car. (`debug=True`)  | `422` JSON court (151 car.), sans traceback            |
| 7 Sans privileges    | touch dans models/ | `root` : crée `modele_pirate.pkl`              | `app` : `Permission denied`                            |
| 8 Journal            | lecture des logs   | Écrit `cle=admin` et `donnees={...}`           | Aucune donnée client ; trace `id`, `proba`, `401/422/429` |
