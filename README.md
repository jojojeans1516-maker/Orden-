# Orden — mise en service

Déjà fait : projet Supabase « orden », base de données, fonctions d'envoi et d'agent IA, tâche chaque minute.

1. Twilio : créer un compte, acheter un numéro (SMS + appels), activer la Côte d'Ivoire dans les autorisations géographiques. Compte prépayé sans recharge automatique pour limiter les dépenses.
2. Supabase > projet orden > Authentication > Sign In / Providers > Phone : activer, fournisseur Twilio.
3. Supabase > Edge Functions > Secrets : TWILIO_ACCOUNT_SID, TWILIO_AUTH_TOKEN, TWILIO_FROM, ANTHROPIC_API_KEY.
4. Héberger index.html (par exemple en le déposant sur https://app.netlify.com/drop).

L'application passe seule du mode démo au mode réel une fois l'étape 2 faite.
Test : créer un rappel dans 3 minutes avec « À l'heure prévue ».
