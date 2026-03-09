# Backlog Scrum - Kodex-Admin

Este backlog define a base de tarefas a serem seguidas para concretizar o Painel Administrativo Master da Kodex.

## Setup e Estrutura
- [ ] Definir a arquitetura da aplicação Kodex-Admin: Será apenas Frontend (Next.js/React) chamando o Gateway Coded ou terá um Backend BFF em Go?
- [ ] Inicializar o repositório base/pasta `src` do Kodex-Admin.
- [ ] Implementar sistema de Autenticação para Funcionários Kodex.

## Funcionalidades Core
- [ ] **Módulo da Equipe Kodex (RBAC):**
  - [ ] Tela de Criação de novos Administradores (Exclusiva do Super Admin).
  - [ ] Gestão de Permissões: Checkbox para liberar acesso a "Planos", "Lojistas", "Faturamento", etc.
  - [ ] Guardas de Rota no Painel validando quais módulos o Admin atual pode enxergar.
- [ ] **Módulo de Faturamento e Planos:**
  - [ ] Tela de Criação de Planos (Formulário para definir Preço, Moeda, Nome).
  - [ ] Integração do Formulário enviando request para `POST /plans` do `Kodex-Billings`.
  - [ ] Tela de Listagem e Edição de Planos (Dashboard Administrativo).
- [ ] **Módulo de Lojistas (Tenants):**
  - [ ] Tela de Listagem de Todos os Tenants cadastrados.
  - [ ] Visão 360 do Lojista: Quais módulos do plano ele tem acesso e situação da fatura.
  - [ ] Ação de Bloqueio Manual / Override de Inadimplência.
