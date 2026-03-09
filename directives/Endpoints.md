# Endpoints Relevantes (Kodex-Admin)

O Kodex-Admin necessitará comunicar-se com várias APIs para compor o Dashboard de Gestão:

## Consumo (Rotas Externas que o Admin Chama)

### Kodex-Billings
- `POST http://localhost:8083/plans` -> Cria Planos de assinatura (Orquestra a chamada de `$name`, `$amount` e `$description`).
- `GET http://localhost:8083/plans` -> Lista todos os planos ofertados no SaaS.

### Kodex-Users / Kodex-Auth
- Rotas para listar lojistas ativos/inativos e bloquear contas manualmente.

## Provisão (Rotas que o Kodex-Admin Expõe - Se for um BFF em Go)
*A ser definido no planejamento (se será apenas um Front-end consumindo a malha, ou se terá um Backend for Frontend escrito em Go / Node.js).*
