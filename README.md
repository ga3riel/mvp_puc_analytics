


# MVP PUC RIO Sprint 3: Análise de Dados e Boas Práticas
### Análise de Eficiência Energética e Gasto Energético em Condicionadores de Ar (INMETRO: 2023 vs. 2025)

Aluno: Gabriel Pinto de Lira do Nascimento Matricula: 4052026000244

Pós Graduação em Machine Learning e Analytics | Sprint 3

MVP - Dezembro de 2026

# MVP — Pós-Graduação em Análise de Dados (PUC)

Repositório de engenharia, pré-processamento, auditoria de qualidade, análise exploratória comparativa e valoração financeira (tarifa Light RJ 2026) das tabelas públicas do **Programa Brasileiro de Etiquetagem (PBE/INMETRO)** para **condicionadores de ar**.

---

## 1. Resumo Executivo

Contexto: Em 2023 fiz uma pesquisa sobre novos ar condicionados, pois mudei de apartamento e precisei comprar equipamentos novos.  Por conta disso tive acesso a uma base de dados do INMETRO que não existe mais, e por conta do MVP desidi comparar com a base de 2025. 

Escolhi como tema então a análise da evolução tecnológica, regulatória e de eficiência energética do catálogo brasileiro de condicionadores de ar certificados pelo INMETRO entre **2023** e **2025**. Considero o tema extremamente relevante, visto a atual crise climática, com grande impacto na oferta e preço da energia.

Com a aproximação de regras mais rígidas de etiquetagem — passando da referência de $\text{IDRS} \ge 5,50\text{ Wh/Wh}$ (2023–2025) para $\text{IDRS} \ge 7,00\text{ Wh/Wh}$ nos novos critérios de Classe A em Splits (2026+) —, o estudo responde a três perguntas centrais:

**1. Como o catálogo evoluiu em volume, distribuição de IDRS, rotação variável (*inverter*) e fluido refrigerante (R-32 vs. R-410A)?**
   (inverter é um modo rotação do motor mais economico que varia a velocidade da rotação de acordo com o uso, e não de maneira fixa como era antes, com impacto no consumo e na variabilidade térmica da refrigeração do ambiente. O Fluido R-32 é um padráo de gás mais recente e mais ecológico sendo sensivelmente menos prejudicial a camada de ozonio por exemplo e sendo mais eficiente energéticamente)
   
**3. Qual o impacto da evolução técnica e regulatória na economia de energia? Quanto dos atributos técnicos impactam na economia?**

**4. Qual é a economia financeira potencial anual ao escolher modelos mais eficientes em comparação à uma referência fixa de 2023 (com o cenário tarifário da Light na cidade do Rio de Janeiro, em 2026)?** Vale a pena trocar de equipamento? Qual a escala da economia?

---

## 2. Hipóteses do MVP

- **H1 — Evolução regulatória e de portfólio ($2023 \rightarrow 2025$):** O catálogo certificado cresceu e deslocou sua distribuição de IDRS para patamares mais altos, reduzindo significativamente a cauda de modelos antigos de baixa eficiência (velocidade fixa e R-410A).
- **H2 — Consistência técnica por segmento:** Indicadores técnicos (Tipo, Rotação e Fluido Refrigerante) explicam parte relevante do IDRS, mas comparações de consumo e eficiência só são válidas dentro da mesma faixa de $\text{BTU/h}$ e tipo, evitando confusão de escala (ex.: *Split Hi-Wall* vs. *Janela*). 
- **H3 — Retorno financeiro marginal (simulação 1 ano):** Um IDRS superior dentro do mesmo segmento tende a reduzir o custo energético anual, qual é a escala dessa economia?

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
    
- **D3 — Limpeza e seleção:**
  - Foram retirados cerca de 29 registros que indicavam discrepância no consumo anual bem como na nota IRDS ao se comparar aos demais. As tabelas do INMETRO (especialmente 2025, que é mais extensa) trazem campos administrativos, de ensaio ou complementares — como número de registro, status de modelo/registro, carga de fluido, potência em espera, especificações de ensaio por temperatura ou colunas legadas
  - tanto em pre_processar_2023 quanto em pre_processar_2025, o snapshot é montado manualmente com 12 campos (identificação, Tipo, Rotacao, Fluido, BTU, Watts, IDRS, Consumo_* e Nota)
 

### Diagnóstico de EDA e Qualidade Exploratória

Antes da agregação final em 2023 vs. 2025, a análise exploratória (EDA) foi estruturada para separar **efeito de escala**, **desbalanceamento regulatório** e **ruído de registro**:

- **Completude e *missings*:** a variável de eficiência (`IDRS`) não apresenta nulos críticos após a auditoria, enquanto lacunas em colunas específicas de arquitetura (*Split* vs. *Janela*) são tratadas como ausências estruturais, não como perda de coleta.
- **Extremos, assimetria e dispersão:** a concentração próxima ao piso regulatório (`5,50 Wh/Wh`) e a correção da escala anômala da **CONSUL** (`55,00` → `5,50 Wh/Wh` em coluna derivada) evitam distorção severa de média e desvio-padrão (ex.: redução do DP de `1,96` para `0,83 Wh/Wh` na leitura de 2025 reportada na EDA).
- **Frequências e desbalanceamento:** o catálogo de 2025 é altamente concentrado em **Nota A**, **Split Hi-Wall**, **rotação variável (*inverter*)** e **R-32**, exigindo estratificação por `Tipo` e `Faixa_BTU` para evitar conclusões enviesadas por subgrupos pequenos.
- **Relações numéricas e não causalidade:** diagnósticos numéricos (média, mediana, moda, DP, Q1/Q3, ausências) e correlações de Pearson/dispersões servem para distinguir capacidade/consumo de eficiência relativa, sem extrapolar causalidade.
- **Detalhamento completo:** o desdobramento tabular (estatísticas numéricas, frequências categóricas e correlações) está documentado no notebook principal e em `Bloco2, Analise Exploratoria Comparativa `.


---

## 5. Principais Achados Comparativos (2023 vs. 2025)

| Indicador / Métrica | Base 2023 (n=514) | Base 2025 (n=1.508) | Variação (2025 - 2023) |
| :--- | ---: | ---: | ---: |
| IDRS médio (Wh/Wh) | 5,62 | 6,06 | +0,44 Wh/Wh |
| IDRS mediano (Wh/Wh) | 5,70 | 5,77 | +0,07 Wh/Wh |
| IDRS Q1 / Q3 (Wh/Wh) | 5,50 / 6,31 | 5,50 / 6,50 | 0,00 / +0,19 Wh/Wh |
| Modelos com Nota A | 85,88% (444) | 92,98% (1.405) | +7,10 p.p. |
| Modelos com IDRS ≥ 7,0 Wh/Wh | 13,60% (aprox. 70) | 22,10% (aprox. 333) | +8,50 p.p. |
| Velocidade variável (Inverter) | 80,00% | 98,50% | +18,50 p.p. |
| Fluido refrigerante R-32 | 36,40% | 83,60% | +47,20 p.p. |

Nota: Q1 = primeiro quartil; Q3 = terceiro quartil; p.p. = pontos percentuais. As contagens indicadas como "aprox." são estimativas.

*\*Nota: contagens exatas de rótulos brutos (517 / 1.511) e tabela deduplicada (514 / 1.508) estão documentadas nas células de auditoria do notebook.*

### Síntese dos Resultados
- **Salto tecnológico:** A velocidade fixa caiu de ~20% em 2023 para apenas 1,52% (23 modelos) em 2025, enquanto o fluido R-32 saltou de ~36% para 83,6%.
- **Régua regulatória:** Como 92,98% da base de 2025 já está concentrada na Nota A, o corte **IDRS ≥ 7,00 Wh/Wh** discrimina com muito mais nitidez o avanço real do topo de eficiência (+8,50 p.p.).
- **Valoração Financeira (Light RJ 2026):** Referência tarifária baseada na REH ANEEL nº 3.571/2026 (tarifa base sem tributos: **R$ 0,88056/kWh**; tarifa efetiva média adotada: **R$ 1,235/kWh**). A economia anual foi calculada contra uma referência fixa (o pior modelo de 2023 na mesma faixa de BTU):
- A economia para a maioria das categorias ficou acima de 60% sobre o pior valor por categorias de 2023, simulando um cenário extremo de economia (Bloco 3). Por conta disso foi feita uma outra simulação de cenário (bloco 4) que usa o valor da mediana e Quantis tendo como referencia apenas os prórpios modelos de 2025 com uma economia de até 20% a maior sobre a mediana.


**Economia Anual (R$) = max(0, Consumo_pior_2023_da_faixa - Consumo_modelo) × Tarifa (R$/kWh)**




## 6. Estrutura do Repositório e Artefatos Gerados

```text
mvp_puc_analytics/
├── Condicionadores de ar_IRDS_2023_Inmetro.csv      # Base bruta 2023
├── condicionadores_de_ar_2025_IRDS_inmetro.csv      # Base bruta 2025
├── README.md                                        # Este documento
├── [nmvp_picRio_Analytics_ar_condiconado].ipynb                       # Pipeline completo (Google Colab)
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

- **Catálogo $\ne$ Market Share:** As tabelas do INMETRO listam modelos homologados, não volume de vendas ou consumo real dos equipamentos instalada no país.
- **Anomalias na fonte pública:** Correções como D1 (`CONSUL = 55,00 -> 5,50`) baseiam-se em evidência de domínio e inspeção, não em retificação oficial publicada pelo órgão.
- **Campos estruturalmente ausentes:** Colunas como `Modelo` (Janela) vs. `Unidade Interna/Externa` (Split) e `Se outro fluido refrigerante, especificar` são nulas por característica do esquema, não por falha de coleta.

## 8.1 Conclusão

Entre **2023** e **2025**, o catálogo certificado de condicionadores de ar no PBE/INMETRO passou por expansão relevante de volume e por uma transição tecnológica consistente — com queda drástica da velocidade fixa, avanço expressivo do fluido **R-32** e elevação do patamar de **IDRS** —, sustentando **H1** em linhas gerais[cite: 2, 5, 7].

Na prática analítica, a **Nota A** sob a régua antiga (**IDRS ≥ 5,50 Wh/Wh** para *Splits*) já não separa bem os equipamentos em 2025 (alta concentração na base), tornando o corte de **IDRS ≥ 7,00 Wh/Wh** mais informativo para acompanhar a prontidão ao cenário regulatório mais rígido[cite: 2, 5, 7]. Ainda assim, **H2** impõe cautela: comparações diretas de consumo e eficiência só fazem sentido dentro do mesmo tipo de equipamento e faixa de capacidade (`BTU/h`), e a auditoria prévia (correção de escala, duplicatas, truncamentos e anomalias de consumo) é decisiva para não enviesar médias e desvios[cite: 1, 2, 5, 10, 11].

Por fim, **H3** reforça o limite da leitura financeira: a simulação de economia anual sob a referência tarifária da Light RJ (2026), comparada à base fixa de 2023 dentro de cada faixa de BTU, ajuda a ordenar cenários marginais de consumo, mas não substitui medições reais de uso residencial ou comercial nem custos operacionais completos (como instalação e manutenção)[cite: 1, 2, 4].

### Modelo Mais Econômico por Faixa de BTU (2025 vs. Base 2023)
| Faixa_BTU | Fabricante | Modelo_Mais_Economico | IDRS_corrigido | Consumo_kWh_ano | Ref_Pior_2023_kWh | Econ_kWh_ano | Econ_Max_1ano_RS |
| :--- | :--- | :--- | ---: | ---: | ---: | ---: | ---: |
| **7,5k** | CONSUL | CCK07CBXNA | 5.10 | 325.0 | 805.15 | 480.15 | 592.99 |
| **9k** | VIX | AS-09UW2RLDDK00_IDU / AS-09UW2RLDDK00_ODU | 9.25 | 216.0 | 1040.00 | 824.00 | 1017.64 |
| **12k** | SAMSUNG | AR60H12C1AWNAZ + AR60H12C1AWXAZ | 7.00 | 287.0 | 1369.00 | 1082.00 | 1336.27 |
| **18k** | TECHFRIO | ECO18IND / ECO18OUT | 7.00 | 315.0 | 2195.32 | 1880.32 | 2322.20 |
| **24k** | SAMSUNG | AR60H24C1AWNAZ + AR60H24C1AWXAZ | 7.00 | 416.0 | 2474.00 | 2058.00 | 2541.63 |
| **30k** | AIWA | AWS-AC-30QF | 7.00 | 802.0 | 3256.38 | 2454.38 | 3031.16 |
| **36k** | HAIER | HSQA-36RH1MAP/IN + HSQA-36RH1MAP/OU | 7.18 | 1163.0 | 4050.00 | 2887.00 | 3565.44 |
| **>=48k** | CARRIER | 38CQVF48515MCA / 42ZQVF48C5A | 7.00 | 1660.9 | 6285.00 | 4624.10 | 5710.76 |

---

- Extremo contra extremo: compara o melhor consumo de 2025 contra o pior consumo de 2023 na mesma faixa (Ref_Pior_2023_kWh). Como o pior modelo de 2023 é um único ponto extremo, a economia máxima tende a ficar bem acima do ganho típico da mediana.

- Anomalias de consumo residual: embora o código filtre Consumo_kWh_num >= 100 (e respeite Flag_Consumo_anomalo quando disponível), valores muito baixos ainda podem passar

- Mistura de tecnologias/tipos na mesma faixa: se o pior modelo de 2023 da faixa for de Janela ou velocidade fixa e o melhor de 2025 for Split Hi-Wall Inverter, o valor em R$ reflete tanto a troca de categoria/tecnologia quanto o ganho de eficiência.

- Hipótese de uso do INMETRO: o Consumo_kWh_ano pressupõe o ciclo padrão sazonal de etiquetagem (2.080 h/ano); em casas ou escritórios com mais ou menos horas de uso, ou sob outra faixa de tributos/bandeira tarifária, o valor real na conta de luz muda proporcionalment


### Comparação dos Indicadores: Força da Correlação com o IDRS (Pearson)

Ao avaliar a associação linear entre o `IDRS_corrigido` e os diferentes indicadores de consumo e potência (base de 2025), observa-se que a relação fica substancialmente mais nítida quando o efeito de escala térmica (capacidade em BTU/h) é removido:

| Indicador | Correlação de Pearson ($r$) | Interpretação |
| :--- | :---: | :--- |
| **Consumo por 1.000 BTU** (`Consumo_por_1k_BTU`) | **-0,593** | Moderada, negativa |
| **Consumo anual (kWh)** (`Consumo_kWh_num` / `raw`) | -0,276 | Fraca, negativa |
| **Potência a 35 °C (carga parcial)** | -0,263 | Fraca, negativa |
| **log(1 + consumo)** (`log1p_Consumo_kWh`) | -0,234 | Fraca, negativa |
| **Potência a 29 °C (carga parcial)** | -0,211 | Fraca, negativa |


**Síntese conclusiva:**
* A correlação negativa em todos os indicadores confirma que modelos com maior eficiência sazonal (IDRS) tendem a demandar menor energia e potência.
* O salto de magnitude de **$r = -0,276$** (consumo anual bruto) para **$r = -0,593$** (`Consumo_por_1k_BTU`) evidencia que o porte do aparelho mascara o ganho de eficiência quando os modelos são analisados de forma agregada.
* Por isso, comparações justas de consumo e valoração financeira devem sempre ser feitas **estratificadas por faixa de BTU/h** ou normalizadas pela capacidade térmica, lembrando que correlação linear não implica causalidade e é sensível a *outliers* (como os registros com consumo anual subestimado).

## 9. Revisão Metodológica
A revisão no Bloco 4 trocou a âncora financeira anterior — baseada no pior modelo de 2023, que misturava porte térmico, diferenças de catálogo (514 vs. 1.508 modelos) por um núcleo em 2025 (Consumo_por_1k_BTU e IDRS_corrigido, com economia vs. P50 e P75 na tarifa efetiva média da Light RJ 2026. Obtive uma economia prevista mais conservadora, porém menos superestimada. 

| Faixa_BTU | n_modelos | idrs_mediana | kwh_1k_btu_mediana | econ_mediana_vs_p50_RS | econ_top10_vs_p50_RS | econ_mediana_vs_p75_RS |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **7,5k** | 5 | 4,50 | 57,00 | 0,00 | 105,47 | 91,39 |
| **9k** | 218 | 5,72 | 40,53 | 0,00 | 97,07 | 32,11 |
| **12k** | 271 | 5,80 | 40,42 | 0,00 | 118,07 | 52,39 |
| **18k** | 223 | 6,00 | 40,22 | 0,00 | 165,49 | 70,40 |
| **24k** | 255 | 6,00 | 40,36 | 0,00 | 197,97 | 102,51 |
| **30k** | 145 | 5,86 | 40,67 | 0,00 | 286,52 | 58,04 |
| **36k** | 156 | 5,61 | 42,97 | 0,00 | 281,02 | 46,93 |
| **>=48k** | 199 | 5,57 | 41,00 | 0,00 | 471,77 | 207,97 |

## 10. Declaração de Uso de IA

Ferramentas de inteligência artificial foram utilizadas exclusivamente como apoio técnico na estruturação e revisão de código Python (limpeza, visualização com `matplotlib`/`seaborn` e `OneHotEncoder`), bem como na formatação da documentação em Markdown. A definição do problema, validação dos dados, execução no Google Colab e formulação das conclusões analíticas são de responsabilidade integral da autoria do projeto.
