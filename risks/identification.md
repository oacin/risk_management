# 1. Identificação de riscos

**Base:** estudo de caso fictício da Unidade 3. Os riscos abaixo são possibilidades derivadas do cenário, não ocorrências adicionais confirmadas.

| ID | Risco | Descrição e contexto de ocorrência |
|---|---|---|
| R1 | Falha ou atraso na integração com prontuário | A API externa tem documentação insuficiente e passou por mudanças. A integração, considerada crítica, pode exigir ajustes inesperados ou impedir testes completos. |
| R2 | Retrabalho por mudanças no agendamento | Novas validações e regras de negócio solicitadas por stakeholders podem exigir alterações em funcionalidades já implementadas. |
| R3 | Atraso nas entregas | O aumento da carga de trabalho e as dificuldades relatadas para cumprir os prazos podem comprometer entregas planejadas. |
| R4 | Defeitos por pressão sobre testes | Com mudanças de requisitos e integração instável, a equipe pode ter menos tempo para testar os fluxos críticos antes da entrega. |
| R5 | Desalinhamento sobre prioridades | Mudanças de requisitos e limitações de capacidade podem gerar expectativas diferentes entre stakeholders e equipe técnica se não houver alinhamento explícito. |

## Pontos a esclarecer

- Qual é a falha concreta da API, com que frequência ocorre e existe suporte do fornecedor?
- Quais regras de agendamento mudaram e quais funcionalidades já prontas serão afetadas?
- Qual é o cronograma vigente, a capacidade disponível e o esforço restante?
- Quais testes de integração e regressão já existem?

Essas respostas são necessárias para refinar a análise e evitar tratar hipóteses como fatos.
