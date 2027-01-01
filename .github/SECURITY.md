# Politique de sécurité — REDTeam

La sécurité du projet est une priorité. Merci de contribuer à maintenir un environnement sûr et responsable.

## Versions supportées

| Version | Supportée |
| --- | --- |
| v1.1.x | ✅ |
| < v1.1.0 | ❌ |

## Signaler une vulnérabilité

Si tu identifies une faille :

1. Ne crée pas d'issue publique.
2. Utilise le **signalement privé de vulnérabilité** GitHub : onglet **Security and quality** du dépôt → **Report a vulnerability** (https://github.com/teremuhamblin/REDTeam/security/advisories/new).
3. Fournis :
   - une description détaillée ;
   - les étapes de reproduction ;
   - l'impact potentiel ;
   - un correctif proposé, si possible.

## Analyse interne

Les mainteneurs s'engagent à :

- accuser réception sous 48 h ;
- analyser sous 7 jours ;
- proposer un correctif selon la sévérité.

## Ce qui ne doit jamais être soumis

- Secrets, jetons, mots de passe ou clés privées (la protection contre les secrets et la push protection sont activées).
- Données personnelles de tiers.
- Code ou contenu destiné à un usage hors environnement de laboratoire autorisé.

## Protections activées sur ce dépôt

Dependabot (alertes, malware, security updates groupées, version updates hebdomadaires), CodeQL (Python et GitHub Actions), secret scanning avec push protection, dependency graph et signalement privé de vulnérabilité.
