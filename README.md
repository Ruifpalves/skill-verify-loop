[README.md](https://github.com/user-attachments/files/29604942/README.md)
# skill-verify-loop

Uma **Claude Agent Skill** que obriga o Claude a construir e editar projetos web
em ciclo fechado: alterar → verificar contra execução real → corrigir → repetir
→ só depois avançar. Nada de "acho que compila". Só conta o output verdadeiro dos
comandos (`tsc`, `lint`, `build`).

A skill em si vive em [`build-verify-loop-skill/SKILL.md`](build-verify-loop-skill/SKILL.md).

## O problema que resolve

Um modelo de linguagem tende a declarar código como "pronto" sem o correr. Isso
produz falsa confiança: erros de tipos, de lint e de build passam despercebidos
até rebentarem mais à frente. Esta skill fecha essa lacuna, forçando verificação
real depois de cada alteração.

## O ciclo

1. Faz a alteração mais pequena que faz sentido.
2. Corre a verificação e lê o output real.
3. Se houver erros, corrige a causa raiz e volta ao passo 2.
4. Só continua quando o check passa limpo.
5. Reporta em curto o que mudou e que passou.

## Comandos de verificação

Por ordem, do mais rápido ao mais lento:

```bash
npx tsc --noEmit   # tipos
npm run lint       # lint
npm run build      # a verdade final
npm test           # se existirem testes
```

Adaptáveis ao gestor de pacotes do projeto (pnpm, yarn, bun).

## Guardrails

- **Cap de 5 iterações** no mesmo erro antes de pedir ajuda.
- **Proibido** fazer o build passar com `// @ts-ignore`, `any` a esmo, regras de
  lint desligadas ou testes apagados.
- Qualquer supressão necessária é dita ao utilizador de forma explícita.
- Progresso visível a cada loop, para o utilizador poder parar a tempo.

## O que NÃO faz

Cobre só o que é binário (compila / tipos / lint / testes). Não julga design, UX
nem qualidade de texto. Isso continua a precisar de olhos humanos.

## Como instalar

Esta skill é uma pasta com um `SKILL.md`. Para a usar, coloca a pasta
`build-verify-loop-skill/` no diretório de skills do teu cliente Claude.

No Claude Code, o local habitual é:

```bash
# global (todos os projetos)
git clone https://github.com/Ruifpalves/skill-verify-loop.git
cp -r skill-verify-loop/build-verify-loop-skill ~/.claude/skills/

# ou só neste projeto
cp -r skill-verify-loop/build-verify-loop-skill .claude/skills/
```

Confirma o caminho exato e o método de carregamento na documentação atual das
Agent Skills em https://docs.claude.com.

## Licença

MIT. Ver [`LICENSE`](LICENSE).
