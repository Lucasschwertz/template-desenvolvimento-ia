# Estratégia de testes e qualidade

- **Sistema:** [PREENCHER: nome]
- **Responsável:** [PREENCHER: pessoa ou equipe]
- **Última atualização:** [PREENCHER: AAAA-MM-DD]

## 1. Objetivo

[PREENCHER: descreva quais riscos esta estratégia deve controlar e qual nível
de confiança é necessário para entregar.]

Testes devem comprovar comportamentos e riscos relevantes. Quantidade de testes
ou cobertura isolada não substitui critérios de aceitação claros.

## 2. Escopo de qualidade

### Incluído

- [PREENCHER: componentes, fluxos e contratos]

### Excluído

- [PREENCHER: exclusão e justificativa]

## 3. Matriz de riscos

| Risco | Probabilidade | Impacto | Tipo de verificação | Prioridade |
|---|---|---|---|---|
| [PREENCHER] | [PREENCHER] | [PREENCHER] | [PREENCHER] | [PREENCHER] |

## 4. Níveis de teste

Adote apenas os níveis úteis para o projeto e registre exceções.

| Nível | Objetivo | Escopo | Dependências permitidas | Quando executar |
|---|---|---|---|---|
| Unidade | Verificar regra isolada | [PREENCHER] | [PREENCHER] | [PREENCHER] |
| Integração | Verificar colaboração e contratos | [PREENCHER] | [PREENCHER] | [PREENCHER] |
| Sistema | Verificar fluxo completo | [PREENCHER] | [PREENCHER] | [PREENCHER] |
| Aceitação | Confirmar necessidade do usuário | [PREENCHER] | [PREENCHER] | [PREENCHER] |

Considere também, conforme os requisitos: segurança, desempenho, carga,
acessibilidade, recuperação, compatibilidade, migração e operação.

## 5. Casos críticos

| ID | Cenário | Resultado esperado | Evidência | Responsável |
|---|---|---|---|---|
| CT-001 | [PREENCHER] | [PREENCHER] | [PREENCHER] | [PREENCHER] |

Inclua caminhos de sucesso, entradas inválidas, indisponibilidade de
dependências, limites, autorização indevida e recuperação de falhas.

## 6. Dados e ambientes de teste

- Use dados sintéticos, anonimizados ou explicitamente autorizados.
- Não copie credenciais ou dados de produção para testes.
- Torne a preparação repetível: `[PREENCHER: procedimento]`.
- Isole efeitos entre casos e limpe recursos temporários com segurança.
- Documente diferenças relevantes entre ambientes: `[PREENCHER]`.

## 7. Automação e comandos

| Verificação | Comando | Pré-requisito | Resultado esperado |
|---|---|---|---|
| Testes rápidos | `[PREENCHER: comando]` | [PREENCHER] | [PREENCHER] |
| Testes completos | `[PREENCHER: comando]` | [PREENCHER] | [PREENCHER] |
| Formatação | `[PREENCHER: comando]` | [PREENCHER] | [PREENCHER] |
| Lint | `[PREENCHER: comando]` | [PREENCHER] | [PREENCHER] |
| Análise estática | `[PREENCHER: comando]` | [PREENCHER] | [PREENCHER] |
| Segurança | `[PREENCHER: comando]` | [PREENCHER] | [PREENCHER] |

## 8. Uso de IA nos testes

- Casos ou dados gerados por IA exigem revisão humana.
- Não envie código confidencial, segredos ou dados pessoais a serviços não
  aprovados.
- Preserve a rastreabilidade entre requisito, caso e resultado.
- Avalie saídas não determinísticas por critérios mensuráveis e conjuntos de
  referência versionados quando aplicável.
- Não aceite a própria IA avaliada como única fonte de aprovação.

## 9. Critérios de aprovação

- [ ] Testes relacionados à mudança foram aprovados.
- [ ] Fluxos críticos foram validados no ambiente adequado.
- [ ] Não existem falhas críticas abertas.
- [ ] Falhas aceitas possuem justificativa, responsável e prazo.
- [ ] Regressões, segurança e privacidade foram avaliadas.
- [ ] Evidências estão vinculadas à entrega.
- [ ] [PREENCHER: limite de qualidade específico]

## 10. Registro de execução

| Data | Versão ou alteração | Ambiente | Resultado | Evidência | Responsável |
|---|---|---|---|---|---|
| [PREENCHER] | [PREENCHER] | [PREENCHER] | [PREENCHER] | [PREENCHER] | [PREENCHER] |

## 11. Limitações conhecidas

- [PREENCHER: risco não coberto, justificativa e plano]
