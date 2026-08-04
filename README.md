# GHL — Ciclo de Recompra (reciclagem de lead vendido)

Sistema de 2 workflows. Quando o lead é marcado como vendido, o card vai para
`Vendido` e fica lá (métrica preservada). Quando o cliente manda mensagem
depois, o card volta sozinho para o topo do funil como oportunidade nova.

Testado e validado. Replicável em qualquer sub-conta.

---

## 1. Pré-requisitos

### 1.1 Etapas do pipeline

Em `Settings > Opportunities & Pipelines`, o funil precisa ter, **nesta ordem**:

| # | Etapa |
|---|-------|
| 1 | Nova Oportunidade |
| 2 | Preço Enviado |
| 3 | Vendido |

A ordem importa: `Nova Oportunidade` tem que vir **antes** de `Vendido`.
Se estiver invertido, o workflow `#03` falha em silêncio.

### 1.2 Tags

Criar em `Settings > Tags` (ou deixar criar na hora):

| Tag | Papel | Vida |
|-----|-------|------|
| `#01 - novo leads` | etapa — lead novo | temporária |
| `#02 - preço enviado` | etapa — preço enviado | temporária |
| `#03 - vendido` | **gatilho** da venda | removida após 24h |
| `nova demanda` | etapa | temporária |
| `cc` | cliente comprou — histórico | **permanente** |
| `ev` | flag: está em Vendido agora | removida na recompra |

`cc` e `ev` nunca podem entrar em nenhuma ação `Remove Tag` fora das descritas
aqui. `cc` é o histórico de venda; `ev` é o espelho da etapa `Vendido`.

Motivo do `ev`: o `If/Else` do GHL nesta conta **não oferece** categoria
`Oportunidade`. Sem condição de etapa, usamos a tag como espelho da etapa.

---

## 2. Workflow `#03 - Tag de Vendido`

### 2.1 Trigger

- Tipo: `Tag De Contato` (Contact Tag)
- Condição: `Tag adicionada` `includes` `#03 - vendido`

### 2.2 Ações (em ordem)

**1. `Criar ou atualizar oportunidade`**

| Campo | Valor |
|-------|-------|
| NO PIPELINE | `Funil pipeline de Vendas` |
| NA ETAPA DO PIPELINE | `Vendido` |
| NOME DA OPORTUNIDADE | *(vazio)* |
| FONTE DA OPORTUNIDADE | *(vazio)* |
| VALOR DA OPORTUNIDADE | *(vazio)* |
| STATUS | `won` |
| PERMITIR MOVIDA PARA ETAPA ANTERIOR | **ON** |
| PERMITIR OPORTUNIDADES DUPLICADAS | **OFF** |

Campos vazios = não altera o dado existente. Preencher apaga nome/valor
originais da oportunidade.

**2. `Adicionar tag de contato`** → `cc`

**3. `Adicionar tag de contato`** → `ev`

(Podem ser uma ação só com as duas tags. Duas ações separadas funcionam igual.)

**4. `Wait`**

- Tipo: `Por um período de tempo determinado`
- Período: `1`
- Unidade: `days`
- Janela de avanço: OFF

**5. `Remova tag de contato`**

- REMOVER TODAS AS TAGS: OFF
- TAGS: `#01 - novo leads`, `#02 - preço enviado`, `nova demanda`, `#03 - vendido`

Remover `#03 - vendido` é obrigatório — o trigger só dispara quando a tag vai
de ausente para presente. Sem remover, a segunda venda nunca dispara.

### 2.3 Configurações

| Opção | Valor |
|-------|-------|
| Habilitar reentrada | **ON** |
| Permitir múltiplas oportunidades | OFF |
| Parar ao receber resposta | **OFF** |
| Marcar como lido(a) | OFF |
| Fuso horário | Fuso horário da conta (confirmar `America/Sao_Paulo`) |

`Parar ao receber resposta` ligado mataria o Wait de 24h na primeira mensagem
do cliente.

### 2.4 Diagrama

```
Trigger: tag "#03 - vendido" adicionada
  |
  v
Criar ou atualizar oportunidade  ->  Vendido, status won
  |
  v
Adicionar tag  ->  cc
  |
  v
Adicionar tag  ->  ev
  |
  v
Wait  ->  1 dia
  |
  v
Remove Tag  ->  #01, #02, nova demanda, #03
  |
  v
FIM
```

---

## 3. Workflow `#04 recompra`

### 3.1 Triggers

Três triggers separados — o campo de canal aceita um canal por trigger.

| # | Tipo | Filtros |
|---|------|---------|
| 1 | `Cliente Respondeu` | Canal de resposta = `Facebook Messenger` · Tem tag includes `cc` |
| 2 | `Cliente Respondeu` | Canal de resposta = `DM do Instagram` · Tem tag includes `cc` |
| 3 | `Cliente Respondeu` | Canal de resposta = `WhatsApp` · Tem tag includes `cc` |

Adicionar/remover triggers conforme os canais que a conta realmente usa
(SMS, E-mail, etc).

### 3.2 Ação 1 — `If/else`

Nome: `Condition`

Branch `Branch`, operador **AND**:

| Campo | Operador | Valor |
|-------|----------|-------|
| Tags | Inclui | `cc` |
| Tags | Inclui | `ev` |

Branch `None` (nenhuma condição atendida): **deixar vazia**.

O `cc` é redundante (os triggers já filtram), mas não atrapalha.

### 3.3 Ações dentro da Branch

**1. `Criar ou atualizar oportunidade`**

| Campo | Valor |
|-------|-------|
| NO PIPELINE | `Funil pipeline de Vendas` |
| NA ETAPA DO PIPELINE | `Nova Oportunidade` |
| NOME / FONTE / VALOR | *(vazios)* |
| STATUS | `open` |
| PERMITIR MOVIDA PARA ETAPA ANTERIOR | **ON** |
| PERMITIR OPORTUNIDADES DUPLICADAS | **OFF** |

O toggle de etapa anterior é obrigatório: `Vendido` -> `Nova Oportunidade` é
movimento para trás. Com ele OFF, o GHL recusa sem avisar.

**2. `Remova tag de contato`**

- REMOVER TODAS AS TAGS: OFF
- TAGS: `ev`

Sem isso a flag fica grudada e **toda** mensagem futura do cliente move o card.

### 3.4 Configurações

Idênticas às do `#03`:

| Opção | Valor |
|-------|-------|
| Habilitar reentrada | **ON** |
| Permitir múltiplas oportunidades | OFF |
| Parar ao receber resposta | OFF |
| Marcar como lido(a) | **OFF** |

`Marcar como lido` ligado aqui marcaria a mensagem do cliente como lida antes
de alguém ver. Manter OFF.

### 3.5 Diagrama

```
Trigger: Cliente Respondeu (Facebook / Instagram / WhatsApp)
         filtro: tem tag "cc"
  |
  v
If/Else:  Tags inclui "cc"  E  Tags inclui "ev"
  |
  +-- Branch (verdadeiro)
  |     |
  |     v
  |   Criar ou atualizar oportunidade -> Nova Oportunidade, status open
  |     |                                + toggle etapa anterior ON
  |     v
  |   Remove Tag -> ev
  |     |
  |     v
  |    FIM
  |
  +-- None (falso) -> FIM
```

---

## 4. Ciclo de vida completo

```
Vendedor adiciona tag "#03 - vendido"
   |
   v
[#03] card -> Vendido (GANHO)
      contato ganha cc + ev
   |
   | 24 horas
   v
[#03] tags de etapa removidas (#01, #02, nova demanda, #03)
      cc e ev permanecem
   |
   | cliente manda mensagem (dias, meses depois)
   v
[#04] card -> Nova Oportunidade (aberto)
      ev removida, cc permanece
   |
   v
Ciclo pronto para repetir
```

---

## 5. Teste de validação

Sempre rodar antes de entregar para o cliente.

### Preparo

1. Criar contato `TESTE recompra` com um número de WhatsApp real (o seu).
2. Criar oportunidade para ele em `Nova Oportunidade`.
3. **Encurtar o Wait do `#03`** de `1 days` para `2 minutes`. Salvar.
4. Publicar os dois workflows.

> Enquanto o Wait estiver em 2 minutos, vendas reais nessa janela terão as tags
> limpas cedo demais. Testar em horário parado e restaurar logo.

### Ciclo 1

5. Adicionar tag `#03 - vendido` no contato de teste.
6. Em ~10s conferir: card em `Vendido` com selo `GANHO`; contato tem `cc` e `ev`.
7. Após 2 min conferir: `#03 - vendido` removida; `cc` e `ev` permanecem.
8. Do celular, mandar WhatsApp para o número do negócio.
9. Conferir: card em `Nova Oportunidade`, status aberto, sem selo GANHO;
   `ev` removida; `cc` permanece.
10. **Checagem de duplicata:** somar as oportunidades das 3 colunas antes e
    depois. O total tem que ser **idêntico**. Se subiu 1, criou card novo em vez
    de mover.

### Ciclo 2

11. Repetir do passo 5 no mesmo contato. Valida `Habilitar reentrada`.

### Restaurar

12. `#03` > `Wait` > `1` `days`. **Salvar.**
13. Apagar contato e oportunidade de teste.

---

## 6. Diagnóstico

| Sintoma | Causa provável |
|---------|----------------|
| Card não sai de `Vendido` | Toggle `PERMITIR MOVIDA PARA ETAPA ANTERIOR` OFF no `#04` |
| Card não vai para `Vendido` | Etapa `Nova Oportunidade` posicionada depois de `Vendido` no funil, com toggle OFF no `#03` |
| `#04` nunca dispara | Tag `ev` não foi adicionada pelo `#03`; ou canal do trigger não bate |
| `#04` cai sempre na branch `None` | Nome das tags diferente (conferir minúsculas: `cc`, `ev`) |
| Segunda venda não dispara o `#03` | Tag `#03 - vendido` não removida; ou Wait de 24h ainda rodando; ou `Habilitar reentrada` OFF |
| Total de oportunidades sobe | `PERMITIR OPORTUNIDADES DUPLICADAS` ligado; ou status `won` impedindo a atualização — nesse caso deixar STATUS vazio no `#03` |
| Card volta sozinho sem demanda real | Cliente mandou "obrigada" após as 24h. Aumentar o Wait do `#03` |

Log detalhado ação a ação: aba `Registros de execução` do workflow.

---

## 7. Melhorias opcionais

**`#05 - Limpa flag`** — blindagem contra arrasto manual de card.

Se alguém arrastar o card para fora de `Vendido` na mão, a tag `ev` fica órfã e
a próxima mensagem do cliente move o card sem motivo.

- Trigger: `Pipeline Stage Changed`, pipeline `Funil pipeline de Vendas`
- Filtro: etapa diferente de `Vendido` (se não houver operador "diferente",
  criar um trigger por etapa)
- Ação: `Remova tag de contato` -> `ev`

Implementar só se o problema aparecer na prática.

**Receita real** — o campo `VALOR DA OPORTUNIDADE` fica vazio em todo o fluxo,
então o relatório de receita mostra R$ 0,00 mesmo com status `won`. Para ter
receita de verdade, o vendedor precisa preencher o valor no card antes de
adicionar a tag `#03 - vendido`.

**Re-tag de etapa** — se quiser que o card reciclado também carregue tag de
etapa, adicionar `Adicionar tag de contato` -> `nova demanda` no fim da Branch
do `#04`. Só fazer se o workflow `#01` **não** disparar mensagem de boas-vindas
nessa tag, senão cliente antigo recebe spam.

---

## 8. Checklist de implantação

- [ ] Etapas do funil na ordem certa (`Nova Oportunidade` antes de `Vendido`)
- [ ] Tags `cc` e `ev` criadas
- [ ] `#03` — trigger, 5 ações, status `won`, toggle etapa anterior ON, duplicadas OFF
- [ ] `#03` — Wait `1 days`
- [ ] `#03` — `cc` e `ev` fora do `Remove Tag`
- [ ] `#03` — Configurações: reentrada ON, múltiplas oportunidades OFF, parar ao responder OFF
- [ ] `#04` — 3 triggers com filtro `cc`
- [ ] `#04` — If/Else `cc` AND `ev`, branch `None` vazia
- [ ] `#04` — etapa `Nova Oportunidade`, status `open`, toggle etapa anterior ON, duplicadas OFF
- [ ] `#04` — `Remove Tag` -> `ev`
- [ ] `#04` — Configurações iguais às do `#03`
- [ ] Teste ciclo 1 aprovado
- [ ] Teste ciclo 2 aprovado
- [ ] Total de oportunidades inalterado após o teste
- [ ] Wait restaurado para `1 days`
- [ ] Contato de teste apagado
- [ ] Ambos publicados
