# Guide de test — TalentsConnect en ligne

Adresse : **https://d.talentsconnect.fr**

Ce guide liste les comptes de démonstration et décrit un test complet, de la création d’un compte jusqu’au certificat d’accompagnement.

## Comptes de démonstration

Mot de passe commun : **`Mentorat2026!`**

| Rôle | Nom | Email de connexion | Particularité |
|---|---|---|---|
| Admin | Équipe Modération | `admin@demo.talents-connectes.test` | Espace d’administration (`/admin`) |
| Mentorée | Aminata Diallo | `aminata@demo.talents-connectes.test` | Jeune diplômée, parcours vierge : compte de la démo du jury |
| Mentoré | Mohamed Soumah | `mohamed@demo.talents-connectes.test` | Porteur de projet, déjà en mentorat avec Thierno |
| Mentore | Fatoumata Camara | `fatoumata@demo.talents-connectes.test` | Développement web, profil vérifié : mentore de la démo |
| Mentor | Thierno Baldé | `thierno@demo.talents-connectes.test` | Entrepreneuriat et financement, vérifié, mentore Mohamed |
| Mentore | Mariama Bangoura | `mariama@demo.talents-connectes.test` | Orientation et Campus France, vérifiée |
| Mentore | Aïssatou Barry | `aissatou@demo.talents-connectes.test` | Édition et métiers du livre, vérifiée |
| Mentor | Sékou Kourouma | `sekou@demo.talents-connectes.test` | Cybersécurité, vérification en attente |
| Mentor | Lansana Fofana | `lansana@demo.talents-connectes.test` | Leadership et prise de parole, non vérifié |

Ce sont des profils fictifs, créés par la seed.

## Test complet, de la création au certificat

**Préparation** : deux navigateurs, par exemple Chrome normal et une fenêtre de navigation privée.

- **M** = le nouveau mentoré.
- **F** = Fatoumata.

Pour l’administration, se déconnecter de F et se reconnecter en admin dans la même fenêtre.

### 1. Création du compte (M)

1. Aller sur `/inscription` et créer un compte mentoré avec une vraie adresse email.
2. Si un email de confirmation arrive, cliquer sur le lien : sans confirmation, l’envoi de demandes est bloqué.
3. Compléter le profil : situation, objectif, domaines, compétences, ville.
4. La visite guidée se lance : parcourir les 7 étapes.

### 2. Trouver un mentor (M)

5. Sur le tableau de bord, les « Mentors pour vous » s’affichent, avec la raison de chaque suggestion.
6. Dans « Trouver un mentor », taper `developpement web` (sans accent), puis ouvrir la fiche de Fatoumata.
7. Cliquer sur « Demander un accompagnement ». Objectif : « Devenir développeuse web junior », avec un message motivé. Après l’envoi, la demande est **En attente**.

### 3. Acceptation (F)

8. Se connecter en Fatoumata, ouvrir « Demandes reçues », lire la demande et cliquer sur **Accepter**. La cloche de M signale la réponse.

### 4. Créneau et séance

9. **F** : dans « Disponibilités », créer un créneau qui commence **dans 5 minutes**, d’une durée de **15 minutes**. Une séance ne peut être marquée réalisée qu’après son début : un créneau proche permet de finir le test le jour même.
10. **M** : dans « Mentorats », ouvrir l’espace du mentorat, cliquer sur « Réserver une séance », choisir ce créneau et indiquer le sujet « Revue de mon portfolio ».
11. **F** : dans « Séances », cliquer sur **Confirmer**. Un lien de visio (Jitsi Meet, service externe) est créé.

### 5. Échanger et suivre (M et F)

12. S’envoyer des messages dans « Messagerie ». En option, lancer un appel audio ou vidéo depuis la conversation, sur deux appareils.
13. **M** : dans les objectifs du mentorat, créer « Publier mon portfolio » avec 3 jalons.
14. **F** : cocher un jalon (la progression passe à 33 %), écrire un retour, puis partager une ressource dans le mentorat.

### 6. Fin de l’accompagnement

15. Une fois l’heure de début passée, **F** marque la séance **réalisée** dans « Séances ».
16. **M**, puis **F** : chacun évalue la séance (note et commentaire).
17. **M** ou **F** clique sur **Clôturer le mentorat** (bilan facultatif). Un certificat d’accompagnement est délivré à Fatoumata.
18. Ouvrir le certificat depuis l’espace du mentorat ou la fiche de Fatoumata. Il est vérifiable publiquement via `/certificats/<code>`.

### 7. Administration (admin)

19. Dans `/admin`, le tableau de bord et le pilotage montrent les chiffres réels, qui comptent maintenant le test.
20. Le journal d’audit trace les actions de l’équipe. Le certificat de Fatoumata apparaît dans « Certificats ».
21. Dans « Vérifications », la demande de Sékou est en attente : la valider, ou la refuser avec un motif.
22. Dans « Comptes », suspendre puis réactiver le compte de test.

### Option : devenir mentor

Avec le compte M, aller dans « Mon compte » puis « Devenir mentor ». Remplir le profil de mentor, la motivation et les justificatifs. L’admin accepte dans « Vérifications », et le compte devient mentor.

C’est refusé tant qu’un mentorat est en cours en tant que mentoré : le faire après l’étape 17.

## Remettre la base à zéro

Ce test crée de vraies données en ligne. Avant de présenter au jury, remettre la base à zéro pour retrouver les seuls comptes ci-dessus. C’est indispensable si le compte d’Aminata a servi au test, car la démo suppose que son parcours est vierge.

L’opération supprime tous les comptes, messages et photos : la sauvegarde de l’étape 1 permet de revenir en arrière.

Se connecter au serveur avec `ssh vps-runner`, puis :

```bash
cd /opt/talentsconnect

# 1. Sauvegarde
docker compose exec -T postgres sh -c 'pg_dump -U "$POSTGRES_USER" "$POSTGRES_DB"' > sauvegarde-$(date +%F-%H%M).sql
ls -lh sauvegarde-*.sql

# 2. Arrêt de l’application
docker compose stop app

# 3. Base vidée, migrations rejouées, puis données de démonstration
docker compose run --rm --no-deps -e SEED_DEMO=true -w /app/backend --entrypoint sh app -c 'npx prisma migrate reset --force && npx prisma db seed'

# 4. Redémarrage et vérification
docker compose up -d app
sleep 30
curl -s http://127.0.0.1:3300/api/v1/health
```

Résultat attendu :

- **Étape 1** : un fichier `sauvegarde-….sql` qui ne pèse pas 0 octet.
- **Étape 3** : la liste des migrations, puis « Seed terminée » (7 domaines, 6 mentors, 2 mentorés).
- **Étape 4** : `{"status":"ok","database":"up",...}`.

## Voir les utilisateurs inscrits

Sur le serveur, dans `/opt/talentsconnect` :

```bash
docker compose exec postgres sh -c 'psql -U "$POSTGRES_USER" -d "$POSTGRES_DB"'
```

Puis, dans `psql` :

```sql
-- Comptes créés par de vraies personnes (hors démonstration)
SELECT first_name, last_name, email, role, status, created_at
FROM users WHERE email NOT LIKE '%@demo.talents-connectes.test'
ORDER BY created_at DESC;

-- Personnes actives dans les 15 dernières minutes
SELECT u.first_name, u.last_name, u.email, u.role, max(s.last_used_at) AS derniere_activite
FROM auth_sessions s JOIN users u ON u.id = s.user_id
WHERE s.revoked_at IS NULL AND s.expires_at > now() AND s.last_used_at > now() - interval '15 minutes'
GROUP BY u.id ORDER BY derniere_activite DESC;
```

Pour sortir : `\q`.

Sans ligne de commande, la page `/admin/comptes` liste aussi tous les comptes.
