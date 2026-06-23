# Claude Dev Pipeline — Time de 4 Agentes que Entrega Features Enquanto Você Dorme

Um pipeline de **4 agentes especialistas** pro Claude Code. Você digita **um comando** e ele roda
Planejador → Programador → Testador → Revisor em sequência, cada um passando o trabalho pro próximo.
Você vai dormir e acorda com a feature pronta, testes rodados e um code review esperando seu aval.

> O pipeline **nunca faz merge sozinho**. Ele sempre deixa a branch pra você revisar. Você é o portão humano final.

---

## Instalação

### Em um projeto existente (mais comum)
Copie a pasta `.claude/` pra dentro do seu projeto e crie a pasta de handoff:

```bash
cp -r claude-dev-pipeline/.claude  /caminho/do/seu/projeto/
mkdir -p /caminho/do/seu/projeto/.pipeline
```

### Projeto novo
É só clonar este repo e trabalhar dentro dele.

```bash
git clone https://github.com/joaopauloecho/claude-dev-pipeline.git
cd claude-dev-pipeline
```

Abra o projeto no Claude Code — os 4 subagentes e o comando `/ship` já ficam disponíveis.

---

## Uso

Abra o Claude Code e rode:

```
/ship adicionar rate limiting no endpoint de login, máx 5 tentativas/min por IP, retornar 429 ao estourar o limite
```

Outros exemplos:

```
/ship construir uma página de configurações do usuário com preferências de notificação por email
/ship refatorar o módulo de pagamento para suportar múltiplas moedas
```

O comando dispara os 4 agentes em ordem. Se algo der errado em qualquer estágio, o pipeline para e te diz o que aconteceu.

### Rodando durante a noite
1. Crie uma branch nova pra feature.
2. Rode `/ship` com seu pedido.
3. Feche o notebook.
4. De manhã: leia `.pipeline/review.md`. Se o veredito for **SHIP**, revise o código e faça o merge. Se for **NEEDS WORK** ou **BLOCK**, leia o feedback e decida o próximo passo.

---

## Os 4 agentes

| Agente | Modelo | Papel |
|--------|--------|-------|
| **Planner** (`planner.md`) | Opus | Transforma o pedido vago em uma spec concreta. Não escreve código. |
| **Coder** (`coder.md`) | Sonnet | Implementa exatamente o que a spec diz. Não planeja, não revisa. |
| **Tester** (`tester.md`) | Sonnet | Escreve e roda testes. Se falha, para — não conserta o código. |
| **Reviewer** (`reviewer.md`) | Opus | Veredito final (SHIP / NEEDS WORK / BLOCK). **Somente leitura.** |

### Por que um pipeline ganha de um agente fazendo tudo
Um agente só, tentando planejar + programar + testar + revisar, enche a janela de contexto com tudo de
uma vez e a qualidade cai. Quatro especialistas mantêm contextos limpos e enxutos — cada um faz seu
trabalho melhor porque não está distraído com os outros três.

A passagem de bastão acontece via **arquivos de handoff** na pasta `.pipeline/`:
`spec.md` → `changes.md` → `test-results.md` → `review.md`. Nenhum agente precisa saber o que os
outros pensam; ele só lê o arquivo que o anterior deixou.

### Por que o Reviewer é somente leitura
Um modelo que pode consertar o que ele mesmo julga produz revisões enviesadas — ele tende a aprovar o
que poderia simplesmente corrigir. Sem permissão de editar, ele não tem escolha a não ser ser honesto.

---

## Modelo de custo

| Agente | Modelo | Por quê |
|--------|--------|---------|
| Planner | Opus | Roda 1x por feature. A qualidade da spec define tudo lá na frente. |
| Coder | Sonnet | Gera a maior parte dos tokens. Implementar contra spec clara não precisa de Opus. |
| Tester | Sonnet | Trabalho delimitado; o Sonnet dá conta bem. |
| Reviewer | Opus | Roda 1x por feature. Último portão de qualidade. |

Resultado: ~70% do gasto vai pro Sonnet (barato) e ~30% pro Opus (caro).

---

## Dicas

- **Pedidos claros rendem mais.** "máx 5 tentativas/min por IP, retornar 429" > "adicione rate limiting em algum lugar".
- **Comece com features pequenas** (um endpoint, uma página) até confiar no pipeline.
- **Leia os arquivos de `.pipeline/`** mesmo quando o veredito for SHIP — você aprende como cada agente pensa.
- **Limpe a `.pipeline/` entre features** pra os agentes não lerem arquivos velhos: `rm -f .pipeline/*.md`.
- **Idioma:** as definições dos agentes ficam em inglês (mais robusto e os literais precisam ser em inglês de qualquer forma). Você fala com o `/ship` em português normalmente. Se quiser comentários/commits em PT-BR, adicione a linha `Write all code comments, commit messages, and the .pipeline/*.md files in Brazilian Portuguese.` no final de cada arquivo de agente.
- **Features em paralelo:** use um `git worktree` por feature pra os agentes não editarem os mesmos arquivos.

---

## Estrutura

```
.
├── .claude/
│   ├── agents/
│   │   ├── planner.md
│   │   ├── coder.md
│   │   ├── tester.md
│   │   └── reviewer.md
│   └── commands/
│       └── ship.md
├── .pipeline/        # pasta de handoff (arquivos gerados são ignorados pelo git)
│   └── .gitkeep
├── .gitignore
└── README.md
```
