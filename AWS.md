# AWS · Segmentation & load balancing

[Cyber Lab](README.md) · [VPC](https://soumah-portofolio.base44.app/projets/infrastructure-cloud-securisee-aws) · [ALB](https://soumah-portofolio.base44.app/projets/repartition-de-charge-aws)

## 01 · Administration privée / Private administration

```mermaid
flowchart LR
  Admin["Poste admin / Admin workstation"] -->|SSH| B
  subgraph V["VPC"]
    subgraph P["Public"]
      B["EC2 · Bastion"]
    end
    subgraph S["Privé / Private"]
      T["EC2 · IP privée / Private IP"]
    end
    B -->|SSH| T
  end
```

**FR** · L’instance cible est dépourvue d’adresse publique. Le bastion sert de point d’entrée. Pour vérifier l’isolation, examiner la table de routage du sous-réseau privé, la source autorisée par le groupe de sécurité et les règles de retour de l’ACL réseau. Un échec SSH isolé ne prouve pas que la segmentation est correcte.

**EN** · The target has no public IP. The bastion is the administration entry point. Check the private subnet route table, the allowed source in the security group and the network ACL return path. An SSH timeout alone cannot establish that isolation works.

## 02 · Répartition HTTP / HTTP load balancing

```mermaid
flowchart TD
  C["Client HTTP"] --> ALB["Application Load Balancer"]
  ALB --> TG["Groupe cible / Target group"]
  TG --> A["Apache · EC2 A"]
  TG --> B["Apache · EC2 B"]
  TG --> D["Apache · EC2 C"]
```

**FR** · Dans cet autre laboratoire, les trois serveurs Apache ont été déclarés sains par le groupe cible. Pour distinguer disponibilité et répartition, identifier le serveur dans chaque réponse et comparer plusieurs requêtes. Trois cibles saines ne garantissent pas une distribution égale.

**EN** · In this separate lab, all three Apache servers passed target health checks. Identify the server in each response and compare repeated requests to observe traffic distribution. Health checks alone do not establish an even split.
