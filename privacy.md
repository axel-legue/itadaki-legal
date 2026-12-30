---
title: "Politique de confidentialité"
---
[English version below](#english)

# Politique de confidentialité — Itadaki

**Dernière mise à jour :** 01/10/2026

Itadaki respecte ta vie privée. Cette politique explique quelles données sont traitées, pourquoi, par qui et combien de temps, ainsi que les droits dont tu disposes.

## 1) Responsable du traitement
**Éditeur :** Axel Legué (développeur indépendant)
**Contact :** itadaki.app@gmail.com
**Pays :** France

## 2) Principe : tes données restent sur ton appareil
Tes recettes, menus, listes de courses et préférences sont enregistrés **localement sur ton appareil**. L’éditeur n’y a pas accès.

L’application fonctionne **sans compte**. Une **connexion facultative** (Google ou e-mail) est proposée (voir section 3.2). Certaines fonctionnalités font appel à des services tiers, décrits ci-dessous.

## 3) Données traitées

### 3.1 Données que tu fournis
- **Contenu de recette** que tu saisis ou modifies (titre, ingrédients, étapes, photos, etc.) : stocké uniquement sur ton appareil.
- **Photos** prises ou choisies pour l’**import de recette par IA** : envoyées au service d’IA pour analyse (voir section 6).
- **Liens (URL) de recettes** et, pour les publications de réseaux sociaux (ex. Instagram, TikTok), **le texte de la publication** : envoyés au service d’IA lorsque l’import par lien le nécessite (voir section 6).
- **Identifiants WebDAV** (adresse du serveur, nom d’utilisateur, mot de passe) si tu configures cette sauvegarde : stockés sur ton appareil, le mot de passe étant chiffré.

### 3.2 Connexion (facultative)
Tu peux te connecter **avec Google** ou **avec ton adresse e-mail** :
- **avec Google**, nous recevons via **Firebase Authentication** : un **identifiant unique**, ton **adresse e-mail** et ton **nom d’affichage** ;
- **avec ton e-mail**, ton adresse est transmise à notre prestataire **Brevo** pour t’envoyer un **code de connexion à usage unique**. Ce code est conservé sous forme hachée (non lisible) au plus 24 heures. Un compte Firebase Authentication est créé avec ton adresse e-mail, et une empreinte non réversible de cette adresse est conservée pour rattacher tes connexions suivantes au même compte.

Ce compte sert uniquement à conserver tes **compteurs d’utilisation** (nombre d’imports IA et d’imports web utilisés) dans **Cloud Firestore**, pour qu’ils suivent ton compte d’un appareil à l’autre. **Tes recettes ne sont pas envoyées sur nos serveurs.**

### 3.3 Sauvegarde (facultative, à ton initiative)
Tu peux exporter ou sauvegarder tes données :
- **vers un fichier** à l’emplacement de ton choix ;
- **vers Google Drive** : la sauvegarde est placée dans un **dossier privé réservé à l’application** (autorisation `drive.appdata`) ; l’application n’a pas accès au reste de ton Drive ;
- **vers un serveur WebDAV** que tu choisis.

Ces sauvegardes sont transmises directement de ton appareil vers le service choisi ; l’éditeur n’y a pas accès. Leur conservation relève de ce service et de toi.

### 3.4 Données collectées automatiquement
- **Diagnostic (Firebase Crashlytics)** : rapports de plantage et rapports d’erreurs non bloquantes (ex. échec d’un achat, d’une connexion ou d’un import par IA), trace technique, modèle d’appareil, version d’Android et de l’application, ainsi que des informations techniques utiles au diagnostic (statut d’abonnement, origine de l’installation, version du Play Store) et le parcours dans l’écran d’abonnement (affichage, début, réussite ou échec d’un achat) qui précède l’erreur.
- **Identifiant de compte** : si tu es connecté, les rapports de diagnostic sont associés à l’**identifiant technique de ton compte** (jamais à ton e-mail ni à ton nom), afin de pouvoir retrouver et corriger un problème que tu nous signales.
- **Achats (Google Play Billing)** : statut de ton abonnement et informations de transaction, gérés par Google Play. L’éditeur ne reçoit **jamais** tes coordonnées bancaires.
- **Protection du service (Firebase App Check / Play Integrity)** : vérification que les requêtes proviennent bien de l’application authentique, afin d’éviter les abus des services d’IA.
- **Configuration à distance (Firebase Remote Config)** : récupération de paramètres techniques de l’application (ex. choix du modèle d’IA).

L’application **n’affiche pas de publicité**, n’utilise **aucun outil de mesure d’audience** ni traceur publicitaire, et ne vend pas tes données.

## 4) Finalités et bases légales (RGPD)

| Finalité | Données | Base légale |
|---|---|---|
| Fournir les fonctionnalités de l’app (recettes, menus, liste de courses) | Contenu saisi (local) | Exécution du contrat |
| Importer une recette par IA (photo ou lien) | Photos, URL, texte de publication | Exécution du contrat (fonctionnalité que tu déclenches) |
| Connexion (Google ou e-mail) et synchronisation des compteurs d’utilisation | Identifiant, e-mail, nom (Google), code de connexion haché, compteurs | Exécution du contrat |
| Sauvegarde Google Drive / WebDAV | Tes données exportées, identifiants WebDAV | Exécution du contrat (à ta demande) |
| Gérer les abonnements | Statut d’abonnement, transactions | Exécution du contrat et obligations légales |
| Corriger les bugs et assurer la stabilité | Données de diagnostic | Intérêt légitime |
| Protéger le service contre les abus | Données d’intégrité de l’appareil et de l’app | Intérêt légitime |

## 5) Destinataires et sous-traitants
Nous ne vendons ni ne louons tes données. Elles peuvent être traitées par :
- **Google Firebase** (Authentication, Cloud Firestore, Crashlytics, App Check, Remote Config, Firebase AI Logic) ;
- **Google Cloud** (Cloud Functions, région europe-west1, et API Gemini via Vertex AI) pour l’import par IA et la connexion par e-mail ;
- **Google** (API Gemini, via Firebase AI Logic) pour l’import par IA ;
- **Brevo** (France) pour l’envoi des codes de connexion par e-mail ;
- **Google Play** (paiements et abonnements) ;
- **Google Drive** ou **ton serveur WebDAV**, uniquement si tu actives la sauvegarde correspondante.

Les prestataires Google peuvent traiter des données **en dehors de l’Union européenne**, notamment aux États-Unis. Ces transferts sont encadrés par des garanties appropriées (Data Privacy Framework UE–États-Unis et/ou clauses contractuelles types de la Commission européenne), conformément aux conditions de Google.

## 6) Import par IA : photos, liens et texte
Lorsque tu déclenches un import par IA :
- les **photos** (ou le **texte de la publication** et son **URL** pour un import par lien) sont envoyés à **Google Gemini** pour en extraire une recette structurée, via nos **Cloud Functions** (Vertex AI) ou via **Firebase AI Logic** selon ton offre ;
- **l’éditeur ne conserve aucune copie** de ces contenus sur ses serveurs (seuls tes compteurs d’utilisation sont mis à jour) ; la recette obtenue et les photos restent sur ton appareil ;
- Google traite ces contenus pour générer la réponse, selon ses propres conditions applicables à l’API Gemini ;
- le résultat peut contenir des erreurs : vérifie-le et corrige-le avant usage (quantités, allergènes, cuisson, etc.).

> Conseil : évite de photographier des éléments contenant des informations personnelles (visages, adresses, documents officiels).

## 7) Durées de conservation
- **Recettes et contenu saisi** : sur ton appareil, jusqu’à ce que tu les supprimes ou désinstalles l’application.
- **Photos et textes envoyés à l’IA** : non conservés par l’éditeur ; traités par Google le temps de générer la réponse, selon ses conditions.
- **Compte, compteurs d’utilisation et empreinte de l’adresse e-mail** (si tu t’es connecté) : jusqu’à la suppression de ton compte sur demande (voir section 8).
- **Codes de connexion par e-mail** : 24 heures au plus.
- **Données de diagnostic (Crashlytics)** : 90 jours.
- **Achats et abonnements** : selon les règles de Google Play et les obligations légales (comptables notamment).
- **Sauvegardes Drive / WebDAV** : tant que tu les conserves sur le service choisi.

## 8) Tes droits
Conformément au RGPD et à la loi Informatique et Libertés, tu disposes des droits d’**accès**, de **rectification**, d’**effacement**, de **limitation**, d’**opposition**, de **portabilité**, du droit de **retirer ton consentement** à tout moment, et du droit de définir des directives relatives au sort de tes données après ton décès.

Pour exercer ces droits, ou **demander la suppression de ton compte et des données associées** : **itadaki.app@gmail.com**. Indique l’adresse e-mail utilisée pour te connecter (compte Google ou connexion par e-mail). Nous répondons dans un délai d’un mois.

Tu peux aussi, à tout moment et sans nous contacter :
- te **déconnecter** de ton compte dans l’application ;
- supprimer tes recettes ou **désinstaller l’application** pour effacer les données locales ;
- si tu t’es connecté avec Google, révoquer l’accès d’Itadaki à ton compte Google depuis les paramètres de ton compte Google (Sécurité → Applications tierces).

Si tu estimes que tes droits ne sont pas respectés, tu peux introduire une réclamation auprès de la **CNIL** (www.cnil.fr).

## 9) Mineurs
L’application s’adresse à un public général. Si tu as moins de 15 ans, demande l’accord d’un parent avant de te connecter ou de souscrire un abonnement.

## 10) Sécurité
Nous mettons en œuvre des mesures raisonnables pour protéger tes données : chiffrement des échanges (HTTPS), chiffrement local du mot de passe WebDAV, vérification App Check, et minimisation des données collectées. Aucun système n’est toutefois infaillible.

## 11) Modifications
Cette politique peut être mise à jour, notamment en cas d’évolution des fonctionnalités. La date de « Dernière mise à jour » sera modifiée en conséquence et, en cas de changement important, tu en seras informé dans l’application.

---

<a id="english"></a>

# Privacy Policy — Itadaki (English)

**Last updated:** October 1, 2026

*Translation of the French version above.*

Itadaki respects your privacy. This policy explains what data is processed, why, by whom and for how long, as well as the rights you have.

## 1) Data controller
**Publisher:** Axel Legué (independent developer)
**Contact:** itadaki.app@gmail.com
**Country:** France

## 2) Principle: your data stays on your device
Your recipes, meal plans, shopping lists and preferences are stored **locally on your device**. The publisher has no access to them.

The app works **without an account**. An **optional sign-in** (Google or email) is offered (see section 3.2). Some features rely on third-party services, described below.

## 3) Data processed

### 3.1 Data you provide
- **Recipe content** you enter or edit (title, ingredients, steps, photos, etc.): stored only on your device.
- **Photos** taken or chosen for **AI recipe import**: sent to the AI service for analysis (see section 6).
- **Recipe links (URLs)** and, for social media posts (e.g. Instagram, TikTok), **the text of the post**: sent to the AI service when the link import requires it (see section 6).
- **WebDAV credentials** (server address, username, password) if you set up this backup: stored on your device, with the password encrypted.

### 3.2 Sign-in (optional)
You can sign in **with Google** or **with your email address**:
- **with Google**, we receive through **Firebase Authentication**: a **unique identifier**, your **email address** and your **display name**;
- **with your email**, your address is passed to our provider **Brevo** to send you a **single-use sign-in code**. This code is kept in hashed (unreadable) form for 24 hours at most. A Firebase Authentication account is created with your email address, and a non-reversible fingerprint of that address is kept to link your later sign-ins to the same account.

This account is only used to keep your **usage counters** (number of AI imports and web imports used) in **Cloud Firestore**, so that they follow your account from one device to another. **Your recipes are not sent to our servers.**

### 3.3 Backup (optional, at your initiative)
You can export or back up your data:
- **to a file** in the location of your choice;
- **to Google Drive**: the backup is placed in a **private folder reserved for the app** (`drive.appdata` permission); the app has no access to the rest of your Drive;
- **to a WebDAV server** of your choice.

These backups are sent directly from your device to the chosen service; the publisher has no access to them. How long they are kept depends on that service and on you.

### 3.4 Data collected automatically
- **Diagnostics (Firebase Crashlytics)**: crash reports and non-blocking error reports (e.g. a failed purchase, sign-in or AI import), stack trace, device model, Android and app versions, as well as technical information useful for diagnosis (subscription status, installation source, Play Store version) and the steps on the subscription screen (display, start, success or failure of a purchase) that precede the error.
- **Account identifier**: if you are signed in, diagnostic reports are associated with your account's **technical identifier** (never with your email or name), so that we can find and fix a problem you report to us.
- **Purchases (Google Play Billing)**: your subscription status and transaction information, managed by Google Play. The publisher **never** receives your bank details.
- **Service protection (Firebase App Check / Play Integrity)**: checks that requests come from the genuine app, to prevent abuse of the AI services.
- **Remote configuration (Firebase Remote Config)**: retrieval of the app's technical settings (e.g. choice of AI model).

The app **shows no ads**, uses **no audience measurement tool** or advertising tracker, and does not sell your data.

## 4) Purposes and legal bases (GDPR)

| Purpose | Data | Legal basis |
|---|---|---|
| Provide the app's features (recipes, meal plans, shopping list) | Content you enter (local) | Performance of the contract |
| Import a recipe with AI (photo or link) | Photos, URL, post text | Performance of the contract (feature you trigger) |
| Sign-in (Google or email) and syncing of usage counters | Identifier, email, name (Google), hashed sign-in code, counters | Performance of the contract |
| Google Drive / WebDAV backup | Your exported data, WebDAV credentials | Performance of the contract (at your request) |
| Manage subscriptions | Subscription status, transactions | Performance of the contract and legal obligations |
| Fix bugs and ensure stability | Diagnostic data | Legitimate interest |
| Protect the service against abuse | Device and app integrity data | Legitimate interest |

## 5) Recipients and processors
We neither sell nor rent your data. It may be processed by:
- **Google Firebase** (Authentication, Cloud Firestore, Crashlytics, App Check, Remote Config, Firebase AI Logic);
- **Google Cloud** (Cloud Functions, europe-west1 region, and the Gemini API through Vertex AI) for AI import and email sign-in;
- **Google** (Gemini API, through Firebase AI Logic) for AI import;
- **Brevo** (France) to send sign-in codes by email;
- **Google Play** (payments and subscriptions);
- **Google Drive** or **your WebDAV server**, only if you turn on the corresponding backup.

Google's services may process data **outside the European Union**, including in the United States. These transfers are governed by appropriate safeguards (EU–US Data Privacy Framework and/or the European Commission's standard contractual clauses), in accordance with Google's terms.

## 6) AI import: photos, links and text
When you start an AI import:
- the **photos** (or the **text of the post** and its **URL** for a link import) are sent to **Google Gemini** to extract a structured recipe, through our **Cloud Functions** (Vertex AI) or through **Firebase AI Logic** depending on your plan;
- **the publisher keeps no copy** of this content on its servers (only your usage counters are updated); the resulting recipe and the photos stay on your device;
- Google processes this content to generate the response, under its own terms applicable to the Gemini API;
- the result may contain errors: check and correct it before use (quantities, allergens, cooking, etc.).

> Tip: avoid photographing anything that contains personal information (faces, addresses, official documents).

## 7) Retention periods
- **Recipes and content you enter**: on your device, until you delete them or uninstall the app.
- **Photos and text sent to the AI**: not kept by the publisher; processed by Google for as long as it takes to generate the response, under its terms.
- **Account, usage counters and email address fingerprint** (if you signed in): until your account is deleted on request (see section 8).
- **Email sign-in codes**: 24 hours at most.
- **Diagnostic data (Crashlytics)**: 90 days.
- **Purchases and subscriptions**: according to Google Play's rules and legal obligations (accounting in particular).
- **Drive / WebDAV backups**: for as long as you keep them on the chosen service.

## 8) Your rights
Under the GDPR and the French Data Protection Act, you have the rights of **access**, **rectification**, **erasure**, **restriction**, **objection** and **portability**, the right to **withdraw your consent** at any time, and the right to set instructions about what happens to your data after your death.

To exercise these rights, or to **request the deletion of your account and the associated data**: **itadaki.app@gmail.com**. State the email address you used to sign in (Google account or email sign-in). We reply within one month.

You can also, at any time and without contacting us:
- **sign out** of your account in the app;
- delete your recipes or **uninstall the app** to erase local data;
- if you signed in with Google, revoke Itadaki's access to your Google account from your Google account settings (Security → Third-party apps).

If you believe your rights are not being respected, you can lodge a complaint with the **CNIL**, the French data protection authority (www.cnil.fr).

## 9) Minors
The app is intended for a general audience. If you are under 15, ask a parent for permission before signing in or subscribing.

## 10) Security
We take reasonable measures to protect your data: encrypted communications (HTTPS), local encryption of the WebDAV password, App Check verification, and minimization of the data collected. However, no system is infallible.

## 11) Changes
This policy may be updated, in particular when features change. The “Last updated” date will be changed accordingly and, in the event of a significant change, you will be informed in the app.
