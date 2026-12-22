# Motociclos com seguro por concelho, 2015–2025

Parque de motociclos com seguro válido em cada um dos 308 concelhos de Portugal (2015, 2019, 2024, 2025), população residente (2023), crescimento 2019–2025 e motociclos por mil habitantes.

Insured motorcycles in each of Portugal's 308 municipalities (2015, 2019, 2024, 2025), resident population (2023), growth 2019–2025 and motorcycles per 1,000 residents.

- **Estudo / study:** https://carin.pt/estudos/motas-por-concelho-2025/ (PT) · https://carin.pt/en/research/motas-por-concelho-2025/ (EN)
- **Ficheiro / file:** [`motas-por-concelho-2025.csv`](motas-por-concelho-2025.csv) — UTF-8, separador vírgula, decimal ponto.
- **Gráficos / charts:** [`graficos/`](graficos/) — PNG 1200 px em PT, EN, RU e UA, livres para a imprensa com a fonte.
- **Licença / licence:** CC BY 4.0 — «Fonte: CarIn.pt, com dados da ASF e do INE».

## Campos / fields

| Campo | Descrição | Description |
| --- | --- | --- |
| `concelho` | Concelho; homónimos com a ilha ou região entre parênteses, p. ex. «Lagoa (Algarve)» | Municipality; namesakes carry the island or region |
| `distrito` | Distrito ou região autónoma | District or autonomous region |
| `nuts3` | Sub-região NUTS III | NUTS 3 sub-region |
| `populacao_2023` | População residente, estimativa INE 2023 | Resident population, INE 2023 estimate |
| `motos_2015`, `motos_2019`, `motos_2024`, `motos_2025` | Motociclos com seguro válido a 31 de dezembro | Motorcycles with valid insurance on 31 December |
| `crescimento_2019_2025_pct` | Variação 2019→2025, % | Change 2019→2025, % |
| `motos_por_1000_hab` | Motociclos 2025 por mil habitantes (população 2023) | 2025 motorcycles per 1,000 residents (2023 population) |
| `comparavel` | `sim` se a série é comparável (≥300 motos em 2019 e nenhuma variação anual >40%); `nao` se há quebra de série | `sim` = comparable series; `nao` = series break, excluded from growth rankings |

## Metodologia / methodology

- **Parque:** ASF, *Parque Automóvel Seguro – série até 2025*, categoria «Motociclos» (todas as cilindradas; ciclomotores são outra categoria), por concelho de circulação habitual declarado no seguro — não necessariamente o de residência. https://www.asf.com.pt/estat%C3%ADsticas/seguros/estat%C3%ADsticas-anuais/parque-autom%C3%B3vel-seguro
- **População:** INE, estimativas anuais da população residente, 2023. https://www.ine.pt/xurl/indx/0008273/PT
- Os totais nacionais da ASF (640 047 em 2025) incluem algumas centenas de apólices sem concelho, por isso ficam ligeiramente acima da soma da tabela (640 023).
- Próxima atualização: dados de 2026, previstos para julho de 2027.

## Citar / cite

> CarIn.pt (2026). *Motociclos com seguro por concelho, 2015–2025* [conjunto de dados]. Dados da ASF e do INE. https://carin.pt/estudos/motas-por-concelho-2025/
