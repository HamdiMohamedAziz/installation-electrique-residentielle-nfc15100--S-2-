# ⚡ Conception d'une installation électrique résidentielle

Projet personnel de conception complète d'une installation électrique basse tension pour un logement résidentiel, réalisé selon la norme **NF C 15-100** : bilan de puissance, schéma unifilaire du tableau général et plans d'implantation (éclairage, prises de courant et courants faibles).

> Projet réalisé à titre personnel dans le cadre d'une recherche d'emploi en ingénierie électrique.

---

## 📁 Contenu du projet

| Livrable | Description |
|---|---|
| [Bilan de puissance](#-1-bilan-de-puissance) | Puissance installée et diversifiée (coefficients Ku / Ks), réserve de 20 % et dimensionnement du disjoncteur d'abonné |
| [Schéma unifilaire](#-2-schéma-unifilaire) | Tableau général : différentiels, disjoncteurs divisionnaires, sections de câble |
| [Plan d'éclairage](#-3-plan-déclairage) | Implantation des points lumineux, commandes, va-et-vient, télérupteur |
| [Plan des prises](#-4-plan-des-prises-de-courant-et-courants-faibles) | Prises de courant, circuits spécialisés et courants faibles (TV, RJ45) |

---

## 🧭 Méthodologie

1. **Recensement** des récepteurs par pièce et calcul de la puissance installée
2. **Application des coefficients** d'utilisation (Ku) et de simultanéité (Ks) pour obtenir la puissance diversifiée
3. **Dimensionnement** du disjoncteur d'abonné et des différentiels (calibre, sensibilité, type AC / A selon les récepteurs)
4. **Répartition des circuits** au tableau général, choix des sections de câble et des disjoncteurs
5. **Réalisation des plans** d'implantation (éclairage et prises) conformes aux règles de la NF C 15-100

---

## 📊 1. Bilan de puissance

![Bilan de puissance](Images/bilan-de-puissance.png)

Pour chaque circuit : nombre d'appareils, puissance unitaire, puissance installée, coefficient d'utilisation **Ku**, puissance d'utilisation et coefficient de simultanéité **Ks** par circuit.

| Étape | Valeur |
|---|---|
| Somme des puissances d'utilisation des circuits | **8 880 W** |
| Coefficient de simultanéité du tableau (Ks) | 0,6 |
| Puissance après Ks | 5 328 W |
| Réserve pour extensions futures | + 20 % |
| **Puissance totale retenue** | **6 393,6 W** |

Circuits pris en compte : 3 circuits de prises (C1P, C2P, C3P), climatisation, 2 circuits de volets roulants (C1VR, C2VR), four, réfrigérateur, lave-linge et éclairage (650 W : spots LED, appliques, tubes LED, luminaires multilampes, lampes de lustre).

Sur la base d'une alimentation monophasée 230 V, la puissance retenue correspond à un courant d'environ **28 A**, d'où le choix d'un **disjoncteur d'abonné 32 A bipolaire**.

---

## 🔌 2. Schéma unifilaire

![Schéma unifilaire].(Images/schema-unifilaire.png)

- Arrivée depuis le réseau STEG par câble **2 × 6 mm²**, protégée par un disjoncteur **32 A 2P**
- Trois interrupteurs différentiels **40 A / 30 mA** :
  - **Type AC** : C2P, C2VR, C3P, C-Ref, C-T, C1E, C2E
  - **Type AC** : C1P, C1VR, C-F, C3E, C4E, C5E
  - **Type A** : Clim, C-LL (climatiseur et lave-linge, récepteurs à électronique de puissance)
- Circuits d'éclairage : **10 A** en **3 × 1,5 mm²** (C1E à C5E, télérupteur C-T)
- Volets roulants : **16 A** en **3 × 1,5 mm²**
- Prises, four, climatisation, lave-linge : **20 A** en **3 × 2,5 mm²**
- Réfrigérateur : **16 A** en **3 × 2,5 mm²**

---

## 💡 3. Plan d'éclairage

![Plan d'éclairage](Images/plan-eclairage.png)

- Spots LED, appliques murales, luminaires multilampes, tubes LED et lustre
- Commandes : interrupteurs simples, doubles, va-et-vient, boutons-poussoirs (télérupteur) et détecteur de présence, à **120 cm** du sol
- Repérage des circuits C1E à C5E et C-T vers le tableau général
- Nombre de conducteurs de 1,5 mm² indiqué sur chaque liaison

---

## 🔋 4. Plan des prises de courant et courants faibles

![Plan des prises](Images/plan-prises.png)

- Prises 2P+T à **45 cm** du sol
- Circuits de prises C1P, C2P et C3P
- Circuits spécialisés : four (C-F), réfrigérateur (C-Ref), lave-linge (C-LL) et climatisation (Clim)
- Volets roulants (C1VR, C2VR) avec boutons-poussoirs deux directions
- Courants faibles : prises TV et prises RJ45 (câble de données)
- Compteur d'énergie (kWh) et boîtes de dérivation

---

## 📚 Normes et références

- **NF C 15-100** — Installations électriques à basse tension
- [Infographie NF C 15-100 grand public — Legrand](https://assets.legrand.com/editorial/legrandfr/normes/infographie-norme-nfc15100-grand-public.pdf) — synthèse pédagogique des principales exigences
- [Cours NF C 15-100 — Meleec, Schneider](http://siteelectrotechnique.free.fr/Documents%20TGE/cours%20Meleec_NORMES_NFC15-100_C.pdf) — détail des règles de dimensionnement et de mise en œuvre
- [Bibliothèque de symboles électriques NF C 15-100 (DWG) — CalculPro](https://calculpro.fr/outils/electricite/symboles-electriques-nfc-15-100-dwg) — symboles normalisés utilisés sur les plans

## 🛠️ Outils utilisés

- **AutoCAD** — plans d'implantation et schéma unifilaire
- **Excel** — bilan de puissance

## 📂 Structure du dépôt

```
.
├── README.md
└── images/
    ├── bilan-de-puissance.png
    ├── schema-unifilaire.png
    ├── plan-eclairage.png
    └── plan-prises.png
```
