# Impacto no gerenciador web — correções dos questionários

**Data:** 2026-10-23
**Origem:** correções de [REVISAO-QUESTIONARIOS.md](REVISAO-QUESTIONARIOS.md)
**Branches:** `fix/assessments-protocol-texts` (app) · `fix/berg-classification-labels` (`../stf-api`)
**Repo afetado:** `../stf-gerenciador-web` (nenhuma alteração feita lá ainda)

## Resumo

| Alteração | Afeta o gerenciador? | Precisa mudar código lá? |
|-----------|----------------------|--------------------------|
| Berg — rótulos da classificação (API) | **Sim** — aparece automaticamente | Não (recomendado alinhar a ajuda) |
| Berg — interpretação no tutorial (app) | **Sim** — o texto de ajuda do gerenciador ficou divergente | **Sim** |
| Berg — instruções dos itens 3, 5, 8, 10, 13 (app) | **Sim** — rótulos duplicados no gerenciador | **Sim** (paridade) |
| MEEM — Registro, Atenção, L5 (app) | **Sim** — rótulos duplicados no gerenciador | **Sim** (paridade) |
| Tinetti — item 14 (app) | **Sim** — rótulos duplicados no gerenciador | **Sim** (paridade) |
| Berg — legendas 0–4 por item (app) | Não — gerenciador mostra só o número da nota | Não |
| Katz — descrições das opções (app) | Não — gerenciador mostra só "Independente/Assistência/Dependente" | Não |
| TUG — texto do 2º ensaio (app) | Não — gerenciador usa texto próprio dos ensaios | Não |
| `versionTag` Berg → `berg-cutoff-2026-10` (API) | Não — gerenciador não exibe `versionTag` | Não |

---

## 1. Rótulos de classificação do Berg (vêm da API)

`../stf-api/src/scoring-rules/index.ts` — `BERG_CLASSIFICATION`:

| Código (inalterado) | Antes | Depois |
|---------------------|-------|--------|
| `BERG_SEVERE` | Risco gravíssimo de quedas (0–20) | Prejuízo do equilíbrio (0–20) |
| `BERG_MODERATE` | Risco moderado a alto de quedas (21–40) | Equilíbrio aceitável (21–40) |
| `BERG_LOW` | Baixo risco de quedas (41–56) | Bom equilíbrio (41–56) |

- O gerenciador exibe o `classificationLabel` recebido da API → avaliações **novas** já aparecem com o texto novo, sem mudança de código.
- Avaliações finalizadas **antes** da mudança mantêm o rótulo antigo (gravado no `AssessmentResult`). Listas e históricos podem mostrar os dois textos lado a lado.
- **Cor do badge:** `src/features/assessments/classificationTone.ts` resolve a cor pelo **código** (`CODE_TONE`), e os códigos não mudaram → cores continuam corretas.
  - O fallback `toneFromLabel` (usado só quando não há código) procura `"gravíssimo"` / `"baixo risco"` — não reconhece os novos textos. Na prática não deve disparar, já que a API sempre envia o código.

## 2. Ajuda do instrumento Berg — precisa atualizar

`src/features/assessments/instrumentHelpContent.ts` (linhas ~69–73, usado em `TestDoubtsPage`):

```ts
{ range: '0–20',  description: 'Risco gravíssimo de quedas.',      tone: 'risk' },
{ range: '21–40', description: 'Risco moderado a alto de quedas.', tone: 'warning' },
{ range: '41–56', description: 'Baixo risco de quedas.',           tone: 'good' },
```

Trocar para (conforme `docs/clinical-protocols/instruments/berg/assess.md` §4):

```ts
{ range: '0–20',  description: 'Prejuízo do equilíbrio.', tone: 'risk' },
{ range: '21–40', description: 'Equilíbrio aceitável.',   tone: 'warning' },
{ range: '41–56', description: 'Bom equilíbrio.',         tone: 'good' },
```

Opcional: adicionar a observação da doc — "valores abaixo de 45 são usados com frequência como alerta para maior risco de quedas, mas o ponto de corte pode variar".

## 3. Rótulos dos itens — paridade com o app

`src/features/assessments/assessmentItemLabels.ts` declara "paridade com o app mobile". Estes itens ficaram desatualizados:

| Linha | Item | Novo texto no app (`frontend/src/features/assessments/questionnaires/`) |
|-------|------|-------------------------------------------------------------------------|
| 16 | `berg_3` | Título: **Sentado sem apoio nas costas** · Pergunta: "Com os pés apoiados no chão ou num banquinho, fique sentado sem apoiar as costas, com os braços cruzados, por 2 minutos." |
| 18 | `berg_5` | "Arrume as cadeiras perpendicularmente ou uma de frente para a outra para uma transferência em pivô. Peça ao paciente para transferir-se de uma cadeira com apoio de braço para uma sem apoio de braço, e vice-versa. …" |
| 21 | `berg_8` | "Levante o braço a 90°. Estique os dedos e tente alcançar à frente o mais longe possível. …" |
| 10 | `berg_10` | "Vire-se para olhar diretamente atrás de você por cima do ombro esquerdo, sem tirar os pés do chão. Faça o mesmo por cima do ombro direito. …" |
| 13 | `berg_13` | "(Demonstre para o paciente.) Coloque um pé diretamente à frente do outro, na mesma linha; …" |
| 47 | `meem_registro` | "Mencione as palavras vaso, carro e tijolo, levando 1 segundo para cada uma. Peça para repetir. 1 ponto por palavra correta." |
| 29 | `meem_atencao` | "Sete seriado (100−7=93−7=86−7=79−7=72−7=65), interrompendo após cinco respostas, ou soletrar MUNDO de trás para frente. 1 ponto por resposta correta (máx. 5)." |
| 35 | `meem_l5` | "Peça para escrever uma frase de sua própria autoria, com sujeito e objeto e que faça sentido (ignore erros de ortografia)." |
| 53 | `tinetti_14` | "caminhada em linha reta (~3 m de comprimento por 30 cm de largura)." |

Textos completos: copiar de `berg.ts`, `meem.ts` e `tinetti.ts` (sem o prefixo "Instruções: " / "Observação: ", como já é feito lá).

> O gerenciador corta a pergunta em **72 caracteres** (`QUESTION_PREVIEW_MAX`, `truncateQuestion`). Os textos novos do Berg 5, 8, 10 e 13 são longos — só o início vai aparecer, o que é aceitável para pré-visualização.

## 4. Mocks (baixa prioridade)

`src/mocks/mockStore.ts` usa rótulos de classificação que já não batiam com a API antes desta mudança (ex.: "Risco moderado de queda", "Dependência leve"). Só afeta o modo `VITE_USE_MOCK_API=true`; alinhar se quiser que o mock reflita os rótulos reais do Berg.

## Ordem sugerida

1. Merge da branch da API (`fix/berg-classification-labels`) — gerenciador passa a exibir os rótulos novos.
2. No gerenciador: atualizar `instrumentHelpContent.ts` (§2) e `assessmentItemLabels.ts` (§3) na mesma entrega, para não ficar texto divergente entre ajuda e resultado.
3. Mocks (§4), se desejado.
