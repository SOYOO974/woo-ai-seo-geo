# Architecture, Modules Métier & Schéma — WASGO (v4.9)

> Référence technique rattachée à [`AGENTS.md`](../../AGENTS.md). Consolide l'architecture complète des modules Images, Contenu SEO, Fact-Checking, Synchronisation SEO et le répertoire des options/métadonnées WordPress.

---

## 1. Identité & Arborescence

- **Nom** : WooCommerce AI SEO & GEO Optimization (WASGO)
- **Dépôt GitHub** : `SOYOO974/woo-ai-seo-geo` (mises à jour via `plugin-update-checker` v5.6)
- **Text Domain** : `wasgo`
- **Dépendances** : WooCommerce (`woocommerce/woocommerce.php`) et Action Scheduler (natif WooCommerce)

```text
woo-ai-seo-geo/
├── woocommerce-ai-seo-geo-optimization.php # Point d'entrée, vérification WooCommerce, PUC v5.6 & hooks
├── plugin-update-checker/                  # YahnisElsts/plugin-update-checker v5.6
├── assets/
│   ├── css/admin.css                       # UI admin (onglets, badges, cartes, barres de progression)
│   └── js/admin.js                         # AJAX, polling Action Scheduler, preview, review queue
├── includes/
│   ├── class-wasgo-settings.php            # Déclaration, sanitization et migration douce des options wp_options (wasgo_db_version)
│   ├── class-wasgo-logs.php                # Logs WC_Logger + purge batch des anciens CPT wasgo_log
│   ├── class-wasgo-image-generator.php     # Délégation multi-providers, auto-fallback Gemini, aplatissement GD RGBA -> RGB blanc, WebP & swap
│   ├── class-wasgo-batch-processor.php     # Batch Action Scheduler images principales & galeries
│   ├── class-wasgo-ajax.php                # Endpoints AJAX images (start, stop, progress, regen, purge)
│   ├── class-wasgo-content-utility.php     # Extraction métadonnées produits (attributs, specs, catégories)
│   ├── class-wasgo-content-generator.php   # Générateur OpenAI avec JSON Schema / Structured Outputs
│   ├── class-wasgo-content-validator.php   # Validateur anti-hallucination (fact-checking + vision)
│   ├── class-wasgo-content-orchestrator.php# Cycle de vie contenu (génération, retry, commit DB, review queue)
│   ├── class-wasgo-content-batch-processor.php # Batch Action Scheduler contenu (produits + catégories)
│   ├── class-wasgo-content-ajax.php        # Endpoints AJAX contenu (bulk, unitaire, preview, approbation)
│   ├── class-wasgo-meta-boxes.php          # Métaboxes Produit et champs Catégorie Produit
│   ├── class-wasgo-admin-menu.php          # Panneau admin (Dashboard, Images, Contenu, Réglages)
│   └── providers/
│       ├── interface-wasgo-image-provider.php       # Interface WASGO_Image_Provider_Interface
│       ├── class-wasgo-provider-gemini.php          # Adaptateur Google Gemini Vision (direct & fallback)
│       ├── class-wasgo-provider-magnific.php        # Adaptateur Magnific API (JSON-RPC 2.0 / Nano Banana Pro)
│       ├── class-wasgo-provider-higgsfield.php      # Adaptateur Higgsfield AI (packshot avec polling)
│       └── class-wasgo-image-provider-factory.php   # Factory et sélecteur de provider actif
```

---

## 2. Fonctionnement des Modules Métier

### Module A : Traitement & Amélioration d'Images (Multi-Providers & Auto-Fallback)
- **Providers supportés** :
  - **Magnific AI** : JSON-RPC 2.0 (`https://mcp.magnific.com`), upload binaire direct S3 présigné (`creations_request_upload` → PUT → `creations_finalize_upload`), génération packshot studio via `imagen-nano-banana-2` (Nano Banana Pro), polling `creations_wait`.
  - **Higgsfield AI** : soumission sur `https://api.higgsfield.ai/v2/{model}` (`higgsfield-ai/soul` par défaut, clé `KEY_ID:KEY_SECRET` ou Bearer) avec image encodée en data URI et polling `/requests/{id}/status`.
  - **Google Gemini Vision** : appel API v1beta (modèle par défaut `gemini-nano-banana-3` configurable via `wasgo_gemini_model`, verrou anti-transparence `generationConfig.imageConfig.background = opaque` sur Nano Banana 3 avec retry automatique sans `generationConfig` en cas de HTTP 400 `INVALID_ARGUMENT`).
- **Auto-Fallback Gemini** : si le provider principal échoue (timeout, quota, clé expirée) et que `wasgo_image_fallback_gemini` est actif, WASGO journalise un avertissement dans `WC_Logger` et bascule automatiquement sur Gemini.
- **Cycle complet d'une image** :
  1. Lecture de l'image source (originale ou backup `original_wasgo_image_id` / `original_ebp_image_url`).
  2. Substitution `[PRODUCT_TITLE]` dans le prompt et appel au provider actif (avec fallback).
  3. Aplatissement préventif GD des PNG dotés d'un canal alpha (RGBA / `tRNS`) sur fond blanc pur RGB `(255, 255, 255)`, puis redimensionnement (`wasgo_max_height`), compression (`wasgo_image_quality`) et conversion WebP via `wp_get_image_editor()` si `wasgo_auto_compress` est actif.
  4. Insertion du nouvel attachement et remplacement de la vignette (`set_post_thumbnail`).
  5. Pose de `prevent_ebp_image_sync = 1` pour empêcher tout écrasement ERP.
  6. Chaînage automatique post-image (v4.6+) : si `wasgo_content_auto_process` est actif, planification de `wasgo_process_single_content` en arrière-plan.
- **Galeries** : traitement unitaire indépendant via Action Scheduler (`wasgo_process_gallery_item`) sur `_product_image_gallery`.

### Module B : Génération de Contenu & Métadonnées SEO
- **Moteur** : OpenAI configurable via `wasgo_openai_model` (`gpt-4o-2024-08-06` maintenu par défaut pour la régularité des listes à puces) avec `response_format => json_schema`.
- **Champs générés** :
  - Produit : `short` (`post_excerpt`), `long` (`post_content`), `title` (Meta Title), `desc` (Meta Description).
  - Catégorie : `cat_title`, `cat_desc`.
- **Contexte injecté** : titre, catégories, attributs WooCommerce, specs dynamiques sélectionnées (`WASGO_Content_Utility::get_available_specs()`), image produit en multimodal (`image_url`) si `wasgo_content_image_required` est actif, langue cible (`wasgo_content_language`).
- **Filtrage champs vides (v4.6+)** : en mode automatique unitaire, seuls les champs vides (ou copie brute du titre) sont générés ; les verrous `prevent_ebp_description_sync = '1'` et `prevent_ebp_title_sync = '1'` sont posés à la sauvegarde.
- **Compatibilité imports REST / ERP** : `enqueue_auto_process` branché sur `woocommerce_new_product`, `woocommerce_update_product` et `save_post_product`.

### Module C : Double Passe de Validation Anti-Hallucination
1. **Passe 1 (Génération)** : renvoie JSON structuré + `confidence_score`, `ambiguity_flags` et `assumptions_made`.
2. **Passe 2 (Fact-Checking, température 0)** : vérifie le texte face aux specs, à la catégorie et à la photo produit (couleurs/matières).
   - `pass` (score `>= 0.85`, abaissé à `>= 0.75` pour `short` afin de ne pas bloquer les listes à puces factuelles) : sauvegarde directe.
   - `retry` (tentative `< 2`) : relance avec `feedback_text`.
   - `fail` : placement dans la file de révision (`_wasgo_content_review` + `_wasgo_needs_review = 1`).

### Module D : Synchronisation Multi-Plugins SEO
- **The SEO Framework (TSF)** : produits `_genesis_title` / `_genesis_description` ; catégories termmeta sérialisé `autodescription-term-settings` (`doctitle`, `description`).
- **Rank Math SEO** : `rank_math_title` et `rank_math_description` (produits + catégories).
- **Yoast SEO** : produits `_yoast_wpseo_title` / `_yoast_wpseo_metadesc` ; catégories `wpseo_title` / `wpseo_desc`.
- **Fallback universel** : `_wasgo_ai_title` et `_wasgo_ai_desc`.

---

## 3. Répertoire des Données & Schéma WordPress

### Options Globales (`wp_options`)
| Option | Rôle |
| :--- | :--- |
| `wasgo_db_version` | Version du schéma d'options pour les migrations douces au chargement (`4.9` : migration auto des anciens modèles Gemini preview vers `gemini-nano-banana-3`) |
| `wasgo_image_provider` | Provider IA image actif (`gemini`, `magnific`, `higgsfield`) |
| `wasgo_image_fallback_gemini` | Repli automatique vers Gemini en cas d'échec du provider principal |
| `wasgo_gemini_api_key` / `wasgo_gemini_model` | Clé API et modèle Google Gemini (`gemini-nano-banana-3` par défaut) |
| `wasgo_magnific_api_key` / `wasgo_magnific_model` | Clé API / Bearer et modèle Magnific (`imagen-nano-banana-2`) |
| `wasgo_higgsfield_api_key` / `wasgo_higgsfield_model` | Clé API (`KEY_ID:KEY_SECRET` ou Bearer) et modèle Higgsfield (`higgsfield-ai/soul`) |
| `wasgo_openai_api_key` / `wasgo_openai_model` | Clé API OpenAI et modèle texte (`gpt-4o-2024-08-06` par défaut) |
| `wasgo_ai_prompt` | Prompt maître d'optimisation d'images |
| `wasgo_delete_original` / `wasgo_auto_compress` | Suppression de l'original et conversion/compression WebP |
| `wasgo_image_quality` / `wasgo_max_height` | Qualité WebP (`85`) et hauteur max (`1000` px) |
| `wasgo_auto_clear_logs` / `wasgo_exclude_outofstock` | Purge auto logs > 30 j et exclusion des ruptures |
| `wasgo_auto_process_new` / `wasgo_enhance_gallery` | Traitement auto à la publication et traitement des galeries |
| `wasgo_content_[type]_prompt` / `_specs` / `disable_[type]` | Prompts, specs injectées et toggles par type (`short`, `long`, `title`, `desc`, `cat_title`, `cat_desc`) |
| `wasgo_content_out_of_stock` / `_auto_process` / `_image_required` | Filtres et déclencheurs du pipeline contenu |
| `wasgo_content_language` / `_include_categories` | Langue cible et injection de l'arborescence catégories |

### Métadonnées Produits (`wp_postmeta`) & Catégories (`wp_termmeta`)
- **Produits** : `prevent_ebp_image_sync`, `prevent_ebp_description_sync`, `prevent_ebp_title_sync`, `original_wasgo_image_id`, `original_ebp_image_url`, `_wasgo_disable_ai_gen`, `_wasgo_ai_fields`, `_wasgo_content_review`, `_wasgo_needs_review`, `wasgo_api_failed`, `wasgo_batch_attempt`, `wasgo_gallery_enhanced`.
- **Catégories** : `_wasgo_disable_cat_ai_gen`, `_wasgo_ai_fields`, `_wasgo_content_review`, `_wasgo_needs_review`.
- **Logs** : `WC_Logger` fichiers tournants `wp-content/uploads/wc-logs/` (sources `wasgo-image`, `wasgo-content`) ; outil de purge des anciens CPT `wasgo_log` résiduels conservé dans `WASGO_Logs`.

---

## 4. Arbitrages CTO & Historique des Dettes Résolues

1. **Token GitHub PAT en clair (Résolu)** : supprimé du code source ; authentification optionnelle via constante `WASGO_GITHUB_ACCESS_TOKEN` dans `wp-config.php`.
2. **Engorgement `wp_posts` par CPT `wasgo_log` (Résolu v4.4)** : migration complète vers `WC_Logger` + lecteur `fseek` arrière (< 1 Mo RAM) + bouton de purge batch.
3. **Architecture multi-providers & auto-fallback (Résolu v4.5)** : abstraction `WASGO_Image_Provider_Interface` (Magnific Nano Banana Pro, Higgsfield, Gemini).
4. **Migration Gemini Nano Banana 3 & verrou anti-transparence (Résolu v4.9)** : passage du modèle par défaut déprécié `gemini-3.1-flash-image-preview` (0.067 USD/img 1K) vers `gemini-nano-banana-3` (0.0336 USD/img 1K, -50 %), migration douce automatique via `wasgo_db_version < 4.9`, verrou `generationConfig.imageConfig.background = opaque` (avec retry sans `generationConfig` sur HTTP 400 `INVALID_ARGUMENT`) et aplatissement GD RGBA sur fond blanc pur RGB `(255, 255, 255)` avant conversion WebP/sauvegarde.
5. **Brique GEO différée (Arbitrage validé)** : priorité à la fiabilité des pipelines Images et Contenu SEO ; Schema.org LocalBusiness et ancrage géographique reportés en backlog produit.
