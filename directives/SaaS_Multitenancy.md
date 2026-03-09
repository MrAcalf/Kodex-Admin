# Arquitetura SaaS Multi-tenant (Visão do Admin)

O **Kodex-Admin** é o único sistema no ecossistema Kodex que **não obedece ao isolamento de Tenant**. 

Pela sua natureza de painel gerencial, o utilizador desta aplicação (um funcionário da agência Kodex com token `SUPER_ADMIN`) possui permissão "God Mode".

## Regras de Crossover e Permissões
1. **Sem Tenant_ID no Login:** O usuário acessa a plataforma master com suas credenciais globais cadastradas no `Kodex-Users / IAM`, recebendo um token Master (seja ele Super Admin ou Admin).
2. **Global View:** As queries e chamadas de request geradas pelo painel `Kodex-Admin` trafegam para os demais microserviços solicitando listagens "sem filtro de ID", para que seja possível ver *todos* os clientes B2B.
3. **Controle de Acesso Modular (RBAC):** Apesar de não haver isolamento vertical de dados (Tenants), existe o isolamento horizontal de **Módulo**. Um Admin do financeiro pode ver as faturas (consumindo `Kodex-Billings`), mas não pode suspender um Lojista (ação no `Kodex-Users`), a menos que o Super Admin lhe conceda essa chave específica.

Portanto, o conceito de Multi-tenancy aqui se aplica de modo invertido: o painel enxerga e controla os limites de todos os Tenants, mas ele mesmo não está restrito a nenhum.
