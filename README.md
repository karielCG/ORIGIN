# ORIGIN STUDIO

Plateforme musicale Next.js + Supabase pour la promotion et la monétisation des œuvres.

## Installation

1. Copier `.env.example` vers `.env.local`.
2. Créer un projet Supabase gratuit.
3. Exécuter `supabase/schema.sql` dans le SQL Editor Supabase.
4. Configurer Supabase Auth, les buckets et les politiques RLS.
5. Installer : `npm install`.
6. Développer : `npm run dev`.

## Architecture recommandée

- Application : Vercel (Next.js gratuit pour projets personnels)
- Base de données/Auth/Storage : Supabase
- Images : buckets publics `covers` et `artist-photos`
- Audio source : bucket privé `audio`
- Paiement : adapter serveur MTN/Airtel à configurer avec les identifiants du prestataire
- Destinataire : `+242068038116`

## Sécurité financière

Les transactions ne passent jamais du statut `pending` à `confirmed` depuis le navigateur. Seul un webhook signé ou un processus serveur de rapprochement vérifiable peut confirmer un paiement. Les fichiers audio ne sont servis qu'après confirmation.

## Déploiement

Configurer les variables d'environnement dans Vercel, exécuter le build puis connecter un domaine personnalisé.

## Création sécurisée du compte administrateur

1. Configurez `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY` et `ADMIN_BOOTSTRAP_SECRET` dans `.env.local` sur le serveur.
2. Appliquez `supabase/schema.sql` dans Supabase.
3. Appelez une seule fois `/api/admin/bootstrap` avec le secret serveur pour créer ou mettre à jour `princekariel@gmail.com`.
4. Supprimez `ADMIN_BOOTSTRAP_SECRET` après l'initialisation ou désactivez la route en production.

N'envoyez jamais `SUPABASE_SERVICE_ROLE_KEY` ni `ADMIN_BOOTSTRAP_SECRET` dans une variable `NEXT_PUBLIC_*`.
