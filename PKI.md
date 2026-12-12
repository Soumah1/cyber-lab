# PKI · Signature numérique / Digital signatures

[Cyber Lab](README.md) · [Laboratoire OpenSSL](https://soumah-portofolio.base44.app/projets/autorite-certification-privee)

**FR** · Une autorité de certification privée établit un lien entre une identité et une clé publique. Dans ce laboratoire, deux questions sont distinctes. Le certificat est-il digne de confiance ? La signature correspond-elle aux octets du document ?

**EN** · A private certificate authority binds an identity to a public key. Certificate trust and document integrity require separate checks.

| Cas / Case | Résultat attendu / Expected result |
| --- | --- |
| Document original et bonne clé / Original and matching key | Signature valide / Valid signature |
| Un octet modifié / One byte changed | Échec de vérification / Verification fails |
| Certificat hors de la chaîne approuvée / Untrusted certificate chain | Identité non établie même si la signature correspond / Identity remains untrusted even if the signature matches |

Une signature ne chiffre pas le document. A signature does not encrypt the document.
