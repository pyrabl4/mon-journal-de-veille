<!-- Modèle d'une entrée du journal de veille : copiez ce bloc en haut de README.md à chaque veille. -->

# Mon journal de veille

## 11/12/2026 — Mixed content.

- **Source** : [cookies et traceurs.](https://developer.mozilla.org/en-US/docs/Web/Security/Defenses/Mixed_content) — MDN
- **Ce que j'ai appris** : Le contenu mixte d'une page web se divise en deux catégories : le « contenu pouvant être mis à niveau » et le « contenu bloquable ». Les navigateurs doivent automatiquement convertir les requêtes de contenu pouvant être mis à niveau de HTTP en HTTPS et bloquer les requêtes de contenu bloquable.

Cette approche garantit que tout contenu dans un contexte sécurisé est soit chargé via un canal sécurisé, soit bloqué, ce qui est plus sûr pour les utilisateurs que d'afficher un mélange de contenu sécurisé et non sécurisé, et moins perturbateur que de rendre les pages Web inutilisables en bloquant absolument tout le contenu non sécurisé.

- **Pourquoi c'est utile pour un développeur web** : Car les requêtes à contenu mixte sont des requêtes non sécurisées de ressources provenant d'un contexte sécurisé.

- **Ce que je vais faire ou vérifier** : 


## 04/12/2026 — Cookies et traceurs.

- **Source** : [cookies et traceurs.](https://www.cnil.fr/fr/cookies-et-autres-traceurs/que-dit-la-loi) — cnil 
- **Ce que j'ai appris** : Cookies et traceurs peuvent être déposés et/ou lus, par exemple lors de la consultation d'un site web, d’une application mobile, ou encore de l'installation ou de l'utilisation d'un logiciel et ce, quel que soit le type de terminal utilisé : ordinateur, smartphone, tablette numérique ou console de jeux vidéo connectée à internet.

- **Pourquoi c'est utile pour un développeur web** : Pour que l'utilisateur doit pouvoir accepter ou refuser le dépôt et/ou la lecture des cookies avec le même degré de simplicité.

- **Ce que je vais faire ou vérifier** : utilisateur doit pouvoir accepter ou refuser le dépôt et/ou la lecture des cookies avec le même degré de simplicité.


## 30/11/2026 — prévention des attaques XSS.

- **Source** : [attaques XSS.](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html) — OWASP 
- **Ce que j'ai appris** : L'expression « Cross-Site Scripting » (XSS) est impropre. À l'origine, ce terme désignait les premières versions de l'attaque, principalement axées sur le vol de données entre sites. Depuis, sa signification s'est élargie pour inclure l'injection de pratiquement n'importe quel type de contenu.

- **Pourquoi c'est utile pour un développeur web** : Pour prévenir les attaques XSS, il est impératif de protéger chaque point d'insertion de données non fiables dans la page.

- **Ce que je vais faire ou vérifier** : 


## 20/11/2026 — Spécifier JavaScript.

- **Source** : [Spécifier JavaScript.](https://tc39.es/) — TC39

- **Ce que j'ai appris** : Le TC39 d'Ecma International est un groupe de développeurs JavaScript, d'implémenteurs, d'universitaires et plus encore, qui collaborent avec la communauté pour maintenir et faire évoluer la définition de JavaScript.                                                                                                                                                                                                                                                                                                                                                                                              

- **Pourquoi c'est utile pour un développeur web** : pour maintenir et faire évoluer la définition de JavaScript.

- **Ce que je vais faire ou vérifier** : 


## 13/11/2026 — Référence (compatibilité)

- **Source** : [Référence (compatibilité). badges de base](https://developer.mozilla.org/en-US/docs/Glossary/Baseline/Compatibility) — MDN

- **Ce que j'ai appris** : Les fonctionnalités listées comme largement disponibles bénéficient d'une prise en charge constante dans chacun des navigateurs de base depuis au moins 2,5 ans.

Les fonctionnalités listées comme nouvellement disponibles fonctionnent au moins dans la dernière version stable de chacun des navigateurs de base, mais peuvent ne pas fonctionner avec les navigateurs et appareils plus anciens.


- **Pourquoi c'est utile pour un développeur web** : Pour la compatibilité avec les navigateurs

- **Ce que je vais faire ou vérifier** : verifier la compatibilité avec les navigateurs


## 30/10/2026 — Les mots de passe

- **Source** : [Recommandations relatives à l’authentification multifacteur et aux mots de passe](https://messervices.cyber.gouv.fr/guides/recommandations-relatives-lauthentification-multifacteur-et-aux-mots-de-passe) — gouv.fr

- **Ce que j'ai appris** : Privilégier l'utilisation de l'authentification multifacteur.
Privilégier l'utilisation de l'authentification reposant sur un facteur de possession.
Adapter la robustesse d'un mot de passe à son contexte d'utilisation.

- **Pourquoi c'est utile pour un développeur web** : Pour la sécurité

- **Ce que je vais faire ou vérifier** : J'adapterai la robustesse de mes mots de passe à son contexte d'utilisation.
