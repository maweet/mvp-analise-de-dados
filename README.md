# Análise exploratória e pré-processamento da cobertura vacinal contra o sarampo nos municípios brasileiros (2013–2022)

**Autora:** Marina Araujo Gonzaga  
**Versão:** 17/12/2026 — v1.0  
**Notebook no Google Colab:** [Abrir MVP_Analise_Dados_Vacinacao_v1.ipynb](https://colab.research.google.com/drive/13OTz7gJw7_Qbt33mupmU0cjgaB29gxfc?usp=sharing)

---

## Sobre o projeto

Este repositório reúne o código e os dados públicos utilizados no **MVP de Análise de Dados e Boas Práticas**, com foco em pré-processamento e análise exploratória da cobertura vacinal contra o sarampo nos municípios brasileiros entre **2013 e 2022**.

* **Unidade de observação:** município-ano (`5.570` municípios ativos × `10` anos = `55.700` registros na base integrada `df_mvp`).
* **Indicadores analisados:**
  * **TVD1:** 1ª dose da vacina Tríplice Viral (sarampo, caxumba e rubéola);
  * **TVD2:** 2ª dose da vacina Tríplice Viral;
  * **SCRVZ:** vacina Tetraviral (sarampo, caxumba, rubéola e varicela).
* **Escopo:** exclusivamente descritivo e exploratório (não há modelagem preditiva nem variável-alvo).

---

## Arquivos do repositório

| Arquivo | Descrição |
| :--- | :--- |
| `MVP_Analise_Dados_Vacinacao_v1.ipynb` | Notebook principal (análise exploratória, gráficos, pré-processamento D1–D3 e conclusões). |
| `TVD1_ANO_MUNICIPIO.csv` | Dados brutos de cobertura vacinal da Tríplice Viral — 1ª dose (1999–2022; recorte usado: 2013–2022). |
| `TVD2_ANO_MUNICIPIO.csv` | Dados brutos de cobertura vacinal da Tríplice Viral — 2ª dose (2013–2022). |
| `Tetraviral_SCRVZ_ANO_MUNICIPIO.csv` | Dados brutos de cobertura vacinal da Tetraviral (2013–2022). |

*Formato dos CSVs:* codificação `latin1` e delimitador `;`.

---

## Fonte dos dados

* **Origem:** Sistema de Informações do Programa Nacional de Imunizações (SI-PNI), via DATASUS / TABNET ([tabnet.datasus.gov.br](http://tabnet.datasus.gov.br/cgi/dhdat.exe?bd_pni/cpnibr.def)).
* **Data de extração:** 13/09/2026.
* **Condições de uso:** dados públicos, agregados por município e ano, sem identificação individual.

---

## Principais decisões de pré-processamento

* **D1 — Padronização e formato *long*:** remoção da linha `"Total"`, limpeza dos nomes municipais, extração das chaves territoriais (`cod_ibge_6`, `nome_municipio`, `cod_uf`, `uf`, `regiao`), conversão dos percentuais para `float` e transformação de formato largo (*wide*) para longo (*long*) no período 2013–2022.
* **D2 — Integração das bases:** *inner join* pela chave `(cod_ibge_6, ano)`, mantendo os `5.570` municípios ativos presentes nas três bases e removendo o registro extinto `431453 PINTO BANDEIRA (EXTINTO)` (presente apenas em TVD1, com zero em todos os anos do recorte).
* **D3 — Valores acima de 100% e sensibilidade:** manutenção dos valores originais publicados pelo DATASUS nas colunas principais (`cobertura_*`) e criação das colunas auxiliares `cobertura_*_teto100` (teto em 100%) e `meta95_*` (atingimento da meta de 95%) para análise de sensibilidade.

---

## Principais achados (descritivos)

* **Evolução temporal da TVD1 (H1):** mediana municipal acima ou igual à meta de 95% entre 2013 e 2016 (pico de `114,16%` em 2014), queda em 2017 (`92,50%`), leve recuperação em 2018–2019 (`97,37%` e `97,91%`), forte recuo em 2020–2021 (mínimo de `85,67%` em 2021, com `33,23%` dos municípios na meta) e recuperação parcial em 2022 (`92,48%`).
* **Diferenças regionais e entre doses (H1 e H2):** no acumulado 2013–2022, Centro-Oeste (`100,00%`), Sudeste (`100,00%`) e Sul (`98,78%`) registram as maiores medianas de TVD1, enquanto Nordeste (`95,44%`) e Norte (`90,21%`) ficam abaixo. Em todas as regiões, a TVD2 (mediana geral `80,47%`) é menor que a TVD1 (`97,81%`), e a SCRVZ apresenta a maior dispersão (`35,71%`, com `5.537` registros zerados).
* **Sensibilidade (D3):** limitar valores acima de 100% reduz a média da TVD1 de `101,62%` para `89,11%`, mas não altera a mediana geral do período nem o percentual de registros município-ano na meta de 95%.

*Nota metodológica:* os arquivos do TABNET trazem apenas o percentual calculado (sem número de doses nem população-alvo), portanto as estatísticas são **não ponderadas** e não permitem inferências causais ou acompanhamento individual (abandono vacinal).

---

## Como reproduzir

Não é necessário baixar os arquivos CSV manualmente. Basta abrir o notebook pelo link do Google Colab no topo deste README (ou baixar `MVP_Analise_Dados_Vacinacao_v1.ipynb`) e executar as células em ordem a partir da **Seção 3** — os três CSVs são carregados diretamente via URL `raw` deste repositório.

Principais bibliotecas utilizadas: `pandas`, `numpy`, `matplotlib` e `seaborn`.

---

## Referências

* **BRASIL. Ministério da Saúde. DATASUS / SI-PNI (TABNET).** Imunizações — Cobertura vacinal por município. Disponível em: http://tabnet.datasus.gov.br/cgi/dhdat.exe?bd_pni/cpnibr.def. Data de extração: 13/09/2026.
* **BRASIL. Ministério da Saúde. Boletim Epidemiológico Mercosul – COVIGSAL.** Brasília: Ministério da Saúde, 2025. Disponível em: https://www.gov.br/saude/pt-br/centrais-de-conteudo/publicacoes/boletins/epidemiologicos/especiais/2025/boletim-epidemiologico-mercosul-covigsal.pdf. Acesso em: 20/09/2026.
* **INSTITUTO BRASILEIRO DE GEOGRAFIA E ESTATÍSTICA (IBGE).** Códigos dos municípios. Rio de Janeiro: IBGE, [s. d.]. Disponível em: https://www.ibge.gov.br/explica/codigos-dos-municipios.php. Acesso em: 07/12/2026.

## Declaração de uso de IA

Ferramentas de Inteligência Artificial generativa (**Google Gemini** e **ChatGPT / OpenAI**) foram utilizadas como apoio técnico para revisão da estrutura das seções, depuração de código Python (`pandas`, `matplotlib`, `seaborn`) e revisão de redação e consistência do texto.
