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
- **Plano de ação:** síntese do Plano Estadual de Enfrentamento aos Efeitos do El Niño 2026–2027, da Matriz Interinstitucional de Ações (aba Cópia de Matriz_Original, 12/12/2026) e do Relatório de cruzamento estratégico: valor por eixo e por fonte, perfil das 84 subações, matriz interativa eixo × risco com filtros (inclusive por órgão) e busca, **poços por órgão** (`#plano-pocos`), matriz de probabilidade × impacto dos 11 riscos, níveis operacionais, governança e indicadores. A parte final cruza a matriz com os dados do painel: nove achados, quadro necessidade × cobertura com a lista de municípios, ficha de cada município com as ações que o alcançam e alertas técnicos, e tabela dos 167. Links diretos: `#plano`, `#plano-eixos`, `#plano-cruz`, `#plano-mun`.
- **Documentos para download** (na aba Plano de ação, `#plano-dl`): caderno técnico em PDF e planilha XLSX, consolidados ou por eixo, gerados na pasta `downloads/`. O PDF tem capa no padrão do Plano Estadual, indicadores, gráficos, matriz de riscos, matriz de ações, achados da aderência territorial e notas metodológicas; a planilha tem resumo calculado por fórmulas, gráficos, subações, riscos, achados e, no consolidado e no Eixo 2, a aba de municípios.
- **Cronograma** (`#cronograma`): as faixas de prazo da matriz (menos de 2 meses, 2 a 4 meses, mais de 4 meses) numa linha do tempo de 12 meses a partir do mês de início escolhido, com o número de ações em andamento a cada mês e filtros por eixo, órgão e prazo.
- **Orçamento** (`#orcamento`): investimento = recurso em caixa + estadual a buscar + federal a buscar, com a meta de executar tudo em 3 meses (3/12 do ano): desembolso mês a mês, composição, distribuição por eixo e por órgão, compatibilidade dos prazos com a meta e tabela das ações com situação (pronta, parcial, a captar).
- **Escolas** (`#escolas`): as 112 escolas estaduais em alerta hídrico do levantamento da SEEC (Censo Escolar 2025): mapa por município, ranking por impacto hídrico, o que cada escola tem ou não tem (água, saneamento, estrutura e conforto) e as ações propostas pela SEEC.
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

- `dados/matriz_acoes.csv`: as 84 subações da Matriz Interinstitucional (aba Cópia de Matriz_Original, 12/12/2026), com eixo, ação, responsável, tipo, prioridade, nível, risco, quantidade, valor, abrangência, prazo (meses), origem do recurso e as cinco colunas de fonte. Linha A48 corrigida (colunas deslocadas na planilha) e códigos `A.2.x` padronizados como `A2.x`.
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


## Versão 7 (13/12/2026)

### Matriz: aba Cópia de Matriz_Original
O painel passou a usar só a aba **Cópia de Matriz_Original** da planilha *Matriz Enfrentamento_03_12_2026.xlsm* (Drive, versão de 12/12/2026). São 84 subações e R$ 530.600.215,91 somados linha a linha (o rodapé da planilha soma R$ 529.368.005,90 porque não conta valores digitados como texto). Linhas sem código recebem `L` + número da linha (por exemplo, `L19` é a adutora emergencial Acari–Carnaúba dos Dantas–Parelhas). Na nova versão as colunas de recurso estão em outra ordem (U caixa, V estadual a buscar, W estadual empenhado, X federal garantido, Y federal a buscar); o painel lê cada uma pelo nome.

Com a matriz nova, a cobertura estrutural por município foi recalculada: saíram as ações nominais A2.23, A2.25, A2.28, A2.30 e A2.31 da versão anterior; entraram A2.29 (Parelhas, recurso em caixa, cobertura B) e L19 (adutora sem recurso garantido, cobertura C). Mudaram de classe 12 municípios, entre eles Areia Branca e Porto do Mangue (de B para D) e São João do Sabugi (de B para C).

### Plano orçamentário
- Investimento = caixa + estadual a buscar + federal a buscar = R$ 106,3 milhões (caixa R$ 16,7 mi; estadual a buscar R$ 21,3 mi; federal a buscar R$ 68,3 mi).
- Meta de execução em 3 meses: R$ 35,4 milhões por mês. O caixa cobre 47% do primeiro mês.
- Federal garantido (R$ 24,3 mi) e estadual empenhado (R$ 2,0 mi) ficam fora da conta do investimento, como definido para o plano.

### Escolas
- `dados/escolas_alerta_hidrico_seec.csv`: as 112 escolas da aba LEVANTAMENTO da planilha da SEEC (*ACOES_EL_NINO_LEVANTAMENTO_ESCOLAS_ESTADUAIS_v2.xlsx*), com prioridade, matrículas, fontes de água e infraestrutura. A planilha da Educação tem estrutura diferente da matriz online; as 24 ações que ela propõe (A54 a A57 da SEEC) aparecem na aba Escolas, separadas da matriz.
- Ordem do ranking: prioridade da SEEC; depois pontos de fragilidade (sem rede pública 3, carro-pipa 3, município em alerta da Caern 2 ou em emergência 1, zona rural 1); depois matrículas.
- O censo não traz coordenadas das escolas urbanas, por isso o mapa da aba agrupa as escolas por município.

### Downloads
- `downloads/matriz_acoes_2026-12-12.xlsx`: orçamento com fórmulas, subações e escolas em alerta. Os cadernos em PDF e XLSX por eixo continuam os de 05/12, feitos com a versão anterior da matriz.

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
