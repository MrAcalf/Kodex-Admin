# Modelos de Dados (Kodex-Admin)

Neste momento, o `Kodex-Admin` atuará principalmente como um **agregador** (BFF - Backend For Frontend) e interface visual (Painel) consumindo os microserviços subjacentes. As entidades primordiais que o Kodex-Admin orquestra advêm dos outros serviços:

## 1. Planos (Kodex-Billings)
- `PlanID` (UUID)
- `Nome` (String)
- `Amount` (Inteiro/String)
- `Status` (Booleano/String)

## 2. Lojistas / Tenants (Kodex-Users & Kodex-Auth)
- `TenantID` (UUID)
- `TenantSlug` (String)
- `IsActive` (Booleano)
- O Administrador poderá desativar Tenants manualmente ou aplicar "overrides" na bilhetagem.

## 3. Contas da Equipe Kodex (Backoffice)
- **Super Admin:** O dono da plataforma. Possui acesso irrestrito a todos os módulos e configurações do Backoffice, incluindo a capacidade de criar e gerenciar a permissão de outros Admins. Identificado estruturalmente pela `Role: SUPER_ADMIN`.
- **Admin:** Membros da sua equipe (ex: financeiro, suporte, vendas). Possuem acesso granular configurado pelo Super Admin. Seus acessos são mapeados por `Modules` ou `Permissions` (ex: pode acessar cobranças, mas não pode deletar Lojistas). Identificados pela `Role: ADMIN` com Claims adicionais de acesso.
