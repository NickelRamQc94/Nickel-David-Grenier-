## 3. Le concept : Maybe Long Dating, une personne à la fois

CupidONE est une plateforme de rencontre à canal unique pour les personnes qui recherchent du sérieux, tout en restant ouvertes à s’amuser si la chimie est là.

Le problème attaqué : parler avec 15 personnes en même temps, dispersion, fatigue décisionnelle, ghosting, conversations zombies.

La réponse :

- une seule conversation active à la fois ;
- tant qu’un match est actif, le swipe est verrouillé ;
- les autres profils sont mis en pause ;
- pour recommencer à swiper, une des deux personnes se déconnecte proprement, et les deux sont libérées ;
- le but primaire : arriver vers un sentiment d’appartenance mutuel ;
- au pire, une amitié moderne ;
- un partenariat sexuel sain et serein peut exister, sans encourager les champions des coups de circuit ;
- réduire le risque à la source, sans prétendre garantir la santé de qui que ce soit ;
- intégrité, bien-être humain, temps pris pour chaque personne, expérience poussée au bout avant de passer au suivant.

Si le but de départ est simplement de s’amuser sans intention, la personne n’est pas la clientèle visée. Il y aura plus de non que de oui au départ : c’est le prix d’une communauté ciblée, et c’est assumé dès l’entrée.

Accroche d’accueil québécoise :

> Ici, personne ne juge : nous trouverons torchon à votre guenille, pied à votre soulier et sauce à votre spaghetti… mais surtout chaleur à votre soleil. 🌞

Filtre bidirectionnel strict : la plateforme ne suggère jamais un profil qui ne correspond pas simultanément à l’orientation et au genre recherchés de part et d’autre. La seule conversation active part donc sur une base viable dès la première seconde.

Post-scriptum aux curieux, aux réservés et à ceux qui explorent en douceur : discrétion, bienveillance, aucune étiquette forcée, algorithme adapté à la fluidité des intérêts, personne en face probablement dans le même état d’esprit.

Toujours chimie mutuelle — bien à vous, et que la force de la chimie mutuelle soit avec vous. Peace. ✌️ 🌞

## 4. Audit FAIT / DÉF / HYP / LIM

- FAIT — La source propre identifiée pour cupidONE est Texte_coll.txt, qui contient la quasi-totalité de texte_206.txt : 98 paragraphes sur 100.
- DÉF — CupidONE : plateforme à canal unique, un seul match actif, swipe verrouillé pendant la session, micro-sondage après 5 échanges, probabilité de réciprocité, double consentement pour poursuivre.
- LIM — Dans le fichier source brut, aucune équation formelle, aucun poids, aucun seuil numérique définitif, aucune donnée de calibration empirique. Le modèle de réciprocité reste à calibrer. Les formules et le seuil 0,70 ci-dessous sont la couche d’ingénierie formalisée proposée pour combler cette absence, pas une calibration déjà mesurée.
- HYP — L’impact du verrou single-thread et de la fenêtre des 5 échanges sur la rétention et la conversion vers l’abonnement reste à tester sur un échantillon réel.

Sources croisées du rapport collé par Nickel : dossier d’ingénierie système CupidONE / CupidTWO, module d’accueil « Orientation, Attirance et Alignement », cartographie Univers Nickel, synthèses produit et économique, fondations mathématiques de décision et de diagnostic. Le rapport collé contenait des répétitions ; elles sont comptées une seule fois ici. Duplication mécanique n’est pas confirmation indépendante.

## 5. Mécanique single-thread en 4 étapes

1. Ouverture du canal exclusif — gel automatique du balayage, profil mis en stase hors du bassin général.
2. Fenêtre d’observation — 5 premiers échanges, dynamiques observées de façon anonyme : fluidité, cohérence, symétrie de latence, parité lexicale, sans exposer le contenu intime.
3. Point de contrôle — micro-sondage anonyme rapide, avis consultatif facultatif, jamais une sentence absolue.
4. Déconnexion symétrique — si une seule personne ne veut pas poursuivre, le match se dissout proprement et les deux récupèrent immédiatement le swipe.

Frictions à surveiller : peur de rester pris avec un mauvais match, zone grise entre sérieux et légèreté, justification du paiement, santé sexuelle traitée avec responsabilité et sans garantie impossible.

## 6. Les 5 échanges, le sondage et le carré de validation 😅

Après le 5e échange, sondage ciblé et calcul d’une probabilité de réciprocité.

Signaux formalisés, à calibrer :

- symétrie des délais de réponse ;
- parité de longueur et densité lexicale relative ;
- score croisé du micro-sondage anonyme ;
- pénalité de friction : hésitations, ruptures de rythme, incohérences ;
- fonction sigmoïde pour borner le score entre 0 et 1 ;
- poids et seuil à calibrer expérimentalement.

**Signal élevé**

Probabilité proposée ≥ 0,70 : maintien du verrou single-thread, on continue sur la lancée.

**Signal faible**

Probabilité proposée < 0,70 : message neutre et bienveillant, incohérences et incertitudes apparentes, suggestion de passer au suivant, souhait de chimie mutuelle, administrateurs qui veulent réduire le risque à la source et éviter les désagréments.

Puis la page de contrôle la plus chiante, assumée comme signature :

> Maintenant, libre à vous. Nous avons fait part de notre opinion. Cela dit, si vous souhaitez continuer ou poursuivre cette conversation avec cet utilisateur, la partie plate du consentement est maintenant à prendre en considération. Nous n’apercevons aucune négation, tout au contraire, tout cela tout en votre honneur. Si vous désirez poursuivre la conversation, nous vous souhaitons toujours chimie mutuelle, mais nous vous demandons quand même de cocher le carré. 😅 Bien à vous, chimie mutuelle.

Règle d’or du double consentement asymétrique :

- la discussion ne continue que si les deux cochent le carré individuellement et indépendamment ;
- si l’un coche et l’autre passe au suivant, le match se ferme proprement ;
- les deux récupèrent immédiatement le swipe ;
- personne n’est retenu dans un échange à sens unique ;
- qui poursuit malgré l’avis assume un choix éclairé et ne peut pas blâmer la plateforme de lui avoir fait perdre son temps ou son argent.

Le petit bonhomme avec la goutte de sueur désamorce la lourdeur administrative. La friction consciente protège l’utilisateur et la plateforme sans infantiliser les adultes.

Suite possible après les deux carrés cochés : question de clarification au 6e message, deuxième point de contrôle plus discret au 15e échange.
