# Project Forge

Uma skill para o [OpenCode](https://opencode.ai) que transforma uma ideia bruta em um projeto validado — com análise, perguntas, **6 rodadas de revisão crítica + re-análise**, opiniões honestas, rascunho para testar e um loop de aprovação que só termina quando você diz "pronto".

## O que ela faz

1. **Classifica** o projeto: técnico (código), geral (plano/documento/negócio) ou híbrido.
2. **Pergunta** o que falta (objetivo, público, restrições, critérios de sucesso).
3. **Revisa 6 vezes** com lentes diferentes: clareza/escopo, viabilidade, requisitos faltantes, riscos, estrutura/decisões, custo/prazo/complexidade.
4. **Re-analisa** o documento inteiro de novo, caçando contradições e requisitos órfãos.
5. **Dá opinião honesta**: fazer, fazer menor ou não fazer — com riscos e alternativa mais barata.
6. **Entrega o rascunho** (`SPEC.md`) e, após aprovação, gera `codigo/` ou `plano/` executável.
7. **Repete o loop**: se você aprovar, ela continua melhorando; se reprovar, pergunta o motivo, registra e refaz as revisões.
8. **Entrega o pacote final** com `RESUMO.md`, como testar e riscos restantes.

Tudo fica em arquivos no seu projeto: `ANALISE.md`, `SPEC.md`, `REVISOES.md`, `OPINIOES.md`, `codigo/` ou `plano/` e `RESUMO.md`.

## Estrutura

```
project-forge/
├── .opencode/
│   └── skills/
│       ├── index.json              # catálogo HTTP (opcional)
│       └── project-forge/
│           ├── SKILL.md            # fluxo principal
│           └── references/
│               ├── review-lenses.md
│               ├── spec-template.md
│               └── question-bank.md
├── LICENSE
└── README.md
```

## Instalação

### Opção 1 — copiar para as skills globais (recomendado para usar já)

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.config\opencode\skills" | Out-Null
Copy-Item -Recurse -Force ".\.opencode\skills\project-forge" "$env:USERPROFILE\.config\opencode\skills\project-forge"
```

Depois entre em qualquer projeto e use `@project-forge` ou simplesmente diga que quer criar/planejar um projeto. A skill é descoberta automaticamente em `~/.config/opencode/skills`.

### Opção 2 — apontar o repo no `opencode.json` global

Edite `~/.config/opencode/opencode.json` (ou `.opencode/opencode.json` do projeto):

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "skills": ["./project-forge/.opencode/skills"]
}
```

Use um caminho absoluto se o OpenCode não estiver rodando dentro deste diretório.

### Opção 3 — catálogo HTTP (para outras pessoas consumirem)

No `opencode.json` de quem quiser usar:

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "skills": ["https://raw.githubusercontent.com/lczz1n/project-forge/main/.opencode/skills/"]
}
```

A URL termina em `.opencode/skills/` porque é lá que está o `index.json`. Substitua `lczz1n` pelo seu usuário do GitHub. **Importante:** increment o campo `version` do `index.json` sempre que alterar os arquivos, senão o cache não atualiza.

## Como usar

Abra o OpenCode num diretório de trabalho e fale naturalmente:

> quero criar um projeto para controlar minha IPTV box, quero que ele analise, pergunte e me entregue um rascunho

Ou invoque direto:

```
@project-forge quero criar um gerador de releases
```

A skill vai usar a ferramenta de perguntas para cada decisão. Responda, aprove ou reprove — ela cuida do resto.

## Publicando no GitHub

```powershell
git init
git add .
git commit -m "feat: project-forge skill"
gh repo create project-forge --public --source=. --remote=origin --push
```

Se já tiver o repo criado, troque o último comando por:

```powershell
git remote add origin https://github.com/lczz1n/project-forge.git
git push -u origin main
```

## Personalizando

- **Número de revisões:** edite a Fase 3 no `SKILL.md` (padrão: 6 + re-análise).
- **Lentes:** adicione ou troque lentes em `references/review-lenses.md`.
- **Perguntas:** ajuste `references/question-bank.md`.
- **Modelo da spec:** ajuste `references/spec-template.md`.

As alterações no OpenCode são aplicadas ao salvar; use `/reload` se precisar forçar.

## Licença

MIT — veja [LICENSE](LICENSE).
