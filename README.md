# Painel de Monitoramento dos Efeitos do El Niño no Rio Grande do Norte

Painel interativo que cruza o risco do El Niño 2026/27 com a situação hídrica dos 167 municípios do Rio Grande do Norte: decreto de emergência por seca, alerta de colapso da Caern, reservatórios monitorados pela ANA e pontos d'água cadastrados no SIAGAS (Serviço Geológico do Brasil).

**Painel:** abra o `index.html` ou o link do GitHub Pages deste repositório.

Situação de referência: 1º de dezembro de 2026.

## Como usar o mapa

- **Tema dos municípios** (cores): agrupado em Situação e risco, Clima, Geologia e água subterrânea, População e abastecimento rural, Infraestrutura hídrica e Referência. Só um tema fica ativo por vez. Cada opção mostra, logo abaixo do nome, a fonte e o ano do dado. Os grupos incluem também **Plano de ação × território** (necessidade × cobertura e cobertura estrutural prevista) e, em Infraestrutura, os municípios beneficiados pelo PISF.
- **Camadas sobrepostas** (liga/desliga, combináveis com qualquer tema): limites municipais, nomes, divisão regional do IBGE (contorno e nome, com escolha do nível), domínios hidrogeológicos, reservatórios, adutoras, localização exata dos 12.383 pontos do SIAGAS (filtráveis pela situação), totais de poços por município, postos de chuva da EMPARN e escolas rurais.
- **Navegação**: duplo clique num município aproxima o mapa nele; botões + e − ou Ctrl + roda do mouse dão zoom; com o mapa aproximado, arraste para mover; a casinha (ou Esc) volta ao estado inteiro. A busca também aproxima o município escolhido.
- **Legenda flutuante**: fica no canto inferior direito do mapa e mostra só o tema ativo e as camadas ligadas, cada uma com fonte e ano. Pode ser recolhida pelo cabeçalho (no celular começa recolhida).
- **Tela cheia**: botão no canto superior direito do mapa (Esc para sair).
- **Prévia e detalhe**: passar o mouse mostra um quadro que muda conforme o que está ligado: o valor do tema ativo (com dados de apoio), uma linha para cada camada sobreposta ativa (reservatórios, adutora, domínios, poços, postos da EMPARN, escolas, região) e a população. O clique fixa a ficha completa no topo do painel lateral, agora com a seção do plano de ação.
- O mapa usa coordenadas geográficas no datum SIRGAS 2000, com barra de escala e indicação do norte.

## Principais números

| Indicador | Valor | Fonte |
|---|---|---|
| Municípios em emergência por seca | 123 de 167 | Decreto estadual nº 35.925, vigente desde 28/09/2026, por 180 dias |
| Municípios em risco de colapso no abastecimento | 9 (Seridó, mais de 63 mil pessoas) | Caern |
| Municípios com zona rural na Operação Carro-Pipa | 77 | Governo do RN |
| Território em seca | 86% | Monitor de Secas/ANA |
| Volume dos reservatórios | 43,17% da capacidade; 16 de 69 açudes abaixo de 10% e 4 abaixo de 1% | Igarn, 30/11/2026 |
| População total | 3,46 milhões | IBGE, estimativa de 1º/07/2025 |
| População rural | 595 mil pessoas | IBGE, Censo 2022 |
| Área em solos rasos ou de baixa infiltração | 56% do RN; 100% (mediana) nos 9 municípios em alerta | Pedologia IBGE 1:250.000 |
| Cisternas entregues | 57,6 mil até 2017 | MDS/Programa Cisternas |
| Escolas públicas rurais em funcionamento | 885 | INEP, 2022 |
| Mananciais super ou hipereutróficos | 32 de 57 pontos com coleta | Igarn, 2025 (classe recalculada) |
| Pontos d'água cadastrados | 12.383 | SIAGAS/SGB, consulta de 01/12/2026 |
| Poços tubulares | 11.100, sendo 4.189 em operação | SIAGAS/SGB |
| Municípios ligados a um sistema adutor integrado | 80 (Monsenhor Expedito 30, Alto Oeste 26, Projeto Seridó 24) | Caern, MIDR |
| Municípios do alerta Caern na etapa do Projeto Seridó ainda sem obra | 7 de 9 | MIDR/Brasil 61 |

## Abas

- **Panorama por região** (na aba Painel): indicadores somados por mesorregião, microrregião, região intermediária ou imediata.

- **Painel:** mapa, números-chave, infraestrutura, reservatórios, qualidade da água, SIAGAS e tabela dos 167 municípios.
- **Plano de ação:** síntese do Plano Estadual de Enfrentamento aos Efeitos do El Niño 2026–2027, da Matriz Interinstitucional de Ações e do Relatório de cruzamento estratégico: valor por eixo e por fonte, perfil das 87 subações, matriz interativa eixo × risco com filtros e busca, matriz de probabilidade × impacto dos 11 riscos, níveis operacionais, governança e indicadores. A parte final cruza a matriz com os dados do painel: nove achados, quadro necessidade × cobertura com a lista de municípios, ficha de cada município com as ações que o alcançam e alertas técnicos, e tabela dos 167. Links diretos: `#plano`, `#plano-eixos`, `#plano-cruz`, `#plano-mun`.
- **Documentos para download** (na aba Plano de ação, `#plano-dl`): caderno técnico em PDF e planilha XLSX, consolidados ou por eixo, gerados na pasta `downloads/`. O PDF tem capa no padrão do Plano Estadual, indicadores, gráficos, matriz de riscos, matriz de ações, achados da aderência territorial e notas metodológicas; a planilha tem resumo calculado por fórmulas, gráficos, subações, riscos, achados e, no consolidado e no Eixo 2, a aba de municípios.
- **Metodologia:** para cada tema do mapa, o que mede, a conta, as classes, a fonte com ano e os limites, com 24 referências numeradas (`#metodologia`).
- **Relatório por município:** escolha um município (ou clique nele no mapa e depois em "Ver relatório completo") para ver numa página emergência e risco, população, água subterrânea, reservatórios, abastecimento rural (com a lista de escolas públicas rurais), qualidade da água e a comparação com a média do RN. Dá para imprimir ou salvar em PDF e copiar um resumo em texto. Cada relatório tem link próprio: `#r-<código IBGE>`, por exemplo `#r-2403103` para Currais Novos.

## Camadas do mapa

O botão **Limpar mapa** deixa só os limites municipais e desliga todas as sobreposições; **Restaurar camadas** volta ao estado anterior. A camada "Mapa limpo" também pode ser escolhida na lista.


**Municípios (fundo):**
- Risco El Niño: alerta Caern, emergência pelo decreto ou fora do decreto.
- Todos os pontos d'água do SIAGAS por 100 km².
- Poços tubulares em operação por 100 km².
- Sistemas adutores: Monsenhor Expedito, Alto Oeste e Projeto Seridó, este separado por etapa (1ª etapa em obra, etapa seguinte sem obra, etapa não detalhada).
- Cisternas por 1.000 moradores rurais (MDS até 2017 ÷ Censo 2022).
- População rural (%).
- Clima, normal 1991–2020 (CHIRPS e TerraClimate, média por município no Google Earth Engine): chuva média anual, índice de aridez (chuva ÷ evapotranspiração potencial), déficit hídrico anual e irregularidade da chuva (coeficiente de variação).
- Geologia e água subterrânea: área de cada município sobre rocha cristalina (mapa geológico SGB 1:500.000), vazão mediana dos poços e percentual de poços com água dentro do limite de sais (SIAGAS).
- Lista de atenção: municípios fora do alerta da Caern com déficit hídrico igual ao dos 9 em alerta e 80% ou mais da área em rocha cristalina (17).
- Vulnerabilidade combinada: município em emergência com menos de 15 pontos d'água por 100 km², ou no alerta da Caern. É um critério de triagem desta análise, não uma classificação oficial.

- Solos: % da área em solos rasos ou de baixa infiltração (Neossolos Litólicos, afloramentos e solos líticos, Luvissolos, Planossolos, Vertissolos) e ordem de solo predominante, pela Pedologia do IBGE 1:250.000 classificada pelo SiBCS.
- Divisões regionais (IBGE): municípios coloridos por mesorregião, microrregião, região intermediária ou região imediata.

- Beneficiados pelo PISF: desde 2020 (35), no horizonte de 2035 (36), não beneficiados (96). Shapefile `Municipios_Beneficiados_PISF`, campo `ben_pisf`; a origem do arquivo não está informada nele.
- Plano: necessidade × cobertura (6 classes) e cobertura estrutural prevista (A a D). Critérios na aba Metodologia.

**Sobreposições:**
- Classes hidropedológicas dos solos (raso ou pedregoso; pouco profundo e de baixa infiltração; profundo; aluviais e hidromórficos), simplificadas a cerca de 600 m.
- Limites e nomes da divisão regional escolhida, sobre qualquer camada.
- Adutoras e canais com o traçado real do Atlas Águas (ANA, 2021): 16 adutoras em operação e 12 planejadas no RN, mais o canal do Ramal do Apodi. O Eixo Norte pelo rio Piranhas-Açu segue esquemático.
- Escolas públicas rurais em funcionamento (INEP 2022).
- Domínios hidrogeológicos (cristalino, Arenito Açu, Calcário Jandaíra, costeiro, aluviões, coberturas delgadas), simplificados a cerca de 1 km.
- Postos pluviométricos da EMPARN com série boa ou regular em 1991–2020 (106), coloridos pela média anual; contorno tracejado nos postos de código ANA, cuja série precisa ser conferida.
- 69 reservatórios do Igarn (30/11/2026), com cor pelo volume (%) e tamanho pela capacidade; posição pelas coordenadas do SNIRH quando disponíveis.
- Subcamadas do SIAGAS: poços tubulares (total e em operação), escavados, fontes e nascentes, poços de monitoramento e pontos sem tipo informado.

## Infraestrutura hídrica

O arquivo `dados/infraestrutura_hidrica.csv` traz a situação de cada estrutura, com data e fonte.

| Estrutura | Situação | Dados principais |
|---|---|---|
| Eixo Norte do PISF pelo rio Piranhas-Açu | Em operação desde 14/08/2025 | Entra por Jardim de Piranhas e segue até Oiticica e Armando Ribeiro Gonçalves |
| Barragem de Oiticica | Inaugurada em mar/2025 | 742,6 hm³ no projeto; 294 mil pessoas em 22 municípios |
| Projeto Seridó | Em obra; conclusão prevista para o fim de 2026 | 24 municípios e ~300 mil pessoas; adutora de 112 km |
| Ramal do Apodi | Água no Alto Oeste desde 03/07/2026; obra final prevista para fev/2027 | 115 km; 750 mil pessoas em 54 municípios, 32 deles no RN |
| Adutora do Alto Oeste | Em operação | 367 km, capta em Santa Cruz do Apodi, 26 municípios |
| Adutora Monsenhor Expedito | Em operação | Capta na Lagoa do Bonfim, 30 municípios |
| Adutora do Agreste Potiguar | Em implantação; conclusão prevista para meados de 2028 | 170 km |
| Programa Água Doce / Cisternas | Em operação / em execução | 153 dessalinizadores; 2.300 cisternas entregues desde 2023 |

O traçado das linhas no mapa é esquemático: liga as sedes municipais por onde a água passa e não representa o eixo real dos canais e tubulações.

## Os pontos d'água do SIAGAS

O SIAGAS registra cada local de captação de água subterrânea como um "ponto d'água". O campo *natureza do ponto* diz que tipo de obra é, e o campo *situação* diz se ela funciona.

| Natureza | RN | Descrição técnica |
|---|---|---|
| Poço tubular | 11.100 | Furo aberto por sonda (rotativa ou percussora), com 4 a 8 polegadas de diâmetro, revestido com PVC ou aço, filtros na camada que dá água e bomba submersa. No cristalino (Seridó, Alto Oeste, Agreste), a água vem de fraturas da rocha: poços de 40 a 80 m, vazão baixa e água frequentemente salobra. Na Bacia Potiguar (aquíferos Jandaíra e Açu), os poços chegam a centenas de metros e têm vazão alta. |
| Escavado: amazonas, cacimba, ponteira | 65 | Captam o lençol raso, em geral em aluvião de rio. Recarregam rápido com chuva, mas secam primeiro na estiagem. Estão muito subcadastrados. |
| Fonte natural e nascente | 16 | Pontos em que a água subterrânea aflora sem obra de captação. |
| Poço de monitoramento | 543 | Servem para medir nível e qualidade da água (rede RIMAS e piezômetros); não abastecem. |
| Sem tipo informado | 659 | Registros com o campo de natureza vazio. |

"Em operação" corresponde às situações **EQUIPADO** e **BOMBEANDO**. A distribuição completa da situação dos tubulares está em `dados/siagas_situacao_tubulares_rn.csv`.

## Dados

- `dados/municipios.csv`: os 167 municípios, com código IBGE, decreto, alerta Caern, área e contagens do SIAGAS por tipo.
- `dados/reservatorios.csv`: os 69 reservatórios do Igarn, com capacidade, volume em 30/11/2026, volume no fim de 2015 (SNIRH) e coordenadas.
- `dados/qualidade_agua_igarn.csv`: IQA e IET de 64 pontos de coleta, com as classes originais e as recalculadas.
- `dados/siagas_situacao_tubulares_rn.csv`: os poços tubulares do RN por situação.
- `dados/clima_municipios_rn.csv`: indicadores de clima por município (normal 1991–2020).
- `dados/geologia_municipios_rn.csv`: área por domínio hidrogeológico, vazão, salinidade e poços secos por município, e a lista de atenção.
- `dados/pocos_por_dominio_rn.csv`: desempenho dos poços do SIAGAS em cada domínio hidrogeológico.
- `dados/estacoes_emparn.csv`: os 255 postos pluviométricos da EMPARN, com coordenadas, média anual 1991–2020 e qualidade da série.
- `dados/validacao_chirps_emparn.csv`: comparação entre o CHIRPS e os 106 postos da EMPARN de série boa ou regular.

### Dicionário de colunas: `dados/clima_municipios_rn.csv`

| Coluna | Significado | Unidade |
|---|---|---|
| `chuva_mm_ano` | Chuva média anual 1991–2020, média dos pixels do CHIRPS 2.0 no município | mm/ano |
| `cv_chuva` | Coeficiente de variação da chuva anual 1991–2020 (desvio-padrão ÷ média): irregularidade entre anos | adimensional |
| `etp_mm_ano` | Evapotranspiração potencial média anual (TerraClimate) | mm/ano |
| `indice_aridez` | Chuva (TerraClimate) ÷ evapotranspiração potencial. Abaixo de 0,50 = semiárido; 0,50 a 0,65 = subúmido seco (PNUMA) | adimensional |
| `deficit_mm_ano` | Déficit hídrico climático anual (TerraClimate): água que falta para atender à evapotranspiração | mm/ano |
| `declividade_graus` | Declividade média do terreno (Copernicus DEM GLO-30) | graus |
| `classe_aridez` | Classe pelo índice de aridez | texto |
| `rank_deficit`, `rank_mais_seco` | Posição entre os 167 municípios (1 = maior déficit / menor chuva) | posição |

### Dicionário de colunas: `dados/municipios.csv`

| Coluna | Significado | Unidade |
|---|---|---|
| `cod_ibge` | Código IBGE do município, com 7 dígitos | código |
| `municipio` | Nome oficial do IBGE | texto |
| `mesorregiao`, `microrregiao` | Divisão regional clássica do IBGE (1989): 4 mesorregiões e 19 microrregiões | texto |
| `regiao_intermediaria`, `regiao_imediata` | Divisão regional atual do IBGE (2017): 3 regiões intermediárias e 11 imediatas | texto |
| `decreto_emergencia_35925` | 1 se o município está no Decreto estadual 35.925/2026 (emergência por seca); 0 se não está | 0/1 |
| `alerta_caern` | 1 se está entre os 9 municípios do Seridó com risco de colapso no abastecimento apontado pela Caern; 0 se não está | 0/1 |
| `area_km2` | Área calculada a partir do limite do IBGE simplificado; pode diferir 1 a 2% da área oficial | km² |
| `pontos_agua_siagas` | Total de registros do SIAGAS no município, de todos os tipos e situações | registros |
| `tubulares` | Registros com natureza POÇO TUBULAR, em qualquer situação | poços |
| `tubulares_em_operacao` | Tubulares com situação EQUIPADO ou BOMBEANDO (é um piso, porque muitos registros não informam a situação) | poços |
| `escavados` | Soma de POÇO AMAZONAS, POÇO ESCAVADO (CACIMBA/CISTERNA) e POÇO PONTEIRA | poços |
| `fontes_nascentes` | Soma de FONTE NATURAL e NASCENTE | pontos |
| `monitoramento` | POÇO DE MONITORAMENTO (rede RIMAS e piezômetros); esses poços não abastecem | poços |
| `sem_tipo` | Registros com a natureza do ponto vazia | registros |
| `pontos_por_100km2` | pontos_agua_siagas ÷ area_km2 × 100 | por 100 km² |
| `em_operacao_por_100km2` | tubulares_em_operacao ÷ area_km2 × 100 | por 100 km² |
| `pop_total_2022`, `pop_rural_2022`, `pct_rural` | População total e rural no Censo 2022 | pessoas / % |
| `cisternas_ate_2017` | Cisternas entregues pelo Programa Cisternas até 2017, todos os tipos | cisternas |
| `cisternas_por_mil_rurais` | cisternas_ate_2017 ÷ pop_rural_2022 × 1.000 | por mil moradores rurais |
| `escolas_publicas_rurais_funcionando` | Escolas municipais, estaduais e federais na zona rural e em funcionamento (INEP 2022) | escolas |
| `semiarido` | 1 se o município aparece como semiárido no arquivo de cisternas do MDS | 0/1 |
| `sistema_adutor` | Sistema integrado que atende ou vai atender o município, segundo as fontes; vazio quando as fontes não o ligam a nenhum dos três sistemas mapeados | texto |

A coluna `% em operação` do painel é calculada como tubulares_em_operacao ÷ tubulares × 100.

### Solos

- `dados/solos_municipios_rn.csv`: % da área de terra de cada município em cada classe hidropedológica, solo predominante e sua participação.

### Plano de ação

- `dados/matriz_acoes.csv`: as 87 subações da Matriz Interinstitucional (aba Matriz_Original), com eixo, ação, responsável, tipo, prioridade, nível, risco, quantidade, valor, abrangência, prazo (meses), origem do recurso e as cinco colunas de fonte. Linha A48 corrigida (colunas deslocadas na planilha) e códigos `A.2.x` padronizados como `A2.x`.
- `dados/plano_cruzamento_municipios.csv`: necessidade (1 a 4), cobertura (A a D), PISF, ações que citam o município, classe de lacuna (1 a 6) e os indicadores usados na leitura técnica.

As colunas de fonte da matriz não são exclusivas em algumas linhas (Garantia Safra A42.1 e cisternas A2.8), por isso somam 102% do valor total.

## Dados da pasta "PA - El Nino"

Os dados novos vieram de quatro arquivos .rar (Adutoras_2021_2024, Censo_Escolas_2022, Cisternas_2018 e Reservatorios_RN):

- **Atlas Águas 2021 (ANA):** adutoras e canais do PISF. O status (Operando ou Planejado) é o de 2021; parte das adutoras planejadas, como as do Projeto Seridó, está hoje em obra.
- **Catálogo de Escolas (INEP, 2022):** 2.997 escolas com coordenadas, das quais 885 são públicas, rurais e em funcionamento.
- **Programa Cisternas (MDS):** total acumulado por município até 2017. As entregas posteriores (cerca de 2.300 entre 2023 e fev/2026) não estão no arquivo.
- **Censo 2022 (IBGE):** população urbana e rural por município.
- **Igarn:** volume de 69 reservatórios em 30/11/2026 e qualidade da água (IQA e IET) em 64 pontos. No arquivo original, as colunas de classe não batem com os valores, por isso o painel recalcula as classes com as faixas da CETESB (IQA) e de Lamparelli (IET).
- **SNIRH/ANA:** posição de 54 reservatórios e volume no início e no fim de 2015. Os valores -100 e 9999 do arquivo foram tratados como sem dado.

## Limites

- O SIAGAS não cobre todos os poços perfurados. A contagem indica a infraestrutura cadastrada, não a vazão nem a qualidade da água.
- A situação "em operação" é um piso: em 4.131 tubulares a situação não foi informada, e as vistorias têm datas diferentes.
- Os reservatórios aparecem na sede do município, em posição aproximada.
- Geologia: o mapa do SGB é de 1:500.000, então aluviões estreitas e pequenas manchas sedimentares podem não aparecer. O arquivo do SIAGAS usado não informa a natureza do ponto (inclui poços de monitoramento) e só parte dos poços tem vazão (3.596) ou condutividade (5.463) medidas; as medianas municipais exigem 5 ou mais poços medidos. A lista de atenção mostra semelhança de clima e geologia com os municípios em alerta, não risco confirmado.
- O CHIRPS tem resolução de ~5 km e subestima a chuva no Leste Potiguar (cerca de 18% abaixo dos postos). No interior, a diferença média para os postos da EMPARN é de 11% (correlação de 0,91, sem os postos de código ANA). Os 20 postos de código ANA no relatório da EMPARN ficam em média 22% acima do CHIRPS e dos postos vizinhos do mesmo município; a série deles deve ser conferida no Hidroweb antes de uso.
- Os limites municipais (IBGE, via geodata-br) foram simplificados para o mapa, com tolerância de cerca de 400 m.
- A lista nominal dos municípios da Operação Carro-Pipa não foi publicada nas fontes consultadas.

## Fontes

- Decreto estadual nº 35.925/2026; lista de municípios publicada pelo Agora RN em 27/09/2026.
- Painel El Niño 2026-2027 (Inmet, Cemaden, ANA, SGB, Sedec) e projeções CPC/NOAA de 12/11/2026.
- ANA: boletim dos reservatórios do PISF de 09/11/2026 e Monitor de Secas.
- SIAGAS/Serviço Geológico do Brasil, consultas de 01/12/2026.
- MARÉ – Monitor de Antecipação e Resposta ao El Niño (monitorelnino.com.br).

---
Dados reunidos em 01/12/2026.


## População

A população total usada no mapa, nas fichas, no relatório e no cruzamento com o plano é a estimativa do IBGE para 1º de julho de 2025 (SIDRA, tabela 6579), coluna `pop_estimada_2025`. As colunas `pop_total_2022` e `pop_rural_2022` são do Censo Demográfico 2022, a única fonte oficial com recorte urbano/rural por município; o percentual rural continua referido a 2022.


## Versão 6 (07/12/2026)

### Social, povos e comunidades tradicionais e assentamentos

- **Grupo Social no mapa**: população total (estimativa IBGE 2025), população rural, cisternas, pessoas quilombolas e indígenas (Censo 2022), famílias em assentamentos e a maior vulnerabilidade entre as comunidades de cada município.
- **Camadas** “Povos, comunidades e assentamentos”: 8 territórios quilombolas e 280 assentamentos (INCRA) e 12 aldeias indígenas (FUNAI), coloridos pela vulnerabilidade ou pelo tipo. Passar o mouse mostra a avaliação; o clique fixa a ficha.
- **Aba Comunidades** (`#comunidades`): índice de vulnerabilidade de cada comunidade (IVC = média de exposição, sensibilidade e falta de capacidade adaptativa), gráfico de pressão × capacidade de resposta, classes por tipo, famílias por classe, microrregiões, ranking, ficha com parecer técnico e ações recomendadas, propostas para a matriz, evidências científicas e tabela das 300 comunidades.
- **Aba Impactos socioambientais** (`#impactos`): 12 impactos com peso de 0 a 100, calculado pela classificação de risco do plano e pela exposição medida no painel, comparado com a resposta da matriz.
- As comunidades também aparecem no tooltip e na ficha do município, no relatório por município, no alcance municipal do plano, nos achados da aderência territorial, na metodologia e nos documentos para download (caderno temático em PDF e XLSX).

### Matriz de 06/12/2026

93 subações e R$ 1.913.484.870,07 (somados linha a linha). Novidades em relação à versão de 03/12: A2.27 a A2.32 (Caern, R$ 100,2 milhões) e recurso federal a buscar de R$ 11,6 milhões em A45.2 (131 municípios). O rodapé da planilha soma R$ 1.913.155.078 porque suas fórmulas não alcançam as últimas linhas. Com as novas ações nominais, Guamaré, Macau, Mossoró e São João do Sabugi passam à cobertura B e Natal à C.

### Novos dados

- `dados/comunidades_vulnerabilidade_rn.csv`: 300 comunidades com índice, componentes, indicadores e principais fatores.
- `dados/impactos_socioambientais_rn.csv`: impactos, riscos, P × I, exposição medida, peso e resposta da matriz.
- `dados/social_municipios_rn.csv`: pessoas quilombolas e indígenas (Censo 2022), comunidades e famílias assentadas por município.
- `downloads/plano_elnino_rn_comunidades.pdf` e `.xlsx`: caderno temático das comunidades.

### Comunidades quilombolas certificadas pela Fundação Cultural Palmares (07/12/2026)

A camada e a avaliação passaram a incluir as 40 comunidades quilombolas certificadas pela Fundação Cultural Palmares no RN (332 comunidades no total). Oito coincidem com os territórios do INCRA e mantêm o polígono, agora com o nome da certidão (Jatobá, Acauã, Aroeira, Capoeiras, Sítio Pavilhão, Boa Vista dos Negros, Nova Descoberta e Macambira). As outras 32 não têm coordenadas: aparecem com contorno tracejado em volta de um ponto interno do município, e seus indicadores locais (solo, cristalino, poços, salinidade, adutora) são calculados sobre a área do município. A coluna `loc` de `dados/comunidades_vulnerabilidade_rn.csv` indica o tipo de localização. Com coordenadas de campo, basta substituir o ponto e recalcular.

## Versão 7 (11/12/2026)

### Matriz Interinstitucional de 11/12/2026
- 95 linhas de subação, R$ 1.769.540.345,35 (antes: 93 e R$ 1.913.484.870,07).
- Saíram A2.27 a A2.32 da versão de 06/12 (adutoras Pendências–Macau e Apodi–Mossoró, São José do Seridó, São João do Sabugi, Natal e reúso). Entraram as novas A2.27 (perfuratriz em Caraúbas), A2.28 (plano de abastecimento emergencial), A2.29 (melhoria do sistema de Parelhas) e A2.30 (norma da ARSEP), além de nove linhas sem código na planilha (Bioágua, poços estratégicos, capacitação, fiscalização ambiental, suplementação do rebanho, cestas do MDS), identificadas como `L` + número da linha.
- A2.6 passou de 3.000 para 500 poços; A2.15 de 300 para 100 dessalinizadores. R7 passou a ter uma subação (L73).
- Cobertura estrutural refeita (`cruz4`): Parelhas passa a B (A2.29); São João do Sabugi passa a C; Guamaré, Macau e Mossoró voltam a A; Natal passa a D.

### Nova aba: Ranking de urgência (`#urgencia`)
- Índice de Urgência Municipal (IUM) = 100 × (0,30 situação oficial + 0,20 ameaça climática + 0,15 fragilidade do meio físico + 0,15 pessoas expostas + 0,20 lacuna de resposta). Classes: máxima ≥ 65, alta 52–65, moderada 38–52, baixa < 38. Robustez a pesos iguais: Spearman 0,99.
- Gráficos: barras empilhadas por dimensão, mapa por classe, histograma, dispersão IUM × lacuna, órgãos executores por prioridade e atividades por situação do recurso.
- Ficha do município: perfil das cinco dimensões, indicadores, atividades a executar com prioridade, órgão responsável e subações da matriz com valor e situação do recurso.
- Arquivos: `dados/ranking_urgencia_municipios.csv`, `dados/plano_atividades_municipios.csv`, `downloads/plano_elnino_rn_urgencia.pdf` e `.xlsx` (pesos editáveis).

## Versão 8 (11/12/2026, tarde)
- Matriz: 2ª revisão de 11/12/2026, com 93 linhas e R$ 1.776.198.557,43. Saíram três subações da SESAP/CEREST; entrou a distribuição de feno a preço subsidiado (EMPARN/EMATER); A58.1 passou a R$ 6,1 milhões e 8 municípios; A42.1 ganhou recurso estadual empenhado; cestas do MDS subiram a R$ 12,4 milhões; quatro subações mudaram de nível. Linhas sem código mantêm o identificador da 1ª revisão (pelo texto).
- Plano de Ação (versão 2): nova seção "Risco por mesorregião" na aba Plano de ação, com a Tabela 18 (probabilidade × impacto e Índice de Risco Regional) e as ações prioritárias das Tabelas 24 a 27 ligadas às subações da matriz. Na ficha do ranking de urgência, as subações priorizadas para a mesorregião do município aparecem marcadas.
- Caderno do ranking em PDF: corrigida a sobreposição da tabela (a classe da tabela coincidia com a classe do título da capa, posicionada de forma absoluta) e o gráfico passou a ser dividido em blocos que não atravessam páginas.

## Versão 9 (13/12/2026)
- **Matriz:** passa a ser lida só da aba "Cópia de Matriz_Original" (as demais abas são desconsideradas). São 84 subações e R$ 529.770.215,91, somados linha a linha. Saíram as grandes obras de adução (Projeto Seridó Norte e Sul, Sistema Adutor do Agreste, Costa Branca, Ramal do Apodi, canal do Pataxó e comboios de perfuração). A 1ª etapa do Projeto Seridó continua contada como obra em execução, fora da matriz.
- **Aba Orçamento (`#orcamento`):** soma as cinco fontes (caixa, estadual empenhado, federal garantido, estadual a buscar e federal a buscar), R$ 132,6 milhões em 41 subações. Mostra o desembolso mensal na meta de 3 meses (ou nos prazos da matriz), a execução acumulada, a distribuição por fonte, eixo e órgão, e a tabela das subações.
- **Plano de ação:** nova seção "Poços previstos na matriz", com filtro por órgão (SAPE, SEDRAF e SEMARH) e os municípios onde perfurar rende mais; e "Prazos de execução", com as faixas de prazo marcadas na matriz (uma subação pode ter mais de uma), por eixo e por órgão.
- **Aba Escolas (`#escolas`):** 112 escolas estaduais em alerta hídrico (levantamento da SEEC, Censo Escolar 2025). Inclui mapa, ranking de impacto hídrico, ficha com o que cada escola tem e o que falta, e as 24 subações propostas pela SEEC (identificadas como "SEEC-", porque os códigos A54 a A57 da matriz online pertencem a outros órgãos).
- **Dados novos:** `dados/escolas_alerta_hidrico_rn.csv` e `dados/acoes_propostas_seec.csv`. PDFs e planilhas foram gerados de novo.

## Versão 10 (17/12/2026)
- **Matriz de 17/12/2026** (Matriz Enfrentamento_03_12_2026.xlsm), com as duas abas consideradas:
  - `Matriz_Original_TODAS.AÇÕES`: 93 subações, R$ 1.756.554.557,43. É a base do Plano de ação, do ranking de urgência e da cobertura territorial.
  - `Matriz_Original_Ações_RESPOSTA `: 84 subações, R$ 529.770.215,91. É a base padrão da aba Orçamento (com seletor para TODAS.AÇÕES) e marca as subações de resposta.
  - Na aba TODAS.AÇÕES mudaram A40.2 (R$ 192 mil → R$ 248 mil), A41.1 (R$ 22,7 mi → R$ 3 mi em caixa, OGU) e A58.1 (fontes federais).
- **Plano de ação**: filtro "Todas as ações / só resposta / só fora da resposta", selo "só em TODAS" e achados reescritos.
- **Escolas**: nova seção "O que o Plano diz sobre as escolas" (versão 3 do Plano): 112 escolas em alerta por mesorregião e 49 escolas de Natal em níveis de risco de alagamento.
- **Nova aba Bombeiros (CBM)**: ações do CBMRN na matriz, 4.016 ocorrências da Operação AMA (jul–nov/2026), mapa da Operação Protetor do Bioma Caatinga (132 de 167 municípios visitados) e onde reforçar a prevenção. Dados em `dados/cbm_municipios_rn.csv` e `dados/cbm_ama_ocorrencias_2026.csv`.
- Downloads (PDF e XLSX) regenerados; a aba Subações dos XLSX ganhou a coluna "Na aba RESPOSTA".
- **Layout novo** adotado em `index.html`: mesma paleta, navegação lateral numerada em telas largas, cabeçalho centralizado, tipografia IBM Plex e indicadores em formato de instrumento. O layout anterior, com o mesmo conteúdo, fica em `layout_anterior.html`.
