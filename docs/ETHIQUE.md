# Éthique, biais et vie privée

## Biais algorithmiques
Les systèmes de reconnaissance faciale présentent historiquement de moins bonnes performances pour les femmes et les peaux foncées. FairFace a été choisi pour son équilibrage ethnique, de genre et d'âge. Des écarts subsistent (voir `RESULTATS.md`) : il faut mesurer les performances par sous-groupe.

## Risque de stéréotypes
Associer un film à un genre ou un âge risque de renforcer des stéréotypes. Les recommandations sont indicatives et devraient être diversifiées.

## Données personnelles (RGPD)
- Les images sont traitées en mémoire pour l'inférence ; l'application ne les enregistre pas.
- Les données biométriques sont sensibles : informer l'utilisateur et obtenir son consentement avant tout usage.
- L'estimation est probabiliste et ne doit servir à aucune décision à fort enjeu.
