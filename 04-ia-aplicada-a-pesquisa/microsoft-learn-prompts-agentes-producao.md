# Microsoft Learn — Criar estratégias avançadas de prompts para agentes de IA de produção

- **Data de conclusão:** 29/11/2026
- **Plataforma:** Microsoft Learn (Nível 4 — 2200/5299 XP)
- **Trilha:** Criar funcionalidades de vários agentes de nível de produção com Microsoft Foundry
- **Status:** Módulo aprovado com conquista

## Pontos-chave consolidados
- **Separação estrutural contra injeção de prompt:** delimitar documentos externos (como PDFs e artigos) usando tags no estilo XML (`<documento>...</documento>`), instruindo o modelo a tratar o conteúdo interno apenas como dado de análise, nunca como comando.
- **Governança e bloqueio de regressões de segurança:** em agentes clínicos e críticos, quedas na taxa de recusa segura bloqueiam a implantação mesmo que haja ganho marginal em métricas de precisão; a causa do gatilho deve ser corrigida e reavaliada antes de ir para produção.
- **Injeção de contexto dinâmico em raciocínio multi-etapas:** inserir novas diretrizes em fronteiras limpas entre etapas de raciocínio, preservando a coerência lógica sem ignorar atualizações críticas.

## Aplicação prática nos meus estudos
- Usar delimitadores XML nos meus prompts de síntese científica para separar minhas instruções de estudo do texto bruto de artigos e repositórios.
