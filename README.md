# [PREENCHER: nome do projeto]

> [PREENCHER: descreva em uma frase o problema resolvido e para quem.]

Este repositório é um ponto de partida neutro para desenvolver aplicações com
apoio de ferramentas de inteligência artificial. Ele organiza contexto,
requisitos, decisões, testes e instruções operacionais sem definir linguagem,
framework, banco de dados, infraestrutura ou provedor.

## Como usar este template

1. Substitua todos os campos `[PREENCHER: ...]` por informações do projeto.
2. Registre objetivos e limites em [`docs/PRD.md`](docs/PRD.md).
3. Descreva a solução em [`docs/architecture.md`](docs/architecture.md).
4. Divida a entrega em etapas em [`docs/roadmap.md`](docs/roadmap.md).
5. Defina a estratégia de qualidade em [`docs/testing.md`](docs/testing.md).
6. Registre decisões relevantes em `docs/adr/`.
7. Ajuste `AGENTS.md`, `.gitignore` e `.env.example` à realidade do projeto.
8. Remova orientações do template que não sejam aplicáveis.

Antes da primeira entrega, confirme que não restaram campos obrigatórios sem
preenchimento:

```text
Pesquisar no repositório por: [PREENCHER:
```

## Criando um novo projeto a partir deste template

Este repositório é apenas o molde. Não desenvolva aplicações reais diretamente
nele: mantê-lo limpo, genérico e independente de tecnologia permite que seja
reutilizado com segurança em projetos diferentes.

Para iniciar um projeto:

1. No GitHub, acesse este repositório e selecione **Use this template** para
   criar um novo repositório. Não use fork nem reutilize a pasta local do
   template como projeto.
2. Crie o novo repositório como **privado** por padrão. Torne-o público somente
   após uma decisão explícita que considere propriedade intelectual, dados,
   credenciais, licenças e políticas da organização.
3. Clone o repositório recém-criado em uma nova pasta local e abra essa pasta no
   VS Code. Confirme que o repositório remoto configurado é o do projeto, não o
   repositório-template.
4. Antes de implementar, substitua os campos de exemplo e documente o projeto
   em `README.md`, `docs/PRD.md`, `docs/architecture.md`, `docs/roadmap.md`,
   `docs/testing.md` e `AGENTS.md`.
5. Revise em conjunto o contexto, o escopo, as restrições, os critérios de
   aceitação, a arquitetura inicial, a estratégia de testes e as regras de
   trabalho.
6. Use o Codex somente depois que esse contexto estiver documentado. Cada tarefa
   deve partir do repositório específico do projeto e respeitar as instruções do
   respectivo `AGENTS.md`.
7. Caso o Lovable seja utilizado, conceda acesso somente ao repositório
   específico do projeto. Não conceda acesso ao repositório-template nem a
   outros repositórios sem necessidade e autorização.

O GitHub continua sendo a fonte oficial da verdade para código, documentação,
histórico e colaboração. Alterações feitas localmente ou por ferramentas
assistidas por IA só passam a integrar o projeto depois de revisadas e
registradas no repositório correto.

## Visão geral

- **Produto:** [PREENCHER: nome e resumo]
- **Público:** [PREENCHER: usuários ou sistemas consumidores]
- **Estado:** [PREENCHER: descoberta, desenvolvimento, operação ou outro]
- **Responsáveis:** [PREENCHER: equipe, área ou contatos]
- **Documentação principal:** [`docs/`](docs/)

## Escopo

### Incluído

- [PREENCHER: capacidade ou resultado esperado]

### Fora do escopo

- [PREENCHER: limite explícito]

## Estrutura

```text
.
|-- .github/             # colaboração e automações do repositório
|-- docs/                # produto, arquitetura, qualidade e decisões
|   |-- adr/             # registros individuais de decisão
|   `-- prompts/         # prompts versionados e respectivos contextos
|-- src/                 # código-fonte
|-- tests/               # testes automatizados e recursos de teste
|-- .env.example         # catálogo de configuração sem segredos
|-- AGENTS.md            # instruções para assistentes de IA
`-- README.md            # entrada principal do projeto
```

Adapte a estrutura somente após documentar a necessidade. A organização deve
refletir o produto, não as limitações deste template.

## Configuração local

### Pré-requisitos

- [PREENCHER: ferramentas e versões mínimas]
- [PREENCHER: acessos ou serviços necessários]

### Preparação

1. Crie sua configuração local a partir de `.env.example`.
2. Preencha apenas valores locais e nunca versione credenciais.
3. Execute: `[PREENCHER: comando de preparação]`.
4. Inicie: `[PREENCHER: comando de execução]`.
5. Verifique: `[PREENCHER: endereço, comando ou resultado esperado]`.

## Comandos principais

| Finalidade | Comando |
|---|---|
| Preparar ambiente | `[PREENCHER: comando]` |
| Executar localmente | `[PREENCHER: comando]` |
| Executar testes | `[PREENCHER: comando]` |
| Verificar qualidade | `[PREENCHER: comando]` |
| Gerar artefato | `[PREENCHER: comando]` |

## Desenvolvimento assistido por IA

- Forneça ao assistente apenas o contexto necessário para a tarefa.
- Peça análise da causa e do impacto antes de alterações relevantes.
- Prefira mudanças pequenas, revisáveis e cobertas por validação.
- Não forneça segredos, dados pessoais ou conteúdo confidencial em prompts.
- Trate toda saída gerada como contribuição não confiável até revisão humana.
- Registre prompts reutilizáveis em `docs/prompts/`, incluindo objetivo,
  entradas permitidas, saída esperada e limitações.
- Registre decisões duradouras em `docs/adr/`, não apenas em conversas.

## Qualidade e segurança

Os critérios mínimos estão em [`docs/testing.md`](docs/testing.md). Antes de uma
entrega, execute os testes aplicáveis, revise alterações, valide fluxos críticos
e verifique a ausência de segredos e dados indevidos.

## Contribuição

1. Crie uma branch de trabalho conforme a convenção `[PREENCHER: convenção]`.
2. Mantenha cada alteração focada em um único objetivo.
3. Atualize código, testes e documentação em conjunto.
4. Use o modelo de pull request e descreva evidências de validação.
5. Solicite revisão de `[PREENCHER: equipe ou responsáveis]`.

## Licença

[PREENCHER: informe a licença ou a política de uso interno.]
