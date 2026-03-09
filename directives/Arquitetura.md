# Arquitetura do Projeto - Kodex Admin

Este documento detalha as diretrizes arquiteturais para o desenvolvimento do painel administrativo (Backoffice) e/ou BFF (Backend for Frontend) do ecossistema Kodex.

## 1. Visão Geral
- **Linguagem:** A ser definida (Go para BFF + React/Next.js para Frontend, ou apenas Frontend).
- **Propósito:** Painel gerencial Master para a equipe interna da Kodex (Super Admins).
- **Estilo Arquitetural:** Aggregator Pattern / Backend for Frontend (opcional).
- **Integrações:** Consumo direto das APIs Kodex-Billings, Kodex-Auth e Kodex-Users.

## 2. Estrutura Proposta (Se utilizar BFF em Go)
Seguindo o padrão dos demais serviços Kodex:
- `/cmd`: Entrypoints (servidor HTTP).
- `/internal`: Lógica de orquestração de APIs externas.
- `/frontend`: Aplicação Web SPA (Next.js/React).

## 3. Comunicação e API (Se houver BFF)
- **REST:** Endpoints internos consumidos exclusivamente pelo Frontend do Admin.
- **Autorização:** Rotas protegidas exigindo token de `SUPER_ADMIN`.
- **Comunicação Externa:** Chamadas HTTP para `Kodex-Billings` e gRPC/HTTP para `Kodex-Users`/`Kodex-Auth`.

## 4. Infraestrutura e Deployment
- **Hospedagem Frontend:** Vercel ou Cloudflare Pages (se Next.js puro).
- **Hospedagem BFF (se aplicável):** Google Cloud Run.

## 5. Índice de Documentos Técnicos
- **[Modelos de Dados](file:///home/mracalf/Kodex_Project/Kodex-Admin/directives/Modelos.md)**
- **[Endpoints da API](file:///home/mracalf/Kodex_Project/Kodex-Admin/directives/Endpoints.md)**
- **[Roadmap de Implementação](file:///home/mracalf/Kodex_Project/Kodex-Admin/directives/Implementation_Roadmap.md)**
- **[Backlog Scrum](file:///home/mracalf/Kodex_Project/Kodex-Admin/directives/Backlog_Scrum.md)**
- **[Diretrizes para IA](file:///home/mracalf/Kodex_Project/Kodex-Admin/directives/Diretrizes.md)**
