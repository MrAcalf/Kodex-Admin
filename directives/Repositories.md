# Interfaces de Repositório (Repository Pattern) - Kodex Admin

Diferentemente dos outros microserviços (como Kodex-Products ou Kodex-Users), o **Kodex-Admin** em sua concepção primária atua como um agregador de dados (Backend For Frontend ou Client-side puro).

Portanto, ele **não possui banco de dados próprio** na fase 1 e não implementa o padrão de Repositórios de persistência.

## Comunicação de Dados
Todo o acesso a dados para exibir no painel administrativo deve ser realizado através de chamadas HTTP/gRPC para os microserviços correspondentes:

- `Kodex-Users` (Para ler Tenants/Lojistas).
- `Kodex-Billings` (Para ler Planos, Entitlements e Faturas).
- `Kodex-Auth` (Para Autenticação e Autorização).

> [!NOTE]
> Caso a evolução do projeto exija armazenar logs de auditoria (Auditing) ou configurações específicas do dashboard que não pertençam a nenhum outro domínio, este arquivo deve ser atualizado com as interfaces `AuditRepository` ou `ConfigRepository`.
