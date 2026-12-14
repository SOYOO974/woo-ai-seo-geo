# AGENTS.md — WooCommerce AI SEO & GEO Optimization (WASGO v4.9)

> **Règle de maintenance du contexte** : Ce fichier est plafonné à **`<= 15 000` octets** (Profil 2 — Extension publique SOYOO). Zéro secret, clé API, token GitHub, URL privée ou donnée client dans ce dépôt public (`SOYOO974/woo-ai-seo-geo`).

---

## 1. Invariants Techniques Non-Négociables & Garde-Fous

1. **Sanctuarisation & Découplage Produit** :
   - Source de vérité unique : `C:\Antigravity\woo-plugins\woo-ai-seo-geo`. Interdiction de coder en dur des identifiants, clés API ou règles spécifiques à un site client dans le cœur du plugin ; tout passe par `WASGO_Settings` ou `apply_filters()`.
2. **Sécurité Dépôt Public & Zéro Token en Clair** :
   - Aucune clé OpenAI, Gemini, Magnific, Higgsfield ni aucun GitHub PAT en clair dans le dépôt.
   - L'authentification PUC v5.6 optionnelle (si repo privé) repose uniquement sur la constante `WASGO_GITHUB_ACCESS_TOKEN` définie dans `wp-config.php`.
3. **Zéro Déploiement FTP par Défaut & Release PUC v5.6** :
   - Interdiction de déployer par FTP/SFTP sans demande explicite. Distribution via **GitHub Releases** (`SOYOO974/woo-ai-seo-geo`, `enableReleaseAssets()`).
   - Packaging ZIP strictement POSIX (`/`) — jamais `Compress-Archive` PowerShell.
4. **Architecture Logs `WC_Logger` (Zéro Bloat `wp_posts` depuis v4.4)** :
   - Ne jamais réintroduire d'insertion de logs en CPT `wasgo_log` dans `wp_posts`/`wp_postmeta`. Tous les journaux transitent par `wc_get_logger()` (sources `wasgo-image` et `wasgo-content`), lus via `fseek` arrière (< 1 Mo RAM).
5. **Pipeline Images Multi-Providers & Auto-Fallback Gemini (v4.5–v4.9)** :
   - Toute intégration image implémente `WASGO_Image_Provider_Interface` via `WASGO_Image_Provider_Factory` (`magnific` Nano Banana Pro `imagen-nano-banana-2`, `higgsfield`, `gemini` `gemini-nano-banana-3` par défaut).
   - Migration douce indexée sur `wasgo_db_version < 4.9` mettant à jour automatiquement les anciens modèles Gemini preview (`gemini-3.1-flash-image-preview`, `gemini-2.5-flash-image`, `gemini-2.5-flash-image-preview`) vers `gemini-nano-banana-3` sans écraser un modèle personnalisé.
   - Double verrou anti-transparence RGBA sur Nano Banana 3 : `generationConfig.imageConfig.background = 'opaque'` (avec retry automatique sans `generationConfig` sur HTTP 400 `INVALID_ARGUMENT`) + aplatissement GD des PNG RGBA sur fond blanc pur RGB `(255, 255, 255)` avant conversion WebP/sauvegarde.
   - En cas d'erreur/timeout/quota du provider principal, `WASGO_Image_Generator` journalise un warning et bascule automatiquement sur Gemini si `wasgo_image_fallback_gemini` est actif.
6. **Pipeline Contenu, Fact-Checking & Protection ERP (v4.6–v4.8)** :
   - Modèle LLM configurable via `wasgo_openai_model` (`gpt-4o-2024-08-06` maintenu par défaut pour la régularité des bullet points) avec Structured Outputs JSON Schema et double passe anti-hallucination (seuil `0.85`, abaissé à `0.75` sur `short`, sinon file `_wasgo_needs_review = 1`).
   - En mode automatique unitaire : ne régénérer que les champs réellement vides et poser systématiquement les verrous anti-écrasement ERP (`prevent_ebp_image_sync = '1'`, `prevent_ebp_description_sync = '1'`, `prevent_ebp_title_sync = '1'`).
   - Compatibilité synchronisée avec **The SEO Framework (TSF)**, **Rank Math SEO** et **Yoast SEO** (produits + catégories).

---

## 2. Architecture & Clés

| Fichier / Dossier | Rôle / Portée |
| :--- | :--- |
| [`woocommerce-ai-seo-geo-optimization.php`](woocommerce-ai-seo-geo-optimization.php) | Bootstrap, constantes `WASGO_VERSION` & `WASGO_PLUGIN_FILE`, vérification WooCommerce, PUC v5.6, liens rapides `plugins.php`. |
| [`includes/providers/`](includes/providers/) | Couche multi-providers image : `interface-wasgo-image-provider.php`, `class-wasgo-image-provider-factory.php`, adaptateurs `gemini` (`gemini-nano-banana-3`, verrou `opaque` + retry HTTP 400), `magnific` (JSON-RPC 2.0), `higgsfield`. |
| [`includes/class-wasgo-image-generator.php`](includes/class-wasgo-image-generator.php) | Orchestration image, auto-fallback Gemini, aplatissement GD RGBA sur fond blanc pur, compression WebP (`wp_get_image_editor`), swap vignette et chaînage post-image. |
| [`includes/class-wasgo-content-generator.php`](includes/class-wasgo-content-generator.php) & [`class-wasgo-content-validator.php`](includes/class-wasgo-content-validator.php) | Génération OpenAI JSON Schema + passe 2 de fact-checking visuel/specs et routage vers la file de révision. |
| [`includes/class-wasgo-content-orchestrator.php`](includes/class-wasgo-content-orchestrator.php) | Cycle de vie contenu, retry, filtrage champs vides, écriture multi-plugins SEO (TSF/Rank Math/Yoast) et drapeaux anti-écrasement ERP. |
| [`includes/class-wasgo-batch-processor.php`](includes/class-wasgo-batch-processor.php) & [`class-wasgo-content-batch-processor.php`](includes/class-wasgo-content-batch-processor.php) | Files asynchrones Action Scheduler (images principales, galeries, contenus produits/catégories). |
| [`includes/class-wasgo-settings.php`](includes/class-wasgo-settings.php), [`class-wasgo-logs.php`](includes/class-wasgo-logs.php), [`class-wasgo-admin-menu.php`](includes/class-wasgo-admin-menu.php), [`class-wasgo-meta-boxes.php`](includes/class-wasgo-meta-boxes.php) | Réglages sanitisés, lecteur `WC_Logger` (`fseek`) + purge legacy `wasgo_log`, écrans admin et métaboxes produit/catégorie. |
| [`includes/class-wasgo-ajax.php`](includes/class-wasgo-ajax.php) & [`class-wasgo-content-ajax.php`](includes/class-wasgo-content-ajax.php) | Contrôleurs AJAX (batch, unitaire, preview live, approbation review queue, purge). |

---

## 3. Checklist Pré-Release en 6 Points

- [ ] `php -l` valide sur 100 % des fichiers PHP :
  ```powershell
  Get-ChildItem -Recurse -Filter *.php | Where-Object { $_.FullName -notmatch '\\\.git\\' } | ForEach-Object { php -l $_.FullName }
  ```
- [ ] `git diff` contrôlé : zéro clé API, token GitHub, URL privée ou donnée client.
- [ ] Versions alignées sur les 2 emplacements de `woocommerce-ai-seo-geo-optimization.php` (`Version: X.Y` et `WASGO_VERSION`).
- [ ] Mise à jour de `AGENTS.md`, `ROADMAP.md` et `docs/architecture/01-architecture-modules-and-schema.md` si un module/option change.
- [ ] Commit conventionnel (`feat/fix: ... (vX.Y)`) et `git push origin main`.
- [ ] Tag Git (`git tag X.Y && git push origin X.Y`) + publication `gh release create X.Y woocommerce-ai-seo-geo-optimization.zip --title "Version X.Y — <Titre>" --notes-file ...` (archive ZIP POSIX obligatoire pour `enableReleaseAssets()` PUC v5.6).

---

## 4. Table de Routage

| Document | Rôle | Quand le lire |
| :--- | :--- | :--- |
| [`docs/architecture/01-architecture-modules-and-schema.md`](docs/architecture/01-architecture-modules-and-schema.md) | Spécification détaillée des 4 modules métier (Images, Contenu, Fact-Checking, Sync SEO), schéma complet `wp_options` / `wp_postmeta` / `wp_termmeta` et arbitrages CTO. | **Avant toute modification des providers IA, du schéma de métadonnées, de la sync SEO ou du fact-checker**. |
| [`ROADMAP.md`](ROADMAP.md) | Lots livrés (v4.4–v4.9), prochaines releases (Lot 3 texte multi-modèles) et backlog produit (brique GEO différée). | **Pour prioriser les prochaines évolutions ou consigner une idée produit**. |
| [`README.md`](README.md) | Présentation générale publique du plugin. | **Pour mettre à jour la documentation vitrine GitHub**. |
