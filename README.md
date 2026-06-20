# oci-a1-grabber

Chasse une instance **Oracle Cloud Always Free Ampere A1** (ARM) malgré l'erreur
« Out of host capacity », via **GitHub Actions** (cron ~10 min) — donc sans dépendre
d'un Mac allumé.

- Tente `VM.Standard.A1.Flex` **1 OCPU / 6 Go** d'abord (sûr sous le plafond gratuit
  réduit à 2/12 depuis ~juin 2026), puis 2/12, sur les 3 ADs de la région.
- `--no-retry` (évite l'inflation du retry interne SDK) + 1 essai par AD/cycle (anti-429).
- **Garde anti-doublon** : ne crée rien si une instance `jobagentic` existe déjà.
- Au succès : ouvre une **issue** avec l'IP publique.

Secrets requis (Settings → Secrets and variables → Actions) :
`OCI_KEY` (clé privée API **dédiée**), `OCI_USER`, `OCI_TENANCY`, `OCI_FINGERPRINT`,
`OCI_REGION`, `OCI_COMPARTMENT`, `OCI_SUBNET`, `OCI_SSH_PUBKEY`.

> Clé API dédiée au CI (isolée), **à révoquer** une fois l'instance attrapée.
> Réf. recherche : pas de raccourci capacité (PAYG ne donne PAS de priorité) —
> seul le retry persistant marche. Repo jetable.
