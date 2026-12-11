# État des lieux Supabase — ORIGIN STUDIO

Ce document décrit uniquement les éléments visibles dans le dépôt. Il n’a été établi à partir d’aucune connexion au projet Supabase ni d’aucune requête modificatrice.

## 1. Structure prévue de la base

### Source principale

- `supabase/schema.sql` : structure SQL principale.
- `supabase/seed_catalog.sql` : données initiales réelles du catalogue.

### Extension

- `pgcrypto` : activée pour `gen_random_uuid()`.

### Tables

#### `public.artists`

- `id` : UUID, clé primaire, défaut `gen_random_uuid()`.
- `name` : texte, nullable.
- `slug` : texte, obligatoire, unique.
- `bio` : texte.
- `genre` : texte.
- `photo_url` : texte.
- `active` : booléen, défaut `true`.
- `mobile_money_number` : texte.
- `created_at` : timestamptz, défaut `now()`.

#### `public.tracks`

- `id` : UUID, clé primaire, défaut `gen_random_uuid()`.
- `artist_id` : UUID obligatoire, clé étrangère vers `public.artists(id)`, suppression restreinte.
- `title` : texte obligatoire.
- `slug` : texte obligatoire, unique.
- `description` : texte.
- `cover_url` : texte.
- `preview_url` : texte.
- `source_url` : texte.
- `price` : entier, défaut `300`, contrainte `>= 0`.
- `published` : booléen, défaut `false`.
- `download_enabled` : booléen, défaut `true`.
- `created_at` : timestamptz, défaut `now()`.

#### `public.events`

- `id` : UUID, clé primaire.
- `title` : texte obligatoire.
- `description` : texte.
- `location` : texte.
- `poster_url` : texte.
- `starts_at` : timestamptz obligatoire.
- `published` : booléen, défaut `false`.
- `created_at` : timestamptz, défaut `now()`.

#### `public.transactions`

- `id` : UUID, clé primaire.
- `track_id` : UUID obligatoire, clé étrangère vers `public.tracks(id)`.
- `artist_id` : UUID obligatoire, clé étrangère vers `public.artists(id)`.
- `amount` : entier obligatoire, contrainte `>= 0`.
- `platform_amount` : entier obligatoire, contrainte `>= 0`.
- `artist_amount` : entier obligatoire, contrainte `>= 0`.
- `status` : texte obligatoire, défaut `pending`.
- Valeurs autorisées : `pending`, `confirmed`, `failed`, `refunded`.
- `provider` : texte.
- `provider_reference` : texte.
- `verification_payload` : JSONB.
- `buyer_ip` : type `inet`.
- `proof_url` : texte.
- `payment_reference` : texte.
- `submitted_at` : timestamptz.
- `reviewed_by` : UUID.
- `reviewed_at` : timestamptz.
- `confirmed_at` : timestamptz.
- `created_at` : timestamptz, défaut `now()`.
- Contrainte unique sur `(provider, provider_reference)`.

#### `public.downloads`

- `id` : UUID, clé primaire.
- `transaction_id` : UUID obligatoire, clé étrangère vers `public.transactions(id)`.
- `track_id` : UUID obligatoire, clé étrangère vers `public.tracks(id)`.
- `download_token` : texte unique obligatoire.
- `expires_at` : timestamptz obligatoire.
- `used_at` : timestamptz.
- `created_at` : timestamptz, défaut `now()`.

#### `public.redistributions`

- `id` : UUID, clé primaire.
- `artist_id` : UUID obligatoire, clé étrangère vers `public.artists(id)`.
- `amount` : entier obligatoire, contrainte `>= 0`.
- `status` : texte, défaut `pending`.
- Valeurs autorisées : `pending`, `processing`, `paid`, `failed`, `cancelled`.
- `provider_reference` : texte.
- `confirmed_by` : UUID.
- `confirmed_at` : timestamptz.
- `created_at` : timestamptz, défaut `now()`.

#### `public.artist_access_tokens`

- `id` : UUID, clé primaire.
- `artist_id` : UUID obligatoire, clé étrangère vers `public.artists(id)` avec suppression en cascade.
- `token_hash` : texte obligatoire, unique.
- `expires_at` : timestamptz.
- `revoked_at` : timestamptz.
- `created_at` : timestamptz, défaut `now()`.

#### `public.site_settings`

- `key` : texte, clé primaire.
- `value` : JSONB obligatoire.
- `updated_at` : timestamptz, défaut `now()`.

#### `public.contact_messages`

- `id` : UUID, clé primaire.
- `name` : texte obligatoire.
- `email` : texte obligatoire.
- `subject` : texte.
- `message` : texte obligatoire.
- `created_at` : timestamptz, défaut `now()`.

#### `public.admin_profiles`

- `id` : UUID, clé primaire, référence `auth.users(id)` avec suppression en cascade.
- `email` : texte obligatoire, unique.
- `active` : booléen, défaut `true`.
- `created_at` : timestamptz, défaut `now()`.

### Relations principales

- `tracks.artist_id -> artists.id`
- `transactions.track_id -> tracks.id`
- `transactions.artist_id -> artists.id`
- `downloads.transaction_id -> transactions.id`
- `downloads.track_id -> tracks.id`
- `redistributions.artist_id -> artists.id`
- `artist_access_tokens.artist_id -> artists.id`
- `admin_profiles.id -> auth.users.id`

### Index

Déclarés dans `supabase/schema.sql` :

- `tracks_artist_idx` sur `tracks(artist_id)`.
- `tracks_published_idx` sur `tracks(published)`.
- `transactions_status_idx` sur `transactions(status)`.
- `transactions_track_idx` sur `transactions(track_id)`.
- `transactions_artist_idx` sur `transactions(artist_id)`.

### Vues, fonctions et triggers

- Aucune vue SQL identifiée dans les fichiers présents.
- Aucun trigger identifié.
- Aucune fonction PostgreSQL personnalisée identifiée.
- Aucun trigger de mise à jour automatique du catalogue ou des soldes identifié.

## 2. Sécurité

### RLS

RLS activé dans `supabase/schema.sql` sur toutes les tables suivantes :

- `artists`
- `tracks`
- `events`
- `transactions`
- `downloads`
- `redistributions`
- `artist_access_tokens`
- `site_settings`
- `contact_messages`
- `admin_profiles`

### Politiques visibles

- `artists` : lecture publique lorsque `active = true`.
- `tracks` : lecture publique lorsque `published = true`.
- `events` : lecture publique lorsque `published = true`.
- `site_settings` : lecture publique uniquement pour les clés `site`, `contact` et `theme`.
- `admin_profiles` : lecture uniquement pour l’utilisateur dont l’UUID correspond à `auth.uid()`.

### Politiques absentes du dépôt

Aucune politique explicite n’est fournie pour :

- créer, modifier ou supprimer des artistes ;
- créer, modifier ou supprimer des morceaux ;
- gérer les événements ;
- lire ou modifier les transactions ;
- lire ou supprimer les téléchargements ;
- gérer les redistributions ;
- gérer les jetons d’artistes ;
- créer ou lire les messages de contact ;
- gérer les profils administrateurs hors lecture de son propre profil.

Ces opérations doivent donc être réalisées par une route serveur avec la clé de service, disposer de politiques supplémentaires non présentes dans le dépôt, ou être bloquées par RLS.

### Fonctions Supabase influençant l’accès

- Aucune fonction Edge Supabase n’est présente.
- Auth Supabase est utilisé pour l’authentification administrateur.
- `admin_profiles.active = true` est utilisé comme condition d’autorisation administrative côté application.

## 3. Autres éléments Supabase

### Auth

Utilisée dans :

- `src/app/admin/page.tsx`
- `src/app/api/admin/bootstrap/route.ts`
- `src/app/api/admin/payments/review/route.ts`

Fonctions utilisées :

- `signInWithPassword`
- `getSession`
- `signOut`
- `auth.admin.createUser`
- `auth.admin.updateUserById`
- `auth.admin.listUsers`
- `auth.getUser`

### Storage

Buckets déclarés dans `supabase/schema.sql` :

#### `covers`

- Public.
- Taille maximale : 5 Mo.
- Types : JPEG, PNG, WebP.

#### `artist-photos`

- Public.
- Taille maximale : 5 Mo.
- Types : JPEG, PNG, WebP.

#### `audio`

- Privé.
- Taille maximale : 100 Mo.
- Types : MPEG, MP4, WAV, OGG, FLAC.

#### `payment-proofs`

- Privé.
- Taille maximale : 10 Mo.
- Types : JPEG, PNG, WebP.

Aucune règle explicite `storage.objects` ni politique Storage n’est présente dans le dépôt.

### Realtime

- Aucun abonnement Realtime identifié.
- Aucun canal, présence ou publication Realtime identifiés.

### Edge Functions

- Aucun dossier de fonctions Edge identifié.
- Les opérations serveur sont implémentées sous `src/app/api` avec Next.js.

## 4. Lien avec l’application

### Initialisation Supabase

Source : `src/lib/supabase.ts`.

Le dépôt initialise un client Supabase avec :

- `NEXT_PUBLIC_SUPABASE_URL`
- `NEXT_PUBLIC_SUPABASE_ANON_KEY`

La clé de service est attendue séparément avec `SUPABASE_SERVICE_ROLE_KEY` dans les routes serveur.

Aucune clé réelle n’est présente dans `.env.example`.

### Principales opérations navigateur

- `src/app/admin/page.tsx` : connexion, récupération de session et vérification du profil administrateur.
- Certaines données administratives sont actuellement persistées dans `localStorage`.
- Les captures de paiement du mode aperçu local sont enregistrées dans `localStorage`.
- Les modifications administratives de morceaux, artistes, événements et paramètres ne sont pas entièrement reliées à Supabase dans l’état actuel du dépôt.

### Principales opérations serveur

#### Page d’accueil

Source : `src/app/page.tsx`.

Lit :

- `artists`
- `tracks`
- `events`

#### Page catalogue

Source : `src/app/telechargements/page.tsx`.

Lit les morceaux publiés avec leur artiste.

#### Page artiste

Source : `src/app/artistes/[slug]/page.tsx`.

Lit :

- `artists`
- ses `tracks`

#### Création de paiement

Source : `src/app/api/payments/create/route.ts`.

- Lit les détails du morceau.
- Vérifie `published` et `download_enabled`.
- Crée une transaction `pending`.
- Calcule la répartition 35 % plateforme et 65 % artiste.

#### Soumission de preuve

Source : `src/app/api/payments/submit/route.ts`.

- Valide le type et la taille de l’image.
- Téléverse la preuve dans `payment-proofs`.
- Met à jour `proof_url`, `payment_reference` et `submitted_at` dans `transactions`.

#### Validation administrative

Source : `src/app/api/admin/payments/review/route.ts`.

- Vérifie le jeton Bearer Auth.
- Vérifie l’UUID dans `admin_profiles` et `active = true`.
- Lit les transactions soumises.
- Génère une URL signée vers la capture privée.
- Confirme ou rejette une transaction.

#### Téléchargement confirmé

Source : `src/app/api/downloads/[id]/route.ts`.

- Vérifie que la transaction est `confirmed`.
- Redirige vers une URL publique locale ou une URL signée privée valide temporairement.

#### Formulaire de contact

Source : `src/app/api/contact/route.ts`.

- Insère les données dans `contact_messages` via la route serveur.

#### Bootstrap administrateur

Source : `src/app/api/admin/bootstrap/route.ts`.

- Recherche ou crée un utilisateur Auth.
- Met à jour son mot de passe, son e-mail et sa confirmation.
- Insère ou met à jour son entrée dans `admin_profiles`.
- Requiert `SUPABASE_SERVICE_ROLE_KEY` et une valeur de bootstrap serveur.

## 5. Historique et incertitudes

### Migrations présentes

Le dépôt ne contient pas de dossier `supabase/migrations`. Il contient deux scripts SQL autonomes :

1. `supabase/schema.sql` : structure, RLS, politiques visibles, index et buckets.
2. `supabase/seed_catalog.sql` : catalogue initial avec les artistes DOUBLE ZAY, BER CHRIS ONE et BJM OFFICIEL.

Ordre prévu :

1. Exécuter `schema.sql`.
2. Exécuter `seed_catalog.sql`.
3. Configurer les variables d’environnement Supabase.
4. Exécuter la route de bootstrap administrateur si nécessaire.

`seed_catalog.sql` utilise `ON CONFLICT (slug)` pour artistes et morceaux, ce qui permet théoriquement de rejouer l’insertion du catalogue.

### Confirmer à partir du dépôt

- Les tables et colonnes prévues.
- Les clés étrangères visibles.
- Les contraintes de montants et statuts.
- Les politiques RLS déclarées.
- Les buckets attendus.
- Les routes serveur susceptibles d’être utilisées.

### À vérifier directement dans Supabase

- Existence réelle de toutes les tables et colonnes.
- État exact des politiques RLS actuelles.
- Politiques du stockage `storage.objects`.
- Existence réelle des buckets.
- Existence ou absence d’index supplémentaires.
- Utilisateurs Auth existants.
- Profil administratif correspondant.
- Connexion automatique et configuration SMTP éventuelle.
- Variables d’environnement réellement configurées sur Vercel ou sur l’hébergement.
- Existence de données réelles dans chaque table.
- État réel des transactions et captures.
- Présence d’une éventuelle migration appliquée hors du dépôt.
- Fonctionnement réel des politiques avec `anon` et `service_role`.
- Configuration du bucket audio privé.
- Mise à disposition des fichiers audio réels.

## Risques et questions à vérifier

1. Aucun `supabase/migrations` versionné n’existe actuellement.
2. Les politiques RLS visibles ne couvrent pas la gestion complète des artistes, morceaux, paiements et événements.
3. Aucun script de politiques Storage n’est présent.
4. Aucun projet Supabase réel n’est interrogeable depuis les seuls fichiers du dépôt.
5. Les modifications administrateur sont actuellement majoritairement locales au navigateur.
6. Le catalogue public utilise un repli local lorsque Supabase est absent ou vide.
7. Aucune intégration fournisseur MTN/Airtel automatique ni webhook signé n’est implémentée.
8. Le mode administration sans mot de passe existe uniquement pour le développement local et doit être vérifié avant tout déploiement.
9. Le numéro Mobile Money utilisé dans les composants locaux doit être cohérent avec toutes les routes, variables d’exemple et futurs scripts.
10. Aucun trigger ne calcule les redistributions ou ne verrouille automatiquement les doubles paiements.
