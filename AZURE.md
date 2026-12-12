# Azure · Identité et réseau / Identity and networking

[Cyber Lab](README.md) · [App Service](https://soumah-portofolio.base44.app/projets/application-web-azure) · [SSO](https://soumah-portofolio.base44.app/projets/sso-google-azure) · [VM](https://soumah-portofolio.base44.app/projets/infrastructure-virtuelle-azure)

## 01 · Application web / Web app

```mermaid
sequenceDiagram
  participant U as Navigateur / Browser
  participant A as Azure App Service
  participant G as Google Identity
  U->>A: Page protégée / Protected page
  A-->>U: Redirection / Redirect
  U->>G: Connexion / Sign in
  G-->>U: Retour / Redirect back
  U->>A: Callback
  A->>A: Validation et session / Validation and session
  A-->>U: Accès ou refus / Allow or deny
```

**FR** · Le schéma simplifie les échanges de fédération d’identité. Google authentifie la personne. L’application doit encore autoriser la ressource. Vérifier séparément une visite anonyme, une session valide et un compte connecté sans permission.

**EN** · This simplified flow separates identity verification from resource authorization. Test anonymous access, a valid session and an authenticated account that lacks the required permission.

## 02 · Machine virtuelle / Virtual machine

```mermaid
flowchart LR
  A["Poste admin / Admin client"] -->|SSH| N
  subgraph V["Azure VNet"]
    N{"Règles NSG / NSG rules"}
    N -->|Allow| VM["Linux VM"]
    N -->|Deny| R["Trafic bloqué / Dropped traffic"]
  end
```

**FR** · Cet exercice distinct porte sur la priorité des règles du groupe de sécurité réseau. La session SSH n’a pas été établie pendant le test documenté. La cause reste indéterminée. Il faut distinguer les règles effectives, la disponibilité du service et l’authentification.

**EN** · This separate exercise examines network security group priorities. The documented SSH attempt did not establish a session. The root cause remains unresolved. Effective rules, service availability and authentication require separate checks.
