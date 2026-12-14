# ROADMAP — WooCommerce AI SEO & GEO Optimization (WASGO)

> Feuille de route produit de l'extension publique `SOYOO974/woo-ai-seo-geo` (version actuelle : `v4.9`).

---

## 1. Prochaines Releases & Corrections

- [x] **v4.4 (Lot 1)** — Migration des logs CPT `wasgo_log` vers `WC_Logger` (`wasgo-image`, `wasgo-content`), lecteur `fseek` (< 1 Mo RAM) et outil de purge batch des anciens posts résiduels.
- [x] **v4.5 (Lot 2)** — Abstraction multi-providers image (`WASGO_Image_Provider_Interface` : Magnific Nano Banana Pro, Higgsfield AI, Google Gemini Vision) avec auto-fallback Gemini et écran réglages modernisé.
- [x] **v4.6 (Lot 2.1)** — Chaînage automatique post-image → contenu, filtrage des champs vides, drapeaux anti-écrasement ERP (`prevent_ebp_*`), hooks REST/ERP et seuil de confiance adaptatif `0.75` pour `short`.
- [x] **v4.8 (Lot 2.2)** — Liens rapides `plugins.php`, option `wasgo_openai_model` (`gpt-4o-2024-08-06` maintenu par défaut) et constante `WASGO_PLUGIN_FILE`.
- [x] **v4.9 (Alignement endpoint Google Gemini Image)** — Migration du modèle par défaut vers `gemini-nano-banana-3` (-50 % coût/image 1K), migration douce des anciens modèles preview (`wasgo_db_version < 4.9`), verrou `imageConfig.background = opaque` (avec fallback HTTP 400) et aplatissement GD RGBA sur fond blanc pur RGB `(255, 255, 255)` avant WebP.
- [ ] **Lot 3 — Moteur de texte & fact-checking multi-modèles** — Abstraire `WASGO_Content_Generator` et `WASGO_Content_Validator` pour supporter OpenAI (GPT-4o / GPT-4o-mini), Google Gemini (Flash / Pro) et Anthropic Claude, avec gestion renforcée des timeouts sur gros catalogues.

---

## 2. Backlog & Idées Produit

- [ ] **Brique GEO (Generative Engine Optimization & SEO Local)** — Génération structurée `Schema.org` (`Product`, `LocalBusiness`, FAQ) et enrichissement sémantique local optionnel (volontairement différé tant que les pipelines Images/Contenu sont prioritaires).
- [ ] **Internationalisation complète (`fr_FR` + Loco Translate)** — Générer et maintenir `languages/wasgo.pot`, `wasgo-fr_FR.po` et `wasgo-fr_FR.mo` synchronisés.
- [ ] **Tableau de bord des coûts estimés & quotas** — Suivi indicatif des appels/tokens par provider (OpenAI, Magnific, Higgsfield, Gemini) dans l'onglet Dashboard.
- [ ] **Packaging release ZIP POSIX automatisé** — Ajouter un script de build ZIP POSIX dédié (ou réutiliser `release_packager.py`) pour joindre l'archive `.zip` à chaque GitHub Release PUC v5.6.
