# Éco-Responsable — Documentation, Maquettes & Références

Dépôt central de documentation, de gouvernance, de design (300 écrans Figma), de présentations institutionnelles et de prototypes interactifs du projet **Éco-Responsable**.

## Structure du dépôt

- [`01-concours-ecoskills-2027/`](./01-concours-ecoskills-2027/) — Dossier complet **EcoSkills Challenge 2027** (Groupe Eiffage / Agorize) : cahier des charges, roadmap, supply chain & reverse logistics, répartition équipe, exports `.docx` / `.pdf` et présentation officielle (`Presentation_Generale_Concours_EcoSkills2027_v3.pptx` / `.pdf`).
- [`02-implementation-cameroun-roadmap/`](./02-implementation-cameroun-roadmap/) — Implémentation terrain Cameroun (Yaoundé → Douala → Cameroun → Afrique → Monde) & **Dossier Officiel Partenariat HYSACAM** (`.md`, `.docx`, `.pdf`, `Presentation_Officielle_Partenariat_HYSACAM.pptx` / `.pdf`).
- [`figma-ameliorations/`](./figma-ameliorations/) — Audit du design Figma, **Catalogue des 300 interfaces fonctionnelles** (60 par plateforme) et **Plugin Figma 1-clic** (`figma-plugin-retouches/`).
- [`demo-map-3d/`](./demo-map-3d/) — Carte 3D isométrique ramifiée de Yaoundé (MapLibre GL 60 FPS, 3 branches HYSACAM, 3 bennes live, Heatmap WebGL, OSRM + pont natif **CoMaps**).
- [`demo-prototype-v2/`](./demo-prototype-v2/) — Prototype interactif multi-plateformes (Web, Desktop, Mobile, USSD `*123#`).
- [`assets/`](./assets/) — Logos officiels (`Éco-Responsable`, `HYSACAM`, `Kernel Forge`) et visuels IA haute résolution.

## Écosystème des 7 dépôts GitHub

| Dépôt | Rôle | Stack |
| :--- | :--- | :--- |
| [`eco-backend-appwrite`](https://github.com/Masteroy12345/eco-backend-appwrite) | Backend BaaS, BDD, Storage & Functions | Appwrite (`https://appwrite.kernelforge.codes/v1`) |
| [`eco-ussd-gateway`](https://github.com/Masteroy12345/eco-ussd-gateway) | Passerelle USSD (`*123#`) & SMS (60 écrans) | Node.js / TypeScript + Appwrite |
| [`eco-mobile-citoyen`](https://github.com/Masteroy12345/eco-mobile-citoyen) | App Mobile Citoyen (60 écrans) | Flutter + Appwrite SDK + MapLibre 3D |
| [`eco-mobile-agent`](https://github.com/Masteroy12345/eco-mobile-agent) | App Mobile Agent HYSACAM (60 écrans) | Flutter + Appwrite SDK + MapLibre + CoMaps |
| [`eco-web-marketplace`](https://github.com/Masteroy12345/eco-web-marketplace) | Marketplace B2B/B2C & Bourse BTP (60 écrans) | Next.js / React + Appwrite SDK |
| [`eco-desktop-backoffice`](https://github.com/Masteroy12345/eco-desktop-backoffice) | Back-Office HYSACAM, Mairie & Opérateur (60 écrans) | React / Electron / Tauri + MapLibre 3D |
| [`eco-docs-references`](https://github.com/Masteroy12345/eco-docs-references) | Documentation, PPTX/PDF, Figma 300 écrans, Démo 3D | Markdown, DOCX, PDF, HTML/WebGL |

## Références techniques & design

- **Backend Appwrite** : `https://appwrite.kernelforge.codes/v1` · Projet `ECO-RESPONSABLE` (`6b0e8422001e741bee56`)
- **Charte graphique** : Vert Forêt `#114B36` · Or `#E2B04A` · Fond Crème `#FAF9F5`
- **Cartographie & GPS** : OpenStreetMap / MapLibre GL (0 FCFA) + **CoMaps** (`https://www.comaps.app/`, Apache 2.0) via `cm://route`
- **Figma** : [Maquette ECO (300 écrans)](https://www.figma.com/design/Hmd267VTx65G8cuegHRfe6/ECO?node-id=0-1)
