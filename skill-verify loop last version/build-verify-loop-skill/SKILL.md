---
name: build-verify-loop-skill
description: "Constrói e edita projetos web (Next.js/React/Vite) com auto-correção em loop. Depois de CADA alteração de código, corre verificação real (build, typecheck, lint) e entra em loop a corrigir até ficar limpo antes de continuar. Usa sempre esta skill quando o utilizador estiver a construir, editar, refatorar ou debugar um website, frontend, componente, página ou app web, mesmo que não peça explicitamente \"verifica\" ou \"loop\". Trigger em qualquer trabalho de construção web onde possam aparecer erros de build, TypeScript ou lint."
---

# Build-Verify Loop

Construir código sem o verificar contra execução real produz falsa confiança.
Esta skill faz o Claude trabalhar em ciclo: alterar → verificar → corrigir o que
falhou → repetir → só depois continuar.

## Princípio central

O check tem de bater contra execução real, nunca contra o juízo do próprio
modelo. "Acho que compila" não conta. Só conta o output verdadeiro do comando.

## O ciclo (a seguir em cada tarefa de construção)

1. Faz a alteração mais pequena que faz sentido (um componente, uma página, uma
   feature).
2. Corre o comando de verificação (ver "Comandos" abaixo). Lê o **output real**.
3. Se houver erros:
   - Lê a mensagem de erro toda, identifica a causa raiz, não o sintoma.
   - Corrige.
   - Volta ao passo 2. **Não avances com erros por resolver.**
4. Quando a verificação passa limpa, aí sim continua para a próxima tarefa.
5. Mostra ao utilizador, de forma curta, o que mudou e que o check passou.

## Exemplo de um loop

```text
1. Altero: adiciono prop `total` ao componente <Resumo>.
2. Corro: npx tsc --noEmit
   Output: src/App.tsx(42): error TS2741: Property 'total' is missing
   in type '{}' but required in type 'ResumoProps'.
3. Causa raiz: <Resumo /> é usado em App.tsx sem a prop nova.
   Corrijo: passo total={res.total} no local de uso.
4. Corro outra vez: npx tsc --noEmit → limpo (exit 0).
5. Sigo para lint e build. Só depois avanço para a próxima tarefa.
```

Nota o que NÃO se fez: tornar a prop opcional (`total?:`) só para calar o
erro. Isso mudava o contrato do componente para esconder o sintoma.

## Comandos de verificação (Next.js / React / Vite)

Corre por esta ordem, do mais rápido ao mais lento:

```bash
# 1. Tipos (rápido, apanha a maioria)
npx tsc --noEmit

# 2. Lint
npm run lint

# 3. Build (a verdade final)
npm run build
```

Se o projeto tiver testes, corre-os também:

```bash
npm test
```

Adapta os comandos ao gestor de pacotes do projeto (pnpm, yarn, bun) lendo o
`package.json` antes.

Duas armadilhas a evitar:

- **Monorepos/workspaces:** o build na raiz pode não cobrir o package que
  alteraste. Verifica o package afetado (ex.: `pnpm --filter <pkg> build`),
  não apenas a raiz.
- **Encadeamento de shell:** não encadeies checks com `&&` num único comando —
  um passo intermédio com exit code diferente de 0 (ex.: `grep -c` a devolver
  0) corta a cadeia e mascara o resultado. Corre cada verificação num comando
  separado e lê o exit code de cada uma.

## Guardrails (obrigatórios)

- **Cap de iterações:** se o mesmo erro persistir após 5 tentativas, para e pede
  ajuda ao utilizador. Não entres em loop infinito. "Mesmo erro" = mesmo código
  de erro (ex.: TS2345) ou mesma regra de lint no mesmo ficheiro; mudar a
  mensagem sem mudar a causa também conta.
- **Não desligar o check:** é proibido fazer o build "passar" desativando regras
  de lint, metendo `// @ts-ignore`, `any` a esmo, ou apagando testes. Isso é
  batota e mascara o erro.
- **Sem supressão silenciosa:** se tiveres mesmo de suprimir algo, di-lo ao
  utilizador de forma explícita e explica porquê.
- **Progresso visível:** a cada loop, diz em uma linha o que estás a corrigir,
  para o utilizador poder parar se for por mau caminho.

## O que esta skill NÃO resolve

Verificação automática só cobre o que é binário: compila ou não, tipos batem ou
não, lint limpo ou não. **Não** cobre julgamento subjetivo: se o design está
bonito, se o UX faz sentido, se o texto soa bem. Para isso, diz ao utilizador
para ver com os próprios olhos. Não marques como "validado" o que só um humano
pode julgar.

## Memória de erros (estilo CLAUDE.md)

Quando o utilizador corrige algo teu, ou quando um erro se repete, escreve a
regra no `CLAUDE.md` do projeto para não voltar. Exemplo de regra fixa de
segurança a aplicar sempre em projetos com Supabase:

> RLS tem de estar ativado em todas as tabelas com dados. Nenhuma policy
> `USING(true)` em produção.

## Verificação no browser (opcional, mais forte)

Para mudanças de UI, depois do build passar, abre o site e confirma visualmente
que a página carrega e não parte. Em Next.js local: `npm run dev` e verifica a
rota afetada. Erros de runtime (ecrã branco, hydration error) muitas vezes não
aparecem no build, só no browser.
