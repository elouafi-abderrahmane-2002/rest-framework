# ⚡ OCA REST Framework — FastAPI pour Odoo + JWT Bearer Auth

Odoo a un framework REST natif — mais il est verbeux, peu typé, et pas vraiment adapté
aux intégrations modernes. Ce projet intègre **FastAPI** dans Odoo via le framework OCA,
avec authentification JWT Bearer et documentation auto-générée.

Résultat : vous écrivez des endpoints Odoo comme vous écririez une API FastAPI normale —
avec des types Python, Pydantic, et Swagger UI intégré.

---

## Ce que ce module change

```
  AVANT (Odoo RPC classique)          APRÈS (OCA FastAPI)
  ─────────────────────────           ───────────────────
                                       
  Client                              Client
    │                                   │
    │  POST /web/dataset/call_kw       │  GET /api/partners/
    │  { model, method, args,          │  Authorization: Bearer eyJ...
    │    kwargs, context }             │
    │  (verbeux, non-standard)         │  (REST standard, typé)
    │                                  │
    ▼                                  ▼
  Odoo RPC Handler                  FastAPI Router (dans Odoo)
    │                                   │
    │  pas de types                    │  Pydantic validation
    │  pas de docs auto                │  Swagger UI auto-généré
    │  auth par session cookie         │  JWT Bearer stateless
    │                                  │
    ▼                                  ▼
  ORM Odoo                          ORM Odoo
```

---

## Architecture du module

```
  Request: GET /api/partners/
  Authorization: Bearer eyJhbGciOiJIUzI1NiJ9...
         │
         ▼
  ┌─────────────────────────────────────────────────┐
  │              FastAPI Auth JWT Layer              │
  │                                                 │
  │  1. Extraire le token du header Authorization  │
  │  2. Valider la signature JWT (secret / JWKS)   │
  │  3. Vérifier expiration + claims               │
  │  4. Résoudre l'utilisateur Odoo correspondant  │
  │                                                 │
  │  Token invalide → 401 Unauthorized              │
  │  Token valide   → env['res.partner'] avec       │
  │                   les droits de l'utilisateur   │
  └───────────────────────┬─────────────────────────┘
                          │
  ┌───────────────────────▼─────────────────────────┐
  │              FastAPI Router Odoo                 │
  │                                                 │
  │  @router.get("/partners/")                      │
  │  def list_partners(                             │
  │      env: Annotated[Environment, Depends(...)], │
  │      limit: int = 50                            │
  │  ) -> list[PartnerSchema]:                      │
  │      return env['res.partner'].search([])       │
  └───────────────────────┬─────────────────────────┘
                          │
                          ▼
                    JSON Response
              + Swagger UI sur /docs
```

---

## Modules inclus dans le framework OCA

| Module | Description |
|---|---|
| `fastapi` | Intégration FastAPI dans Odoo, routing, dépendances |
| `fastapi_auth_jwt` | Auth JWT Bearer — `Authorization: Bearer eyJ...` |
| `fastapi_auth_jwt_demo` | Exemples et tests pour fastapi_auth_jwt |

---

## Exemple concret : un endpoint Odoo en FastAPI

```python
from fastapi import APIRouter, Depends
from odoo.addons.fastapi.dependencies import authenticated_partner_env
from pydantic import BaseModel

router = APIRouter(prefix="/partners", tags=["Partners"])

class PartnerOut(BaseModel):
    id: int
    name: str
    email: str | None

@router.get("/", response_model=list[PartnerOut])
def list_partners(
    env = Depends(authenticated_partner_env),
    limit: int = 50,
    offset: int = 0,
):
    """Liste les partenaires Odoo accessibles par l'utilisateur authentifié."""
    partners = env['res.partner'].search([], limit=limit, offset=offset)
    return [{'id': p.id, 'name': p.name, 'email': p.email} for p in partners]
```

**Ce que vous obtenez automatiquement :**
- Swagger UI sur `/api/docs`
- Validation des paramètres `limit` et `offset` par Pydantic
- 401 automatique si le JWT est absent ou invalide
- Filtrage des données selon les droits de l'utilisateur Odoo

---

## Configuration JWT

```python
# Dans la configuration Odoo (res.config.settings ou ir.config_parameter)

# Option 1 : Secret symétrique (HMAC)
auth_jwt_validator.secret_key = "your-secret-key"
auth_jwt_validator.algorithm = "HS256"

# Option 2 : Clé publique asymétrique (RS256 — recommandé en prod)
auth_jwt_validator.public_key_pem = "-----BEGIN PUBLIC KEY-----\n..."
auth_jwt_validator.algorithm = "RS256"

# Option 3 : JWKS (ex: Azure AD, Auth0, Keycloak)
auth_jwt_validator.jwks_uri = "https://login.microsoftonline.com/.../jwks"
```

---

## Installation

```bash
# Cloner dans le dossier addons Odoo
git clone https://github.com/elouafi-abderrahmane-2002/rest-framework-odoo.git addons/rest_framework

# Installer les dépendances Python
pip install fastapi pydantic python-jose

# Activer les modules dans Odoo
# Apps → Update → Installer "fastapi" puis "fastapi_auth_jwt"
```

---

## Ce qui m'a le plus intéressé

Le système de dépendances FastAPI (`Depends()`) est élégant pour résoudre les problèmes
d'auth dans Odoo. Plutôt que de vérifier le token dans chaque endpoint, vous déclarez
simplement `env = Depends(authenticated_partner_env)` et le framework fait tout :
extraction du token, validation, résolution de l'utilisateur Odoo, et liaison à
l'environnement ORM avec les bons droits.

C'est exactement le genre d'abstraction qui rend le code lisible et testable.

---

*Projet réalisé dans le cadre de ma formation ingénieur — ENSET Mohammedia*
*Par **Abderrahmane Elouafi** · [LinkedIn](https://www.linkedin.com/in/abderrahmane-elouafi-43226736b/) · [Portfolio](https://my-first-porfolio-six.vercel.app/)*
