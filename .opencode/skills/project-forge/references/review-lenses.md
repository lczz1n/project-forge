# Lentes de revisão

Use **uma lente por rodada**, nesta ordem obrigatória na primeira passagem (R1–R6). Depois da R6, faça a re-análise (RA). Nas iterações seguintes, continue R7, R8, ... rotacionando as lentes e sempre terminando com RA.

## Formato do registro em REVISOES.md

```markdown
## Rn — Nome da lente
- Achado: ...
- Severidade: bloqueante | alta | média | baixa
- Evidência: seção/linha do rascunho
- Mudança aplicada: ... (ou "nenhuma — justificativa: ...")
```

---

## R1 — Clareza e escopo

- Dá para explicar o projeto em uma frase?
- O que está **fora** do escopo está dito explicitamente?
- Existem termos vagos ("rápido", "bonito", "melhor", "simples") sem definição mensurável?
- O nome do projeto e os termos são consistentes?

## R2 — Viabilidade

- É possível com o tempo, dinheiro e ferramentas disponíveis?
- Qual é a menor versão que entrega valor real (MVP)?
- O que depende de terceiros, API, permissão ou aprovação externa?
- Qual premissa, se falsa, derruba o projeto?

## R3 — Requisitos faltantes

- O que o usuário não perguntou mas vai precisar?
- Entradas, saídas, estados de erro, limites, permissões, dados, backup?
- Os critérios de sucesso são mensuráveis ou são opinião?
- Como se mede "pronto"?

## R4 — Riscos e modos de falha

- O que pode dar errado? Qual é o plano B?
- Segurança/privacidade (técnico) ou reputação/legal (geral)?
- Existe ponto de irreversibilidade? Como mitigar?
- O que acontece se o usuário abandonar no meio?

## R5 — Estrutura e decisões

- **Técnico:** stack, fronteiras, estrutura de pastas, contratos, persistência, testes, deploy.
- **Geral:** etapas, responsáveis, recursos, cronograma, entregáveis, comunicação.
- Cada decisão importante registra alternativa considerada e motivo?
- A estrutura comporta o crescimento previsto sem reescrita?

## R6 — Custo, prazo e complexidade

- Quanto custa a versão completa (tempo, dinheiro, atenção)?
- O que dá para cortar sem perder o objetivo?
- Se isso falhar completamente, ainda valeu ter começado?
- Existe uma alternativa 10x mais barata que resolve 80% do problema?

## RA — Re-análise final

Releia o documento **inteiro** e marque:

- [ ] Contradições entre seções
- [ ] Requisitos que não viraram tarefa/arquivo
- [ ] Tarefas que não vêm de nenhum requisito
- [ ] Nomes, versões ou números inconsistentes
- [ ] Alinhamento com as respostas reais do usuário
- [ ] Critérios de sucesso ainda mensuráveis

Se algo aparecer, corrija e registre. Se nada aparecer, registre "nenhuma mudança" com a justificativa da checagem.

---

## Lentes extras para iterações de código/plano (R7+)

- **Executabilidade:** os comandos/passos funcionam do zero numa máquina limpa?
- **Testabilidade:** existe um teste simples que prova que está funcionando?
- **Manutenibilidade:** outra pessoa conseguiria editar isso amanhã?
- **Degenerescência:** o que foi "melhorado" e acabou aumentando a complexidade sem ganho?
