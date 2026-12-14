# Journal de travail

_Simon Van de Meersche · généré le lundi 14 décembre 2026 à 11:05_

> Version partagée : les notes personnelles ne sont pas incluses.

Cette page résume le travail réalisé sur nos projets : ce qui a été livré, l'état d'avancement de chaque projet et les sujets en cours. Elle est mise à jour automatiquement à partir du code, des pull requests et des livraisons. Aucune note personnelle n'y figure. Utilise la recherche pour retrouver un sujet, un client ou un mot-clé dans tout l'historique.

## Résumé pour associés

- **Elevedia** — Cockpit client unifié pour les verticales, avec une configuration vocale canonique.
- **Elevedia** — Parcours d'activation fiabilisé : checklist, parité des agents et garde-fous sur les essais.
- **Elevedia** — Self-service immobilier : essai sans carte, abonnement, activation et attribution du numéro.
- **Elevedia** — Sécurité renforcée : rôles admin, isolation des données et limites anti-abus sur les formulaires publics.
- **Multichannel** — Inbox email fiabilisée : nos propres messages ne sont plus ingérés comme des réponses prospects.
- **Hashtag** — Nouveau backend SEO avec rotation automatique des clés.
- **Momentum** — Interface de focus interactive, gestion des zones/projets et ambiances sonores.
- **Momentum OS** — Dossiers Google Drive reliés aux zones, import de documents en tâches et copie en une tâche.
- **Mail Hub** — Triage email automatique, relances et API locale pour l'interface.
- **Mailspring** — Politique de notification et catégories Gmail/Outlook.
- **Talkify** — Dictée vocale avec mode toggle, démarrage explicite et clés phonétiques insensibles aux accents.
- **Mnemosyne** — Conseiller d'automatisation (routines, fiches sourcées, installateur 0.2).
- **Ideta** — Moteur d'IA hybride local/cloud, avec repli automatique entre les deux.
- **Ops** — Studio vidéo (formats, voix, musique) et infrastructure/Mission Control consolidés.

## dimanche 13 décembre 2026

**1 PR fusionnée · 1 PR ouverte**

### Elevedia — agents vocaux

- **PR fusionnée** · SEO fiches clients P0 — surface unique (308), sitemaps hygiène, noindex thin, schema types

---

## vendredi 11 décembre 2026

**3 PR fusionnées · 5 PR ouvertes**

### Elevedia — agents vocaux

- **PR fusionnée** · Prestations supplémentaires à la création d'un RDV
- **PR fusionnée** · Actions serveur après déploiement + heures réelles du jour dans l'agenda
- **PR fusionnée** · Griser les heures fermées dans la grille agenda
- **PR ouverte** · Réconcilier SMS Factor, voir les refus bloqués, arrêter les retries
- **PR ouverte** · Safe for every voice agent, every vertical

---

## jeudi 10 décembre 2026

**7 PR fusionnées · 8 PR ouvertes**

### Elevedia — agents vocaux

- **PR fusionnée** · Medecins: CIM² Sandron — same-day rules, agenda sources, bulk cancel, staff access, booking submenu/prices
- **PR fusionnée** · Medecins: planifiable resources (technician agenda, public filter, per-resource iCal)
- **PR ouverte** · CIM² resource SQL inherits clinic working hours
- **PR fusionnée** · CIM² resource SQL inherits clinic working hours
- **PR fusionnée** · Collection colors in agenda
- **PR fusionnée** · Ajouter une prestation depuis un RDV
- **PR fusionnée** · CIM2 multi-exam prompt uses one book_appointment call
- **PR fusionnée** · Picker d'ajout de prestation façon Planity

---

## mercredi 9 décembre 2026

**6 PR fusionnées · 8 PR ouvertes**

### Elevedia — agents vocaux

- **PR fusionnée** · Platform admins can manage clinic child tables
- **PR fusionnée** · 'Qui fait quoi ?' matrix in the agenda
- **PR fusionnée** · Per-practitioner agenda colors
- **PR ouverte** · Supabase blackboard + Hermes fleet + HITL
- **PR fusionnée** · Fold the duplicates banner after two groups
- **PR fusionnée** · Open-week agenda — hide closed days behind a « fermé » gap
- **PR ouverte** · QA layer, quality_v2 persistence and admin panel
- **PR fusionnée** · Wave 1 shared motion, MoreSheet, tabs and vertical fixes

---

## mardi 8 décembre 2026

**4 PR fusionnées · 4 PR ouvertes**

### Elevedia — agents vocaux

- **PR fusionnée** · Medecins: annulations 24/48/toutes + SMS validation
- **PR fusionnée** · Agenda plein cadre, plein hauteur — refonte de l'espace de travail
- **PR fusionnée** · Default covers + complete SEO for booking sites
- **PR fusionnée** · Ship public assets in the booking image

---

## lundi 7 décembre 2026

**1 PR fusionnée · 1 PR ouverte**

### Elevedia — agents vocaux

- **PR fusionnée** · Identity, 10-tool MCP gateway and PWA shell

---

## jeudi 3 décembre 2026

**9 PR fusionnées · 9 PR ouvertes**

### Elevedia — agents vocaux

- **PR fusionnée** · MCP agent surface (read + gated writes)
- **PR fusionnée** · Mark MCP surfaces live
- **PR fusionnée** · Re-register workflow
- **PR fusionnée** · Write tokens + client wiring
- **PR fusionnée** · Hermes connected
- **PR fusionnée** · Admin UI for agent tokens and MCP audit

### Momentum OS

- **PR fusionnée** · Momentum core agent surface (read + gated writes)
- **PR fusionnée** · Mark Momentum MCP live
- **PR fusionnée** · Write token + smoke

---

## mercredi 2 décembre 2026

**1 PR fusionnée · 2 PR ouvertes**

### Elevedia — agents vocaux

- **PR fusionnée** · Menu-sync cron authentifié via /internal (CRON_SECRET)
- **PR ouverte** · Cartes santé infra = flotte actuelle (OVH / GEX44 / A6000)

---

## lundi 30 novembre 2026

**1 PR fusionnée · 2 PR ouvertes**

### Elevedia — agents vocaux

- **PR fusionnée** · Extract KB document text on upload for agent context
- **PR ouverte** · Signed link to manage an appointment from SMS

---

## dimanche 29 novembre 2026

**1 PR fusionnée · 1 PR ouverte**

### Elevedia — agents vocaux

- **PR fusionnée** · Knowledge base documents (upload, download, list)

---

## samedi 28 novembre 2026

**7 PR fusionnées · 7 PR ouvertes**

### Elevedia — agents vocaux

- **PR fusionnée** · Retell-like conversation settings + interactions (voice modal, model popover, token tooltip)
- **PR fusionnée** · Ai-design-check — 0 errors on platform, developers, landing
- **PR fusionnée** · Contain Quickstart code column at phone widths
- **PR fusionnée** · Console auth cannot hang the shell (splash loop)
- **PR fusionnée** · Per-agent model catalogue (EU local + GPT + Claude)
- **PR fusionnée** · Provider marks, flags and live stats in the agent builder
- **PR fusionnée** · Portraits for every voice in the agent builder

---

## vendredi 27 novembre 2026

**5 PR fusionnées · 5 PR ouvertes**

### Elevedia — agents vocaux

- **PR fusionnée** · Retell-style agent builder (phase 1)
- **PR fusionnée** · Dense dark agent studio closer to Retell
- **PR fusionnée** · Developers branding + light/dark theme + compact agent bar
- **PR fusionnée** · Full-height dense agent studio
- **PR fusionnée** · Fleet advanced settings (speech, languages, STT, call)

---

## jeudi 26 novembre 2026

**5 PR fusionnées · 5 PR ouvertes**

### Elevedia — agents vocaux

- **PR fusionnée** · Internal fleet console for dashboard agents
- **PR fusionnée** · Password reset and change-password flows
- **PR fusionnée** · Keep all console tabs for staff + one-click project key
- **PR fusionnée** · Staff console key falls back to the internal project
- **PR fusionnée** · Auto-connect staff to the internal project

---

## mardi 24 novembre 2026

**2 PR fusionnées · 2 PR ouvertes**

### Elevedia — agents vocaux

- **PR fusionnée** · Retirer les surfaces resto héritées des verticales non-resto
- **PR fusionnée** · NOTIFY pgrst après migrations platform 0034/0035

---

## lundi 23 novembre 2026

**3 PR fusionnées · 3 PR ouvertes**

### Elevedia — agents vocaux

- **PR fusionnée** · Admin businesses page dit « services », plus « restaurants »
- **PR fusionnée** · Libellés « service » / « établissement » à la place de « restaurant »
- **PR fusionnée** · Libellés cabinet (médecins) et agence (immo)

---

## mercredi 18 novembre 2026

**1 PR fusionnée · 1 PR ouverte**

### Elevedia — agents vocaux

- **PR fusionnée** · Patient reschedule from the calendar, 24 h cutoff

---

## vendredi 13 novembre 2026

**1 PR fusionnée · 1 PR ouverte**

### Elevedia — agents vocaux

- **PR fusionnée** · Growth pages — calculator, 10 comparison/integration pages, referral pilot

---

## jeudi 12 novembre 2026

**1 PR fusionnée · 1 PR ouverte**

### Elevedia — agents vocaux

- **PR fusionnée** · Integration pages, comparison pages and partner funnels

---

## mardi 10 novembre 2026

**8 PR fusionnées · 8 PR ouvertes**

### Elevedia — agents vocaux

- **PR fusionnée** · CRM: a selected call list opens the dense list (no session/time filter)
- **PR fusionnée** · CRM: chunk large PostgREST .in() queries (496-lead list was 414)
- **PR fusionnée** · CRM: label the hover phone as mobile or landline
- **PR fusionnée** · CRM: contact name + role on each call-list row
- **PR fusionnée** · DB: Treg/LinkedIn decision-maker enrichment for call lists
- **PR fusionnée** · DB: safe Treg batch resume (skip existing, stop on 402/429)
- **PR fusionnée** · CRM: restore the Treg contact-search panel on master
- **PR fusionnée** · Play/pause a call from the admin tables

---

## lundi 9 novembre 2026

**21 PR fusionnées · 21 PR ouvertes**

### Elevedia — agents vocaux

- **PR fusionnée** · CRM→MC observability: collision detector + MC contact state + daily report
- **PR fusionnée** · CRM: contact state + email lease at the top of the establishment fiche
- **PR fusionnée** · Collision detector used a jsonb operator on json
- **PR fusionnée** · Collision detector only flags email touchpoints
- **PR fusionnée** · CRM sync: reconcile activities, reply leases, directory backfill, heartbeat
- **PR fusionnée** · CRM: lease badge on the call queue, MC engagement timeline, call-marker stats
- **PR fusionnée** · Reconcile must not rewrite the last-contact timestamp
- **PR fusionnée** · Stage reconcile must not pass base_at=now
- **PR fusionnée** · CRM sync: propagate active leases to newly mapped leads
- **PR fusionnée** · CRM: choose the call list on /a-appeler (newest list by default)
- **PR fusionnée** · CRM: order active lists by creation date for the selector default
- **PR fusionnée** · CRM: show the vertical (Immo/Resto/Medical) on each call list
- **PR fusionnée** · CRM: restore the hover context card on /a-appeler rows
- **PR fusionnée** · DB: build real-agency call lists (immo filter + size estimate)
- **PR fusionnée** · Enrichment: extract team size from the website (agency lead quality)
- **PR fusionnée** · DB: use the website-extracted team size in the agency list builder
- **PR fusionnée** · CRM: show manager and verified team size in the call-list hover
- **PR fusionnée** · DB: default team-size extraction to the opencode-go/DeepSeek pool
- **PR fusionnée** · DB: repeatable per-vertical lead sourcing (configs + role-aware extraction)
- **PR fusionnée** · DB: enrich a call list in position order

### Multichannel — outreach

- **PR fusionnée** · CRM sync: push email events, retire legacy blocker sweep, keep CRM deferrals

---

## dimanche 8 novembre 2026

**4 PR fusionnées · 4 PR ouvertes**

### Elevedia — agents vocaux

- **PR fusionnée** · CRM → MC: outcome-driven contact leases (2j/7j/90j/DNC) + pause/cancel + one list per campaign
- **PR fusionnée** · CRM: call-started lease, reply out of the queue, call-list outcome activities

### Multichannel — outreach

- **PR fusionnée** · Filter conversations by campaign
- **PR fusionnée** · Engine: defer touchpoints during short CRM contact leases

---

## vendredi 6 novembre 2026

**1 PR fusionnée · 1 PR ouverte**

### Multichannel — outreach

- **PR fusionnée** · Reject multi-line subjects and gate sequence activation on preflight

---

## mercredi 4 novembre 2026

**6 PR fusionnées · 6 PR ouvertes**

### Multichannel — outreach

- **PR fusionnée** · Declare enrichment provider API key fields
- **PR fusionnée** · Convert synced signals to leads with explicit email
- **PR fusionnée** · Bench: add B2B enrichment provider benchmark

### Elevedia — agents vocaux

- **PR fusionnée** · Show today's tasks in a popup on login
- **PR fusionnée** · Fiche propriétaire (email/DOB) + jours de visite multi-créneaux et 2-4 semaines
- **PR fusionnée** · Open a 28-day availability window for a listing

---

## mardi 3 novembre 2026

**1 PR fusionnée · 1 PR ouverte**

### Elevedia — agents vocaux

- **PR fusionnée** · Garde anti double-booking sur les « RDV à valider »

---

## lundi 2 novembre 2026

**4 PR fusionnées · 4 PR ouvertes**

### Elevedia — agents vocaux

- **PR fusionnée** · Patient record completion + practical info on the booking site
- **PR fusionnée** · Confirm a second booking when the phone already has an upcoming one
- **PR fusionnée** · Cahier IDR — agenda live, messages, biens, plages de visite, mobile
- **PR fusionnée** · Admin transcript: show engine clips and silences

---

## dimanche 1 novembre 2026

**1 PR fusionnée · 1 PR ouverte**

### Elevedia — agents vocaux

- **PR fusionnée** · SMS Factor partout — ledger provider-neutre, MO/DLR/STOP, CRM

---

## samedi 31 octobre 2026

**7 PR fusionnées · 7 PR ouvertes**

### Elevedia — agents vocaux

- **PR fusionnée** · Multi-vertical voice bridge
- **PR fusionnée** · Medical voice appointments create the patient
- **PR fusionnée** · Bird adapter + signed webhook
- **PR fusionnée** · Phonic voice picker for the demo agents
- **PR fusionnée** · Route outbound SMS through Bird when SMS_PROVIDER=bird
- **PR fusionnée** · SMS Factor adapter + provider switch
- **PR fusionnée** · Redeploy API when app-sms changes

---

## vendredi 30 octobre 2026

**1 PR fusionnée · 1 PR ouverte**

### Elevedia — agents vocaux

- **PR fusionnée** · Resto demo in hub + /v1/voice/tools bridge; fix immo tools

---

## lundi 26 octobre 2026

**1 PR fusionnée · 1 PR ouverte**

### Elevedia — agents vocaux

- **PR fusionnée** · Self-serve voice agents — vérité d'activation, rollback flows, spine lifecycle, contrat d'essai

---

## vendredi 23 octobre 2026

**3 PR fusionnées · 3 PR ouvertes**

### Elevedia — agents vocaux

- **PR fusionnée** · Complete births with retention policy and pre-exam instructions
- **PR fusionnée** · Formal verification: exhaustive flow explorer + call lifecycle model + agent charters
- **PR fusionnée** · Reclassify missing greeting_end as hangup-during-greeting

---

## jeudi 22 octobre 2026

**14 PR fusionnées · 7 PR ouvertes**

### Elevedia — agents vocaux

- **PR fusionnée** · Acquisition provenance — lead → restaurant link, cold_email/reseau_direct
- **PR fusionnée** · Plus de fausses répétitions dans les transcriptions d'appel
- **PR fusionnée** · Le juge LLM en 2e ligne de la fiche agent
- **PR fusionnée** · Golden v1.9 — adresse à l'annonce, date de naissance, confirmation du numéro (cahier IDR)
- **PR fusionnée** · Reject truncated Belgian mobile numbers (silent SMS block)
- **PR fusionnée** · CRM directory freshness and platform detection migrations
- **PR fusionnée** · Variable {{outil}} dans l'outreach (plateforme métier détectée)
- **PR fusionnée** · Une heure tapée entre 1h00 et 1h59 un jour de changement d'heure n'est plus décalée
- **PR ouverte** · Day bounds independent of the server clock (rebase of #511)
- **PR fusionnée** · Day bounds independent of the server clock (rebase of #511)
- **PR fusionnée** · Le bandeau « retard » de l'accueil affiche ses refus en phrase lisible
- **PR fusionnée** · Thème nuit — les textes bleu marine redeviennent lisibles partout
- **PR fusionnée** · A filled honeypot must not fake a confirmation (autofill false positive)
- **PR fusionnée** · Fail2ban bans caused by missing PWA assets
- **PR fusionnée** · Honeypot returns the guard error (follow-up #688)

---

## mercredi 21 octobre 2026

**4 PR fusionnées · 5 PR ouvertes · 1 tâche**

### Elevedia — agents vocaux

- **PR fusionnée** · Client cockpit with canonical voice config (all five verticals)
- **PR fusionnée** · Install app-conductor in the dashboard Docker deps stage
- **PR fusionnée** · Dependency-aware setup checklist on all agent pages
- **Tâche** · Agent vocal : transfert d'appel, mise en mute et SMS de confirmation — Spécifications issues de la note du jour : transfert de l'agent vers le portable du restaurateur, mise en mute pour écouter la conversation, et SMS de confirmation au client.
- **PR ouverte** · Unify the client chat with the guided funnel
- **PR fusionnée** · Unify the client chat with the guided funnel

---

## mardi 20 octobre 2026

**2 PR fusionnées · 2 PR ouvertes**

### Elevedia — agents vocaux

- **PR fusionnée** · Hallucinations Whisper, étapes explicites, opportunité manquante
- **PR fusionnée** · Pas de match par préfixe sur un nom à un seul mot

---

## lundi 19 octobre 2026

**8 PR fusionnées · 9 PR ouvertes**

### Elevedia — agents vocaux

- **PR ouverte** · Plus de fausses répétitions dans les transcriptions d'appel
- **PR fusionnée** · Journal vocal — dicter une interaction sans formulaire
- **PR fusionnée** · Laisser /api/voice-log atteindre son auth token
- **PR fusionnée** · Extraction vocale sur Gemma-4 local (Anthropic HS)
- **PR fusionnée** · Schéma vocal tolérant (nulls Gemma-4) + Groq gpt-oss-120b
- **PR fusionnée** · L'annulation vocal supprime aussi l'établissement créé
- **PR fusionnée** · Normalise la raison de perte avant l'enum Postgres
- **PR fusionnée** · Résolveur vocal — pas de match sur un token générique court
- **PR fusionnée** · Groq chat opt-in + erreur LLM lisible

---

## dimanche 18 octobre 2026

**3 PR fusionnées**

### Elevedia — agents vocaux

- **PR fusionnée** · Un seul SMS par annulation de série
- **PR fusionnée** · Rappel de visite H-2 coupable par agence (cahier IDR 14-10)
- **PR fusionnée** · Book-visit enregistre la date de naissance du visiteur (cahier IDR 14-10)

---

## samedi 17 octobre 2026

**1 PR ouverte**

### Elevedia — agents vocaux

- **PR ouverte** · Portage de numéro en self-service (resto) — parcours client, file admin, relances

---

## vendredi 16 octobre 2026

**2 PR fusionnées · 3 PR ouvertes**

### Elevedia — agents vocaux

- **PR ouverte** · Un seul SMS par annulation de série
- **PR fusionnée** · Fenêtres par prestation, RDV chaînés multi-collaborateurs, droits staff, timeline
- **PR fusionnée** · Statut de ship du patch moteur médecins (e797e9d, LIVRÉ)

---

## mercredi 14 octobre 2026

**3 PR ouvertes**

### Elevedia — agents vocaux

- **PR ouverte** · Rappel de visite H-2 coupable par agence (cahier IDR 14-10)
- **PR ouverte** · Book-visit enregistre la date de naissance du visiteur (cahier IDR 14-10)
- **PR ouverte** · Golden v1.9 — adresse à l'annonce, date de naissance, confirmation du numéro (cahier IDR)

---

## jeudi 1 octobre 2026

**8 PR fusionnées · 8 PR ouvertes**

### Elevedia — agents vocaux

- **PR fusionnée** · Dashboard P1 — tickets de table, clients, appels
- **PR fusionnée** · Réglages resto — les choix client pilotent le flow golden (v2)
- **PR fusionnée** · Liste d'attente gatée par la clé catalogue medecins.waitlist.enabled
- **PR fusionnée** · L'assistant self-serve du restaurateur — chat d'abord, garde-fous intacts
- **PR fusionnée** · Consignes pré-examen par acte (CIM² v1)
- **PR fusionnée** · Appointments.prestation_id — le RDV porte l'acte (consignes voix)
- **PR fusionnée** · Capacités bornées, prompt client, verdict du run + montage services
- **PR fusionnée** · Médecins + notaire montés (même coquille)

---

## mercredi 30 septembre 2026

**4 PR fusionnées · 5 PR ouvertes**

### Elevedia — agents vocaux

- **PR ouverte** · Registry(diagrammes): specs flux-appel (gabarit schémas tldraw)
- **PR fusionnée** · SSI-4 — onboarding immo : étape formule + reprise au bon endroit
- **PR fusionnée** · KDS Baba P1 : n° de table figé + passe bar « Plat prêt » + alertes par poste
- **PR fusionnée** · Dashboards clients depuis demo.elevedia.be sans accès admin
- **PR fusionnée** · Resto births get their public booking_slug

---

## mardi 29 septembre 2026

**10 PR fusionnées · 10 PR ouvertes**

### Elevedia — agents vocaux

- **PR fusionnée** · Clonage de voix + cartes voix sur la page agent (alignement phase A)
- **PR fusionnée** · Page agent alignée sur les 4 autres verticales (phase B)
- **PR fusionnée** · Dashboard: marquer les tours agent non prononcés (transcription)
- **PR fusionnée** · Passer full_name au createUser — la naissance médecins mourait à l'étape 1
- **PR fusionnée** · Parité — colonne notifications, schéma Drizzle, garde naissance (phase C)
- **PR fusionnée** · SSI-1 (v1) — essai sans carte : cap des appels test + un essai par téléphone
- **PR fusionnée** · Ops(birth): banc de naissance médecins versionné (smoke dev)
- **PR fusionnée** · SSI-2 — checkout abonnement immo → activation automatique
- **PR fusionnée** · La recette bloquante ne se mettait plus en file depuis le 26-09
- **PR fusionnée** · SSI-3 (immo) — une seule source de prix + portail self-service

---

## lundi 28 septembre 2026

**2 PR fusionnées · 2 PR ouvertes**

### Elevedia — agents vocaux

- **PR fusionnée** · Clonage de voix client via Gradium (4 dashboards)
- **PR fusionnée** · SSI-0 (D2) — le DID se claim à l'activation, plus à la naissance

---

## dimanche 27 septembre 2026

**1 PR fusionnée · 1 PR ouverte**

### Elevedia — agents vocaux

- **PR fusionnée** · Duplex_resume + registre de comportement — les naissances héritent de tous les fixes

---

## samedi 26 septembre 2026

**4 PR fusionnées · 6 PR ouvertes**

### Elevedia — agents vocaux

- **PR fusionnée** · Quota atteint = surconsommation comptée, jamais de pause
- **PR fusionnée** · La migration quota-overage cible consume_minutes (pas consume_new_call_minutes)
- **PR fusionnée** · Quota atteint = surconsommation comptée, jamais de pause
- **PR ouverte** · Une relance sur 5xx/timeout — la confirmation ne part plus en fumée
- **PR ouverte** · Le juge LLM en 2e ligne de la fiche agent
- **PR fusionnée** · Parité de la page /agent avec le client resto

---

## vendredi 25 septembre 2026

**6 PR fusionnées · 6 PR ouvertes**

### Elevedia — agents vocaux

- **PR fusionnée** · Résa invité sans compte sur le site public
- **PR fusionnée** · Parité admin Imovia ↔ Elevedia : agences, analytics, rapports, usage
- **PR fusionnée** · Admin Imovia : page Agents vocaux (liste + fiche agent canonique)
- **PR fusionnée** · Admin Imovia — vérif agents : bug sync numéros, numéro assignable, horaires d'ouverture
- **PR fusionnée** · Admin Imovia — garde-fou numéros : le pool ne peut plus voler un numéro d'une autre verticale
- **PR fusionnée** · HOTFIX — garde-fou pool : basé sur le trunk LiveKit, pas la connexion Telnyx

---

## jeudi 24 septembre 2026

**2 PR ouvertes**

### Elevedia — agents vocaux

- **PR ouverte** · Variable {{outil}} dans l'outreach (plateforme métier détectée)
- **PR ouverte** · Crm_directory_plateformes — plateformes métier des fiches (détection, annuaires, file)

---

## mercredi 23 septembre 2026

**13 PR fusionnées · 14 PR ouvertes**

### Elevedia — agents vocaux

- **PR ouverte** · Security(db): lock down users, definer functions, RLS (migrations NOT applied)
- **PR fusionnée** · Security: lock admin server actions + app_metadata role checks
- **PR fusionnée** · Security: backend fixes (Mollie, SMS pumping, SSRF, IDOR, fail-closed crons)
- **PR fusionnée** · Security(crm): app_metadata roles + ownership checks
- **PR fusionnée** · Security: OAuth callbacks, immo roles, fail-closed crons, tenant filters
- **PR fusionnée** · Public booking limits, customer no-overwrite, server-proven onboarding phone
- **PR fusionnée** · Dashboard: touch-first pass (tablette, doigts, mots simples)
- **PR fusionnée** · Nouveaux agents nés avec la voix Cartesia Inès
- **PR fusionnée** · Cap anonymous order creation (anti SMS/email/kitchen abuse)
- **PR fusionnée** · Sec: CRM gcal OAuth state signing, .env ignore, sharp 0.35.4
- **PR fusionnée** · Close birth parity gaps (immo admin wizard, notaire golden, fr+nl, demos)
- **PR fusionnée** · Sec: invisible anti-bot guard on public forms + medecins signup limits
- **PR fusionnée** · Cartesia credit tracking + premium-voice fallback alert

### Multichannel — outreach

- **PR fusionnée** · Never ingest our own mail as a prospect reply

---

## Répertoire

- **Elevedia** (produit) — Agents vocaux IA pour six verticales : resto, immo, médecins, dentistes, coiffeurs et notaires. · alias : agents vocaux, voix
- **Imovia** (client) — Client immobilier — base, dashboard admin et agents vocaux. · alias : Immo
- **IDR** (client) — Client immobilier — cahier des charges, visites et rappels. · alias : cahier IDR
- **Baba** (client) — Client restaurant — agent vocal et écran cuisine (KDS). · alias : KDS Baba
- **Jacob** (client) — Client restaurant — agent vocal et réservations.
- **Hashtag CBD** (client) — Client e-commerce — synchronisation Hiboutik ↔ Shopify, images produit et SEO. · alias : Hashtag
- **Multichannel** (produit) — Prospection et inbox email multicanale. · alias : outreach, Layton Multichannel
- **Layton** (produit) — Plateforme de signaux d'intention B2B. · alias : intent signals
- **Momentum** (produit) — Moteur de momentum personnel natif Omarchy : score, série, focus. · alias : score, focus
- **Momentum OS** (produit) — Version app de Momentum (React, Electron, Supabase). · alias : MomentumOS
- **Mail Hub** (produit) — Tri et alertes email multi-comptes, en lecture seule. · alias : mailhub
- **Mailspring** (produit) — Client email open source adapté à Mail Hub.
- **Mnemosyne** (produit) — Assistant d'automatisation qui observe l'écran et propose des workflows. · alias : Mnémosyne
- **Talkify** (produit) — Dictée vocale locale et privée pour Omarchy. · alias : dictée, speech-to-text
- **Ideta Cyber** (produit) — Moteur LLM hybride local/cloud pour un projet cyber. · alias : Ideta, cyber
- **Ops** (fonction) — Infrastructure, Mission Control, handbook, sites clients et studio vidéo. · alias : Mission Control, infra, vidéo
- **Restaurants** (verticale) — Verticale restauration : commandes, réservations et KDS. · alias : resto
- **Immobilier** (verticale) — Verticale immobilier : visites, rappels et gestion locative. · alias : immo
- **Médecins** (verticale) — Verticale médecins : rendez-vous, consignes et listes d'attente. · alias : médecin
- **Dentistes** (verticale) — Verticale dentistes : rendez-vous et parcours patient. · alias : dentiste
- **Coiffeurs** (verticale) — Verticale coiffeurs : réservations et blocs de temps. · alias : coiffeur
- **Notaires** (verticale) — Verticale notaires : rendez-vous et dossiers. · alias : notaire
- **SSI** (acronyme) — Parcours self-service : essai, abonnement, activation et numéro. · alias : self-service
- **KDS** (acronyme) — Kitchen Display System — écran cuisine pour les commandes. · alias : écran cuisine
- **CRM** (acronyme) — Gestion de la relation client.
- **DID** (acronyme) — Numéro de téléphone direct attribué à un agent. · alias : numéro direct
- **RLS** (acronyme) — Sécurité au niveau des lignes dans la base de données.
- **HDS** (acronyme) — Hébergement de données de santé.
- **NIS2** (acronyme) — Directive européenne de cybersécurité.
