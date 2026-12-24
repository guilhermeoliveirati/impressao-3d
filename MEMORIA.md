# MEMÓRIA DO PROJETO — PDV 3D (antes Painel Impressão 3D)

> Arquivo para orientar qualquer IA ou pessoa que for mexer neste projeto. Leia inteiro antes de alterar algo.
> Pode virar repositório **público**: não coloque aqui dados de clientes, chaves, senhas nem e-mails.

## Origem

Cópia adaptada do **Painel da Oficina** (`Meu Drive/Mecanica/Painel`, v1.9.7): mesma arquitetura, mesmo visual,
mesmas abas de Despesas, Clientes, Resumo e Config (o Dízimo da Oficina saiu na 1.5.0). A diferença é o negócio: aqui se vendem **peças impressas em 3D**,
e existe a aba **Produtos**, que calcula o custo de produção e o preço de venda.

## Onde fica

Igual à Oficina: código e dados na mesma pasta do Google Drive; o git só leva o código.

- Pasta: `Meu Drive/Impressora 3D` do Google Drive da conta do projeto (no computador, `H:\Meu Drive\Impressora 3D`). É o repositório git.
- Código: GitHub `guilhermeoliveirati/impressao-3d` (público, branch `main`).
- Site: `https://guilhermeoliveirati.github.io/impressao-3d/painel.html` (GitHub Pages, `git push` publica em ~1 minuto).
- O endereço antigo (`/painel-impressao-3d/`) foi abandonado na 1.0.4: o Chrome do Android guardou uma instalação quebrada presa a ele.
  Se a instalação no celular travar de novo ("Não foi possível abrir o aplicativo"), a saída é a mesma: renomear o repositório.
- Dados: `dados.json` nessa pasta do Drive, compartilhado por todos os aparelhos (computador abre pela pasta, tablet/celular pelo Google Drive). Nunca no git.

## Como continuar em outra máquina (pessoa ou IA)

1. **Ler primeiro:** este `MEMORIA.md` inteiro e o `AGENTS.md`. O estado atual está em **Estado atual** e **Versões** (no fim).
2. **Pegar o código:**
   - Máquina com o Google Drive da conta do projeto: abrir a pasta `Meu Drive/Impressora 3D` (já é o repositório git, com o `dados.json`).
     Rodar `git pull` antes de mexer, porque pode haver versão mais nova no GitHub.
   - Máquina sem o Drive: `git clone https://github.com/guilhermeoliveirati/impressao-3d.git`. O `dados.json` **não** vem junto
     (não está no git); para testar, usar um `dados.json` de exemplo ou baixar uma cópia em Config › Baixar cópia do dados.json.
3. **Mexer:** tudo fica em `painel.html` (HTML + CSS + JS, sem build). Seguir as **Regras obrigatórias** abaixo:
   versão nova, linha em **Versões**, entrada em `NOVIDADES` (e em `PASSOS`, se mudar o uso básico).
4. **Testar** sem mexer nos dados reais: ver **Como testar**. Conferir sintaxe com `node --check` e a tela do celular (375 px de largura, sem rolagem lateral).
5. **Publicar:** `git add -A`, conferir com `git status` que `dados.json` e `backup/` **não** entram, `git commit` e `git push`
   (conta do GitHub `guilhermeoliveirati`; o GitHub Pages publica em ~1 minuto). Conferir o site e a versão no rodapé.
6. **Atualizar este arquivo** no fim: Estado atual, Versões e o que for novo em regras/formato.

## Regras obrigatórias (iguais às da Oficina)

1. **Toda alteração aumenta a versão** (`VERSAO` em `painel.html`) e ganha uma linha em **Versões**.
   Correção `x.x.+1`; recurso novo `x.+1.0`; quebra do formato do `dados.json` `+1.0.0`.
2. **Nunca enviar dados para o GitHub**: `dados.json`, `.xlsx`, `.csv` estão no `.gitignore`.
3. **Nunca gravar chaves no código.** As únicas credenciais no código são as públicas do Google (`GOOGLE` em `painel.html`).
4. Interface em **português do Brasil**, letras em `rem`, **sem CSS `zoom`**, valores com `brl()`.
5. A venda **nunca é salva sozinha**: o orçamento aprovado só preenche o formulário; quem salva é o usuário.
   Conflito de gravação: comparar o **conteúdo** (`conteudoConhecido`), não só a data — o Google Drive do computador muda a data ao sincronizar.
   Não usar `confirm()`/`alert()` do navegador (no app instalado podem não aparecer e os botões "não funcionam"):
   usar `confirmar()` e `avisar()` do próprio painel.
6. Antes de mexer no `dados.json` por fora do painel, fazer cópia de segurança.
7. **Toda versão ganha uma entrada no topo de `NOVIDADES`** (em `painel.html`), em linguagem simples, com `novo`
   (o que mudou) e `uso` (como usar). O painel mostra essa janela uma vez em cada aparelho depois da atualização.
   Se a mudança criar ou mudar um passo do uso básico, atualizar também `PASSOS` (o passo a passo do primeiro acesso).
8. `localStorage` usa o prefixo `p3d.` e o IndexedDB se chama `painel-3d`, para não misturar com a Oficina se os dois
   ficarem no mesmo endereço do GitHub Pages.

## Formato do `dados.json`

```jsonc
{
  "versao": 1, "atualizado": "…", "proximoId": 10,     // ids: v vendas, d despesas, p produtos, i impressoras, f filamentos, o orçamentos, c clientes, e estoque, pc parcelamentos
  "taxas": { "Pix": 0, "Débito": 0.0137, "Crédito 1x": 0.0315, … },
  "config": { "energiaKwh": 0.95, "maoDeObraHora": 25, "horasDia": 24 /* entrega sugerida (1.43.0) */, "falhaPct": 10, "margemPct": 100, "arredondar": "90", "estoqueMinimoG": 200, "metaSobra": 0,
              "mesaInteira": true /* 1.54.0 */, "credito": false /* 1.54.0 */, "comprador": "Gui" /* compra o material e paga a luz */, "socios": "Gui, Luan, Caique" /* vazio = pessoas do parcelamento da impressora */, "vendedores": "Flavia, Caique, Guilherme" /* 1.52.0 */,
              "guardarPct": 40, "reinvestirPct": 30, "sociosPct": 30, "minReinvestir": 400 /* valor de 4 filamentos (1.17.0) */ },   // dividasPct saiu na 1.13.0
  "insumos": [ { "id" /* u… */, "nome", "marca", "precoUn" /* custo de 1 un */, "precoVenda" /* venda de 1 un (1.30.0, só informativo) */ } ],   // materiais por unidade: chaveiro, ímã, embalagem (1.24.0)
  "insumoMovs": [ { "id", "data", "insumoId", "tipo": "compra" | "inicial" | "perda", "qtd", "valor", "pagoPor" /* "gui" | "empresa" (1.31.0) */ } ],
  "reembolsos": [ { "id", "data", "valor", "fonte", "obs" } ],   // pagamento ao Gui de outra fonte (abate as compras de filamento)
  "pecasMovs": [ { "id" /* pe… */, "data", "produtoId", "qtd" /* + ou −: acerto “contei e tenho…” */, "custo" /* de 1 peça, catálogo do dia (1.37.0) */, "obs" } ],   // peças prontas em estoque (1.34.0)
  "retiradas": [ { "id", "data", "caixa": "guardar" | "reinvestir" | "socio:Nome", "valor", "obs" } ],   // saídas das caixinhas (1.16.0)
  "falhas": [ { "id" /* fl… */, "data", "orcId", "motivo", "pct" /* parou em % */, "mat": [{f,g}], "h" /* horas perdidas */, "obs" } ],   // ⚠️ Falhou na Fila (1.48.0); cada uma lança perdas em estoque com "falhaId"
  // config (1.48.0): "pixChave", "pixNome", "pixCidade" (Pix só no dados.json, nunca no código); "canais": [{ "nome", "pct", "fixo" }];
  //   "manut": [{ "id", "nome", "cadaH", "feitoH" /* horas impressas quando fez; null = começa agora */ | "cadaD" /* dias (1.50.0) */, "feitoEm" }], "manutV": 2
  //   1.50.0: "limparMesaMin" (limpar a placa a cada mesa, padrão 10; soma na mão de obra e no tempo de cada impressão), "tomadaKwh", "tomadaDesde" (⚡ consumo pela tomada)
  "backups": [ { "id" /* arquivo no Drive */, "data" } ], "ultimoBackup": "AAAA-MM-DD",   // cópia semanal (1.16.0); config.backupPasta se precisou criar pasta  // arredondar: nao | 1 | 90 | 5
  "impressoras": [ { "id", "nome", "preparoMin" /* aquecer e calibrar, 1x por impressão */, "potenciaW", "valor", "vidaUtilH", "manutHora" } ],
  "filamentos":  [ { "id", "nome" /* cor */, "marca", "material", "precoKg", "cor" /* #hex; sem = pelo nome (1.25.0) */ } ],   // cada marca + cor é um filamento
  "proximoCliente": 3,                // próximo código de cliente (#001, #002…)
  "clientes": [ { "id", "codigo", "nome", "telefone" /* só números */ } ],
  "parcelamentos": [ { "id", "descricao", "total", "parcelas", "inicio": "AAAA-MM", "pessoas": ["Eu", …], "pagos": { "AAAA-MM": [true, false, …] },
                     "material": filamentoId | null, "materialG" /* compra de filamento parcelada: entra no estoque */, "data" /* dia da compra (1.13.0) */, "doGui" /* 💰 pago do bolso do Gui (1.14.0) */ } ],
  "estoque": [ { "id", "data", "filamentoId", "tipo": "compra" | "inicial" | "perda", "g", "valor", "kg" /* só inicial: preço do kg do dia */, "obs" /* "acerto de estoque" (1.27.0) */ } ],
  "orcamentos": [ { "id", "data", "cliente", "validade" /* dias; sem uso desde 1.60.1 */, "itens": [ …iguais aos da venda… ], "frete", "valor", "custo", "obs",
                    "status": "aberto" | "producao" | "aprovado" /* vendido */ | "estocado" /* 📦 guardado nas peças prontas, estocadoEm (1.34.0) */ | "recusado", "vendaId": null, "clienteId",
                    "etapa": "fila" | "imprimindo" | "pronto" /* só em producao */, "aprovadoEm": "AAAA-MM-DD",
                    "vendedor" /* 1.53.0 */, "ordem" /* posição na fila */, "prazo": "AAAA-MM-DD" /* entregar até */, "sinal" /* R$ já recebido */, "inicio" /* ISO: ▶ Começar (1.47.0) */ } ],
                    // item de pedido guardado no estoque (1.37.0): "real": { qtd /* peças boas */, prepMin, modeloMin /* mesa */, maoMin, mat: [{f,g /* total */}], ins: [{i,q}], custoUn, partes }   // item pode ter "detalhe" (peça sob medida) e "feito" (peças já impressas pelo 🧩 Plano de impressão, 1.49.0)
  "produtos": [ { "id", "nome", "categoria", "impressoraId", "horas", "minutos", "unidades", "maoMin", "extras",
                  "falhaPct": null, "margemPct": null, "precoVenda": null,   // null = usa o padrão de Config / o preço sugerido
                  "porPeca": true,   // desde 1.7.0: horas/minutos e filamentos.g são de 1 peça (sem: da impressão inteira)
                  "filamentos": [ { "filamentoId", "g" /* de 1 peça; a tela mostra da mesa (1.35.0) */ } ], "insumos": [ { "insumoId", "qtd" /* de 1 peça */ } ], "obs", "preparoMin" /* preparar + timelapse do fatiador, min; null = da impressora (1.22.0) */,
                  "foto" /* data URL JPEG até 600 px (1.18.0) */, "minPronto" /* avisar com menos peças prontas (1.40.0) */, "tamanho", "espessura", "detalhes" /* para o cliente */ } ],
  "vendas": [ { "id", "data", "cliente", "itens": [ { "produtoId"|null, "nome", "qtd", "preco", "custo" } ],
                "frete", "cobrado", "metodo", "vendedor" /* quem vendeu (1.52.0) */, "custo", "taxa", "lucro", "obs", "clienteId",
                "recebido": false /* cliente ainda deve; sem o campo = recebido */, "sinal", "repassado" /* parte do material já entregue ao comprador */ } ],
                // cada item pode ter "mat": [ { "f": filamentoId, "g": gramas POR UNIDADE } ] — usado pelo estoque
                // e "ins": [ { "i": insumoId, "q": unidades POR UNIDADE vendida } ] — estoque dos materiais por unidade (1.24.0); item só de embalagem/material: "insumoId", sem produtoId (1.41.0)
                // e "est": unidades que saíram das peças prontas (1.34.0; material só desconta qtd − est); "custoCat": custo do catálogo de 1 un (1.37.0; "custo" = misturado com o dos lotes)
                // e "partes": custo de 1 unidade por tipo { fil, energia, maquina, falha, mao, extras | outros } — usado nas despesas de produção
  "despesas": [ { "id", "data", "categoria", "descricao", "valor", "pago" /* false = a pagar; sem o campo = paga */, "repete" /* 🔁 todo mês */, "serie" /* id da primeira da série */, "doGui" /* 💰 o Gui pagou do bolso: vendas devolvem (1.14.0) */, "vendaId" /* só nos gastos de produção, lançados pela venda */ } ],
}
```

## Regras de negócio

**Custo de uma impressão** (`custoProduto`):
- tempo da impressão = `preparoMin` da impressora (aquecer e calibrar, 1x) + tempo de 1 peça × peças por impressão, para produto `porPeca`;
  produto antigo sem `porPeca` usa o tempo e os gramas como total da impressão. Editar um antigo converte para 1 peça (tira o preparo e divide)
- filamento = Σ gramas × preço do kg ÷ 1000 (gramas de 1 peça × peças, se `porPeca`)
- energia = potência (W) ÷ 1000 × horas × R$/kWh
- tempo: na tela é um campo só com unidade (horas ou minutos, `lerTempo`/`mostrarTempo`); no `dados.json` continua `horas` + `minutos`
- desgaste e manutenção = horas × (valor da impressora ÷ vida útil em horas + manutenção por hora)
- perdas = (filamento + energia + desgaste) × % de perda (produto ou padrão)
- mão de obra = minutos de trabalho manual ÷ 60 × R$/hora
- **custo por peça** = custo da impressão ÷ peças por impressão + extras por peça

**Preço sugerido** = custo por peça × (1 + margem%), arredondado conforme Config.
**Preço de venda** = `precoVenda` do produto, ou o sugerido se estiver vazio.
A tabela "Preço por forma de pagamento" mostra o preço para receber o mesmo que no Pix: preço ÷ (1 − taxa).

**Venda**: vários itens (do catálogo ou avulsos). Ao escolher um produto, preço e custo vêm do catálogo e ficam
**gravados na venda** (mudar custo/preço depois não altera vendas antigas).
- Valor cobrado = soma dos itens + frete, editável (desconto ou valor a mais).
- Taxa = cobrado × taxa do método.
- **Lucro da venda = cobrado − custo de produção dos itens − taxa.**
- Mão de obra entra como custo; quem quiser que conte como lucro coloca R$ 0/h em Config.

**Orçamento**: mesmos itens da venda, mas não entra em faturamento nem lucro. "✅ Aprovar" põe na **fila de produção** (aba Produção, 1.8.0):
`status:"producao"`, `etapa` fila → imprimindo → pronto, ordem por `aprovadoEm`. "✅ Concluir" abre Vendas preenchida (`orcEmVenda`, etapa vira `pronto`);
ao salvar a venda, o orçamento vira `aprovado` (mostrado como "Vendido") com `vendaId`. Apagar essa venda devolve o pedido para a produção (`pronto`).
A fila mostra tempo de impressão (impressões = qtd ÷ peças por impressão, para cima) e gramas, e avisa se falta material no estoque.

**Gastos de produção em Despesas (1.8.0)**: ao salvar a venda, `despesasDaVenda` lança o custo dela em Despesas, por tipo
(categorias "Produção · Filamento/Energia/Desgaste e manutenção/Perdas e falhas/Mão de obra/Extras/Outros custos"), com `vendaId`.
Editar a venda refaz; apagar a venda apaga. Esses lançamentos **não** são descontados de novo: `agregar` ignora despesas com `vendaId`.
Resumo: faturamento − taxas − custos de produção (Σ custo das vendas) − outras despesas = lucro líquido. `normalizar` lança os gastos de vendas antigas uma vez.
"📤 Enviar" monta um texto para WhatsApp (compartilhar do celular ou copiar).

**Orçamento escolhe da lista (1.6.0)**: cliente é um `<select>` do cadastro (obrigatório) e cada item é um `<select>` do catálogo
(`editorItens(..., catalogo=true)`); não se digita item avulso. "＋ Novo" / "＋ Cadastrar produto novo…" chamam `irCadastrar(tipo, linha)`:
guarda `retorno`, abre Clientes/Produtos com o aviso "Voltar ao orçamento"; ao salvar, volta ao orçamento com o novo já escolhido
(`edO.colocar`). Voltar à aba Orçamentos por qualquer caminho encerra o `retorno`.
Itens antigos fora do catálogo aparecem como "(fora do catálogo)". Vendas continuam aceitando digitação livre.

**Clientes**: código automático em sequência (`proximoCliente`). Venda com nome novo cadastra o cliente sozinho
(`garantirCliente`, sem telefone) e guarda `clienteId`. Ao abrir, nomes antigos sem cadastro também entram. Trocar o nome no cadastro
atualiza vendas e orçamentos. Com telefone, "📤 Enviar" do orçamento abre a conversa no WhatsApp (`wa.me/55…`).

**Peça sob medida**: removida do orçamento na 1.7.2. Peça nova se cadastra em Produtos; itens antigos com `detalhe` continuam aparecendo.

**Estoque de materiais** (aba Estoque, desde 1.5.0): saldo (g) = compras + estoque inicial − perdas − Σ(item.mat.g × qtd) das **vendas**.
Calculado na hora (`estoques()`), nada é baixado à mão: editar/apagar venda devolve os gramas. Orçamento não mexe no estoque.
`mat` vem do produto (gramas ÷ peças por impressão, `matDeProduto`) ou da peça sob medida; item antigo sem `mat` usa o produto atual.
Compra com valor pode atualizar o preço do kg. Abaixo de `estoqueMinimoG` aparece aviso em Geral. Compra de material não é despesa.
Perdas reais (falhas, testes) só entram se registradas como "perda" — o % de perdas de Config é só para o preço.

**Parcelamentos** (aba Despesas): parcela = total ÷ parcelas; parte = parcela ÷ pessoas; ✓ por mês e pessoa em `pagos`.
Quantidade de parcelas: **no máximo 10x** em todos os campos (1.11.0; `normalizar` corta parcelamentos maiores). **Não** entram na lista de Despesas; desde 1.9.0 entram no Resumo
("Parcelas do mês", parcela inteira de todas as pessoas, depois do lucro líquido = "Sobra no mês"), nas Contas do mês e no gráfico de Geral.
Atenção: o desgaste da impressora também está no custo das peças, então enquanto ela é paga a sobra fica mais conservadora. Cadastrado: Bambu Lab A1, R$ 4.499,10,
10x a partir de dez/2026, 3 sócios (R$ 449,91 por mês, R$ 149,97 cada).

**Lançar despesa** (1.11.0, formulário único): pergunta o que é (conta/compra ou 🧵 filamento) e como pagou (à vista ou parcelado, 2x–10x, 1ª parcela e pessoas).
Conta à vista → `despesas`; conta parcelada → `parcelamentos`; filamento à vista → `estoque` (compra); filamento parcelado → `parcelamentos` com `material`/`materialG`.
Filamento sempre pode atualizar o `precoKg` (valor ÷ gramas × 1000). Saiu o botão "＋ Novo parcelamento": o cartão do parcelamento continua editável.
**Para onde vai o dinheiro das vendas** (1.13.0, `fluxo()`): em ordem de data, cada venda entrega o que recebeu (cobrado − taxa):
1º energia da venda ao comprador (Config, "Gui"); 2º as compras de filamento dele ainda não devolvidas, do mais antigo (à vista e parceladas,
só as de data ≤ venda; pode ser mais que o custo da própria venda); 3º mão de obra da venda ao Gui (ordem pedida pelo dono na 1.13.1); o resto: guardar + reinvestir (empresa) e sócios
(`sociosPct`, dividido entre `socios()`). `D.reembolsos` (outra fonte) abate as compras na data dele. Cada compra guarda de onde veio cada pagamento.
O desgaste da impressora entra no resto.
**Ordem desde 1.34.0** (pedido do dono): custo de impressão primeiro — 1º energia e 2º mão de obra ao Gui, 3º desgaste e manutenção à caixinha 🔧;
o **valor líquido** (recebido − custo de impressão) 4º devolve o bolso do Gui (fila acima); 5º o resto vai para guardar/reinvestir/sócios. (Substitui a ordem 1.13.1/1.21.0.)
**Peças prontas** (1.34.0, `pecasProntas`, `usosMat`): saldo = `pecasMovs` + pedidos do cliente fixo 📦 Estoque da empresa (`clienteId:"estoque"`) guardados
(`status:"estocado"`, "📦 Guardar no estoque" na Produção, sem venda) − `item.est` das vendas. O material desses pedidos sai em `estocadoEm`; a venda só gasta material de `qtd − est`.
Venda nova marca "📦 Tirar das peças prontas" (desmarcado quando vem da Produção). Produtos › "Peças prontas em estoque" grava a diferença como acerto. Orçamento não escolhe filamento (vem do produto).
**Despesas pagas do bolso do Gui** (1.14.0, `contasDoGui()`): despesa com `doGui` (desde 1.15.0 sempre, sem olhar `pago`; nome = descrição + categoria) e parcelamento com `doGui` (valor total, no dia `data`)
entram na mesma fila da prioridade 2 que os filamentos (do mais antigo). Marca-se em Lançar despesa (💰) ou no cartão do parcelamento;
parcelado do Gui fica só no nome dele; a repetição mensal leva o `doGui`. Continuam contando como despesa no Resumo (a devolução é só o caminho do dinheiro).
1.15.0: despesa 💰 exige "O que comprou" (descrição) e não tem "Já está pago"; parcelamento de filamento ou 💰 (`doGuiPc`) não tem caixinhas de parcela
nem desconta da sobra; Contas do mês tira tudo que é do Gui (vai para o quadro dele) e mostra ⚡ energia gasta nas vendas do mês (sem caixinha: "✓ vendas" se o fluxo pagou). Venda com lucro negativo pede confirmação. "🧵 Repassei" marca `repassado` (parte do Gui entregue).
Resumo: "Para onde foi o dinheiro" (mês, por venda) e "Filamentos que o Gui comprou" (já voltou, falta, de onde veio) + registro de outra fonte.
Os sócios só pagam a impressora; filamento parcelado fica só no nome do comprador.
**Filamento por rolo (lotes)** (1.13.0, `lotes()`, `custoFil`, `custoItemProd`): cada compra/estoque inicial é um lote com preço do kg; perdas e vendas
gastam o mais antigo primeiro. Orçamento/venda calculam o filamento do item pelos lotes (com a qtd) e mostram "usa 200 g a R$ 120/kg + 100 g a R$ 100/kg".
`precoKgDe(id)` = lote em uso; `render()` copia para `precoKg` (`sincPrecos`). Cache limpo em `render()` e `salvar()` (`limparCache`). Substitui a regra "fica o maior" da 1.12.0.
**1.16.0**: "Paguei o Gui: marcar tudo" (Resumo) marca `repassado` em lote. **Caixinhas** (`renderCaixas`): guardar/reinvestir = o que o fluxo separou −
`retiradas` (pagamento ao Gui com fonte "Caixa…" também sai do guardar); sócios = parte das vendas − retiradas "socio:Nome", + quanto pagou da impressora (✓).
Aviso no item do orçamento/venda quando o preço fica abaixo do sugerido para o custo com o filamento escolhido (`avisoPreco`). Estoque › 🛒 Lista de compras
(abaixo do mínimo, com a última compra; copiar/WhatsApp). Excel do mês: saiu a aba Dízimo (usava `dz`, que não existia mais desde 1.5.0, e quebrava o botão)
e entrou a aba "Divisão". Vendas › 🧾 Recibo pelo WhatsApp. `backupSemanal()`: quem abre pelo Drive envia 1 cópia a cada 7 dias para a pasta do dados.json
(ou "Painel 3D - cópias"), guarda as 8 últimas; Config mostra a data e "Fazer cópia no Drive agora". Produto com filamento apagado mostra aviso (custo do filamento saía R$ 0).
**Regra dos 4 filamentos** (1.17.0, no `fluxo`): os sócios só recebem quando o saldo do Reinvestir (vendas − retiradas "reinvestir", em ordem de data)
chega a `config.minReinvestir` (valor fixo digitado pelo dono; 0 = sem regra). Até lá, a parte dos sócios completa o Reinvestir, só o que falta (`retido` por venda).
**Foto e detalhes do produto** (1.18.0): `reduzirFoto` reduz no aparelho para até 600 px (JPEG 0,75, ~5–40 KB) e guarda em `produto.foto`
(no dados.json: muitas fotos deixam o arquivo maior e a gravação no Drive mais lenta). Catálogo mostra a foto (toque = `verFoto`) e `detalhesProd`;
"📤 Enviar" no produto manda foto + texto pelo compartilhar do celular (sem suporte: WhatsApp só com texto); o orçamento enviado leva os detalhes de cada item.
**Editar de Produtos** usa `editarProd`; o da fila de Produção é `editarPedido` (antes tinham o mesmo nome e o de Produtos abria o orçamento).
**Marca** (1.12.0): `nomeFil(f)` = "cor · marca". No orçamento/venda, cada item com produto escolhe o filamento (`prodComFil` troca o 1º filamento do produto):
custo e `mat` mudam; o preço muda só se o produto usa o preço sugerido. `partesItem` usa o filamento do item.
**Preço do kg na compra**: desde 1.13.0 é pelos lotes (acima); `regraPrecoKg` só monta o texto da prévia.
**Abrir o painel** (1.12.0): com arquivo lembrado, o portão mostra só "Abrir" (outras opções em "Trocar de arquivo ou de conta"); login usa `login_hint`
com o e-mail salvo; a sessão do Google (1 h) renova no próximo toque quando falta pouco; arquivo do Drive sumido (404/403) pergunta se quer escolher de novo.
O Google exige um toque para abrir a janela de login (não dá para entrar sem nenhum toque sem servidor próprio).
**Despesas**: compra do rolo de filamento **não** é despesa (vai em Estoque; o filamento usado entra pelos gastos de produção da venda). Fixas copiáveis: MEI, Aluguel, Internet.
**Resumo**: lucro líquido = faturamento − taxas − custos de produção − outras despesas (= lucro das vendas − despesas sem `vendaId`);
sobra no mês = lucro líquido − parcelas **a pagar** (1.10.0: partes marcadas ✓ não descontam; parcelamento de filamento nunca desconta). **Contas do mês** (1.9.0): despesas sem `vendaId` (✓ = `pago`) e a parte de cada pessoa nas parcelas
(✓ = o mesmo `pc.pagos` da aba Despesas); mostra "Tudo pago" ou quanto falta. Despesas fixas copiadas do mês anterior entram com `pago:false`.
**Geral › Meta do mês** (1.10.0): lucrar despesas + parcelas a pagar do mês atual + `metaSobra`; mostra quanto falta e ≈ quantas vendas (lucro médio).
Geral também avisa **vendas a receber** (`recebido:false`, valor = cobrado − sinal; botão 💰 Recebi em Vendas).
**Despesas que se repetem** (1.10.0): `gerarRecorrentes()` (no `normalizar` e ao salvar) cria, como a pagar, os meses que faltam até o mês atual para cada série
cuja despesa mais recente tem `repete`. Apagar a mais recente para a série (`repete=false` na anterior). Saiu o botão "copiar despesas fixas".
**Parcelamento de filamento** (1.10.0): `material` + `materialG` → entra no estoque (`movsEstoque()`, no mês da 1ª parcela) e não entra na sobra.
**Produção editável** (1.10.0): no cartão, etapa, prazo (atrasado em vermelho) e sinal mudam direto; ▲▼ mudam `ordem`; ✏️ Editar abre o pedido em Orçamentos
(`voltaProd`) e volta à Produção ao salvar (o save mantém os campos que não estão no formulário: `{...ant}`); 📲 Avisar cliente manda texto pelo WhatsApp.
**Menu no celular** (1.10.0): Estoque, Clientes e Config (`class="extra"`) ficam no botão ☰ Mais.
**Geral › No positivo ou no negativo?** (1.9.0): barra por mês da sobra (verde/vermelha) e linha do saldo acumulado desde o primeiro mês com movimento. **Sem dízimo** (removido na 1.5.0; `normalizar()` apaga `D.dizimos` de arquivos antigos).

## Boas-vindas e novidades (desde 1.1.0)

- **Primeiro acesso** em cada aparelho: janela com o passo a passo (`PASSOS`): custos em Config e materiais em Estoque → Produtos → Orçamentos → Vendas → Despesas → Geral/Resumo.
- **Depois de cada atualização**: janela com as entradas de `NOVIDADES` mais novas que a última versão vista no aparelho.
- Guardado só no aparelho: `p3d.passosVistos` e `p3d.versaoVista`. Rever a qualquer hora: Config › Ajuda, ou tocando na versão no rodapé.

## Abas

Geral (KPIs, gráfico mensal, produtos mais vendidos, formas de pagamento, mapa mês × ano, fechamento) ·
**Orçamentos** (proposta, enviar, aprovar → produção) · **Produção** (fila, começar, concluir → venda) · Vendas (itens, pagamento em botões, lista do mês, Excel) · **Produtos** (calculadora + catálogo) · **Estoque** (quanto tem, compras/perdas, cadastro dos filamentos, movimentações) ·
Despesas (e parcelamentos) · Clientes (cadastro com código) · Resumo · Config (custos de produção, impressoras, taxas, ajuda, exportar).

**Valores usados em Config (2026-11-07)**: energia R$ 1,00/kWh (EDP São Paulo, que atende Mogi das Cruzes: ~R$ 0,80 sem impostos,
~R$ 0,95–1,00 com ICMS, PIS/COFINS e bandeira; o certo é conta de luz ÷ kWh). Bambu Lab A1: 95 W médios em PLA (wiki da Bambu),
R$ 4.499,10 (preço total pago, 1.3.0), vida útil 5.000 h, manutenção R$ 0,20/h (bico, placa PEI, correias). Cópias de segurança do `dados.json` ficam em `backup/` (fora do git).

## Como testar sem mexer nos dados reais

Copiar `painel.html` + `dados.json` para uma pasta temporária, `python -m http.server 8765` e no console:
`D = await fetch('dados.json').then(r=>r.json()); iniciar();` — sem "fonte", nada é gravado.
Conferir sintaxe extraindo o `<script>` e rodando `node --check`.

## Google Cloud (criado em 2026-11-05)

- Projeto `painel-impressao-3d` (número 746748382684), na conta dona do Drive do painel. Drive API e Picker API ativas.
- Tela de consentimento "Externo", em modo **Testando**: só os e-mails da lista "Usuários de teste" conseguem entrar
  (hoje, só a conta do projeto). Para outra pessoa usar, adicionar o e-mail dela em Google Auth Platform › Público-alvo.
- Cliente OAuth "Painel Impressao 3D Web": origens `http://localhost:8765` e `https://guilhermeoliveirati.github.io`.
  Se o GitHub Pages ficar em outra conta do GitHub, adicionar a nova origem no cliente e na chave.
- Chave "Picker - Painel Impressao 3D": restrita à Picker API e aos sites acima (o console incluiu também a Service Management API, que não dá acesso a dados).

## Estado atual (2026-12-24, versão 1.62.0)

- Em uso: computador (pasta do Drive) e celular (app instalado, abre pelo Google Drive). Login e sincronização funcionando.
- Dados reais: Bambu Lab A1 e energia em Config; parcelamento da A1 (3 sócios) a partir de dez/2026; ainda sem vendas.
- Para o dono fazer: conferir preço por kg dos filamentos e o valor da hora de trabalho em Config; registrar o estoque inicial
  dos materiais; trocar os 3 produtos "(exemplo)" pelos de verdade.
- 1.5.0: materiais e estoque viraram a aba Estoque; dízimo removido (aba, Resumo e Excel).
- 1.6.0: orçamento só com cliente e produtos do cadastro (listas), com ida e volta para cadastrar.
- 1.6.1: tempo de impressão num campo só, em horas ou minutos (Produtos e peça sob medida).
- 1.7.0: aquecer e calibrar por impressora (A1: 7 min); tempo e gramas de produto/peça sob medida são de 1 peça.
- 1.7.2: saiu a peça sob medida do orçamento; produto novo só pelo cadastro de Produtos.
- 1.8.0: aba Produção (fila dos orçamentos aprovados) e gastos de produção lançados em Despesas pela venda.
- 1.9.0: gráfico positivo × negativo em Geral; parcelas, sobra e contas do mês (✓ pago) no Resumo; despesas com "Já está pago".
- 1.10.0: parcela paga não desconta da sobra; produção editável; avisar cliente; prazo de entrega; sinal e vendas a receber; despesas que se repetem; filamento parcelado no estoque; meta do mês; menu ☰ Mais no celular.
- Para o dono: marcar o parcelamento "Filamento Branco" como compra de filamento (Despesas › Parcelamentos) e dizer os gramas.
- 1.11.0: Lançar despesa num lugar só (conta/filamento, à vista/parcelado); filamento atualiza estoque e preço do kg; parcelas até 10x.
- 1.12.0: marca do filamento; regra do preço do kg; divisão do dinheiro de cada venda (Gui / caixa da impressora / guardar 40, reinvestir 30, dívidas 30); abrir sem escolher conta e arquivo.
- Para o dono: preencher a marca dos filamentos em Estoque › Materiais (uma linha por marca + cor).
- 1.13.0: Editar de Produtos corrigido; Gui recebe primeiro (filamentos que comprou, energia, mão de obra), resto 40 guardar / 30 reinvestir / 30 sócios; filamento por rolo (mais antigo primeiro); quadro de onde veio cada pagamento ao Gui.
- 1.13.1: ordem do dinheiro da venda ao Gui: 1º energia, 2º filamentos comprados, 3º mão de obra.
- 2026-11-08: apagadas do `dados.json` 4 compras de filamentos apagados (e47, e48, pc49, pc50); cópia em `backup/`.
- 1.14.0: despesas pagas do bolso do Gui (💰) entram na devolução da prioridade 2.
- Para o dono: marcar 💰 nas despesas/parcelamentos que o Gui já pagou do bolso (ex.: "Tomada Inteligente", só no nome do Gui).
- 1.15.0: despesa do Gui com "o que comprou", sem caixinha de pago; contas do Gui saem das Contas do mês; energia do mês nas Contas do mês.
- 1.16.0: repasse em lote, caixinhas e sócios, aviso de preço por filamento, lista de compras, Excel com divisão (e consertado), recibo, cópia semanal no Drive.
- Para o dono: Manutag e Porta retrato apontam para filamentos apagados (f2, f51): editar e escolher o filamento de novo. A cópia semanal no Drive ainda não foi testada com a conta real.
- 1.17.0: regra dos 4 filamentos (sócios só recebem com o Reinvestir ≥ valor de 4 filamentos, R$ 400 em Config).
- 1.18.0: foto, tamanho, espessura e detalhes no produto; enviar produto ao cliente; detalhes no orçamento enviado.
- 1.18.1: a lista de filamento do produto mostra “⚠️ escolha o filamento” quando o dele foi apagado (antes parecia escolhido); salvar sem escolher avisa.
- 1.19.0: Resumo do mês detalha o custo de produção por item (com para onde vai cada um) e lista cada outra despesa (`detCustos`, `detDespesas`).
- 1.20.0: Lançar despesa sem os botões Conta/Filamento; categoria em lista (`catsDesp`: Filamento + padrão + já usadas) com nome novo digitado; categoria Filamento (`ehFilCat`) abre os campos de filamento.
- 1.20.1: lista de categorias da despesa só com as já usadas + Filamento (sem as padrão de `CATS`).
- 1.21.0: Resumo › quadro do Gui em cartões (`renderGui`: totais, entregar, cada compra com barra e origem), logo após o Resumo do mês;
  4º no fluxo: desgaste e manutenção (`manut`) vão para a caixinha 🔧 Manutenção (retirada `manutencao`), separada do reinvestir.
- 1.21.1: Caixinhas mostram aviso (`#cxObs`) quando estão zeradas porque as vendas ainda devolvem o bolso do Gui (dado real: venda Teste R$ 25 foi toda para o Gui; faltam R$ 431,23).
- 1.22.0: Produtos com tempos do fatiador em texto (`lerMin`: 8m9s, 6m17s + 38s, 8:09; `fmtHMS`): tempo do modelo da mesa inteira (guardado ÷ peças em `minutos`) e preparo por produto (`preparoMin`, vazio = impressora); mostra o tempo total para conferir.
- 1.22.1: trabalho manual em texto (`lerMin`/`fmtHMS`: 45s, 5m, 1h30m); no dados.json continua `maoMin` em minutos.
- 1.23.0: orçamento: mudar item/qtd/preço volta o valor para a soma (`valorManual=false`); ⏱️ tempo de impressão (`tempoInfo`: impressões × preparo + qtd × modelo de 1 peça; também usado na Produção);
  `editorItens.set` troca filamento apagado do item pelo atual do produto.
- 1.23.1: tempo de impressão (orçamento e Produção) = preparo 1 vez por item + qtd × modelo de 1 peça (regra do dono; não repete o preparo por impressão).
- 1.23.2: saíram da tela de Produtos os campos Detalhes para o cliente e Observação (os valores já gravados em `detalhes`/`obs` são mantidos ao salvar).
- 1.23.3: trabalho manual soma no tempo total (`c.hMao`): produto = impressão + manual; orçamento/Produção = preparo 1 vez + qtd × (modelo + manual ÷ peças por impressão).
- 1.24.0: materiais por unidade (`insumos`, `insumoMovs`, `estInsumos`, `insDoItem`): cadastro e compras em Estoque; produto com `insumos` (custo soma em extras);
  venda grava `ins` e desconta; compra com valor atualiza `precoUn` e entra no que o Gui pagou do bolso (`contasDoGui`, `insQ`).
- 1.25.0: bolinha de cor no filamento: `nomeFil` = emoji mais parecido (`bolinha(corDe(f))`) + nome; `nomeFilTxt` sem emoji para gravar; coluna Cor (color) em Estoque › Materiais.
- 1.26.0: materiais num lugar só na tela (dados continuam em `filamentos` = por grama e `insumos` = por unidade): tabela única `#tMatCfg`, ＋ Novo material pergunta a medida (`novoMat`),
  um formulário de compra/baixa (`fE` decide pelo `insumoDe`), movimentações juntas; produto com uma lista `prodFil` [{id,q}] (`medidaDe`, `opcoesMat` com optgroups).
  Estoque das unidades conta só o `ins` gravado na venda (`insDoItem`): venda antiga não desconta material que o produto ganhou depois; `insGravar` usa o produto ao salvar a venda.
- 2026-11-15: apagadas do `dados.json` 2 compras repetidas do Filamento Vermelho (e111, e112, 1 kg cada, sem valor); cópia em `backup/`.
  Ainda há compras sem valor de filamentos apagados (e92, e93 de f63; e107 de f64): não aparecem no estoque de ninguém; o dono decide se apaga.
- 1.27.0: ✏️ corrigir movimentação do estoque (`editarMov`: o form `fE` troca o lançamento mantendo o id) e “Acertar: contei e tenho…” (lança a diferença com `obs`).
- 1.28.0: Lançar despesa: categorias do usuário primeiro, “Filamento” e “Material por unidade” (`CAT_UN`, `ehUnCat`, tipo `unidade`) no fim; material por unidade = valor total + qtd → `insumoMovs` compra (só à vista).
- 2026-11-15: “Ferramentas / acessórios” separada no dados.json: Alicate → Ferramentas; Tomada inteligente, Tag NFC, Placa de Impressão, Ima → Acessórios (cópia em `backup/`).
- 1.29.0: categoria da despesa é `<select>` fixo (`CATS_DESP`: Acessórios, Ferramentas, Manutenção / peças da impressora + antigas usadas + Filamento); Acessórios = tipo `unidade` (material, valor total, qtd → `insumoMovs`); “＋ Cadastrar material novo…” cria o insumo ali.
- 1.30.0: despesa Acessórios com Material antes do valor; Estoque › Materiais mostra custo e preço de venda por unidade (`insumos.precoVenda`) com lucro; cartões do estoque mostram os dois.
- 1.31.0: Lançar despesa pergunta “Quem pagou?” (`pagou`: gui/empresa; conta → `doGui`; material → `pagoPor` em estoque/insumoMovs/parcelamento).
  Material da empresa (`comprasEmpresa`) não entra no bolso do Gui e sai do 🔁 Reinvestir (caixinha e saldo da regra dos 4 filamentos). Lista de Despesas mostra as compras de material do mês (não somam).
  Compras antigas sem `pagoPor` contam como do Gui.
- 2026-11-15: no dados.json, tudo menos a impressora marcado como pago pelo Gui (`pagoPor:"gui"` nos 8 filamentos parcelados e na compra do NFC; despesas já tinham `doGui`); cópia em `backup/`.
- 1.32.0: Parcelamentos mostra só os não-Gui (`!doGuiPc`, a impressora); lista de Despesas traz compras de material e parcelados 💰 com Editar (`editarMovAqui`, `editarParc` em janela) e ✕, e situação automática pelas vendas (`statusDev` pela chave da fila do `fluxo`).
- 1.33.0: produto sem o campo Impressora na tela (`#pImp` escondido; salva/usa a primeira de Config, `custoProduto` cai na primeira se faltar); Preparar + timelapse antes do Tempo do modelo.
- 1.34.0: dinheiro da venda com custo de impressão primeiro e o líquido devolvendo o bolso do Gui; ✕ Cancelar edição no produto; peças prontas em estoque (cliente 📦 Estoque da empresa); orçamento sem escolha de filamento.
- 1.35.0: Produtos: materiais digitados da mesa inteira (`prodFil` = mesa; `lerProduto` ÷ `unForm()`, `carregarProduto` × peças; o dados.json continua com 1 peça); com mais de 1 peça, tabela Mesa × 1 peça (gastos, custo, venda, lucro) e linha da mesa no catálogo.
- 2026-11-17: Mini Jesus 25 (p136) tinha os gramas da mesa como se fossem de 1 peça (213,2 g × 25 = 5.330 g): divididos por 25 no dados.json; cópia em `backup/`.
- 1.36.0: venda vinda do orçamento (ou ligada a um, ao editar) com itens travados (`edV.travar`, `travarVenda`: sem filamento, sem ＋ Adicionar item);
  aparelho novo sem `driveArquivo`: `abrirDrive` procura `name='dados.json'` (files.list; com o escopo drive.file só aparecem arquivos que o app já abriu nesta conta) antes do seletor do Drive.
- 1.36.1: `loginGoogle` não desiste no `popup_closed` (Chrome do Android avisa antes de o login voltar): espera o callback até 3 min; `abrirDrive` ignora o 2º toque se já abriu. Se ainda falhar, a saída é o login por redirecionamento (precisa cadastrar a URI de redirecionamento no cliente OAuth).
- 1.36.2: orçamento do 📦 Estoque da empresa sem Validade e Entregar até (`ajustaOrcEst`).
- 1.37.0: "📦 Guardar no estoque" abre "O que a impressão gastou" (`gastosEstoque`, `lerGasto`: peças boas, tempos, gramas/unidades da mesa → `custoProduto` sintético → `x.real`);
  peças prontas em lotes com custo (`lotesPecas`, FIFO); venda com `aplicaEstoque` (est + custo do lote, `custoCat`, partes misturadas); Estoque › 📦 Peças prontas (`renderPecasProntas`); ✏️ Corrigir gastos no orçamento guardado.
- 1.38.0: ＋ Registrar produção (`registrarProducao`, na aba Produção e em Produtos › 🏭 Produzi): produto existente ou novo criado ali, peças boas + tempos + materiais da mesa → `calcGasto` (custo e `receita` de 1 peça);
  grava um pedido do Estoque da empresa já `estocado` com `real` (mesmo caminho de lotes/materiais/✏️ Corrigir); "Usar estes números no cadastro" atualiza o produto com a `receita`. Lista das últimas produções na aba Produção (`renderProdEstoque`); cartão do produto com custo real das prontas.
- 1.39.0: um campo só "Tempo total" (produto, Registrar produção e Corrigir gastos): grava `preparoMin:0` e `minutos` = total ÷ peças (ao editar um produto antigo, o campo mostra preparo + modelo, mesmo custo);
  Registrar produção com foto (`reduzirFoto` → `p.foto`); Produtos sem o formulário de cadastro (`#pLado` só aparece ao Editar/Duplicar ou vindo do orçamento), botão "＋ Produto novo (registrar produção)" no catálogo.
- 1.40.0: `produto.minPronto` (Produtos › Editar e Registrar produção); `faltaPronto()` avisa em Geral (`#gAlerta`), na Fila (`#prFalta` com 🏭 Produzi) e no catálogo.
- 1.40.1: campos de gramas com `step="any"` (o navegador recusava 113,68 com step 0.1/1).
- 1.40.2: `fifoItem` (orçamento/venda) lista todos os filamentos do item (antes só `matDoItem(x)[0]`) com o total de gramas; texto puro (`esc` no HTML).
- 1.40.3: `fifoItem` mostra só o total de filamento do item (soma das cores, por peça e da quantidade) e avisa se falta no estoque (pedido do dono).
- 1.41.0: orçamento mostra só ⏱️ Tempo total (h:mm:ss) e 🧵 Filamento total (`#oTempo`); a linha do item só tem avisos (`avisoCat`); lista do item com optgroup 📦 Embalagens e materiais (`ins:<id>` → item sem produto com `insumoId`, `custo`=`precoUn`, `preco`=`precoVenda`||0, `ins:[{i,q:1}]`).
- 1.41.1: Fila de produção mostra o tempo pela frente em dd:hh:mm (`ddhhmm`).
- 1.42.0: orçamento com cabeçalho único dos itens (`.itensCab`; rótulos `.lb` só no celular) e itens mais juntos; `avisoPreco` também avisa ✅ preço acima do sugerido.
- 2026-11-28: orçamento o213 (Fabiana, 7 itens, preços do dono, R$ 97) gravado direto no dados.json; preços fixos testados nos produtos e desfeitos (o dono quer o sugerido no catálogo e ajusta o valor no orçamento). Cópias em `backup/`.
- 1.43.0: peças prontas no orçamento e na Fila (`reservaProntas`: a fila, na ordem, reserva as prontas; `usoProntas`, `hImprimir`, `hPedido`); tempo/filamento só do que falta imprimir; venda vinda da Produção marca "Tirar das peças prontas" se o pedido usou;
  ＋ Vários produtos (janela com busca, `itemDoCatalogo`, `edO.incluir`); entrega sugerida (`horasFila` + pedido ÷ `config.horasDia` (vazio = 24) + 1 dia, botão Usar); 📤 Enviar com imagem (`imagemOrc` em canvas com as fotos; `enviarTextoOrc` = o envio antigo).
- 1.43.1: busca do ＋ Vários produtos consertada (`.vrLin[hidden]`); o que já está no orçamento vem marcado com a quantidade e desmarcar tira (`edO.trocar`); saiu o ＋ Adicionar produto.
- 1.43.2: `fmtTempo` em dias/horas/minutos (1d 5h 54min); Peças prontas junta lotes de mesmo custo e só detalha com custos diferentes.
- 1.44.0 (novo jeito de produzir, aprovado pelo dono): ＋ Produto novo em Produtos (`novoProduto`, ficha uma vez); ▶ Pôr na fila (`porNaFila`: pedido do Estoque da empresa direto em `producao`/`fila`, sem orçamento, obs "lote para o estoque");
  na Fila o lote tem ✓ Terminou (→ `gastosEstoque`, já preenchido pela ficha); 📦 Estoque da empresa saiu da lista de clientes do orçamento (`opcoesCli(comEst)` só ao editar um antigo); 🏭 Produzi / ＋ Registrar produção continuam para o que foi impresso sem planejar; PASSOS 2 refeito.
- 1.45.0: 📂 Ler arquivo do fatiador (`fatiador(box,aplicar,comFoto)`, `lerFatiadorArq`, `lerZip` com `DecompressionStream`): .gcode.3mf com todas as placas (Bambu: Exportar todo o arquivo fatiado); `Metadata/slice_info.config` dá por placa `prediction` (s), `weight` e `filament used_g` por cor; marca placas, cor → filamento (`filDaCor`, mais parecido ou o lembrado em `p3d.corMat`), imagem `plate_N.png` como foto opcional. Em Produtos (`#pFat`), Registrar produção (`#rgFat`) e ✓ Terminou (`.gFat`). Peças por mesa o dono digita.
- 1.45.1: linha nova de material no produto mostrava “g” para material por unidade (o `input` do select trocava o id antes do `change`); `atualizaFil` redesenha sempre no `change`. O custo já era por unidade.
- 2026-12-03: no dados.json, cliente Safira (c252) passou de #013 para #014 e `proximoCliente` = 15 (o #013 fica sem uso, pedido do dono); cópia em `backup/`.
- Expurgo por mesa (troca de cor): ainda não calculado à parte; falta um arquivo multicolorido de exemplo para conferir (o `used_g` do fatiador já inclui o expurgo de cada cor).
- 1.46.0: arquivo de 1 peça sozinha no produto (`p.um` = {min, fil:[{filamentoId,g}] da impressão de 1 peça, arq}; `#pUmFat`/`#pUmInfo`, `prodUm`):
  `custoQtd(p,q)` (usado por `custoItemProd` e `tempoInfo`) = mesas cheias + 1 mesa menor com o resto, tempo e gramas em linha reta entre 1 peça e a mesa (`restoUm`);
  sem `um` (ou 1 peça por mesa) continua mesa ÷ peças. `p.arq` = nome do arquivo da mesa (some ao digitar tempo/gramas de filamento, também no Registrar produção) → tags 📂 arquivo / 📂 1 peça no catálogo.
  Exemplo real (pokébola): 1 peça 3h45m40s/86,26 g; mesa de 3 9h51m49s/258,41 g → R$ 14,43 cada sozinha × R$ 13,80 na mesa.
- 1.46.1: preço do item no orçamento/venda pela quantidade (`precoQtd`: preço fixo do produto, ou o sugerido para o custo `custoItemProd(p,q)`); ao mudar a Qtd só troca se o preço ainda é o automático (`precoAuto`), o digitado fica. Pokébola: 1 = R$ 45,90, 2 = R$ 36,90, 3 = R$ 33,90.
- 1.46.2: lista de produtos do orçamento e do ＋ Vários produtos sem o preço (depende da quantidade).
- 1.46.3: `precoQtd` acima da mesa cheia = no máximo o sugerido da mesa cheia (`sugQtd(p,N)`), regra do dono: mais peças nunca ficam mais caras; o custo do item continua o real.
- 1.47.0 (UI/UX pedida pelo dono): Geral › 📋 Hoje (`renderHoje`: atrasados, entregar hoje/amanhã, prontos sem venda, a receber, orçamento vencendo, produzir, material acabando, impressora ocupada até; `#gAlerta`/`#gReceber` ficam escondidos);
  Produção › 🖨️ Agenda da impressora (`agendaFila`, `renderAgenda`, `fmtQuando`: fila em sequência 24 h/dia desde agora; "Imprimindo" conta de `o.inicio`, gravado por `marcaEtapa`; "vai atrasar" pelo `prazo`);
  orçamento com escada de preço por quantidade (`escadaHtml`, chips `data-eq` mudam a Qtd, dica de levar a mesa cheia) e barra fixa `#oBarra` (total, custo, lucro %, impressão);
  Produtos com filtros `#pFiltros` (`filtroProd`: sem arquivo, sem arquivo de 1 peça, produzir, sem foto).
- 1.47.1: filtros do catálogo contam junto com a busca e mostram “limpar busca” (o dono achou que o filtro não funcionava com “ban” digitado).
- 1.48.0 (12 ideias pedidas pelo dono): lucro por hora de impressora (`lucroHora`, ranking `#pRank`); ⚠️ Falhou na Fila (`falhou`, `D.falhas`, perdas com `falhaId`, `falhaReal` em Config com "Usar X%");
  preço por canal (`config.canais`, `precoCanal` na tabela de preços do produto); 💠 Pix (`pixPayload` BR Code + `crc16`, QR pela biblioteca qrcode-generator 1.4.4 do jsDelivr com SRI, `abrirPix`; orçamento, venda a receber, recibo);
  🖼️ Enviar catálogo (`enviarCatalogo`, `imagemCatalogo` em canvas); 📇 Ficha do cliente (`fichaCli`, `pedirDeNovo`); 🎨 Juntar por cor na Fila (`juntarCor`, ≥ 3 pedidos);
  🔧 Manutenção por horas impressas (`config.manut`, `horasImpressas`, `manutStatus`, `manutFiz`; vencida aparece no Hoje); previsão de filamento (`prevFil`, consumo dos últimos 30 dias; lista de compras ≤ 14 dias, Hoje ≤ 7);
  ↶ Desfazer ao apagar (`apagar` sem confirmação, `toastDesfazer` 10 s com a cópia do D); fotos mais leves (`reduzirFoto` 480 px q 0,7 e botão em Config que reduz as já gravadas; as fotos continuam no dados.json porque o modo pasta não cria outros arquivos com segurança); tema escuro por aparelho (`p3d.tema`, filtro invert).
- Para o dono: preencher chave, nome e cidade do Pix em Config; conferir as tarefas e horas da manutenção.
- 1.49.0: 🧩 Plano de impressão na Fila (`planoImpressao`, `renderPlano`, `imprimiPlano`, `zeraFeito`; regra do dono): imprime por produto, puxado pelo 1º pedido de cliente com o que imprimir;
  o mesmo produto de pedidos seguintes vai de carona na mesa (até as peças por mesa) enquanto o 1º não passa do `prazo` (23:59; se já não dá, só o dele);
  sobra de lugar sugere peças para o estoque (opcional, fora do tempo da fila; ✓ Imprimi cria pedido 📦 `estocado` "sobra da mesa"). ✓ Imprimi grava `item.feito`;
  `faltaItem` (qtd − prontas reservadas − feito) entra em `usoProntas`, `hPedido`, material e cartão ("🧩 Já impresso… desfazer"); pedido completo vai para `pronto`. Editar o pedido mantém o `feito` do mesmo produto.
  Lotes do Estoque da empresa ficam fora do plano. A Agenda continua por pedido (não segue o plano).
- 1.50.0 (pedido do dono): catálogo em imagens 1080×1920 com 12 produtos (3×4), só com foto, selo "N+ por R$" sobre a foto (`imagemCatalogo(P,tit,sub,pg,tot)`, várias páginas enviadas juntas);
  ⚡ consumo pela tomada em Config (`calcTomada`, `horasImpressas(desde)`, "Usar X W" grava `impressoras[0].potenciaW`); `config.limparMesaMin` (10 min) em `custoProduto` (`maoMin` + limpeza, também `hMao`) — subiu os preços sugeridos (+R$ 4,17 de custo por mesa com R$ 25/h);
  manutenção por dias (`cadaD`/`feitoEm`, `diasEntre`, `txtCada`); migração `manutV`: sai "Limpar a placa", lubrificar e bico a cada 7 dias.
- 2026-12-06: no dados.json, Bambu Lab A1 com `potenciaW` 140 (35,10 kWh da tomada desde nov ÷ 251 h impressas registradas; antes 95 W), `tomadaKwh`/`tomadaDesde`; cópia em `backup/`.
- 1.50.1: selo do catálogo “N por R$ X cada” + “total R$ Y” mais fraco (o dono leu “3+ por R$ 36,90” como o preço das 3).
- 1.50.2: chip da escada (`data-ep`) também troca o preço do item (o orçamento o256 tinha o Pikachu a R$ 6, preço fixo antigo, que `precoAuto` tratava como digitado).
- 1.50.3: “🔹 Só 1 peça” no cartão e a tabela por quantidade usam `precoQtd(p,q)` (antes o preço da mesa: Pikachu aparecia com −R$ 6,11).
- 2026-12-07: no dados.json, Manutag e Porta retrato bola de natal sem preço fixo (eram R$ 5,00 e ficaram abaixo do custo com a limpeza da placa): passam ao sugerido R$ 10,90; cópia em `backup/`.
- 1.51.0 (pedido do dono, "Resumo confuso"): Resumo em abas (`abaResumo`, `p3d.resumoAba`; painéis `[data-rp]` mes/gui/cx/ano). Mês: `fraseMes` (fechou positivo/negativo e por quê), 4 KPIs, cascata `#rCasc`
  (linhas `<details>` com barra; `detCustos`/`detDespesas` abrem em "ver detalhe"; textos sem "prioridade N"), Contas do mês e "Para onde foi o dinheiro" fechado (`#rDestSum`). `#tResumo` continua calculado, escondido.
  Dinheiro do Gui: KPIs + barra (`#guiBarra`), um aviso de "falta entregar", compras em duas listas fechadas (`#guiFalta`, `#guiOk`). Caixinhas: saída e lista de saídas em `<details>`. Ano: tocar no mês volta à aba Mês.
- 1.52.0 (pedido do dono): vendedor na venda (`venda.vendedor`; lista `config.vendedores` em texto com vírgulas, padrão "Flavia, Caique, Guilherme", Config › Divisão do dinheiro).
  Botões "Quem vendeu" (`#vVend`, `chipsVendedor`), obrigatório quando há lista; o último fica lembrado no aparelho (`p3d.vendedor`). Lista de vendas mostra o nome e totais por vendedor (`porVendedor`);
  Resumo › Mês ganhou "🧑‍💼 Vendas por vendedor" (`#tVend`); Excel do mês com a coluna Vendedor. Vendas antigas ficam "Sem vendedor".
- 1.53.0: vendedor já no orçamento (`orcamentos[].vendedor`, botões `#oVend` com `chipsVendedor(fO,"#oVend")`, obrigatório menos no 📦 Estoque da empresa); `concluirProd` leva para a venda; cartão do orçamento mostra 🧑‍💼.
- 1.54.0 (regra do dono, "sempre a mesa inteira"): `config.mesaInteira` (padrão ligado, Config › Custos de produção): `qImp(p,q)` arredonda para mesas cheias em `custoItemProd` (preço e custo = mesa cheia em qualquer quantidade; a escada some) e em `tempoInfo` (tempo/filamento da mesa inteira; `tempoInfo(x,true)` = exato, usado no plano);
  orçamento mostra "🖨️ 1 mesa de N: X para o pedido + Y para o estoque"; 🧩 Plano põe a sobra na mesa e no tempo da fila, ✓ Imprimi já vem com as peças do estoque, e avisa se a mesa não vai cheia para não atrasar.
  Desligado = regra 1.46–1.53 (arquivo de 1 peça, preço pela quantidade); o código antigo está também na tag git `v1.53.0`. `config.credito` (padrão desligado): crédito fora dos botões da venda, da tabela de preços e das taxas em Config.
- 1.55.0: ↩️ Voltar para a produção (`voltarProducao(vendaId)`, `btnVoltarProd`): venda que veio de um pedido sai (com os gastos de Despesas), o pedido volta a `producao`/`pronto`; botão na lista de Vendas e no orçamento Vendido; ↶ Desfazer.
- 1.55.1: cartão da Fila com só o total de filamento (`gT`, gramas × `qImpX`, a mesa inteira como o tempo); as cores ficam no `title`.
- 1.56.0: nome do app PDV 3D (`<title>`, manifest `name`/`short_name`, index.html, Excel, boas-vindas; repositório e endereço continuam `impressao-3d`); ✕ Cancelar edição na venda (`#vCancelarTopo`, `modoEdVenda`).
- 2026-12-09: no dados.json, Filamento Branco (f105) acertado para 1.200 g (perda e383 de 521,5 g, "acerto de estoque"); cópia em `backup/`.
- 1.56.1: ícone novo (caixa roxa da impressora imprimindo "3D", escolhido pelo dono entre vários modelos): `icone.svg`, PNGs 192/512 e maskable gerados pelo Chrome headless; `?v=N` nos ícones do manifest e do `<link>` para o aparelho buscar de novo (1.56.2: `?v=3`, desenho maior; maskable com escala 0,98, que cabe no círculo seguro do Android).
- 1.57.0 (pedido do dono, bonecos impressos em partes): `lerFatiadorArq` conta as peças de cada placa (`<object>` não `skipped`) e limpa os nomes; `fatiador(...,{porPlaca:true})` (só em Produtos) mostra por placa nome da parte, peças na placa e "Em 1 peça" (`porUn`), e "As placas são" partes (mesa completa = menor peças÷porUn) ou iguais (soma); preenche Peças por impressão.
  Partes → `produto.placas` [{n, nome, pecas, porUn, min, fil:[{filamentoId,g}]}] (`placasDe` só com 2+; some ao digitar tempo/filamento, como `arq`; tag 🧩 N placas). Custo: limpar a placa × nº de placas.
  Plano: uma linha por placa (chave "produto|placa", `capPl`, `restoPl`, `hPlaca`; `hPedido` usa `hItemFalta`); ✓ Imprimi grava `item.feitoPl[placa]` e `feito` = o menor; partes a mais ficam em `produto.soltas` e viram pedido 📦 "sobra da mesa" quando há uma de cada placa (as soltas ainda não abatem pedidos novos). Cartão do pedido mostra "Copa 2/2 ✓ · Tronco 0/2". Testado com o arquivo real Arvore Grande (3 placas × 5).
- 1.57.1: `feitoPlDe(x,pl)` = maior entre `feito` e `feitoPl[placa]`: pedido com peças marcadas antes de o produto ganhar placas não reimprime. Pedidos existentes passam a mostrar as placas assim que o produto é salvo com o arquivo (nada muda no pedido).
- 1.58.0 (pedido do dono): ✓ Imprimi editável: quantidade por pedido (`data-ia`, até o que falta; o resto fica no plano) e ＋ Incluí peças de outro modelo (`pendentesPlano`: o que falta na fila por produto ou produto|placa; vai aos pedidos na ordem com `marcaFeito`, o excedente vai ao estoque por `sobraEstoque`; opção “Só para o estoque”). O plano continua sugerindo só peças iguais por mesa.
- 1.59.0: ✓ Imprimi › ＋ Incluí peças: escolhe o produto (`optProd`: Esperando na fila / Só para o estoque) e depois a parte (`optParte`, só produto com placas; parte sem pedido vai ao estoque como solta); Produtos › Editar renomeia as partes (`#pPlInfo` com `data-plnome`; `mostrarPlacas` não redesenha as mesmas placas).
- 1.60.0 (pedido do dono, que juntava à mão no WhatsApp as peças da mesma cor de pedidos diferentes): Fila › 📋 Para finalizar (`#prFinal`, `renderFinal`, `corGrupo` = filamento com mais gramas da placa ou do item): `pendentesPlano` por cor ou por produto (`p3d.finalVer`), linha com ✓ e quantidade;
  `imprimiFinal` (confirmar) distribui nos pedidos na ordem com `marcaFeito`, o excedente vai a `sobraEstoque`, pedido completo → pronto, ↶ Desfazer (`toastDesfazer(txt,antes,ico)`). O 🧩 Plano sugerido ficou num `<details>` fechado.
- 1.60.1 (pedido do dono): saiu o campo Validade (dias) do orçamento; sem “válido até” na lista, no Hoje e no envio (texto e imagem). Orçamentos antigos guardam `validade`, que não é mais usada.
- 1.60.2 (pedido do dono): lote do ▶ Pôr na fila (📦 Estoque da empresa) só com as peças pedidas, sem a regra da mesa inteira: `custoItemProd(p,q,exato)`, `itemDoCatalogo(k,q,exato)`, `hItemFalta(x,u,exato)` (exato = `hImprimir(...,true)`, usa o arquivo de 1 peça), `hPedido` passa `ehEstoqueOrc(o)`; gramas do cartão sem `qImpX`. Ex.: 1 Cachorro Natal = 3h10 (antes 21h32, as 4 placas de 9). Pedidos de clientes continuam com a mesa inteira.
- 1.60.3 (pedido do dono): `fmtHMS` com 1 h ou mais mostra dias, horas e minutos ("1d 19h 29min", sem segundos); abaixo de 1 h continua "15m4s". `lerMin` entende "d". Salvar um produto depois de abrir pode arredondar o tempo para o minuto (até 30 s por mesa).
- 1.61.0 (pedido do dono): 🎨 Outra cor no cartão do produto (`outraCor`, `corCurta`): janela com cada filamento do produto (`filamentos` e `placas`) → cor nova, nome sugerido "Nome (Cor)" (não deixa nome repetido); troca o `filamentoId` em `filamentos`, `um.fil` e `placas[].fil` (sem `soltas`) e abre `carregarProduto(q,true)`; quem salva é o usuário. A foto vem da cor antiga.
- 2026-12-21: no dados.json, categoria "Papelari" corrigida para "Papelaria" (produto Regua, p501); cópia em `backup/`.
- 1.62.0 (pedido do dono): 📏 Medida de 1 peça ao ler o arquivo do fatiador no produto (mesa cheia e 1 peça; `opc.med`): `lerFatiadorArq` lê `Metadata/plate_N.json` (`bbox_objects`, largura × comprimento em mm, na posição da mesa) e `max_z_height` do começo do gcode (`z.inicio`, sem descompactar tudo; é a altura da placa) → `placa.med`;
  campos editáveis, "Peça redonda" (Ø = o maior lado), `txtMedida` (altura até 10 mm vai para Espessura, maior entra no Tamanho). Peça de várias placas começa vazia (escolher a parte ou digitar); tamanho já digitado só troca marcando a caixinha. Grava nos campos `tamanho`/`espessura` de sempre.
- Nenhuma tarefa de código pendente. Próximas ideias só quando o dono pedir.


## Versões

| Versão | Data | Mudança |
|---|---|---|
| 1.0.0 | 2026-11-05 | Primeiro modelo, a partir do Painel da Oficina 1.9.7: aba Produtos (custo de filamento, energia, desgaste, perdas, mão de obra, extras; preço sugerido e por forma de pagamento), vendas com vários itens e custo gravado, impressoras e filamentos em Config, Geral com produtos mais vendidos |
| 1.0.1 | 2026-11-05 | Código e dados passam para a pasta Meu Drive › Impressora 3D (Drive da conta do projeto); tela de abertura e seletor do Drive indicam essa pasta |
| 1.0.2 | 2026-11-05 | Atalho no celular: ícones PNG 192/512 (e maskable) no manifest, que o Chrome do Android exige para instalar; eixo do gráfico sem vendas não repete mais "R$ 1" |
| 1.0.3 | 2026-11-05 | Manifest sem o campo `id` (igual à Oficina): a troca de identidade do app deixava o Android achar que ele já estava instalado e não abrir. Não colocar `id` de volta, nem mudar `start_url`, sem desinstalar o app dos aparelhos |
| 1.0.4 | 2026-11-05 | Endereço novo: repositório renomeado para `impressao-3d` (site `/impressao-3d/painel.html`), para o Android instalar o app do zero, sem o registro quebrado do endereço antigo |
| 1.1.0 | 2026-11-06 | Passo a passo no primeiro acesso e janela de novidades a cada versão (o que mudou + como usar); Config › Ajuda e versão no rodapé abrem as duas. Regra: toda versão ganha entrada em `NOVIDADES` |
| 1.2.0 | 2026-11-07 | Aba Orçamentos (proposta, enviar pelo WhatsApp, aprovar → venda preenchida); excluir volta a funcionar (confirmação dentro do painel no lugar de `confirm()`); saem a venda por voz (Gemini) e o tamanho da letra; Config com Bambu Lab A1 e energia da EDP |
| 1.3.0 | 2026-11-07 | Cadastro de clientes com código automático e telefone (WhatsApp); parcelamentos com ✓ por mês e pessoa (A1 em 10x dividida em 3); peça sob medida no orçamento pelos materiais; Enviar abre o WhatsApp do cliente |
| 1.3.1 | 2026-11-07 | Aviso falso de “alterado em outro lugar”: o painel compara o conteúdo do arquivo, não só a data (o Google Drive do computador muda a data ao sincronizar); nomes das pessoas do parcelamento |
| 1.4.0 | 2026-11-07 | Estoque de materiais (compras, estoque inicial, perdas; vendas descontam os gramas; aviso de material acabando em Geral e resumo com barras); parcelas escolhidas numa lista de 1x a 36x |
| 1.5.0 | 2026-11-07 | Materiais e estoque saem de Config para a aba própria Estoque (no lugar do Dízimo no menu); dízimo removido do painel (aba, Resumo, Excel, `dados.json`) |
| 1.6.0 | 2026-11-07 | Orçamento escolhe cliente e produtos em listas do cadastro; se não existir, leva para Clientes/Produtos e volta ao orçamento com o novo escolhido; peça sob medida vira produto ao entrar no orçamento |
| 1.6.1 | 2026-11-07 | Tempo de impressão num campo só, escolhendo horas ou minutos (Produtos e peça sob medida); formato do `dados.json` igual |
| 1.7.0 | 2026-11-07 | Aquecer e calibrar por impressora (`preparoMin`, A1 = 7 min), somado 1x por impressão; tempo e gramas de Produtos e peça sob medida passam a ser de 1 peça (`porPeca`); produtos antigos continuam com a conta antiga até serem editados |
| 1.7.1 | 2026-11-07 | Correção: o ajuste de maiúsculas do nome do cliente (ao sair do campo) mexia no `<select>` do orçamento e trocava `c17` por `C17`, apagando a escolha; agora só vale para `<input>` |
| 1.7.2 | 2026-11-07 | Saiu a calculadora de peça sob medida do orçamento (botão, painel e código); itens antigos com `detalhe` continuam aparecendo |
| 1.8.0 | 2026-11-07 | Aba Produção: orçamento aprovado entra na fila (fila → imprimindo → pronto), concluir abre a venda; ao salvar a venda, os gastos de produção (filamento, energia, desgaste…) entram em Despesas com `vendaId`, sem desconto duplo; Resumo mostra faturamento − taxas − custos de produção − outras despesas |
| 1.9.0 | 2026-11-07 | Geral: gráfico de meses positivos/negativos e saldo acumulado; Resumo: parcelas do mês, sobra, contas do mês com ✓ de pago (despesas ganham `pago`); valores com “−” sem sinal duplicado; tabelas do Resumo e de Geral não alargam mais a tela do celular |
| 1.10.0 | 2026-11-07 | Sobra desconta só parcelas a pagar; Produção editável (etapa, prazo, sinal, ordem, editar pedido, avisar cliente no WhatsApp); prazo de entrega no orçamento; vendas a receber; despesas que se repetem todo mês (sai o copiar fixas); filamento parcelado entra no estoque e fora da sobra; meta do mês em Geral (`metaSobra` em Config); menu ☰ Mais no celular; salvar orçamento mantém campos da produção |
| 1.11.0 | 2026-11-07 | Lançar despesa unificado: conta/compra ou filamento, à vista ou parcelado (vai para despesas, parcelamentos ou estoque); filamento atualiza o estoque e o preço do kg; sai o botão Novo parcelamento; compras de filamento do mês aparecem abaixo das despesas; parcelas limitadas a 10x em todos os campos |
| 1.12.0 | 2026-11-08 | Marca no filamento e escolha do filamento por item no orçamento/venda; preço do kg: maior enquanto tem estoque, o da compra na reposição; cada venda mostra para onde vai o dinheiro (material e energia ao comprador, caixa da impressora, lucro em guardar/reinvestir/dívidas pelos % de Config) e avisa venda que não paga os custos; Repassei; Resumo › Para onde foi o dinheiro; filamento parcelado só no nome do comprador; portão com um botão só, login com a conta lembrada e renovação no toque |
| 1.13.0 | 2026-11-08 | Correção: Editar de Produtos abria o orçamento (função com o mesmo nome da Produção, agora `editarPedido`); dinheiro da venda paga primeiro o Gui (filamentos comprados não devolvidos, do mais antigo, energia, mão de obra) e o resto vai para guardar/reinvestir (empresa) e sócios; pagamentos ao Gui de outra fonte (`reembolsos`); Resumo mostra para onde foi o dinheiro e de onde veio cada pagamento; filamento por rolo (lotes, o mais antigo primeiro) no custo do orçamento e da venda, preço do kg automático |
| 1.13.1 | 2026-11-09 | Dinheiro da venda ao Gui na ordem: 1º energia, 2º filamentos que ele comprou, 3º mão de obra |
| 1.14.0 | 2026-11-09 | Despesa ou parcelamento marcado “💰 Gui pagou do próprio dinheiro” (`doGui`) entra no que as vendas devolvem ao Gui, na prioridade 2 junto com os filamentos; Resumo › “O que o Gui pagou do próprio dinheiro” lista filamentos e contas, quanto voltou e de onde |
| 1.15.0 | 2026-11-09 | Despesa paga pelo Gui pede “o que comprou” e aparece com esse nome no quadro do Gui; sem caixinha de pago nas despesas e parcelamentos do Gui (filamento ou 💰), que não descontam da sobra; Contas do mês sem as contas do Gui e com a energia gasta nas vendas do mês; descrição do filamento parcelado sem “Filamento Filamento” |
| 1.16.0 | 2026-11-09 | Paguei o Gui em lote; caixinhas (guardar, reinvestir) e sócios com saídas (`retiradas`); aviso de preço abaixo do sugerido pelo filamento do item; lista de compras de filamento; Excel do mês consertado (aba Dízimo quebrava) com aba Divisão; recibo da venda pelo WhatsApp; cópia semanal do dados.json no Drive (`backupSemanal`); aviso de produto com filamento apagado |
| 1.17.0 | 2026-11-09 | Regra dos 4 filamentos: a parte dos sócios completa o Reinvestir até ele ter o valor de 4 filamentos (`minReinvestir`, Config, começa em R$ 400); venda e Caixinhas mostram quanto foi retido e quanto falta |
| 1.18.0 | 2026-11-11 | Produto com foto (reduzida para 600 px, guardada no dados.json), tamanho, espessura e detalhes para o cliente; catálogo mostra a foto (toque amplia); 📤 Enviar no produto (foto + detalhes + preço); orçamento enviado leva os detalhes de cada item |
| 1.18.1 | 2026-11-12 | Correção: produto com filamento apagado mostrava o primeiro filamento da lista como escolhido (o produto continuava sem filamento); agora aparece “⚠️ escolha o filamento” e salvar sem escolher avisa |
| 1.19.0 | 2026-11-12 | Resumo do mês: custo de produção separado por item (filamento, energia, desgaste, perdas, mão de obra, extras) com o destino do dinheiro de cada um; outras despesas listadas uma a uma (o que é, data, paga / a pagar / 💰 do Gui) |
| 1.20.0 | 2026-11-12 | Lançar despesa: saem os botões Conta ou compra / Filamento; categoria vira lista com digitação livre (categoria nova aparece nas próximas vezes); categoria “Filamento” abre filamento e gramas |
| 1.20.1 | 2026-11-12 | Lista de categorias da despesa mostra só as já usadas (e Filamento), sem as categorias padrão |
| 1.21.0 | 2026-11-12 | Resumo: “O que o Gui pagou do próprio dinheiro” logo após o Resumo do mês, em cartões (pagou, já voltou, falta voltar, falta entregar, cada compra com barra e origem do dinheiro); desgaste e manutenção viram a caixinha 🔧 Manutenção da impressora (4º no fluxo, depois da mão de obra), separada do reinvestir, com saída própria |
| 1.21.1 | 2026-11-12 | Caixinhas explicam por que estão zeradas/baixas: o dinheiro das vendas ainda está devolvendo o que o Gui pagou do bolso (mostra quanto foi para ele e quanto falta) |
| 1.22.0 | 2026-11-12 | Produtos: tempos como o fatiador mostra (“Tempo do modelo” 8m9s, “Preparar + timelapse” 6m17s + 38s), preparo por produto (`preparoMin`, vazio = o da impressora) e tempo total para conferir com o fatiador |
| 1.22.1 | 2026-11-12 | Trabalho manual do produto aceita segundos, minutos ou horas (45s, 5m, 1h30m); continua guardado em minutos (`maoMin`) |
| 1.23.0 | 2026-11-12 | Orçamento: valor acompanha quantidade, produto e preço; tempo de impressão (impressões × preparo + quantidade × tempo do modelo de 1 peça), também na fila de Produção; item com filamento apagado usa o filamento atual do produto |
| 1.23.1 | 2026-11-12 | Tempo de impressão do orçamento e da Produção: preparo uma vez só por item (seja 1 peça ou 10) + quantidade × tempo do modelo |
| 1.23.2 | 2026-11-12 | Produtos: saem os campos “Detalhes para o cliente” e “Observação” (valores antigos continuam gravados) |
| 1.23.3 | 2026-11-12 | Trabalho manual soma no tempo total do produto e do orçamento/Produção (quantidade × manual de 1 peça) |
| 1.24.0 | 2026-11-15 | Outros materiais por unidade (chaveiro, ímã, embalagem): cadastro, compras, estoque e perdas em Estoque; produto diz quantas unidades usa por peça (custo entra em extras); venda desconta as unidades; compra entra no que o Gui pagou do bolso |
| 1.25.0 | 2026-11-15 | Bolinha com a cor do filamento (⚪ ⚫ 🔴 🔵…) em todas as listas, cartões e textos; cor adivinhada pelo nome ou escolhida em Estoque › Materiais |
| 1.26.0 | 2026-11-15 | Materiais num lugar só: uma tabela em Estoque (por grama ou por unidade, escolhido ao cadastrar), um formulário de compra/baixa e uma lista de movimentações; no produto, uma lista só de materiais de 1 peça (g ou un) |
| 1.27.0 | 2026-11-15 | Estoque: ✏️ corrigir cada movimentação (material, tipo, quantidade, valor, data) e “Acertar: contei e tenho…”, que lança a diferença como perda ou estoque que já tinha |
| 1.28.0 | 2026-11-15 | Lançar despesa: categorias suas primeiro, Filamento e Material por unidade no fim; material por unidade com valor total e quantidade em unidades (vai para o estoque e calcula o preço de 1 unidade); Ferramentas e Acessórios separados |
| 1.29.0 | 2026-11-15 | Categoria da despesa vira lista fixa sem digitar (Acessórios, Ferramentas, Manutenção, Filamento); Acessórios pede material, valor total e unidades; cadastrar material novo na própria despesa |
| 1.30.0 | 2026-11-15 | Despesa de Acessórios: material antes do valor e da quantidade; Estoque mostra o preço de 1 unidade e o preço de venda ao lado (com lucro por unidade) |
| 1.31.0 | 2026-11-15 | Lançar despesa: “Quem pagou?” (Gui, do próprio dinheiro, ou Empresa); material pago pela empresa sai do Reinvestir e não entra no bolso do Gui; compras de material aparecem na lista de Despesas do mês |
| 1.32.0 | 2026-11-15 | Parcelamentos só com a impressora; compras e parcelados do Gui na lista de despesas com Editar e ✕; situação paga automática pelas vendas (✓ pago pelas vendas / falta R$ X / a pagar pelas vendas) |
| 1.33.0 | 2026-11-15 | Produtos: sai o campo Impressora (sempre a Bambu Lab A1, a primeira de Config); Preparar + timelapse antes do Tempo do modelo |
| 1.34.0 | 2026-11-16 | Venda: custo de impressão (energia, mão de obra, desgaste) sai primeiro e o valor líquido devolve o bolso do Gui; ✕ Cancelar edição em Produtos; peças prontas em estoque (acerto no produto, cliente 📦 Estoque da empresa, Guardar no estoque na Produção, venda tira das prontas); orçamento sem escolher filamento |
| 1.35.0 | 2026-11-17 | Produtos: materiais da mesa inteira (como o fatiador; o painel divide pelas peças); tabela da mesa e de 1 peça com gastos, custo, venda e lucro; catálogo mostra a mesa |
| 1.36.0 | 2026-11-18 | Venda do orçamento com itens travados (sem filamento e sem adicionar item); em outro aparelho, depois do login, o painel acha sozinho o dados.json da conta |
| 1.36.1 | 2026-11-18 | Correção: no navegador do celular o login do Google dava “janela do Google fechada” antes de terminar; agora o painel espera o login voltar |
| 1.36.2 | 2026-11-25 | Orçamento para o 📦 Estoque da empresa sem validade e sem data de entrega |
| 1.37.0 | 2026-11-25 | Guardar no estoque pergunta o que a impressão gastou (peças boas, tempos, gramas) e calcula o custo real de cada peça; peças prontas em lotes com custo, a venda usa o custo do lote mais antigo; Estoque mostra peças prontas e valor |
| 1.38.0 | 2026-11-25 | Registrar produção para o estoque direto na Produção (ou Produtos › 🏭 Produzi), criando o produto ali se for novo; custo real por peça, peças prontas e produto atualizado; cartão do produto mostra prontas e custo |
| 1.39.0 | 2026-11-25 | Tempo total num campo só (no lugar de preparar + modelo); foto no Registrar produção; Produtos só com o catálogo (formulário só ao editar), produto novo pela produção |
| 1.40.0 | 2026-11-25 | Aviso para produzir: mínimo de peças prontas por produto; avisa em Geral, na Fila (com 🏭 Produzi) e no catálogo |
| 1.40.1 | 2026-11-25 | Correção: campos de gramas aceitam centésimos (113,68 g), como o fatiador mostra |
| 1.40.2 | 2026-11-25 | Correção: a linha “usa … g” do item no orçamento/venda mostra todos os filamentos e o total por peça (antes só o primeiro) |
| 1.40.3 | 2026-11-25 | Linha do item no orçamento/venda só com o total de filamento (soma das cores) e aviso se falta no estoque |
| 1.41.0 | 2026-11-27 | Orçamento: só Tempo total e Filamento total embaixo dos itens; embalagens e materiais por unidade na lista de produtos (entram no custo e no estoque) |
| 1.41.1 | 2026-11-27 | Fila de produção: tempo de impressão pela frente em dd:hh:mm |
| 1.42.0 | 2026-11-27 | Orçamento: Produto/Qtd/Preço num cabeçalho só e itens mais juntos; aviso ✅ de preço acima do sugerido |
| 1.43.0 | 2026-11-28 | Orçamento e Fila contam as peças prontas (tempo e filamento só do que falta imprimir); ＋ Vários produtos com busca; entrega sugerida; enviar orçamento como imagem com fotos |
| 1.43.1 | 2026-11-28 | ＋ Vários produtos: busca consertada, itens do orçamento já vêm marcados; sai o ＋ Adicionar produto |
| 1.43.2 | 2026-12-02 | Tempos em dias, horas e minutos; Peças prontas sem detalhe de lotes quando o custo é o mesmo |
| 1.44.0 | 2026-12-02 | Novo jeito de produzir: produto novo em Produtos; ▶ Pôr na fila (lote para estoque na Fila) e ✓ Terminou; Estoque da empresa sai do orçamento |
| 1.45.0 | 2026-12-02 | 📂 Ler o arquivo do fatiador (.gcode.3mf com todas as placas): tempo e gramas por cor preenchidos em Produtos, Produzi e Terminou |
| 1.45.1 | 2026-12-03 | Correção: material por unidade (NFC, ímã…) numa linha nova do produto mostrava “g”; agora mostra “un” |
| 1.46.0 | 2026-12-06 | Arquivo de 1 peça sozinha no produto: orçamento com menos peças que a mesa usa o custo e o tempo reais (mesas cheias + uma menor com o resto); marcas 📂 arquivo e 📂 1 peça no catálogo |
| 1.46.1 | 2026-12-06 | Orçamento: preço sugerido acompanha a quantidade (1 peça sozinha custa mais); preço digitado à mão continua |
| 1.46.2 | 2026-12-06 | Lista de produtos do orçamento sem o preço (o preço depende da quantidade) |
| 1.46.3 | 2026-12-06 | Orçamento: com mais peças que a mesa cheia o preço de cada fica no da mesa cheia (não sobe) |
| 1.47.0 | 2026-12-06 | Geral com quadro Hoje (ações do dia); agenda da impressora na Fila (quando cada pedido fica pronto, prazo); escada de preço e barra de total/custo/lucro no orçamento; filtros rápidos no catálogo |
| 1.47.1 | 2026-12-06 | Filtros do catálogo contam com a busca e mostram “limpar busca” |
| 1.48.0 | 2026-12-06 | Lucro por hora de impressora, registrar falha, preço por canal, Pix com QR, enviar catálogo em imagem, ficha do cliente, juntar por cor na fila, manutenção por horas, previsão de filamento, desfazer ao apagar, fotos mais leves e tema escuro |
| 1.49.0 | 2026-12-06 | Plano de impressão na Fila: imprime por produto na ordem do 1º pedido, junta o mesmo produto de outros pedidos sem atrasar a entrega, sugere completar a mesa para o estoque; ✓ Imprimi marca as peças nos pedidos |
| 1.50.0 | 2026-12-06 | Catálogo em imagens de status (12 produtos, só com foto); consumo real pela tomada inteligente; limpar a placa a cada mesa no custo e no tempo; manutenção por dias (lubrificar e bico toda semana) |
| 1.50.1 | 2026-12-06 | Catálogo: selo “3 por R$ 36,90 cada” com o total mais fraco embaixo |
| 1.50.2 | 2026-12-07 | Orçamento: tocar num preço da escada também troca o preço do item |
| 1.50.3 | 2026-12-07 | Correção: lucro de 1 peça sozinha (cartão e tabela por quantidade) com o preço daquela quantidade, não o da mesa cheia |
| 1.51.0 | 2026-12-07 | Resumo em abas (Mês, Dinheiro do Gui, Caixinhas, Ano): frase do mês, 4 números, cascata com barras e detalhes fechados; Gui com um número por assunto e listas fechadas |
| 1.52.0 | 2026-12-07 | Vendedor na venda (Flavia, Caique, Guilherme; lista em Config): botões “Quem vendeu”, nome na lista, totais por vendedor no mês e no Resumo, coluna no Excel |
| 1.53.0 | 2026-12-07 | Vendedor já no orçamento (obrigatório, menos para o Estoque da empresa); a venda vinda da Produção traz o vendedor |
| 1.54.0 | 2026-12-08 | Sempre a mesa inteira: preço e custo da mesa cheia em qualquer quantidade, sobra para o estoque no orçamento e no plano (chave em Config para voltar; tag git v1.53.0); crédito oculto (chave em Config) |
| 1.55.0 | 2026-12-08 | ↩️ Voltar para a produção: venda lançada por engano a partir de um pedido sai e o pedido volta para a Fila como Pronto |
| 1.55.1 | 2026-12-08 | Fila: cartão do pedido com o total de filamento, sem separar por cor |
| 1.56.0 | 2026-12-09 | Nome passa a PDV 3D; ✕ Cancelar edição na venda (em cima e embaixo do formulário) |
| 1.56.1 | 2026-12-09 | Ícone novo: caixa roxa da impressora imprimindo “3D” |
| 1.56.2 | 2026-12-09 | Ícone maior: desenho 15% maior no ícone normal e quase o dobro da área no maskable (Android); PNG 192 refeito por redução do 512 (o Chrome headless não desenha janela de 192 px) |
| 1.57.0 | 2026-12-11 | Peças montadas de várias placas: o arquivo do fatiador mostra cada placa com cores, gramas e peças contadas para conferir e editar; plano de impressão por placa (mesma placa de pedidos diferentes junta), andamento por parte no pedido, limpeza por placa no custo |
| 1.57.1 | 2026-12-11 | Pedido com peças já marcadas como impressas antes de o produto ganhar placas conta essas peças em todas as placas |
| 1.58.0 | 2026-12-11 | ✓ Imprimi editável: quantas peças saíram de cada pedido (o que falta continua no plano) e peças de outros modelos incluídas na mesma mesa (vão aos pedidos que esperam, sobra para o estoque) |
| 1.59.0 | 2026-12-13 | ✓ Imprimi: escolher o produto e depois a parte ao incluir peças de outro modelo; renomear as partes do produto montado de placas em Produtos › Editar |
| 1.60.0 | 2026-12-13 | Fila › 📋 Para finalizar: tudo que falta imprimir nos pedidos, por cor ou por produto, com ✓ Imprimi o que marquei (distribui nos pedidos, sobra ao estoque, desfazer); plano sugerido fica fechado |
| 1.60.1 | 2026-12-14 | Orçamento sem o campo Validade (dias) e sem “válido até” na lista, no Hoje e no envio ao cliente |
| 1.60.2 | 2026-12-15 | ▶ Pôr na fila (lote para o estoque) calcula tempo, filamento e custo só das peças pedidas, não da mesa inteira |
| 1.60.3 | 2026-12-21 | Tempo total e tempos de impressão em dias, horas e minutos (1d 19h 29min); abaixo de 1 hora continua com segundos |
| 1.61.0 | 2026-12-21 | 🎨 Outra cor no produto: cria o mesmo produto trocando só os filamentos (mesa, arquivo de 1 peça e placas), com nome sugerido pela cor nova |
| 1.62.0 | 2026-12-24 | Arquivo do fatiador preenche a medida de 1 peça (Tamanho e Espessura, com opção de diâmetro Ø), editável antes de salvar |
