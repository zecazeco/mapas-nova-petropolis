# Mapas de Risco de Nova Petrópolis

Mapas interativos de Nova Petrópolis (RS) feitos a partir de imagens de satélite, para
ajudar moradores, Defesa Civil e quem usa as rodovias a enxergar onde o terreno é mais
frágil, como a cidade cresce e o que acontece com a mata.

**Acesse:** https://zecazeco.github.io/mapas-nova-petropolis/

## Por que estes mapas

Em maio de 2024, as chuvas extremas no Rio Grande do Sul provocaram centenas de
deslizamentos em Nova Petrópolis. Muitos deles aconteceram em encostas que já davam
sinais de fragilidade quando vistas de cima: declive forte, terreno côncavo que junta
água, beira de estrada e mata cortada. Estes mapas reúnem essas pistas num lugar só,
numa linguagem simples, para que mais gente saiba onde olhar com atenção antes da próxima
chuva forte.

## Os mapas

1. **Encostas**: áreas de atenção alta ou muito alta para deslizamento, setores de
   risco oficiais do Serviço Geológico do Brasil e sinais de alerta no terreno. O modelo
   olha o relevo (declive, forma da encosta, caminho da água), a cobertura do solo e o
   histórico de corte da mata, e aprendeu com os deslizamentos de 2024 de toda a região da Serra,
   não só do município. Usa também um resumo do que os
   satélites viam de cada lugar em 2022, antes dos deslizamentos de 2023 e 2024.
2. **Cicatrizes**: deslizamentos e erosão de margem de rio vistos pelo
   satélite de 2017 a 2026. Mostra o que já aconteceu; o mapa de Encostas mostra onde é mais
   provável acontecer. Cada mancha tem um código (toque nela): se alguma não confere com o
   terreno, informe o código para que seja corrigida.
3. **Rodovias**: trechos da BR-116 e da RS-235 mais sujeitos a queda de barreira, com a
   quilometragem das placas, pontes e bueiros que podem entupir e deslizamentos
   noticiados de 2016 a 2026. Cerca de 55% da BR-116 no município passa por encostas de
   atenção alta ou muito alta.
4. **Crescimento da cidade**: a área urbana ano a ano desde 1985 e as regiões com tendência
   de crescimento nos próximos 10 anos (cerca de 210 ha no ritmo atual). Mostra também
   quanto do crescimento recente avançou sobre encostas de atenção.
5. **Mata**: mata nativa e plantações ano a ano desde 2001, onde foram cortadas e onde a mata
   voltou, com destaque para cortes em encostas de atenção. De 2001 a 2025, cerca de
   1.850 ha de mata ou plantação foram cortados e não voltaram (240 ha em encostas de
   atenção), e cerca de 2.700 ha de mata surgiram ou voltaram.

Cada mapa pode ser visto sobre imagem de satélite ou mapa simples, em 2D ou 3D, e cada
painel traz os números de acerto ao lado da legenda.

## Quanto os mapas acertam

> **Resumo:** as encostas pintadas no mapa ocupam **16% do município** e reuniram **72% dos deslizamentos de
> 2024**. O mapa aprendeu com essa chuva extrema; nas chuvas menores ainda não há um teste confiável de quanto ele
> acerta. No mapa de cicatrizes, cerca de **3 em cada 4** manchas mostradas são deslizamento.

### Encostas: deslizamentos de 2024 em cada cor

| Cor no mapa | Área do município | Deslizamentos de 2024 | Comparado à média |
|---|---:|---:|---:|
| 🟥 Atenção muito alta | 5,3% | **45%** | **7,1×** |
| 🟧 Atenção alta | 10,4% | **27%** | **2,2×** |
| Sem cor (média e baixa) | 84% | 28% | 0,5× |

- O teste usou os 335 deslizamentos de 2024 mapeados pelo Serviço Geológico do Brasil. Cada parte do município foi
  avaliada por um modelo que **não tinha visto** os deslizamentos daquela parte.
- Em outro inventário independente (pontos da NASA), 84% dos deslizamentos caíram nas áreas coloridas. Dos 23 pontos
  de deslizamento conhecidos de moradores, 15 ficaram em atenção alta ou muito alta; das 13 quedas de barreira
  noticiadas nas rodovias, 8.
- Em cinco municípios vizinhos que o modelo **nunca viu** (Canela, Vale Real, Alto Feliz, Linha Nova e Picada Café), o
  mesmo método reuniu **57%** dos deslizamentos de 2024 em 15% da área (de 31% a 82%, conforme o município).

### Encostas: e em outras chuvas?

2024 foi uma chuva extrema, e o mapa aprendeu com ela. Nas chuvas menores, os deslizamentos são pequenos e espalhados,
muitos em cortes de estrada e terrenos mexidos, e **ainda não sabemos com segurança quanto o mapa acerta**:

- na chuva forte de 2023, cerca de **metade** das cicatrizes ficou nas áreas mais altas do mapa (15% do
  município), mais de 3 vezes o acaso;
- nas chuvas menores de outros anos, o resultado ficou **perto do acaso**;
- esses números vêm de um teste refeito em 12/2026, sem um defeito que deixava o modelo "ver" algumas cicatrizes
  nas imagens usadas como dado. Parte das cicatrizes ainda está sendo conferida, e os números podem mudar.
- **Como ler:** a cor diz onde é *mais provável*, não que vai deslizar. Mesmo em atenção muito alta, só cerca de 3% do
  terreno deslizou em 2024. E muitos deslizamentos acontecem em áreas sem cor: **área sem cor não é área sem risco**.

### Cicatrizes: as manchas são mesmo deslizamentos?

Teste principal: **199 manchas sorteadas** (12/2026), conferidas às cegas por morador (sem saber o que o modelo tinha
dito), olhando as imagens do satélite da época da mudança e fotos de alta resolução de antes e depois.

| O que foi medido | Resultado |
|---|---:|
| **Manchas que o mapa mostra** (confiança alta e conferidas por morador, ~700) | **cerca de 77%** são deslizamento (68% a 85%) |
| Confiança alta, já revisadas por morador nas imagens | 74% (62% a 84%) |
| Confiança alta, nunca revisadas | 65% (53% a 75%) |
| Confiança média (oculta; aparece pela caixinha) | 31% (17% a 49%) |
| Confiança baixa (oculta; aparece pela caixinha) | 23% (9% a 43%) |
| Manchas com chuva forte que o modelo descartou | cerca de 2% eram deslizamento |
| Erosão de margem conferida nas imagens | 44 de 45 confirmadas |

- Em 2024 as cicatrizes são grandes e típicas, e o acerto é maior (72% a 85% na confiança alta) do que nos outros anos
  (54% a 62%).
- Só entram deslizamentos com chuva forte pouco antes da mudança: pelo menos 77 mm em 24 horas ou 144 mm em 3 dias.
- Quando não é deslizamento, a mancha costuma ser **corte de mata para lavoura** ou **corte de estrada ou obra**.
- O satélite **não vê tudo**: deslizamentos pequenos (menos de ~400 m²), embaixo de árvores, de chuva fraca ou
  escondidos por nuvem ficam de fora.
- A conferência é visual, à distância, e pode ter erros. Os números entre parênteses mostram a margem de incerteza.
- A data mostrada é a da primeira imagem sem nuvem que mostra a mudança, e pode vir semanas depois do deslizamento.

### Crescimento da cidade: a tendência acerta?

A tendência foi testada no passado: um modelo treinado só com o crescimento de 2006 a 2015
apontou onde a cidade cresceria de 2016 a 2021, e o resultado foi comparado com o que de
fato aconteceu.

| Azul no mapa | Virou cidade ali ou a até 100 m | O próprio terreno virou cidade | Comparado ao acaso |
|---|---:|---:|---:|
| Forte | **55%** | 5,4% | **11×** |
| Média | 54% | 4,6% | 9× |
| Fraca | 52% | 4,5% | 9× |

- **54%** de tudo o que virou cidade de 2016 a 2021 ficou dentro do azul ou a até 100 m dele.
- O teste não usa as estradas: as de hoje incluem as ruas abertas para a cidade nova desses anos, o que inflava o
  acerto (versão anterior desta página: 69% e 18× na faixa forte).
- **Como ler:** o mapa acerta bem a *região* para onde a cidade vai, não o *lote*. O teste
  cobriu 6 anos; em 10 anos, como no mapa, as taxas tendem a ser maiores.

## Fontes

- Imagens de satélite: Sentinel-2 (ESA/Copernicus), CBERS-4A (INPE) e Landsat (NASA/USGS)
- Resumo das imagens de satélite de 2022: Satellite Embeddings (Google DeepMind, via Google Earth Engine)
- Relevo: Copernicus DEM, FABDEM e Terrain Tiles (AWS)
- Inventários de deslizamentos de 2024: Serviço Geológico do Brasil (SGB), UFRGS e NASA
- Setores de risco: SGB, via Defesa Civil de Nova Petrópolis
- Construções: Google Open Buildings
- Mata e plantações: MapBiomas Brasil (Coleção 11)
- Cobertura e perda de floresta: ESA WorldCover e Global Forest Change (Hansen/UMD)
- Geologia e solos: IBGE
- Chuva: pluviômetro de Nova Petrópolis, UFRGS, NASA POWER e NASA IMERG
- Estradas e localidades: OpenStreetMap
- Notícias: Prefeitura de Nova Petrópolis, ABC+, Jornal do Comércio, GZH e Jornal A Ponte
- Fundo do mapa: Esri World Imagery e OpenFreeMap

## Limitações

- O relevo usado tem 30 m de resolução: encostas pequenas, cortes de estrada e aterros
  recentes podem não aparecer.
- O modelo aprendeu principalmente com as chuvas de 2024; outro tipo de chuva pode
  produzir outro padrão de deslizamentos.
- O mapa Cicatrizes depende de imagens sem nuvem: em meses muito nublados a data da queda
  fica imprecisa, e deslizamentos menores que cerca de 300 m² quase não aparecem.
- Profundidade do solo e drenagem de casas e estradas não são vistas por satélite e
  pesam muito no risco real.

## O que pode melhorar

Estes mapas foram feitos só com dados gratuitos. O que mais faria diferença:

- **Imagens de satélite com mais detalhe.** O Sentinel-2 tem pixel de 10 m: um deslizamento pequeno ocupa poucos
  pixels e se confunde com corte de mata, lavoura ou obra. Imagens de 3 m (PlanetScope) ou de menos de 1 m (fotos de
  alta resolução) separariam bem melhor uma cicatriz de deslizamento de uma área desmatada ou de uma estrada nova.
- **Imagens mais frequentes.** Um deslizamento acontece em horas; uma obra ou um desmatamento costuma levar dias ou
  semanas. Com imagens diárias, dava para separar os dois pelo tempo da mudança e datar o deslizamento no dia da
  chuva. Hoje, com uma imagem a cada 5 dias e muita nuvem nos períodos de chuva, a data pode ficar semanas depois.
- **Relevo com mais detalhe (LiDAR).** O relevo usado tem 30 m. Um levantamento LiDAR (laser aéreo, ~1 m) mostraria
  cicatrizes antigas escondidas sob a mata, cortes de estrada, a forma exata das encostas e por onde a água escorre,
  o que melhora tanto o mapa de encostas quanto o de cicatrizes.
- **Mapa de solos mais detalhado.** O tipo e a profundidade do solo pesam muito: deslizamentos acontecem mais onde há
  uma camada fina de terra sobre a rocha (como o Neossolo, solo raso e pedregoso) do que em solos profundos e bem
  drenados (como o Nitossolo). Os mapas de solo disponíveis são muito grosseiros (um mesmo trecho do mapa cobre vários
  morros) e, nos testes, não melhoraram o resultado. Um mapa de solos em escala de detalhe, com a profundidade até a
  rocha medida em campo em alguns pontos, poderia ajudar, sobretudo junto com o relevo LiDAR.
- **Mais pluviômetros (para o mapa de cicatrizes e para os alertas).** O mapa de encostas não usa chuva: ele mostra
  onde o terreno é frágil. Mas o mapa de cicatrizes só aceita um deslizamento quando houve chuva forte (77 mm em
  24 horas ou 144 mm em 3 dias), e hoje essa chuva vem de um só pluviômetro no município e de um satélite com pixel de ~10 km. Uma chuva
  forte isolada numa encosta pode passar sem registro, e o deslizamento que ela causou fica de fora. Com mais
  pluviômetros, o mapa de cicatrizes erraria menos, o mapa de encostas aprenderia com exemplos melhores, e daria para
  saber com mais segurança quanta chuva costuma provocar deslizamentos.
- **Conferência em campo.** A conferência atual é visual, à distância. Visitar uma amostra de manchas confirmaria o
  que é deslizamento e daria um acerto mais seguro.

## Aviso

Os mapas são estimativas feitas a partir de imagens de satélite e de um modelo estatístico.
Eles indicam onde olhar com mais atenção e não substituem a vistoria da Defesa Civil
(telefone 199) nem laudos técnicos. Áreas sem cor não são áreas sem risco.
