# Offre « Montre-nous une pub que tu aimes. On te fait la tienne, avec ton produit, en 72 h »

À lire quand un client envoie une pub de référence et veut la même pour son produit. rea-video fait l'analyse et le plan, ChatCut fait la génération, le montage et l'export. Le chrono de 72 h démarre quand la commande est complète (étape 1) et s'arrête pendant que le client a la main (validation, retouche).

## 1. Commande (H0)

Ne lancez rien tant qu'il manque un élément bloquant. Demandez tout en une fois.

| Élément | Bloquant | Détail |
|---|---|---|
| Pub de référence | oui | Fichier MP4, ou lien (TikTok, Instagram, YouTube, Facebook Ads Library) |
| Photos du produit | oui | 3 à 6 photos HD, plusieurs angles, fond neutre, dont une de face où l'étiquette est lisible |
| Logo | oui | Vectoriel (SVG / PDF) ou PNG transparent |
| Arguments | oui | 3 à 5 bénéfices que le client a le droit d'affirmer, offre / prix, appel à l'action |
| Format et durée | oui | 9:16, 1:1, 16:9 ; durée cible (par défaut celle de la référence) |
| Langue et voix | non | Par défaut : français, voix off si la référence en a une |
| Charte | non | Couleurs, police ; sinon reprises de la référence |
| Mentions obligatoires | non | Mentions légales, « contenu sponsorisé », allégations santé |
| Pour l'UGC | si UGC | Profil du personnage (âge, style, langue, accent), ton (enthousiaste, posé, témoignage), phrases à dire face caméra |

Si la référence est un lien, téléchargez-la dans un dossier vide propre à la commande (`yt-dlp -o "ref.%(ext)s" <lien>`), puis travaillez sur le fichier. Ne la republiez jamais.

## 2. Tri (H0, 10 minutes)

Lancez `rea-video decompose ref.mp4 -o out/ref --lang fr` puis `rea-video summary out/ref/breakdown.json`, et classez la commande d'après le type de vidéo et la ligne « production_mix » :

| Verdict | Types de pub |
|---|---|
| Accepté en 72 h | Pub produit IA (`ai_product`), packshot / plan de table, motion design / rendu par code, avatar ou présentateur IA, montage dynamique de visuels, **UGC généré par IA** |
| Option, délai plus long | **UGC tourné par un vrai créateur**, tournage réel avec acteurs, pub de plus de 60 s |
| Refusé | Pub construite sur un extrait de film ou de série, sur une célébrité ou un influenceur reconnaissable, ou dont l'intérêt est une 3D complexe impossible à approcher |

Dites au client en une phrase ce qui est inclus et ce qui ne l'est pas, avant de commencer.

## 3. Analyse (H0 à H4)

Processus standard de `SKILL.md` : `decompose`, revue visuelle (`review` / `apply-review`), `summary`. Points à vérifier en priorité pour une pub :
- la ligne narrative (`video/content.md`) : accroche des 3 premières secondes, preuve, bascule, appel à l'action ;
- où et combien de temps le produit est visible, et s'il est lisible (étiquette, logo) ;
- l'habillage (sous-titres, texte stylisé, stickers) et la musique (BPM, style, source).

## 4. Adaptation : « la sienne », pas une copie (H4 à H10)

On garde la structure, on change le message.
1. Reprenez chaque étape de la ligne narrative et réécrivez-la avec les arguments du client (étape 1) : même rôle, même durée, nouveau texte. N'inventez aucune allégation.
2. Écrivez `out/ref/remake/intent.yaml` : modèle (choisissez un modèle qui accepte des images de référence pour le produit, vérifiez avec `rea-video models <id>`), `generate`, et les `swaps` (produit d'origine → produit du client avec `image:`, personnage d'origine → personnage générique décrit).
3. `rea-video plan out/ref`, puis les prompts finaux dans `remake/prompts.json`, jusqu'à ce qu'il n'y ait plus de ❌.
4. Envoyez au client le storyboard adapté (une ligne par plan : image de référence, nouveau texte, ce qui change). **Aucune génération payante avant sa validation.** Sans réponse sous le délai convenu, le storyboard est considéré comme validé.

## 5. Production dans ChatCut (H12 à H36)

Passez à ChatCut le plan validé (vidéo de référence, rapport, `intent.yaml`, photos et logo du client) avec la skill qui correspond au type de pub :

| Type de pub | Skill ChatCut |
|---|---|
| UGC pour un produit physique | `chatcut-ugc-ad-guide` |
| Reproduction fidèle de la référence (remplacer produit, personne, décor) | `chatcut-viral-video-cloner` |
| Présentateur ou avatar qui parle | `chatcut-digital-human`, puis `chatcut-lipsync` si besoin |
| Pub à plusieurs scènes, pub scénarisée | `chatcut-short-film-guide` |
| Pub d'application ou de logiciel | `chatcut-app-promo-guide` |
| Plans isolés à générer | `chatcut-video-gen`, `chatcut-image-gen` |
| Voix off, musique, effets sonores | `chatcut-audio` |
| Animations, textes animés, sous-titres stylés | `chatcut-create-motion-graphics`, `chatcut-caption-template-impl` |

Avant chaque génération, donnez au client (ou notez pour le devis) la durée et le nombre de points ChatCut ; soumettez seulement après accord.

### Points de contrôle de l'opérateur

L'opérateur (la personne qui vend l'offre et vous pilote) valide trois fois avant que des points soient dépensés. Arrêtez-vous à chacun, montrez ce qui est demandé, et n'avancez qu'après son « oui » explicite. Une validation ne vaut que pour ce qui a été montré : si vous modifiez ensuite un prompt, l'avatar ou le plan test, redemandez.

1. **Prompts.** Une fois `rea-video plan` sans ❌, montrez le contenu de `remake/prompts.json`, unité par unité : le prompt final, les images de référence fournies (dans l'ordre où le prompt les cite), le modèle et la durée. L'opérateur peut réécrire un prompt directement dans le fichier ; dans ce cas relancez `rea-video plan` et remontrez l'unité modifiée.
2. **Avatar ou personnage.** Quand la pub contient un personnage (UGC IA, présentateur, avatar), générez d'abord une image fixe du personnage (`chatcut-image-gen`) d'après le profil de la commande, et montrez-la avec son coût. Proposez une autre version tant qu'il n'est pas validé. Une fois validé, enregistrez-le dans les assets ChatCut (`manage_character`) et utilisez cette même image comme référence dans tous les plans où il apparaît. Ne générez aucun plan vidéo de ce personnage avant cette validation.
3. **Plan test.** Générez un seul plan avant les autres, de préférence celui qui montre le produit et le personnage ensemble (sinon l'accroche). Montrez le résultat avec le prompt utilisé et les points consommés. Si l'opérateur le refuse, corrigez le prompt, l'avatar ou le modèle et régénérez ce seul plan. Lancez les autres plans seulement après validation du plan test, en rappelant le coût total restant.

Notez dans `remake/validations.md` qui a validé quoi et quand (pas dans `remake/status.md`, que `rea-video remake` réécrit à chaque passage).

### UGC

- **UGC IA (inclus)** : personnage IA générique selon le profil de l'étape 1, phrases du script adapté, ton repris de la section « Performance et émotion » du rapport. Les plans du produit en main et les gros plans d'étiquette suivent la règle « produit lisible » de `remake.md` : vraie photo incrustée, pas de génération.
- **UGC tourné (option)** : donnez au créateur le plan de tournage du rapport (cadrage, lumière, matériel, durée de chaque plan) et le script adapté ; une fois les rushes reçus, ChatCut les monte selon les coupes, les sous-titres et l'habillage de la référence (`chatcut-talking-head-guide` pour la parole).
- Jamais le visage, la voix ou le nom du créateur de la pub de référence. Pas de voix clonée sans l'accord écrit de la personne.
- Ajoutez la mention « contenu généré par IA » quand la plateforme de diffusion l'exige.

## 6. Montage, version 1 (H36 à H48)

Habillage par-dessus les plans générés (jamais généré dans l'image), placé selon le « Positionnement par dialogue » du nouveau texte. Musique remplacée (voir `remake.md`). Livrez la version 1 au client.

## 7. Retouche (H48 à H66)

Une seule série de retouches, regroupée dans un seul message du client. Une demande qui change le script ou le type de pub est une nouvelle commande.

## 8. Contrôle avant livraison

- [ ] Le produit ressemble aux photos du client dans chaque plan (forme, couleur, étiquette, logo) ; vérifiez image par image les plans où il est lisible (`rea-video tiles`).
- [ ] Orthographe et accents des sous-titres et textes.
- [ ] Logo net, couleurs de la charte, mentions obligatoires présentes.
- [ ] Aucune musique, voix, visage ou extrait repris de la référence.
- [ ] Volume normalisé (environ −14 LUFS), pas de saturation.
- [ ] Aucun filigrane, aucune image de travail oubliée.

## 9. Livraison (H72)

MP4 H.264 dans chaque format demandé, fichier de sous-titres SRT, une miniature. Notez dans la mémoire (`rea-video correct` / `rea-video prefs`) ce qui a été corrigé, pour les prochaines commandes.
