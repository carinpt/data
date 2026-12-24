# Importar um carro usado da Alemanha compensa? (dezembro de 2026)

Para 36 modelos populares em Portugal (1.ª matrícula 2019–2021, até 120 000 km, o combustível mais comum de cada modelo), compara o custo de comprar o carro na Alemanha e trazê-lo por conta própria — mediana dos preços pedidos no mobile.de + ISV + transporte + legalização — com a mediana dos preços pedidos em anúncios de carros usados em Portugal.

For 36 popular models in Portugal (first registered 2019–2021, up to 120,000 km, each model's most common fuel), compares buying the car in Germany and bringing it in yourself — median mobile.de asking price + ISV + transport + registration — with the median asking price in Portuguese used-car listings.

- **Estudo / study:** https://carin.pt/estudos/importar-da-alemanha-2026/ (PT) · https://carin.pt/en/research/importar-da-alemanha-2026/ (EN)
- **Ficheiro / file:** [`importar-da-alemanha-2026.csv`](importar-da-alemanha-2026.csv) — UTF-8, vírgula, decimal ponto; 40 linhas (36 incluídas + 4 excluídas com o motivo).
- **Gráficos / charts:** [`graficos/`](graficos/) — PNG em PT, EN, RU e UA.
- **Licença / licence:** CC BY 4.0 — «Fonte: CarIn.pt».

## Campos principais / main fields

| Campo | Descrição |
| --- | --- |
| `preco_de_mediana_eur` | Mediana do preço pedido na Alemanha (1.ª página de resultados do mobile.de, `anuncios_de` anúncios) |
| `isv_mediana_eur`, `custos_importacao_eur` | ISV e custo total de importação (ISV + transporte + legalização), mediana dos `carros_calculados_de` carros calculados por inteiro |
| `chave_na_mao_eur` | Custo de importar por conta própria = preço DE + custos de importação |
| `pt_mediana_eur`, `pt_p25_eur`, `pt_p75_eur`, `pt_anuncios` | Mediana e quartis dos preços pedidos em Portugal, número de anúncios |
| `diferenca_pct`, `veredicto` | Diferença da importação face à mediana PT; `compensa` ≤ −10 %, `depende` ±10 %, `nao_compensa` ≥ +10 % |
| `*_com_servico_*` | O mesmo com um serviço de importação de cerca de 2 500 € |
| `co2_estimado` | `sim` quando o CO₂ (e por isso o ISV) foi estimado a partir de carros semelhantes |
| `incluido`, `motivo_exclusao` | Modelos excluídos e porquê |

## Limitações

Preços pedidos, não preços de venda. Amostra alemã = primeira página de resultados. A mistura de anos, quilómetros e versões pode diferir entre os dois países. Tabela do ISV de 2026. Não inclui o tempo, a viagem e o risco de comprar à distância. Metodologia completa na página do estudo.

## Citar / cite

> CarIn.pt (2026). *Importar um carro usado da Alemanha compensa?* [conjunto de dados]. https://carin.pt/estudos/importar-da-alemanha-2026/
