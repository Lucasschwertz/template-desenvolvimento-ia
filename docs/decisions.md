# Decisões de arquitetura e produto

Este documento funciona como índice e guia para registros de decisão (ADRs).
Decisões duradouras devem ser registradas individualmente em `docs/adr/`.

## Quando criar um ADR

Crie um ADR quando uma escolha:

- altera contratos, dados, segurança, operação ou estrutura relevante;
- introduz ou substitui tecnologia, dependência ou serviço externo;
- possui alternativas razoáveis e consequências de longo prazo;
- restringe decisões futuras ou é difícil de reverter;
- resolve uma dúvida que provavelmente voltará a ser discutida.

Correções rotineiras e decisões facilmente reversíveis podem permanecer na
descrição da alteração, desde que não afetem contratos duradouros.

## Fluxo

1. Copie o modelo abaixo para `docs/adr/NNNN-titulo-curto.md`.
2. Use numeração sequencial e não reutilize números.
3. Marque o estado como `proposta` durante a discussão.
4. Registre contexto, alternativas e consequências antes da aprovação.
5. Após decisão, altere para `aceita` e atualize este índice.
6. Para substituir uma decisão, crie novo ADR e vincule os dois registros.
7. Não apague ADRs aceitos; marque-os como `substituída` ou `obsoleta`.

## Estados permitidos

- `proposta`
- `aceita`
- `rejeitada`
- `substituída`
- `obsoleta`

## Índice

| ADR | Título | Estado | Data | Substitui ou é substituída por |
|---|---|---|---|---|
| [PREENCHER: caminho e número do ADR] | [PREENCHER] | proposta | [AAAA-MM-DD] | — |

Remova a linha de exemplo quando o primeiro ADR real for criado.

## Modelo de ADR

```markdown
# ADR-NNNN: [PREENCHER: título]

- Estado: proposta
- Data: [PREENCHER: AAAA-MM-DD]
- Responsáveis: [PREENCHER]
- Relacionado a: [PREENCHER: requisito, tarefa ou ADR]

## Contexto

[PREENCHER: problema, forças, restrições e evidências.]

## Decisão

[PREENCHER: escolha e limites, sem depender apenas do nome de uma ferramenta.]

## Alternativas consideradas

### [PREENCHER: alternativa]

- Vantagens: [PREENCHER]
- Desvantagens: [PREENCHER]
- Motivo para não escolher: [PREENCHER]

## Consequências

- Positivas: [PREENCHER]
- Negativas: [PREENCHER]
- Riscos e mitigação: [PREENCHER]
- Impacto em segurança, dados e operação: [PREENCHER]

## Validação e revisão

- Evidência de sucesso: [PREENCHER]
- Data ou condição de revisão: [PREENCHER]
```

## Questões ainda não decididas

| Tema | Motivo da decisão pendente | Responsável | Data alvo |
|---|---|---|---|
| [PREENCHER] | [PREENCHER] | [PREENCHER] | [PREENCHER] |
