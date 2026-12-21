# Smart Finance

App personale per le finanze del mese: movimenti, spese fisse in orbita, budget e obiettivi.
Web app installabile (PWA): si aggiunge alla Home di iPhone e al Dock del Mac, i dati stanno su Supabase.

## Messa in funzione
1. Supabase → New project. Poi SQL Editor → incolla `supabase-setup.sql` → Run.
2. Project Settings → API: copia **Project URL** e chiave **anon / publishable** in `config.js`.
3. Authentication → URL Configuration → Site URL: l'indirizzo GitHub Pages dell'app.
4. Apri l'app, **Crea account**, conferma dal link nella mail, **Accedi**.
5. Dopo il primo account: Authentication → Sign In / Providers → disattiva *Allow new users to sign up*.

## Installazione
- **iPhone**: Safari → Condividi → Aggiungi alla schermata Home.
- **Mac**: Safari → File → Aggiungi al Dock.

I dati non sono nel repository: restano nel database, visibili solo dal tuo account (Row Level Security).
