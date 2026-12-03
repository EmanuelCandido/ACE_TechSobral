<div align="center">

# TEC SOBRAL

**Análise inteligente dos dados de estoque da loja Priscila Variedades**

[![Abrir o painel no Streamlit](https://static.streamlit.io/badges/streamlit_badge_black_white.svg)](https://acetechsobral.streamlit.app)

</div>

Tratamento e análise das abas `produto` e `movimentacao` da base simulada do TEC SOBRAL, sistema web de controle de estoque pensado para a loja Priscila Variedades, de Teresina.

- **Atividade:** ACE: Análise Inteligente de Dados
- **Curso:** Engenharia de Software, 4º período, turma 2026.2
- **Instituição:** Centro Universitário Santo Agostinho (UNIFSA), Teresina – PI
- **Professora responsável:** Ma. Heloisa Guimarães Coelho
- **Integrantes:** Arthur Andrade Lima, Emanuel Cândido da Silva Lima, Iago Franquel Freitas Sousa, João Pedro Melo Xavier e Rainan Araújo Coelho
- **Ferramentas:** Python (pandas, NumPy, Matplotlib, Seaborn e Plotly), Google Colab e Streamlit

## Entrega

| Item | Onde está |
|---|---|
| **Painel no Streamlit** | [acetechsobral.streamlit.app](https://acetechsobral.streamlit.app) |
| **Relatório final** | [docs/Relatorio_ACE_TEC_SOBRAL.docx](docs/Relatorio_ACE_TEC_SOBRAL.docx) |
| **Base de dados original** | [bases/bruta/Base_Simulada_TEC_SOBRAL_bruta.xlsx](bases/bruta/Base_Simulada_TEC_SOBRAL_bruta.xlsx) |
| **Bases de dados tratadas** | [bases/tratadas/](bases/tratadas): produtos e movimentações em CSV e Excel, e o relatório de cada etapa |
| **Notebook: produtos** | [DocumentoACE_Produto.ipynb](notebooks/DocumentoACE_Produto.ipynb) [![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/EmanuelCandido/ACE_TechSobral/blob/main/notebooks/DocumentoACE_Produto.ipynb) |
| **Notebook: movimentações** | [DocumentoACE_Movimentacao.ipynb](notebooks/DocumentoACE_Movimentacao.ipynb) [![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/EmanuelCandido/ACE_TechSobral/blob/main/notebooks/DocumentoACE_Movimentacao.ipynb) |
| **Pipeline de tratamento** | [pipeline.py](pipeline.py) |
| **Código do painel** | [app.py](app.py) e [painel/](painel) |
| **Documento do projeto (1ª entrega)** | [docs/Documento_Projeto_TEC_SOBRAL.pdf](docs/Documento_Projeto_TEC_SOBRAL.pdf) |

> [!NOTE]
> O painel usa o plano gratuito do Streamlit e dorme depois de um tempo sem visitas. Se aparecer o botão **Yes, get this app back up!**, clique nele e espere alguns segundos até o painel voltar.

**Sumário**

- [1. O projeto](#1-o-projeto)
- [2. Resultado em números](#2-resultado-em-números)
- [3. Como o trabalho evoluiu](#3-como-o-trabalho-evoluiu)
- [4. Tratamento passo a passo](#4-tratamento-passo-a-passo)
- [5. Decisões e por quê](#5-decisões-e-por-quê)
- [6. O painel (Streamlit)](#6-o-painel-streamlit)
- [7. O que ainda não foi tratado](#7-o-que-ainda-não-foi-tratado)
- [8. Como rodar](#8-como-rodar)
- [9. A pipeline](#9-a-pipeline-pipelinepy)
- [Equipe](#equipe)

---

## 1. O projeto

A loja Priscila Variedades, de Teresina, controla o estoque olhando as prateleiras todo dia. Não há registro de entradas, vendas ou correções, então a falta de um produto só é percebida quando ele já acabou. O TEC SOBRAL é um sistema web que registra cada movimentação, mostra quanto há de cada produto e avisa quando algo está acabando.

Como a loja não tem histórico registrado, a equipe trabalha com a planilha `bases/bruta/Base_Simulada_TEC_SOBRAL_bruta.xlsx`, uma base simulada, criada pela equipe, que imita o que o sistema guardaria. Ela tem seis abas:

| Aba | Linhas | O que guarda |
|---|---:|---|
| `produto` | 147 | Itens da loja, com cor, tamanho, preços e estoque |
| `movimentacao` | 20.349 | Entradas, saídas e correções de estoque |
| `categoria` | 10 | Grupos dos produtos (Papelaria, Ferragens...) |
| `usuario` | 4 | Funcionários que usam o sistema |
| `log_alteracao` | 362 | Quem mudou o quê |
| `backup` | 365 | Uma cópia de segurança por dia |

**Escopo:** as abas `produto` e `movimentacao`, que são as que alimentam o estoque e os relatórios. A aba `categoria` é usada só para mostrar o nome das categorias no painel.

**Objetivo:** deixar os dados organizados e confiáveis, para que o estoque e os relatórios mostrem a situação real da loja. Na prática, isso significa:

- encontrar os erros da base original (informações faltando, linhas repetidas, escritas diferentes);
- padronizar a escrita, para que "SAIDA", "saída" e "VENDA" contem como a mesma coisa;
- retirar as repetições e tratar os valores muito fora do normal;
- criar gráficos e resumos que ajudem a entender o movimento da loja;
- entregar uma base limpa, pronta para ser usada pelo sistema.

---

## 2. Resultado em números

| | Produtos | Movimentações |
|---|---:|---:|
| Linhas na planilha bruta | 147 | 20.349 |
| Linhas duplicadas removidas | 4 | 40 |
| Valores extremos removidos | 5 | 1.048 |
| **Linhas na base tratada** | **138** | **19.261** |
| Registros mantidos | 93,9% | 94,7% |

O que as bases tratadas mostram:

- **93% das movimentações são saídas** (17.949 de 19.261). Há 1.088 entradas e 224 correções.
- Em unidades, saíram 22.399 e entraram 11.462. As correções somam +80, porque as positivas e as negativas se compensam.
- **94% das movimentações são de até 3 unidades.**
- O produto mais movimentado é a **caneta esferográfica**, com 1.996 unidades.
- O estoque vale **R$ 12.376,94** (quantidade atual × preço de venda). **Utilidades domésticas** é a categoria com mais valor: R$ 2.114,11, ou 17% do total.
- O preço de venda acompanha o de compra (**correlação de 0,99**). Os produtos mais caros tendem a ter estoque menor (correlação de −0,39 com o preço de compra e −0,41 com o de venda).
- Nas movimentações, quantidade, preço e saldo quase não se explicam entre si: a correlação mais forte é −0,30, entre preço unitário e saldo.

---

## 3. Como o trabalho evoluiu

### 3.1 Diagnóstico

O primeiro passo foi contar os problemas diretamente na planilha original, antes de corrigir qualquer coisa:

| Problema | Onde | Quantidade |
|---|---|---|
| Linhas repetidas | Movimentações e produtos | 40 e 4 |
| Informação faltando | ID do produto, preço, cor e tamanho | 142, 400, 86 e 115 |
| Escrita diferente | Tipo de movimentação, cor e tamanho | 13 formas de escrever o tipo |
| Preço ou data em formato diferente | Preços e datas | 1.015 preços e 2.913 datas |
| Sinal errado | Quantidade das saídas | 175 |
| Estoque abaixo de zero | Movimentações | 155 |
| Valores muito fora do padrão (z-score acima de 3) | Movimentações e produtos | 1.049 e 6 |

As contagens são da planilha original, antes de qualquer correção. Por isso algumas diferem um pouco das etapas da seção 4, que trabalham sobre a base já sem repetições: no tratamento, o z-score é calculado de novo e remove 1.048 movimentações e 5 produtos.

Exemplos do que foi encontrado:

- o tipo de movimentação deveria ter três valores, mas aparece de 13 jeitos: `SAIDA`, `saída`, `Saida`, `VENDA`, `ENT`, `ajuste`, `Correção`...;
- a mesma cor escrita como `PRETA`, `Preta`, `preta`, `PRETO` e `Preto`;
- preços como texto, alguns com `R$` na frente e outros com vírgula decimal (`3,59`);
- uma venda de 540 unidades de uma vez só.

### 3.2 Notebooks de tratamento

O tratamento foi desenvolvido no Google Colab, em um notebook por aba, na pasta [`notebooks/`](notebooks). Cada etapa é uma função, explicada em um texto antes dela ou em comentários no próprio código, e uma função `pipeline` chama todas na ordem. Os notebooks também geram os gráficos da análise, a normalização, a padronização e a matriz de correlação.

Usando os notebooks, apareceram quatro limitações:

1. **Dependiam do Google Drive.** A planilha precisava estar em `MyDrive/TrabalhoACE_TratamentodeDados`, e o código só rodava dentro do Colab.
2. **O resultado só saía por download manual.** A base tratada era baixada pelo navegador, em uma célula no fim de cada notebook.
3. **A ordem das células importava.** Rodar a célula de correlação sem as anteriores dava `NameError: name 'dados' is not defined`.
4. **Os números estavam espalhados** em saídas de células, sem um resumo único de quantas linhas cada etapa tirou.

### 3.3 Versão consolidada

Para resolver essas limitações sem mudar o tratamento que o grupo definiu, a versão final acrescenta:

- **`pipeline.py`:** repete os dois notebooks na mesma ordem, lendo a planilha de `bases/bruta/`, e salva as bases tratadas em `bases/tratadas/`. Roda com um comando e sempre chega aos mesmos números.
- **Um relatório da pipeline** (`bases/tratadas/relatorio_pipeline.json`), com as linhas antes e depois de cada etapa e o que ela fez.
- **Um painel em Streamlit**, que apresenta o tratamento e as duas bases para quem não vai abrir o código.

A pipeline foi conferida contra os notebooks etapa por etapa: as contagens de duplicatas, sinais corrigidos, preços convertidos, valores extremos, linhas finais, correlações e o valor total do estoque são os mesmos.

```mermaid
flowchart LR
    A["Planilha bruta<br/>bases/bruta/"] --> B["pipeline.py"]
    B --> C["bases/tratadas/<br/>CSVs, Excel e relatório"]
    C --> D["Painel Streamlit<br/>app.py"]
```

---

## 4. Tratamento passo a passo

As etapas abaixo são as dos notebooks, na ordem em que rodam. A ordem importa: por exemplo, as duplicatas só são removidas depois da padronização dos textos, para que `SAIDA` e `saida` na mesma linha contem como repetição.

### 4.1 Aba `produto` (147 → 138 linhas)

| Etapa | O que faz | Resultado |
|---|---|---|
| Padronização dos textos | Em `nome`, `cor` e `tamanho`: tira espaços nas pontas, passa para minúsculas e remove acentos | Nomes distintos: 110 → 99. Cores: 27 → 18. Tamanhos: 12 → 9 |
| Conversão dos preços | Em `preco_compra` e `preco_venda`: tira o `R$`, troca vírgula por ponto e converte para número | 13 e 14 valores no formato `R$ 30,49` convertidos |
| Remoção de duplicatas | Remove linhas idênticas em todas as colunas, mantendo a primeira | 4 removidas (147 → 143) |
| Verificação de nulos | Só conta, não altera | 83 nulos em `cor` e 112 em `tamanho`, mantidos |
| Remoção de valores extremos | Remove a linha se o z-score passar de 3 em `quantidade_atual`, `preco_compra` ou `preco_venda` | 5 removidos (143 → 138): três mochilas escolares, pelo preço, e o caderno brochura e a esponja dupla face, pelo estoque |
| Valor em estoque | Cria `valor_total_estoque` = `quantidade_atual` × `preco_venda` | Total de R$ 12.376,94. A base passa a ter 13 colunas |

### 4.2 Aba `movimentacao` (20.349 → 19.261 linhas)

| Etapa | O que faz | Resultado |
|---|---|---|
| Padronização dos textos | Em `tipo` e `nome_produto`: espaços, minúsculas e acentos | Tipos: 13 → 6 grafias. Nomes de produto continuam 102, agora no mesmo padrão da aba `produto` |
| Remoção de duplicatas | Remove linhas idênticas em todas as colunas | 40 removidas (20.349 → 20.309). Nenhum `id_movimentacao` se repete depois |
| Unificação dos tipos | `ent` → `entrada`, `venda` → `saida`, `ajuste` → `correcao` | Restam 3 tipos |
| Correção do sinal | Saídas com quantidade negativa passam a positivas | 175 corrigidas |
| Conversão do preço unitário | Troca vírgula por ponto e converte para número | 1.015 preços convertidos. 400 ausentes ficam ausentes |
| Remoção de valores extremos | Remove a linha se o z-score passar de 3 em `quantidade`, `preco_unitario` ou `saldo_apos` | 1.048 removidas (748 saídas, 299 entradas e 1 correção) |

Na prática, os limites do z-score ficaram perto de 25,9 unidades, R$ 32,14 de preço e saldo 56.

### 4.3 Análise feita sobre as bases tratadas

Os notebooks também calculam, sem gravar na base tratada:

- **Normalização min-max** para o intervalo de −1 a 1: `2 × (valor − mínimo) / (máximo − mínimo) − 1`;
- **Padronização z-score**: `(valor − média) / desvio-padrão`;
- **Correlação de Pearson** entre as colunas numéricas;
- gráficos de top produtos, quantidade por tipo, quantidade × saldo, custo × venda, estoque por categoria e distribuição de preços.

Tudo isso aparece no painel.

---

## 5. Decisões e por quê

| Decisão | Por quê |
|---|---|
| **Remover valores extremos com z-score acima de 3**, em vez de decidir caso a caso como previa o diagnóstico | Uma regra única é reproduzível e fácil de explicar. O custo é tirar alguns registros que parecem válidos: a esponja dupla face perdeu 242 movimentações, e as mochilas parecem produtos reais de preço alto. A remoção reduz a influência dos extremos, mas deixa lacunas no histórico desses produtos |
| **Manter as correções negativas** | Uma correção pode reduzir o estoque de verdade (produto avariado, vencido, furtado). Só as saídas negativas foram tratadas como erro de digitação, porque uma saída sempre tira produto do estoque |
| **Não estimar preços ausentes** | Inventar um preço mudaria os totais sem base nos dados. Os 400 preços ausentes continuam ausentes, e os cálculos com preço ignoram essas linhas |
| **Manter os nulos de cor e tamanho** | Esses atributos não se aplicam a todo produto: um martelo não tem tamanho e uma peteca não tem cor |
| **Remover acentos e usar minúsculas** | É a forma mais simples de fazer `Camiseta básica` e `camiseta basica` serem o mesmo valor. O efeito colateral é que os nomes ficam sem acento na base tratada |
| **Padronizar antes de remover duplicatas** | Linhas que só diferem na escrita (`SAIDA` e `saida`) também são repetições |
| **Normalização e padronização só para análise** | A base tratada guarda os valores originais, que são os que o sistema usa. As escalas servem para comparar colunas, não para registrar o estoque |
| **A pipeline repete os notebooks sem tratamentos novos** | O painel e os arquivos precisam mostrar os mesmos números que o grupo documentou. Os pontos ainda em aberto ficaram listados (seção 7), não corrigidos às escondidas |

---

## 6. O painel (Streamlit)

O painel está publicado em [acetechsobral.streamlit.app](https://acetechsobral.streamlit.app) e mostra o tratamento e as duas bases para quem não vai abrir o código.

### 6.1 Telas

| Tela | O que mostra |
|---|---|
| **Visão geral** | Antes e depois de cada base, quatro números principais e a lista do que ainda não foi tratado |
| **Tratamento** | Gráfico das linhas removidas por etapa, a tabela das etapas, normalização e padronização (min-max e z-score) e o download das bases tratadas |
| **Produtos** | Filtros por categoria e nome; número de produtos, unidades, valor em estoque e produtos sem estoque; valor por categoria, compra × venda, distribuição do preço de venda, correlação e o cadastro tratado |
| **Movimentações** | Filtros por tipo, categoria e produto; unidades que saíram, entraram e o saldo das correções; os 10 produtos mais movimentados, unidades por tipo, mapa de quantidade × saldo, correlação e a tabela tratada |

| Visão geral | Tratamento |
|---|---|
| ![Tela Visão geral do painel](docs/prints/painel_visao_geral.png) | ![Tela Tratamento do painel](docs/prints/painel_tratamento.png) |
| **Produtos** | **Movimentações** |
| ![Tela Produtos do painel](docs/prints/painel_produtos.png) | ![Tela Movimentações do painel](docs/prints/painel_movimentacoes.png) |

### 6.2 Decisões do painel

- **Pensado para quem avalia o trabalho, no computador**, com tom de apresentação para cliente: o resultado primeiro e rótulos em português comum ("Preço de venda", não `preco_venda`). Nomes de coluna aparecem só nas tabelas e na tela de Tratamento, onde servem para conferir com os notebooks.
- **Título do gráfico diz a conclusão** ("Maior valor: Utilidades domésticas") e é recalculado quando os filtros mudam.
- **Nome da categoria no lugar do número.** As movimentações não têm a categoria, mas o milhar do código do produto é a categoria (4014 → 4) em todas as linhas cujo produto está no cadastro. As 142 linhas sem `id_produto` são de três produtos que não estão no cadastro (cabo micro USB, kit panelinhas e ioiô): para elas, a categoria vem só do código e combina com o nome (Eletrônicos e Brinquedos).
- **Quantidade × saldo como mapa de densidade**, não como gráfico de dispersão: com 19 mil pontos sobrepostos, a dispersão esconde onde está a maioria.
- **Visual sóbrio**: fundo quase branco, um azul de destaque, fonte IBM Plex Sans e uma cor fixa por tipo de movimentação (saída azul, entrada laranja, correção verde-água). A paleta foi testada para daltonismo. Cores e fonte ficam em `.streamlit/config.toml` e `painel/tema.py`.
- **"Valores extremos"** é o nome usado em todo o painel para os outliers.

### 6.3 Situações cobertas

- **Pasta `bases/tratadas/` ausente:** o painel roda a pipeline sozinho na primeira abertura.
- **Planilha ausente ou com abas renomeadas:** mensagem de erro dizendo o que falta e como conferir.
- **Filtro sem resultado:** aviso com o botão "Limpar filtros". Se a busca for de um produto que saiu como valor extremo, o aviso explica isso.
- **Filtro com poucos registros:** a correlação dá lugar a um aviso quando há menos de 3 registros.
- **Pipeline rodada de novo:** o painel lê a versão nova sem precisar reiniciar.

### 6.4 Versão publicada

O app roda no Streamlit Community Cloud, ligado ao ramo `main` deste repositório: cada push atualiza o painel. No plano gratuito, ele dorme depois de um tempo sem visitas (veja o aviso em [Entrega](#entrega)).

---

## 7. O que ainda não foi tratado

Pontos que o diagnóstico ou os notebooks encontraram e que continuam na base tratada:

- **Data e hora** das movimentações continuam como texto, em três formatos: `2025-10-01 08:08:36` (16.530 linhas), `01/10/2025 08:26` (2.319) e só a data (412). Por isso o painel não tem gráfico por mês.
- **152 movimentações** terminam com saldo negativo.
- **393 movimentações** estão sem preço unitário e **142** sem o ID do produto. Essas 142 são de três produtos que não estão no cadastro: cabo micro USB, kit panelinhas e ioiô.
- **1.010 movimentações** são de produtos que saíram do cadastro como valores extremos.
- **`estoque_minimo`** continua como texto, com valores como `sem` e `-` em 12 produtos.
- **Cor e tamanho** ainda têm formas equivalentes separadas: `preto` e `preta`, `branco` e `branca`, `g` e `grande`.
- **15 nomes** aparecem com mais de um código, somando 57 produtos (por exemplo, a camiseta básica tem 8 códigos, um por cor e tamanho). Pode ser só variação de cor ou tamanho, mas vale conferir.

Os modelos de previsão de demanda e de alerta de falta de produto, previstos no documento do projeto, não foram feitos nesta etapa: eles precisam de uma data única por movimentação para montar a série no tempo.

---

## 8. Como rodar

### 8.1 No computador

Precisa de Python 3.10 ou mais novo (testado com 3.12).

```bash
pip install -r requirements.txt
python pipeline.py      # opcional: as bases tratadas já estão em bases/tratadas/
streamlit run app.py
```

O painel abre em `http://localhost:8501`. Se a pasta `bases/tratadas/` for apagada, o painel gera as bases sozinho na primeira abertura.

### 8.2 Os notebooks, no Google Colab

1. Salve `bases/bruta/Base_Simulada_TEC_SOBRAL_bruta.xlsx` no seu Google Drive, na pasta `MyDrive/TrabalhoACE_TratamentodeDados`.
2. Abra o notebook pelo botão **Open in Colab** da tabela [Entrega](#entrega).
3. Rode as células de cima para baixo (*Ambiente de execução → Executar tudo*). A célula de leitura pede permissão para acessar o Drive.

---

## 9. A pipeline (`pipeline.py`)

```bash
python pipeline.py
```

Lê `bases/bruta/Base_Simulada_TEC_SOBRAL_bruta.xlsx`, trata as duas abas e grava em `bases/tratadas/`:

| Arquivo | Conteúdo |
|---|---|
| `produto_tratado.csv` | 138 produtos, 13 colunas |
| `movimentacao_tratada.csv` | 19.261 movimentações, 11 colunas |
| `Base_TEC_SOBRAL_tratada.xlsx` | As duas bases, uma por aba |
| `categoria.csv` | Os 10 nomes de categoria |
| `relatorio_pipeline.json` | Data de geração e, para cada etapa, linhas antes, linhas depois e o que foi feito |

Os CSVs saem em UTF-8 com BOM, para os acentos abrirem certo no Excel.

Para usar outra planilha ou outra pasta de saída:

```bash
python pipeline.py --planilha caminho/da/planilha.xlsx --saida outra_pasta
```

**Como o código está organizado:**

- `padronizar_texto`, `zscore`, `normalizar_min_max` e `marcar_outliers` são as operações usadas pelas duas abas;
- `tratar_produto` e `tratar_movimentacao` fazem as etapas da seção 4, na mesma ordem dos notebooks, e anotam cada uma no relatório;
- `executar` lê a planilha, chama as duas funções e grava os arquivos.

---

## Equipe

Alunos do 4º período de Engenharia de Software da UNIFSA, turma 2026.2.

| | Integrante | GitHub |
|:---:|---|---|
| <img src="https://github.com/arthurandrade76.png?size=96" width="48" alt="Arthur Andrade Lima"> | **Arthur Andrade Lima** | [arthurandrade76](https://github.com/arthurandrade76) |
| <img src="https://github.com/EmanuelCandido.png?size=96" width="48" alt="Emanuel Cândido da Silva Lima"> | **Emanuel Cândido da Silva Lima** | [EmanuelCandido](https://github.com/EmanuelCandido) |
| <img src="https://github.com/IagoFranquel.png?size=96" width="48" alt="Iago Franquel Freitas Sousa"> | **Iago Franquel Freitas Sousa** | [IagoFranquel](https://github.com/IagoFranquel) |
| <img src="https://github.com/JoaoPedroXav.png?size=96" width="48" alt="João Pedro Melo Xavier"> | **João Pedro Melo Xavier** | [JoaoPedroXav](https://github.com/JoaoPedroXav) |
| <img src="https://github.com/RainanCoelho.png?size=96" width="48" alt="Rainan Araújo Coelho"> | **Rainan Araújo Coelho** | [RainanCoelho](https://github.com/RainanCoelho) |

Orientação: Profa. Ma. Heloisa Guimarães Coelho.
