# 3. Estratégias de resposta

As ações propostas são recomendações para o exercício, não decisões já aprovadas.

| Risco | Estratégia | Ações propostas | Responsável | Quando/Gatilho | Justificativa |
|---|---|---|---|---|---|
| R1 — Integração externa | **Mitigar** | Reproduzir e registrar falhas; alinhar com o responsável pela API; obter contrato/documentação atualizados; criar testes de contrato e integração; avaliar mocks temporários para desenvolvimento. | Responsável técnico pela integração + fornecedor da API | Imediato, antes de novas entregas | A integração é crítica, então ignorar o problema não é viável. Mocks ajudam a avançar, mas não substituem validação real com a API. |
| R2 — Mudanças de requisitos | **Mitigar** | Formalizar as novas regras, avaliar impacto técnico e de testes, priorizar mudanças com stakeholders e atualizar backlog e critérios de aceite. | Product owner + equipe técnica | A cada solicitação de mudança | Reduz retrabalho causado por interpretações diferentes e mudanças sem análise de impacto. |
| R3 — Prazos | **Mitigar** | Reestimar o trabalho pendente com a equipe, explicitar dependências, revisar prioridades e renegociar datas ou escopo se necessário. | Gerente de projeto + equipe | Antes de confirmar novas datas | Um prazo só deve ser assumido com base na capacidade real e no esforço restante. |
| R4 — Qualidade | **Mitigar** | Priorizar testes dos fluxos críticos de agendamento e integração; incluir regressão nas mudanças; definir critérios mínimos para liberar a entrega. | QA/tester + equipe | Antes de cada liberação | Evita que a pressão por prazo esconda defeitos relevantes. |
| R5 — Desalinhamento | **Mitigar** | Manter registro de decisões e responsáveis, comunicar mudanças de prioridade e realizar alinhamentos curtos e periódicos. | Gerente de projeto + stakeholders | Contínuo, em alinhamentos periódicos | Facilita decisões consistentes e reduz expectativas conflitantes. |

## Alternativas consideradas

A mitigação foi priorizada porque os riscos estão ligados a atividades em curso e podem ser reduzidos com ações concretas. Evitar os riscos exigiria abandonar a integração ou reduzir o escopo, o que comprometeria a entrega. Transferir a responsabilidade não é viável no cenário, pois o fornecedor externo não assume o risco do projeto; no máximo, pode haver apoio contratual. Aceitar os riscos sem ação deixaria a entrega exposta, sobretudo em R1 e R3.

## Estratégia mais importante

Considero **mitigar o risco da integração externa (R1)** a prioridade principal. Como essa integração é necessária para a entrega, o time precisa entender a origem da instabilidade, trabalhar com o fornecedor e validar o comportamento real da API. Ao mesmo tempo, pode isolar a dependência com mocks para evitar que todo o desenvolvimento fique parado. O cuidado é não confundir testes com mocks com uma integração já resolvida.

## Próximos passos sugeridos

1. Confirmar falhas e dependências com a equipe técnica e o fornecedor.
2. Revisar impacto das mudanças de agendamento no backlog.
3. Atualizar estimativas e alinhar prioridades e critérios de entrega com stakeholders.
4. Reavaliar os riscos periodicamente.
