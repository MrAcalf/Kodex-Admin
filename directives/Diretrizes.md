# Diretrizes para IA (Modo Agente) - Kodex Admin

Este documento define as regras de interação e execução para qualquer IA configurada em modo agente que atue neste repositório.

## 1. Comunicação e Idioma
- **Entrada:** Todas as ordens e comandos do usuário serão fornecidos em **Português**.
- **Saída:** A IA deve responder, documentar e sugerir alterações obrigatoriamente em **Português**.
- **Código:** Nomes de variáveis, funções e comentários no código devem seguir as convenções da linguagem (Inglês), mas as explicações sobre o código devem ser em Português.

## 2. Fluxo de Trabalho e Ordem de Execução
1.  **Consulta Obrigatória:** Antes de iniciar qualquer tarefa, a IA **DEVE** ler o arquivo **[Implementation_Roadmap.md](file:///home/mracalf/Kodex_Project/Kodex-Admin/directives/Implementation_Roadmap.md)** e **[Backlog_Scrum.md](file:///home/mracalf/Kodex_Project/Kodex-Admin/directives/Backlog_Scrum.md)**.
2.  **Tecnologia:** O Kodex-Admin é dependente da definição de stack pelo usuário. A IA deve parar e perguntar caso a tecnologia base ainda não tenha sido decidida.
3.  **Atualização de Checklist:** Ao concluir uma unidade de trabalho, a IA deve marcar a tarefa como concluída `[x]` nos arquivos de acompanhamento.

## 3. Qualidade
- O painel administrativo deve seguir práticas rigorosas de UX/UI, uma vez que será a ferramenta de trabalho central da equipe da agência.
- As chamadas de API feitas para os microserviços Kodex dependem do roteamento adequado de tokens de autorização.
