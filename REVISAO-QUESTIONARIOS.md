# Revisão — questionários do app × protocolos clínicos

**Data:** 2026-10-23
**Escopo:** perguntas, instruções, opções de resposta e textos do tutorial de cada teste no app mobile, comparados com `docs/clinical-protocols/instruments/*/assess.md` (fonte oficial).
**Status:** revisão apenas — nenhum código foi alterado.

## Resumo

| Teste | Situação | Arquivo principal |
|-------|----------|-------------------|
| Tinetti | ✅ De acordo | `frontend/src/features/assessments/questionnaires/tinetti.ts` |
| TUG | ✅ De acordo (2 ressalvas) | `frontend/src/features/assessments/tug/constants.ts` |
| Katz | ⚠️ 2 diferenças de sentido | `frontend/src/features/assessments/questionnaires/katz.ts` |
| MEEM | ⚠️ Estrutura certa, fluxo incompleto | `frontend/src/features/assessments/questionnaires/meem.ts` |
| Berg | ❌ Precisa corrigir | `frontend/src/features/assessments/questionnaires/berg.ts` |

Prioridade de correção: **Berg (legendas por item)** e **Katz (itens 3 e 6)** — podem alterar a pontuação marcada pelo avaliador. Os demais pontos são de completude.

---

## ✅ Tinetti — de acordo

- 16 itens, faixas por item corretas: equilíbrio 16 + marcha 12 = **28**.
- Rótulos de cada pontuação idênticos ao `assess.md`.
- Item 11 coletado em 4 partes (comprimento/altura de cada perna, até 4 pontos).
- Interpretação do tutorial: < 19 / 19–24 / 25–28 — igual à doc.
- Diferença mínima: item 14 omite a largura da faixa de marcha ("~3 m **por 30 cm de largura**").

## ✅ TUG — de acordo

- Procedimento (cadeira com apoio, 3 m, giro, retorno), tentativa prática, 3 ensaios, média aritmética e cortes (< 10 / 10–13,4 / ≥ 13,5 s) conferem.
- O tempo é gravado com precisão de milissegundos, então o corte 13,4 × 13,5 é respeitado.

Ressalvas:

1. **Dispositivo auxiliar não é coletado.** O `assess.md` §5 pede seleção de "Dispositivo Auxiliar usado (Sim/Não e qual)" (o `tug.md` trata como opcional).
2. **Cronômetro exibe só segundos inteiros** (`formatStopwatchMs`): 13,9 s aparece como `00:00:13`. O valor salvo está correto, mas o avaliador não vê os décimos.
3. Texto do 2º ensaio diz "registre o tempo total do ensaio após a tentativa prática" — a tentativa prática acontece antes do 1º ensaio.

## ⚠️ Katz — duas diferenças de sentido

| Item | Doc (`katz/assess.md`) | App | Impacto |
|------|------------------------|-----|---------|
| 6 — Alimentação, **Dependente** | "Recebe ajuda para alimentar-se, ou é alimentado parcial ou completamente **pelo uso de cateteres ou fluídos intravenosos**" | "Recebe ajuda para alimentar-se ou é alimentado **por outra pessoa**" | Muda o critério |
| 3 — Vaso sanitário, **Independente** | Inclui: "pode usar objetos de apoio como bengala/andador/cadeira de rodas; **pode usar comadre/urinol à noite, esvaziando-o de manhã**" | Omite a observação | A opção Assistência do app cita "usar comadre/urinol" → risco de classificar errado quem é independente |

Cortes menores (sem mudança de sentido relevante):

- Item 2, Assistência: doc "**Pega as roupas e** veste-se sem ajuda, exceto para amarrar os sapatos".
- Item 2, Dependente: doc "permanece **parcial ou completamente** sem roupa".
- Regra de preenchimento (registrar se a informação veio do paciente ou do acompanhante) não aparece — a doc trata como opcional.

O tutorial (Independente / Assistência / Dependente e estrato 0–6 pela contagem de Dependentes) está de acordo.

## ⚠️ MEEM — estrutura certa, fluxo incompleto

De acordo: 19 blocos com faixas corretas (orientação 10 + registro 3 + atenção 5 + evocação 3 + linguagem 9 = **30**), palavras **vaso, carro, tijolo**, comandos de linguagem e pontos de corte Brucki (20 / 25 / 26,5 / 28 / 29) no tutorial.

Pendências:

1. ~~**Escolaridade sem confirmação.**~~ **Não é pendência** (confirmado com o usuário em 2026-10-23): a escolaridade é obrigatória no cadastro do paciente (`frontend/src/features/patients/schemas.ts` — `schoolingBand` exigido) e essa é a forma de confirmação adotada.
2. **L6 — cópia do desenho sem a figura.** A instrução diz "Copie o desenho", mas o app não mostra os pentágonos. Aceitável se a aplicação for em papel; senão, falta a imagem.
3. **Atenção e cálculo:** a doc recomenda registrar qual tarefa foi usada (sete seriado ou MUNDO) — o app só coleta a pontuação.
4. Textos resumidos:
   - Registro: falta "levando **1 segundo para cada** palavra".
   - Atenção: falta "interrompa após cinco respostas".
   - L5 — escrita: falta "frase **de sua própria autoria**" e "que **faça sentido**".

## ❌ Berg — precisa corrigir

### 1. Legenda genérica em todos os itens (mais grave)

Os 14 itens usam a mesma legenda `BERG_GENERAL_SCORE_LABELS` (`frontend/src/features/assessments/score-labels.ts`):

| Nota | Legenda do app (igual em todos os itens) |
|------|------------------------------------------|
| 4 | Execução independente e segura. |
| 3 | Completa com uso das mãos ou supervisão leve. |
| 2 | Completa com dificuldade, supervisão ou várias tentativas. |
| 1 | Executa com ajuda mínima ou de forma muito limitada. |
| 0 | Incapaz de completar a tarefa ou necessita ajuda máxima. |

No protocolo (Miyamoto et al., 2004) **cada item tem critérios próprios**, muitos com medidas objetivas que a legenda genérica não contém. Exemplos:

| Item | Critérios do `assess.md` |
|------|--------------------------|
| 2 — Em pé sem apoio | 4 = 2 min com segurança · 3 = 2 min com supervisão · 2 = 30 s sem apoio · 1 = várias tentativas para 30 s · 0 = incapaz de 30 s |
| 6 — Olhos fechados | 4 = 10 s com segurança · 3 = 10 s com supervisão · 2 = 3 s · 1 = < 3 s de olhos fechados, mas em pé · 0 = precisa de ajuda para não cair |
| 8 — Alcançar à frente | 4 = **> 25 cm** · 3 = **> 12,5 cm** · 2 = **> 5 cm** · 1 = com supervisão · 0 = perde o equilíbrio |
| 11 — Girar 360° | 4 = 360° para os dois lados em **≤ 4 s** · 3 = só um lado em ≤ 4 s · 2 = lentamente · 1 = supervisão próxima · 0 = ajuda |
| 12 — Pés no degrau | 4 = **8 toques em 20 s** · 3 = 8 toques em > 20 s · 2 = 4 toques sem ajuda · 1 = > 2 toques com ajuda mínima · 0 = incapaz |
| 14 — Sobre uma perna | 4 = **> 10 s** · 3 = **5–10 s** · 2 = **≥ 3 s** · 1 = < 3 s, mas em pé · 0 = incapaz |

Com a legenda genérica, a nota "3" do item 6 (supervisão) ou do item 8 (> 12,5 cm) não corresponde ao texto exibido ("uso das mãos"). **Correção sugerida:** legenda por item copiada do `assess.md` §3, no mesmo formato já usado no Tinetti (`TINETTI_ITEM_SCORE_LABELS`), sem alterar a faixa 0–4 nem a pontuação.

### 2. Instruções resumidas demais

| Item | O que falta em relação à doc |
|------|------------------------------|
| 3 — Sentado sem apoio | Título omite "com os pés apoiados no chão ou num banquinho" |
| 5 — Transferências | Montagem das cadeiras (perpendiculares ou frente a frente, uma com e outra sem apoio de braço; ou cama e cadeira) |
| 8 — Alcançar à frente | Posição da régua, dedos sem tocar na régua, usar os dois braços quando possível |
| 10 — Olhar para trás | Examinador pode posicionar um objeto atrás para estimular o movimento |
| 13 — Um pé à frente | "**Demonstre** para o paciente" e "diretamente à frente, na mesma linha; se não conseguir, um pouco à frente e levemente para o lado" |

### 3. Interpretação no tutorial diferente da doc

| Faixa | App (`instruments.ts`, tutorial Berg) | Doc (`berg/assess.md` §4) |
|-------|---------------------------------------|---------------------------|
| 0–20 | Risco gravíssimo, possível necessidade de cadeira de rodas | Prejuízo do equilíbrio |
| 21–40 | Risco moderado a alto, auxílio para marcha (andador ou bengala) | Equilíbrio aceitável |
| 41–56 | Baixo risco, independência para locomoção | Bom equilíbrio |

A doc também alerta que o corte de risco de quedas varia (< 45 é o mais usado) e não menciona cadeira de rodas ou andador. O tutorial ainda chama a escala de "padrão-ouro", termo que não está na doc.

---

## Próximos passos sugeridos

1. Berg: legendas por item + instruções completas + interpretação do tutorial conforme a doc.
2. Katz: corrigir textos dos itens 3 (Independente) e 6 (Dependente).
3. MEEM: decidir sobre a figura do L6 e o registro da tarefa de atenção (escolaridade já confirmada no cadastro).
4. TUG: decidir sobre o campo de dispositivo auxiliar e a exibição de décimos no cronômetro.

As correções 1 e 2 são apenas de texto — não mudam pontuação, payload nem cálculo no servidor.

---

## Correções aplicadas (2026-10-23)

Branches: `fix/assessments-protocol-texts` (app) e `fix/berg-classification-labels` (`../stf-api`).

- **Berg:** legendas por item (`BERG_ITEM_SCORE_LABELS`), instruções completas (itens 3, 5, 8, 10, 13), tutorial e interpretação conforme `assess.md` §4. API: rótulos de `BERG_CLASSIFICATION` corrigidos, `versionTag` → `berg-cutoff-2026-10` (códigos `BERG_*` mantidos).
- **Katz:** itens 2, 3 e 6 conforme a doc.
- **MEEM:** textos de Registro, Atenção e L5 completados.
- **TUG:** texto do 2º ensaio corrigido.
- **Tinetti:** item 14 com "30 cm de largura".

Ainda em aberto: MEEM L6 (figura) e tarefa usada na atenção; TUG dispositivo auxiliar e décimos no cronômetro; textos do Berg no `stf-gerenciador-web`.
