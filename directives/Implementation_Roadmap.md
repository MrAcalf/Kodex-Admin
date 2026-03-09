# Roadmap de Implementação - Kodex Admin

Este documento serve como guia mestre para a implementação do Backoffice Master.

---

## Fase 1: Definição Arquitetural
**Objetivo:** Decidir qual ferramenta renderizará as páginas do painel administrativo.

1.  **Definição do Stack:** Decidir entre um aplicativo puramente client-side consumindo as APIs REST (ex: React Administrativo) ou um Fullstack App (Next.js).
2.  **Bootstrap:** Inicializar o repositório dentro da pasta `Kodex-Admin/src`.
3.  **Variáveis de Ambiente:** Mapear URLs dos serviços `Kodex-Billings`, `Kodex-Auth` e `Kodex-Users`.

---

## Fase 2: Segurança e Autenticação Master
**Objetivo:** Garantir que apenas funcionários da Kodex entrem no sistema.

1.  **Tela de Auth:** Interface de Login no painel (E-mail e Senha).
2.  **Integração:** Enviar o login para o endpoint do `Kodex-Auth` e armazenar de forma segura o JWT Token (que deve possuir claim `SUPER_ADMIN`).
3.  **Controle de Acesso (Guards):** Redirecionar usuários sem token administrativo de volta para o login.

---

## Fase 3: Dashboard de Contas (Tenants)
**Objetivo:** Gerenciar as assinaturas e lojistas B2B.

1.  **Tabela de Lojistas:** Integração com o `Kodex-Users` para listar todos os Tenants.
2.  **Visualização de Fatura:** Aba para mostrar status (Atrasado, Inativo, Ativo) consumindo o `Kodex-Billings`.
3.  **Ação Bloquear/Desbloquear:** Inserir botões para forçar alteração no status de permissão de um Tenant caso necessário.

---

## Fase 4: Dashboard de Produtos do SaaS (Planos)
**Objetivo:** Gerar prateleiras de planos customizáveis usando o Paddle por baixo dos panos.

1.  **Criação de Planos:** Formulário pedindo `Nome`, `Preço (ex: 50000 para $500)` e `Moeda`.
2.  **Sincronização:** Fazer um POST para `http://localhost:8083/plans` do `Kodex-Billings`.
3.  **Acompanhamento:** Listar todos os planos criados no Kodex e exibir os respectivos `PaddlePriceID` associados.
