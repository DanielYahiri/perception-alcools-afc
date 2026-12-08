# Perception des alcools : analyse factorielle des correspondances (AFC)

Certains alcools partagent-ils la même image dans l'esprit des consommateurs ? Cette étude répond à la question avec une AFC sous R, à partir des caractéristiques que des consommateurs associent à 8 alcools.

**Rapport complet :** [ouvrir le rapport](https://danielyahiri.github.io/perception-alcools-afc/) · **R · FactoMineR · factoextra · tidyverse · Quarto**

## Les données

Un tableau de contingence croisant 20 caractéristiques et 8 alcools (pastis, whisky, martini, suze, vodka, gin, malibu, bière). Chaque case compte le nombre de personnes qui ont associé une caractéristique à un alcool.

Les caractéristiques couvrent trois dimensions :
- **les occasions de consommation** : avant les repas, la nuit au bar, avec des amis ;
- **l'image sociale** : « fait snob », « vieillotte », « appréciée des jeunes » ;
- **les attributs sensoriels et pratiques** : rafraîchissante, se mélange bien, on aime le goût.

## La démarche

1. **Analyse descriptive** : sommes marginales, profils-lignes et profils-colonnes, pour voir quels alcools et quelles caractéristiques ressortent.
2. **Test du khi-deux** : la liaison entre alcools et caractéristiques est très significative (χ² = 966,74 ; ddl = 133 ; p < 2,2e-16). Les alcools n'ont donc pas les mêmes profils de perception, ce qui justifie l'AFC.
3. **AFC** : le premier plan factoriel résume 82,65 % de l'inertie totale.

## Le résultat

<img src="figures/biplot-afc.png" width="80%" alt="Biplot de l'AFC">

**Axe 1 (49,2 %)** : il oppose l'apéritif traditionnel (le pastis, populaire et rafraîchissant) à l'univers festif et nocturne (vodka, gin, whisky, malibu, des boissons de soirée qui se mélangent).

**Axe 2 (33,4 %)** : il oppose l'image démodée (suze et martini, des apéritifs jugés vieillots) à la boisson du quotidien (la bière, associée à la journée et à la désaltération).

**Conclusion :** les consommateurs font des distinctions nettes entre les alcools. On distingue quatre univers perceptuels :

| Univers | Alcools |
| --- | --- |
| Boissons de soirée | vodka, gin, whisky, malibu |
| Apéritif traditionnel | pastis |
| Apéritifs vieillis | suze, martini |
| Boisson du quotidien | bière |

---

YAHIRI Boh Daniel · Master Data Science, Université Félix Houphouët-Boigny · [LinkedIn](https://linkedin.com/in/yahiri-boh-daniel-35a532392)
