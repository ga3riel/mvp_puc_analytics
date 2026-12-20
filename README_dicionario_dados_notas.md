# Dicionário de Dados, Notas de Auditoria e Limitações

**Projeto:** MVP — Pós-Graduação em Análise de Dados (PUC)  
**Escopo:** Bases públicas do Programa Brasileiro de Etiquetagem (**PBE/INMETRO**) para **condicionadores de ar** (**2023** e **2025**).

---

## 1. Dicionário de Dados

### 1.1 Bases Brutas (Origem PBE/INMETRO)

| Base | Arquivo | Escopo Bruto | Observação |
| :--- | :--- | :--- | :--- |
| **INMETRO 2023** | `Condicionadores de ar_IRDS_2023_Inmetro.csv` | 514 linhas válidas $\times$ 24 colunas | 0 duplicatas exatas; esquema nativo separa modelo *Janela* de *Split*. |
| **INMETRO 2025** | `condicionadores_de_ar_2025_IRDS_inmetro.csv` | 1.511 linhas $\times$ 28 colunas | 3 duplicatas exatas ($1.508$ registros após deduplicação). |

### 1.2 Principais Variáveis Padronizadas e Derivadas (Pipeline Comparativo)

| Variável | Tipo | Unidade / Valores | Descrição e Regra de Tratamento |
| :--- | :--- | :--- | :--- |
| `Ano` | Inteiro | `2023`, `2025` | Ano de referência da tabela do PBE/INMETRO. |
| `Marca_limpa` | Texto | Ex.: `GREE`, `LG`, `CONSUL` | Padronização em maiúsculas, remoção de espaços extras e unificação de grafias (ex.: `KOMECO` e `Komeco`). |
| `Modelo_limpo` | Texto | String | Identificador do modelo (em 2023, mapeado a partir de `Modelo_Janela` ou `Unidade_Interna`/`Unidade_Externa` conforme o tipo). |
| `Tipo_limpo` | Categórica | `Split Hi-Wall`, `Split Cassete`, `Split Piso-teto`, `Janela` | Padronização de capitalização e hífen entre as duas bases. |
| `Rotacao_limpa` | Categórica | `Velocidade Variável`, `Velocidade Fixa` | Tecnologia do compressor (*inverter* vs. *on/off*). |
| `Fluido_limpo` | Categórica | `R32`, `R410A` | Unificação de variantes de grafia (`R-410A`, `R410a`, `R410-A`, `R410` $\rightarrow$ `R410A`; `R-32` $\rightarrow$ `R32`). |
| `IDRS_bruto` | Numérico | $\text{Wh/Wh}$ | Valor original do Índice de Desempenho de Resfriamento Sazonal convertido do padrão BR (vírgula decimal) para `float`. |
| `IDRS_corrigido` | Numérico | $\text{Wh/Wh}$ | Valor tratado após aplicação da decisão **D1** (correção de escala da `CONSUL` de $55,00 \rightarrow 5,50$). |
| `Consumo_kWh_num` | Numérico | $\text{kWh/ano}$ | Consumo anual estimado no ensaio PBE. Em 2023, 19 registros tornaram-se `NaN` após conversão numérica (495 válidos). |
| `BTU_num` | Numérico | $\text{Btu/h}$ | Capacidade nominal de refrigeração padronizada (tratamento de separador de milhar, ex.: `9.000` $\rightarrow$ `9000.0`). |
| `Faixa_BTU` | Ordinal | `7,5k`, `9k`, `12k`, `18k`, `24k`, `30k`, `36k`, `>=48k`, `Truncado (<1k)` | Faixa comercial derivada de `BTU_num` para comparações dentro da mesma escala de potência. |
| `Nota_limpa` | Categórica | `A`, `B`, `C`, `D`, `E`, `F` | Faixa de classificação oficial da etiqueta INMETRO. |
| `Flag_IDRS_55_corrigido` | Booleano | `True` / `False` | Indica os registros que passaram pela correção de escala decimal (**D1**). |
| `Flag_BTU_truncado` | Booleano | `True` / `False` | Sinaliza registros com `BTU_num < 1000` (truncamento na fonte de 2025). |

### 1.3 Variáveis com Ausência Estrutural / Condicional (Não Imputar)

* **2023:**
  * `Unidade Interna / Externa` (8,17% ausentes): nulas por serem equipamentos do tipo *Janela*.
  * `Modelo (Janela)` (82,88% ausentes): nula por serem equipamentos do tipo *Split*.
  * `Carga parcial 35 °C / 29 °C` (~20% ausentes) e `Carga total 100% 29 °C` (83,27% ausentes): condicionais ao ensaio do fabricante.
* **2025:**
  * `Se outro fluido refrigerante, especificar` (99,93% / 1.510 nulos): preenchida apenas quando o gás não é R32/R410A.
  * `Capacidade / Potência a 29 ºC e Carga Total (W)` (~98% nulos): ensaio específico aplicado a poucos modelos.
  * `Modelo Unidade Interna` (1,19%) e `Modelo Unidade Externa` (1,26%): ausentes em aparelhos de *Janela*.

---

## 2. Notas de Auditoria e Decisões de Qualidade

### D1 — Correção de escala anômala no IDRS (2025: `CONSUL`)
* **Problema:** Dois registros da marca `CONSUL` (`CBR12C /CBS12C` e `CBR09C / CBS09C`) apresentaram `IDRS = 55,00 Wh/Wh`, distorcendo a média e o desvio padrão da base de 2025 (média caía de $6,13$ para $6,06$ e desvio de $1,96$ para $0,83$).
* **Decisão:** Reescalar para $5,50\text{ Wh/Wh}$ na coluna `IDRS_corrigido`, preservando `IDRS_bruto` e a marcação `Flag_IDRS_55_corrigido = True` para rastreabilidade completa.

### D2 — Deduplicação e sinalização de BTU truncado (2025)
* **Duplicatas:** Identificadas e removidas 3 duplicatas exatas na base de 2025 ($1.511 \rightarrow 1.508$ registros).
* **BTU truncado:** 3 registros da marca `GREE` apresentaram capacidade nominal truncada em `BTU_num` (`GWH30ATEXF-S6DNA3A`: `30.0`, `GWH12ATC-D6DNA1AB`: `120.0`, `GWC12ATC-D6DNA1BB`: `12.0`). Foram preservados com a *flag* `Flag_BTU_truncado = True` e isolados na categoria `Truncado (<1k)` para não distorcer agrupamentos por faixa de BTU.
* **Consumo anual atípico (`< 100 kWh`):** 23 registros em 2025 apresentaram consumo anual inferior a $100\text{ kWh}$ (ex.: `52,9 kWh` e `39,6 kWh` nos mesmos modelos `CONSUL` com erro de escala, e `73,2 kWh` em um Cassete 36.000 BTU da `ELGIN`). Esses casos foram filtrados nas comparações financeiras (`Consumo_kWh_num >= 100`).

### D3 — Conversão numérica na base de 2023
* **Consumo anual:** Na base de 2023, `Consumo de energia (kWh/ano)` não possuía nulos brutos, mas 19 registros (3,70%) não eram conversíveis para numérico e tornaram-se `NaN` (495 registros válidos).
* **Unidade de `BTUS`:** Na tabela nativa de 2023, a capacidade aparece em escala compacta (milhares, ex.: `12,0` para `12.000 Btu/h`), devendo ser padronizada antes de qualquer cruzamento com 2025.

---

## 3. Limitações Conhecidas

1. **Catálogo $\neq$ *Market Share*:** As tabelas do PBE/INMETRO refletem os modelos **homologados** no período, não o volume de vendas nem o consumo real da frota instalada no país.
2. **Anomalias na fonte pública:** Correções como **D1** (`CONSUL = 55,00` $\rightarrow$ `5,50`) baseiam-se em evidência de domínio e inspeção dos dados, e não em uma errata oficial publicada pelo órgão.
3. **Ausência de retificação oficial para `Consumo < 100 kWh`:** Os 23 registros com consumo anual anormalmente baixo em 2025 foram excluídos do cálculo de economia relativa para evitar vieses, mas permanecem documentados na auditoria.
4. **Disponibilidade da fonte primária de 2023:** O arquivo oficial de referência de 2023 foi baixado previamente do portal do INMETRO (gov.br/inmetro), mas atualmente não se encontra mais hospedado no endereço original devido à política do órgão de sobrescrever as tabelas estáticas pelas versões vigentes. Para fins de auditoria e reprodutibilidade do MVP, o conjunto de dados bruto de 2023 está preservado integralmente no repositório GitHub do projeto.
4. **Comparabilidade entre esquemas:** Pequenas diferenças de nomenclatura e estrutura entre os PDFs/CSVs de 2023 e 2025 exigiram mapeamento heurístico de colunas e normalização de rótulos.
5. **Escopo analítico atual:** Este documento cobre exclusivamente os dados técnicos e regulatórios do PBE/INMETRO (2023 vs. 2025), sem incluir estimativas de preços de varejo ou simulação de *payback*.
