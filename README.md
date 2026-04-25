# MB ERP – V1 Test

Application web simple pour tester la rentabilité :
- devis
- frais généraux modifiables
- coût horaire réel
- suivi chantier prévu/réel
- marge prévue/réelle

## Lancer en local

```bash
npm install
npm run dev
```

## Déploiement Vercel

1. Créer un repository GitHub nommé `mb-erp`
2. Envoyer tous les fichiers de ce dossier dans le repository
3. Aller sur Vercel
4. Add New Project
5. Importer le repository `mb-erp`
6. Framework détecté : Vite
7. Build command : `npm run build`
8. Output directory : `dist`
9. Deploy

## Important

Ceci est une V1 de test sans base de données.
Les valeurs sont modifiables à l'écran, mais ne sont pas encore sauvegardées durablement.
Prochaine étape : ajouter Supabase pour conserver clients, devis, chantiers et frais généraux.
