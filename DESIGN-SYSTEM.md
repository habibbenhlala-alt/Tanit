# TanIT Design System v1

**Principes** — Éditorial (livre scientifique numérique) · bilingue FR/AR · mobile d'abord · une seule teinte de marque (vert émeraude).

## Couleurs (tokens dans `tanit.css`, `:root`)
- Papier `--paper #f7f5ef` · Encre `--ink #18231f` · Filets `--rule`
- Émeraude `--em #0b6b4d` (marque, liens actifs, définitions) · Ocre `--ochre` (mises en garde) · Argile `--clay` (erreurs)
- Mode sombre: mêmes noms, valeurs redéfinies sous `html[data-theme=dark]`.

## Typographie
- Lecture FR: Newsreader (serif) · Lecture AR: Noto Naskh Arabic · Interface: IBM Plex Sans / Plex Sans Arabic
- Échelle 1.2: `--t-xs` … `--t-2xl` · interligne AR 2.0, FR 1.65 · mesure de lecture 38–40rem.

## Espacement & forme
- Grille 4px (`--s1` … `--s8`) · rayons 2–4px · aucune ombre · séparateurs = filets 1px.

## Composants
| Classe | Usage |
|---|---|
| `.row` / `.index` | liste éditoriale (niveaux, matières, cours) — remplace les cartes |
| `.tick` | état d'un cours (fait / pas fait) |
| `.part` `.part-head` | section numérotée d'un cours |
| `.blk` (+ `.def` `.key` `.ask` `.warn`) | paragraphe; seuls def/warn ont un encadré |
| `.note` | remarque repliée (apparaît au toucher) |
| `.plate` | planche scientifique (schéma sur fond papier clair) |
| `.viewseg` | bascule FR+AR / FR / AR |
| `.opt` | réponse de quiz (A, B, C) |
| `.btn`, `.btn.ghost` | actions |
| `.tabs` | navigation basse à 5 entrées |

## Règles
1. Pas d'emoji dans l'interface (les avatars choisis par l'élève restent des emoji).
2. Un seul accent: émeraude. Jamais de dégradé.
3. Chaque encadré doit porter une information pédagogique.
4. Utiliser les propriétés logiques (`inline-start`) pour que le RTL fonctionne.
