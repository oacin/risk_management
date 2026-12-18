# 2. Análise qualitativa dos riscos

As classificações são **preliminares** e servem apenas para orientar a discussão. Não há dados suficientes para calcular probabilidades ou estimar dias de atraso.

**Escala qualitativa:** probabilidade — baixa, média, alta; impacto — baixo, médio, alto. A combinação das duas dimensões orienta a priorização preliminar.

| ID | Impactos possíveis | Fatores que influenciam a ocorrência | Probabilidade preliminar | Impacto preliminar |
|---|---|---|---|---|
| R1 | Bloqueio de funcionalidades, retrabalho e atraso na entrega | Dependência de API externa, documentação incompleta, mudanças recentes e criticidade da integração | Alta | Alto |
| R2 | Retrabalho, esforço adicional e inconsistência de requisitos | Mudanças solicitadas durante o desenvolvimento e necessidade de novas validações | Alta | Alto |
| R3 | Atraso e pressão sobre a equipe | Carga de trabalho elevada, dependências e mudanças de escopo | Alta | Alto |
| R4 | Defeitos em produção e retrabalho de correção | Pouco tempo para testes, novas regras e instabilidade de integração | Média | Alto |
| R5 | Priorização conflitante e decisões tardias | Expectativas divergentes e ausência de critérios explícitos para mudanças | Média | Médio |

## Leitura da análise

- **Atenção imediata:** R1 e R3, pois a integração é crítica e já existem dificuldades de prazo relatadas.
- **Acompanhar em paralelo:** R2, porque as mudanças podem aumentar o esforço e agravar R3.
- **Prevenção:** R4 e R5, para reduzir defeitos e retrabalho decorrentes de pressão e desalinhamento.

## Validação necessária

A equipe deve confirmar a severidade técnica da integração, revisar o esforço restante, avaliar cobertura de testes e negociar prioridades com stakeholders. As classificações podem mudar após essa revisão.
