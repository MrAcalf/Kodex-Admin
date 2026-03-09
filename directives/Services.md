# Camada de Serviços (Use Cases / Business Logic) - Kodex Admin

Este documento define as regras de negócio e serviços agregadores do painel administrativo.

## Regras de Negócio do Backoffice

Como o Kodex-Admin é o portal de visão macro da plataforma, seus "Services" estão focados em orquestrar operações conjuntas.

### 1. Tenant Management Service
Este serviço hipotético (se implementado como um BFF) seria responsável por compilar a visão 360 do assinante:
- Busca os dados do Lojista no `Kodex-Users`.
- Busca o status financeiro no `Kodex-Billings`.
- Devolve um JSON unificado para o Frontend renderizar na "Página do Cliente".

### 2. Plan Synchronization Service
Regra de ouro: A exclusividade de gerar um Plano que impacta o Paddle deve vir do Kodex-Admin.
- O Formulário Web coleta `Nome`, `Preço` e `Moeda`.
- O payload é enviado para o `Kodex-Billings` (que atua como a engine de Faturamento) chamando a API do Paddle.
