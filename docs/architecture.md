# Arquitetura da solução

- **Sistema:** [PREENCHER: nome]
- **Responsável:** [PREENCHER: pessoa ou equipe]
- **Estado:** [PREENCHER: proposta, aprovada ou obsoleta]
- **Última atualização:** [PREENCHER: AAAA-MM-DD]

## 1. Objetivo e limites

[PREENCHER: descreva o que esta arquitetura cobre e o que fica fora dela.]

Requisitos de produto estão em `docs/PRD.md`; decisões específicas devem ser
registradas em `docs/adr/`.

## 2. Direcionadores

| Direcionador | Prioridade | Consequência arquitetural |
|---|---|---|
| [PREENCHER: requisito ou restrição] | [PREENCHER] | [PREENCHER] |

## 3. Contexto

Liste pessoas, sistemas e fronteiras de confiança sem pressupor tecnologia.

| Elemento externo | Relação com o sistema | Dados trocados | Responsabilidade externa |
|---|---|---|---|
| [PREENCHER] | [PREENCHER] | [PREENCHER] | [PREENCHER] |

```text
[PREENCHER: diagrama de contexto simples ou link para artefato versionado]
```

## 4. Visão de componentes

| Componente | Responsabilidade | Entradas e saídas | Dependências |
|---|---|---|---|
| [PREENCHER] | [PREENCHER] | [PREENCHER] | [PREENCHER] |

```text
[PREENCHER: diagrama de componentes]
```

Evite componentes definidos apenas por uma ferramenta. Nomeie-os pela
responsabilidade que exercem.

## 5. Fluxos principais

### Fluxo: [PREENCHER: nome]

1. [PREENCHER: origem e evento]
2. [PREENCHER: processamento e validações]
3. [PREENCHER: resultado ou falha]

Descreva também timeout, repetição, idempotência, concorrência e compensação
quando forem relevantes.

## 6. Modelo de dados

- **Entidades e relações:** [PREENCHER]
- **Propriedade dos dados:** [PREENCHER]
- **Classificação:** [PREENCHER: pública, interna, confidencial ou outra]
- **Validação e integridade:** [PREENCHER]
- **Retenção e descarte:** [PREENCHER]
- **Migração e compatibilidade:** [PREENCHER]

Não inclua credenciais, dados pessoais reais ou amostras de produção.

## 7. Contratos e integrações

| Contrato | Consumidor | Compatibilidade | Falhas esperadas | Evidência |
|---|---|---|---|---|
| [PREENCHER] | [PREENCHER] | [PREENCHER] | [PREENCHER] | [PREENCHER: especificação ou teste] |

## 8. Segurança e privacidade

- **Fronteiras de confiança:** [PREENCHER]
- **Identidade e autorização:** [PREENCHER]
- **Proteção em trânsito e repouso:** [PREENCHER]
- **Gestão de segredos:** [PREENCHER]
- **Validação de entradas e saídas:** [PREENCHER]
- **Auditoria sem dados sensíveis:** [PREENCHER]
- **Ameaças principais e controles:** [PREENCHER]

## 9. Operação e observabilidade

- **Indicadores de saúde:** [PREENCHER]
- **Logs, métricas e rastreamento:** [PREENCHER]
- **Alertas e responsáveis:** [PREENCHER]
- **Capacidade e limites:** [PREENCHER]
- **Recuperação e continuidade:** [PREENCHER]
- **Procedimento de implantação e reversão:** [PREENCHER]

## 10. Ambientes e configuração

| Ambiente | Finalidade | Diferenças permitidas | Dados permitidos |
|---|---|---|---|
| [PREENCHER] | [PREENCHER] | [PREENCHER] | [PREENCHER] |

Configuração deve ser externa ao código quando variar por ambiente. Segredos
nunca devem ser armazenados no repositório.

## 11. Decisões e alternativas

| Tema | Decisão ou estado | Alternativas | Registro |
|---|---|---|---|
| [PREENCHER] | [PREENCHER] | [PREENCHER] | [PREENCHER: ADR ou questão aberta] |

## 12. Riscos técnicos

| Risco | Sinal de ocorrência | Mitigação | Plano de contingência |
|---|---|---|---|
| [PREENCHER] | [PREENCHER] | [PREENCHER] | [PREENCHER] |
