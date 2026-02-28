# Unités de stockage : Go, Mo, GiB, MiB

## Le problème des deux systèmes

Il existe deux systèmes de mesure pour les données numériques, et leur coexistence est source de confusion quotidienne en informatique — notamment en DevOps et administration système.

---

## Système décimal (SI) — les préfixes "classiques"

Défini par le **Système International d'unités**, ce système utilise des puissances de 10.

| Unité | Symbole | Valeur en octets | Puissance |
|---|---|---|---|
| Kilooctet | Ko / KB | 1 000 | 10³ |
| Mégaoctet | Mo / MB | 1 000 000 | 10⁶ |
| Gigaoctet | Go / GB | 1 000 000 000 | 10⁹ |
| Téraoctet | To / TB | 1 000 000 000 000 | 10¹² |

> **Utilisé par** : fabricants de disques durs/SSD, fournisseurs cloud dans leurs interfaces commerciales (Azure Portal, AWS Console), opérateurs télécom.

---

## Système binaire (IEC) — les préfixes "bi"

Défini par la norme **IEC 80000-13** en 1998 pour lever l'ambiguïté, ce système utilise des puissances de 2.

| Unité | Symbole | Valeur en octets | Puissance |
|---|---|---|---|
| Kibioctet | KiB | 1 024 | 2¹⁰ |
| Mébioctet | MiB | 1 048 576 | 2²⁰ |
| Gibioctet | GiB | 1 073 741 824 | 2³⁰ |
| Tébioctet | TiB | 1 099 511 627 776 | 2⁴⁰ |

> **Utilisé par** : systèmes d'exploitation (Linux, Windows), Kubernetes, outils d'administration système, compilateurs, runtimes.

---

## Table de conversions croisées

| Valeur source | En octets | En Mo (décimal) | En MiB (binaire) |
|---|---|---|---|
| 1 Mo | 1 000 000 | 1 Mo | ≈ 0,954 MiB |
| 1 MiB | 1 048 576 | ≈ 1,049 Mo | 1 MiB |
| 4 MiB | 4 194 304 | ≈ 4,19 Mo | 4 MiB |
| 100 MiB | 104 857 600 | ≈ 104,86 Mo | 100 MiB |
| 1 Go | 1 000 000 000 | 1 Go | ≈ 0,931 GiB |
| 1 GiB | 1 073 741 824 | ≈ 1,074 Go | 1 GiB |
| 128 Go | 128 000 000 000 | 128 Go | ≈ 119,2 GiB |
| 1 To | 1 000 000 000 000 | 1 To | ≈ 0,909 TiB |

### Formules de conversion rapide

```
Mo → MiB  :  valeur × (1 000 000 / 1 048 576)  ≈  valeur × 0,9537
MiB → Mo  :  valeur × (1 048 576 / 1 000 000)  ≈  valeur × 1,0486

Go → GiB  :  valeur × (1 000 000 000 / 1 073 741 824)  ≈  valeur × 0,9313
GiB → Go  :  valeur × (1 073 741 824 / 1 000 000 000)  ≈  valeur × 1,0737
```

---

## Cas concret : la "perte" d'espace disque

Un disque Azure P10 annoncé à **128 Go** par Microsoft :

```
128 Go = 128 000 000 000 octets (décimal, commercial)

Vu par Linux :
128 000 000 000 / 1 073 741 824 ≈ 119,2 GiB

→ df -h affichera ~119G, pas 128G
```

Ce n'est pas une "perte" réelle, c'est uniquement un changement d'unité. Tous les octets sont bien présents.

---

## Kubernetes : notation obligatoirement binaire

Dans les manifests Kubernetes, les ressources mémoire utilisent **toujours la notation binaire** (suffixes `Ki`, `Mi`, `Gi`).

```yaml
# Pod spec — resources memory
resources:
  requests:
    memory: "512Mi"   # 512 × 1 048 576 = 536 870 912 octets
    cpu: "250m"
  limits:
    memory: "1Gi"     # 1 073 741 824 octets
    cpu: "500m"
```

### Suffixes acceptés par Kubernetes

| Suffixe | Type | Valeur |
|---|---|---|
| `K` | Décimal | 1 000 |
| `M` | Décimal | 1 000 000 |
| `G` | Décimal | 1 000 000 000 |
| `Ki` | Binaire | 1 024 |
| `Mi` | Binaire | 1 048 576 |
| `Gi` | Binaire | 1 073 741 824 |

> ⚠️ Utiliser `M` à la place de `Mi` dans un limit mémoire sous-estime d'environ 5% la ressource allouée — un conteneur avec `limits.memory: 512M` sera OOMkilled plus tôt qu'avec `512Mi`.

---

## Terraform / Azure — exemple AKS

```hcl
# azure_kubernetes_cluster — os_disk_size_gb est en Go DÉCIMAUX (convention Azure)
resource "azurerm_kubernetes_cluster" "aks" {
  default_node_pool {
    os_disk_size_gb = 128  # 128 Go commercial → ~119 GiB réels dans l'OS
    vm_size         = "Standard_D4s_v3"
  }
}
```

```hcl
# azurerm_managed_disk — disk_size_gb aussi en Go décimaux
resource "azurerm_managed_disk" "data" {
  disk_size_gb = 256  # 256 Go → ~238 GiB visibles sous Linux
}
```

---

## Résumé mnémotechnique

```
Décimal (Mo, Go)  → fabricants, cloud commercial, interfaces utilisateur
Binaire (MiB, GiB) → OS, Kubernetes, outils système, métriques Prometheus

Écart :
  ~5% entre Mo et MiB
  ~7% entre Go et GiB
  ~10% entre To et TiB
```

Plus l'unité est grande, plus l'écart est important entre les deux systèmes.

---

## Références

- [IEC 80000-13:2008](https://www.iso.org/standard/31898.html) — Norme définissant KiB, MiB, GiB
- [Kubernetes — Resource units in Kubernetes](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/#resource-units-in-kubernetes)
- [Azure — Managed Disk sizes](https://learn.microsoft.com/en-us/azure/virtual-machines/disks-types)
