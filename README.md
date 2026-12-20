


# MVP PUC RIO Sprint 3: Análise de Dados e Boas Práticas
### Análise de Eficiência Energética e Gasto Energético em Condicionadores de Ar (INMETRO: 2023 vs. 2025)

Aluno: Gabriel Pinto de Lira do Nascimento Matricula: 4052026000244

Pós Graduação em Machine Learning e Analytics | Sprint 3

MVP - Setembro de 2026

# MVP — Pós-Graduação em Análise de Dados (PUC)

Repositório de engenharia, pré-processamento, auditoria de qualidade, análise exploratória comparativa e valoração financeira (tarifa Light RJ 2026) das tabelas públicas do **Programa Brasileiro de Etiquetagem (PBE/INMETRO)** para **condicionadores de ar**.

---

## 1. Resumo Executivo

Em 2023 fiz uma pesquisa sobre ar condicionado, pois mudei de apartamento e comprei equipamentos novos.  Por conta disso tive acesso a uma base de dados do Inmetro que não existe mais, e consegui comparar com a base de 2025 e analisar a evolução da amostra de equipamentos testados além de ter observado insconsistências que foram tratadas nesse projeto. 

Escolhi como tema então a analisa da evolução tecnológica, regulatória e de eficiência energética do catálogo brasileiro de condicionadores de ar certificados pelo INMETRO entre **2023** e **2025**.

Com a aproximação de regras mais rígidas de etiquetagem — passando da referência de $\text{IDRS} \ge 5,50\text{ Wh/Wh}$ (2023–2025) para $\text{IDRS} \ge 7,00\text{ Wh/Wh}$ nos novos critérios de Classe A em Splits (2026+) —, o estudo responde a três perguntas centrais:

**1. Como o catálogo evoluiu em volume, distribuição de IDRS, rotação variável (*inverter*) e fluido refrigerante (R-32 vs. R-410A)?**
   (inverter é um modo de equipamento mais economico que varia a rotação do motor de acordo com o uso, e não a plena capacidade como era antes. O Fluido R-32 é um padráo de gás mais recente e mais ecológico sendo sens[ivelmente menos prejudicial a camada de ozonio por exemplo e sendo mais eficiente energëticamente)
   
**3. Quais atributos técnicos explicam a eficiência e por que a comparação só é válida dentro da mesma faixa de capacidade ($\text{Btu/h}$)?**

**4. Qual é a economia financeira potencial anual ao escolher modelos mais eficientes em comparação à referência fixa de 2023 (cenário tarifário Light RJ 2026)?**

---

## 2. Hipóteses do MVP

- **H1 — Evolução regulatória e de portfólio ($2023 \rightarrow 2025$):** O catálogo certificado cresceu e deslocou sua distribuição de IDRS para patamares mais altos, reduzindo drasticamente a cauda de modelos antigos de baixa eficiência (velocidade fixa e R-410A).
- **H2 — Consistência técnica por segmento:** Indicadores técnicos (Tipo, Rotação e Fluido Refrigerante) explicam parte relevante do IDRS, mas comparações de consumo e eficiência só são válidas dentro da mesma faixa de $\text{BTU/h}$ e tipo, evitando confusão de escala (ex.: *Split Hi-Wall* vs. *Janela*).
- **H3 — Retorno financeiro marginal (simulação 1, 5 e 10 anos):** Um IDRS superior dentro do mesmo segmento tende a reduzir o custo energético anual; contudo, na camada de preços majoritariamente sintética (`Origem_Preco`), o *payback* deve ser tratado apenas como simulação marginal de cenários, nunca como cotação oficial de varejo.

---

## 3. Fontes de Dados e Reprodutibilidade

- **Base 2025:** Obtida diretamente do portal oficial do INMETRO: condicionadores-de-ar.pdf (e versionada em CSV no repositório do projeto para garantir reprodutibilidade sem depender do PDF remoto).
https://www.gov.br/inmetro/pt-br/assuntos/regulamentacao/avaliacao-da-conformidade/programa-brasileiro-de-etiquetagem/tabelas-de-eficiencia-energetica/condicionadores-de-ar/condicionadores-de-ar.pdf/view


- **Base 2023:** Baixada originalmente do mesmo portal oficial do PBE/INMETRO (v. 22/12/2023), porém o link/arquivo original de 2023 não está mais disponível para download direto no site do INMETRO — o órgão passou a exibir apenas as tabelas mais recentes/vigentes. Por esse motivo, a cópia local obtida previamente foi preservada e versionada no repositório público do projeto no GitHub (Condicionadores de ar_IRDS_2023_Inmetro.csv).

Os dados brutos são carregados diretamente via URL pública (`raw.githubusercontent.com`), sem dependência de credenciais ou caminhos locais:

| Base | Origem | URL Pública | Escopo Bruto |
| :--- | :--- | :--- | :--- |
| **INMETRO 2023** | PBE/INMETRO (v. 22/12/2023) | `Condicionadores de ar_IRDS_2023_Inmetro.csv` | 514 linhas válidas (pós-cabeçalho) $\times$ 24 colunas |
| **INMETRO 2025** | PBE/INMETRO (PDF extraído) | `condicionadores_de_ar_2025_IRDS_inmetro.csv` | 1.511 registros $\times$ 28 colunas (1.508 após deduplicação exata) |

### Padrão Visual dos Gráficos
Para facilitar a leitura imediata em todo o notebook:
- **2023:** Cinza médio (`#94a3b8`)
- **2025:** Azul saturado (`#1d4ed8`)
- **Valoração de Economia:** Degradê sequencial amarelo claro $\rightarrow$ vermelho sangue

---

## 4. Decisões Técnicas e Auditoria de Qualidade (D1–D3)

- **D1 — Correção de escala anômala no IDRS (CONSUL: $55,00 \rightarrow 5,50\text{ Wh/Wh}$):**
  - Dois registros da marca **CONSUL** (`CBR09C/CBS09C` e `CBR12C/CBS12C`) apresentaram erro de formatação decimal ($\text{IDRS} = 55,00$). A correção foi aplicada em coluna derivada (`IDRS_corrigido`), mantendo `IDRS_bruto` e a *flag* `Flag_IDRS_55_corrigido` intactas para rastreabilidade.
- **D2 — Deduplicação, padronização de chaves e sinalização de BTU truncado:**
  - Normalização de `Marca` (ex.: unificação de `KOMECO` e `Komeco`), remoção de 3 duplicatas exatas em 2025 ($1.511 \rightarrow 1.508$), e sinalização dos 3 registros da **GREE** com capacidade truncada ($12$, $30$, $120\text{ Btu/h}$) via `Flag_BTU_truncado`.
- **D3 — Separação estrita da camada de preços sintéticos:**
  - Na planilha auxiliar de preços (1.470 modelos), apenas 23 registros possuem origem `existente_planilha` (demais são estimativas/sintéticos). Por transparência metodológica, a simulação de *payback* permanece separada da análise principal do INMETRO.

---

## 5. Principais Achados Comparativos (2023 vs. 2025)

| Indicador / Métrica | Base 2023 ($n=514$)* | Base 2025 ($n=1.508$)* | Variação ($2023 \rightarrow 2025$) |
| :--- | :---: | :---: | :---: |
| **IDRS Médio ($\text{Wh/Wh}$)** | $5,62$ | $6,06$ | $+0,44\text{ Wh/Wh}$ |
| **IDRS Mediano ($\text{Wh/Wh}$)** | $5,70$ | $5,77$ | $+0,07\text{ Wh/Wh}$ |
| **IDRS — $Q_1 / Q_3$ ($\text{Wh/Wh}$)** | $5,50 / 6,31$ | $5,50 / 6,50$ | $0,00 / +0,19\text{ Wh/Wh}$ |
| **Modelos com Nota A** | $85,88\%$ (444)* | $92,98\%$ (1.405)* | $+7,10\text{ p.p.}$ |
| **Modelos com $\text{IDRS} \ge 7,0\text{ Wh/Wh}$** | $13,60\%$ ($\approx 70$) | $22,10\%$ ($\approx 333$) | $+8,50\text{ p.p.}$ |
| **Velocidade Variável (*Inverter*)** | $80,00\%$ | $98,50\%$ | $+18,50\text{ p.p.}$ |
| **Fluido Refrigerante R-32** | $36,40\%$ | $83,60\%$ | $+47,20\text{ p.p.}$ |

*\*Nota: contagens exatas de rótulos brutos (517 / 1.511) e tabela deduplicada (514 / 1.508) estão documentadas nas células de auditoria do notebook.*

### Síntese dos Resultados
- **Salto tecnológico:** A velocidade fixa caiu de ~20% em 2023 para apenas 1,52% (23 modelos) em 2025, enquanto o fluido R-32 saltou de ~36% para 83,6%.
- **Régua regulatória:** Como 92,98% da base de 2025 já está concentrada na Nota A, o corte $\text{IDRS} \ge 7,00\text{ Wh/Wh}$ discrimina com muito mais nitidez o avanço real do topo de eficiência ($+8,50\text{ p.p.}$).
- **Valoração Financeira (Light RJ 2026):** Referência tarifária baseada na REH ANEEL nº 3.571/2026 (tarifa base sem tributos: $\text{R\$ } 0,88056/\text{kWh}$; tarifa efetiva média adotada: $\text{R\$ } 1,235/\text{kWh}$). A economia anual foi calculada contra uma referência fixa (o pior modelo de 2023 na mesma faixa de BTU):

$$\text{Economia Anual (R\$)} = \max\left(0,\; \text{Consumo}_{\text{pior 2023 da faixa}} - \text{Consumo}_{\text{modelo}}\right) \times \text{Tarifa (R\$/kWh)}$$

---

## 6. Estrutura do Repositório e Artefatos Gerados

```text
mvp_puc_analytics/
├── Condicionadores de ar_IRDS_2023_Inmetro.csv      # Base bruta 2023
├── condicionadores_de_ar_2025_IRDS_inmetro.csv      # Base bruta 2025
├── README.md                                        # Este documento
├── [notebook_principal].ipynb                       # Pipeline completo (Google Colab)
└── outputs/                                         # Gerados na execução do notebook
    ├── inmetro_2023_preprocessado.csv
    ├── inmetro_2025_preprocessado.csv
    ├── inmetro_2023_2025_comparativo.csv
    ├── economia_light_2026_comparativo_fixo2023_por_btu.csv
    ├── modelos_mais_economicos_2025_por_btu.csv
    ├── comparativo_2023_vs_2025.png
    ├── distribuicao_global_idrs_cortes_55_70.png
    ├── dispersao_2025_e_economia_pct_por_btu.png
    ├── histograma_faixas_economia_light_2026.png
    └── multiplos_pequenos_economia_por_btu_2023_vs_2025.png
```

---

## 7. Como Executar (Reprodutibilidade)

1. Abra o notebook principal no Google Colab.
2. Certifique-se de que as bibliotecas abaixo estão disponíveis no ambiente:
   - `pandas`, `numpy`, `matplotlib`, `seaborn`, `scikit-learn`
3. Execute `Runtime > Restart and run all` (*Ambiente de execução > Reiniciar e executar tudo*).
4. Todos os dados são lidos automaticamente via GitHub e todos os CSVs/PNGs de saída são gerados na sessão (com semente fixa `SEED = 42`).

---

## 8. Limitações Conhecidas

- **Catálogo $\ne$ Market Share:** As tabelas do INMETRO listam modelos homologados, não volume de vendas ou consumo real da frota instalada no país.
- **Anomalias na fonte pública:** Correções como D1 (`CONSUL = 55,00 -> 5,50`) baseiam-se em evidência de domínio e inspeção, não em retificação oficial publicada pelo órgão.
- **Campos estruturalmente ausentes:** Colunas como `Modelo` (Janela) vs. `Unidade Interna/Externa` (Split) e `Se outro fluido refrigerante, especificar` são nulas por característica do esquema, não por falha de coleta.
- **Camada de preços:** Estimativas financeiras de *payback* não incluem frete, instalação elétrica ou manutenção, e utilizam majoritariamente preços sintéticos fora da análise principal.

---

## 9. Declaração de Uso de IA

Ferramentas de inteligência artificial foram utilizadas exclusivamente como apoio técnico na estruturação e revisão de código Python (limpeza, visualização com `matplotlib`/`seaborn` e `OneHotEncoder`), bem como na formatação da documentação em Markdown. A definição do problema, validação dos dados, execução no Google Colab e formulação das conclusões analíticas são de responsabilidade integral da autoria do projeto.
