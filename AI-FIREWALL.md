# AI Firewall & Compliance

**Prototype universitaire / University prototype** · INF4173 · UQO  
Abdoulaye Soumah & Mohamet Thiam Ndoye · Supervision / Supervisor · Pr Dhaou Said

[Cyber Lab](README.md) · [English](#english)

## Français

Une équipe veut utiliser un modèle de langage sans lui transmettre les coordonnées de ses clients. Notre prototype examine les requêtes avant envoi et contrôle les réponses avant restitution.

```mermaid
flowchart TD
  Q["Requête / Request"] --> P["Détection et remplacement des données / PII substitution"]
  P --> F{"Politique et contrôles / Policy checks"}
  F -->|Refus / Deny| D["Blocage / Block"]
  F -->|Accord / Allow| L["Modèle / Model"]
  L --> R["Inspection de la réponse / Response checks"]
  R --> S["Restitution contrôlée / Controlled restoration"]
  D -.-> J["Journal chaîné / Hash-linked audit log"]
  R -.-> J
```

### Exemple fictif

| Étape | Contenu |
| --- | --- |
| Demande | Prépare une réponse pour alex@example.org. |
| Texte transmis au modèle | Prépare une réponse pour `[EMAIL_01]`. |
| Réponse inspectée | Le jeton connu peut être restauré. Une nouvelle adresse générée doit rester masquée. |

**Choix technique.** Le remplacement temporaire conserve le contexte utile. La table de correspondance doit rester limitée à la requête concernée. Le journal relie les événements par empreintes pour vérifier leur intégrité. Cette chaîne seule ne garantit ni la confidentialité du journal ni la conformité réglementaire.

**Évaluation.** Trois contrôles utiles sont le masquage avant envoi, le traitement des données inventées en sortie et la détection d’une modification du journal. Les latences affichées dans la démonstration sont simulées. Aucun résultat de production n’en est déduit.

## English

The prototype screens prompts before model invocation and checks responses before returning them to the user. A request such as “Draft a reply to alex@example.org” reaches the model with a temporary email placeholder. Only a recognized placeholder may be restored. A newly generated address should remain masked.

**Design trade-off.** Substitution preserves useful context while introducing a sensitive mapping that needs request-level isolation. A hash-linked audit log supports integrity checks. It does not by itself protect log confidentiality or establish regulatory compliance.

**Evaluation.** Check outbound masking, handling of newly generated personal data and detection of modified audit entries separately. The demo displays simulated latency. These values cannot support production performance claims.

This public case study uses a synthetic example. The implementation remains private.
