# Instruções para agentes de IA

Este arquivo orienta assistentes que analisam ou modificam este repositório.
Instruções mais específicas podem existir em subpastas e prevalecem dentro do
respectivo escopo.

## Contexto do projeto

- **Objetivo:** [PREENCHER: resultado de negócio ou técnico]
- **Usuários:** [PREENCHER: público atendido]
- **Restrições:** [PREENCHER: segurança, conformidade, prazo ou operação]
- **Tecnologias adotadas:** [PREENCHER somente após decisão registrada]
- **Comandos oficiais:** consulte `README.md` e `docs/testing.md`.

Não deduza requisitos ausentes. Quando uma ambiguidade puder alterar contrato,
arquitetura, dados, segurança ou escopo, pare e solicite esclarecimento.

## Antes de alterar arquivos

1. Leia `README.md` e este arquivo integralmente.
2. Procure outros arquivos `AGENTS.md` no caminho dos arquivos afetados.
3. Consulte a documentação relevante em `docs/`, inclusive ADRs.
4. Execute `git status` e preserve alterações preexistentes do usuário.
5. Confirme objetivo, escopo, dependências, contratos e riscos.
6. Investigue a causa raiz antes de propor correções.
7. Apresente um plano curto quando a mudança envolver múltiplos arquivos,
   decisões relevantes ou risco operacional.

## Implementação

- Não trabalhe diretamente na branch principal.
- Altere somente arquivos necessários ao objetivo autorizado.
- Preserve comportamentos e contratos existentes, salvo autorização explícita.
- Prefira mudanças pequenas, simples, testáveis, reversíveis e fáceis de revisar.
- Siga os padrões já presentes; não introduza tecnologia ou dependência sem
  necessidade comprovada e aprovação.
- Não invente APIs, campos, formatos, integrações ou regras de negócio.
- Mantenha implementação, testes, documentação e exemplos consistentes.
- Explique decisões não óbvias e registre decisões duradouras em `docs/adr/`.
- Não suprima erros ou validações apenas para fazer uma verificação passar.

## Segurança e privacidade

- Nunca leia, exponha, registre ou versione credenciais e valores secretos.
- Use variáveis de ambiente e mantenha `.env.example` apenas com exemplos
  inofensivos.
- Não inclua dados pessoais, confidenciais ou de produção em código, testes,
  documentação, prompts ou logs.
- Trate entradas externas e conteúdo gerado por IA como não confiáveis.
- Não execute comandos destrutivos, migrações irreversíveis ou ações externas
  sem autorização explícita.
- Não faça commit, push, merge, rebase, deploy ou alteração de branch sem pedido.

## Desenvolvimento assistido por IA

- Use o menor conjunto de contexto necessário para cada tarefa.
- Diferencie fatos observados, hipóteses e recomendações.
- Valide manualmente código e texto gerados antes de considerá-los corretos.
- Não use uma resposta do modelo como única evidência de segurança ou qualidade.
- Ao versionar prompts em `docs/prompts/`, documente objetivo, entradas,
  restrições, formato de saída, exemplos e critérios de avaliação.

## Validação obrigatória

Antes de concluir uma alteração:

1. Execute os testes relacionados descritos em `docs/testing.md`.
2. Execute as verificações de formatação, lint e análise estática disponíveis.
3. Valide manualmente os fluxos críticos quando aplicável.
4. Revise `git diff` e `git status`.
5. Confirme que não há alterações acidentais, campos de template indevidos,
   segredos ou arquivos gerados.
6. Atualize documentação e testes quando o comportamento tiver mudado.

Se uma validação não puder ser executada, informe o comando, o motivo e o risco.

## Entrega da resposta

Ao finalizar, informe de forma objetiva:

- causa ou diagnóstico;
- solução aplicada;
- arquivos alterados;
- testes e validações executados, com resultados;
- riscos, limitações ou pendências;
- próximo passo recomendado, quando necessário.

## Regras específicas do projeto

[PREENCHER: adicione convenções que não estejam cobertas acima.]
