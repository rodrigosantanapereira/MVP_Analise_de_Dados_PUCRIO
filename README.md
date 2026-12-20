# Perfil dos acidentes nas rodovias federais brasileiras em 2025

MVP da disciplina de Análise de Dados e Boas Práticas (Pós-graduação PUC-Rio).

- **Autor:** Rodrigo Santana Pereira
- **Matrícula:** 405202001574
- **Notebook no Colab:** https://colab.research.google.com/drive/1cO_3-uZyiAlmgQLNkCo9ppVj9JwYb26x?usp=sharing

## Objetivo

Entender o perfil dos acidentes nas rodovias federais do Brasil: onde acontecem (estados, municípios, rodovias e delegacias), quando acontecem (mês, dia da semana e período do dia) e em que condições ocorrem os acidentes graves e fatais.

A análise é descritiva e exploratória, sem treinamento de modelos. O trabalho testa três hipóteses:

- **H1:** a proporção de acidentes com mortos é maior quando há chuva do que quando não há chuva.
- **H2:** colisões frontais resultam em vítimas graves ou fatais com mais frequência do que os demais tipos de acidente.
- **H3:** Minas Gerais e Bahia são os estados com mais acidentes nas rodovias federais.

## Dados

- **Fonte:** Polícia Rodoviária Federal (PRF), Dados Abertos da PRF, seção *Acidentes*, arquivo *Agrupados por ocorrência*, ano 2025.
- **Página oficial:** https://www.gov.br/prf/pt-br/acesso-a-informacao/dados-abertos/dados-abertos-da-prf
- **Dicionário de dados:** https://www.gov.br/prf/pt-br/acesso-a-informacao/dados-abertos/dicionario-acidentes
- **Arquivo:** `datatran2025.zip`, com um CSV separado por `;` e codificação latin-1.
- **Período:** 01/01/2025 a 31/12/2025.
- **Tamanho:** 72.529 acidentes (linhas) e 30 colunas.
- **Unidade de observação:** cada linha é um acidente atendido pela PRF em rodovia federal.
- **Data de obtenção:** 20/11/2026. A PRF atualiza os arquivos mensalmente, então versões baixadas em outras datas podem ter pequenas diferenças.
- **Condições de uso:** dados abertos do governo federal, de uso livre com citação da fonte. Não há dados pessoais identificáveis.

A malha dos estados usada no mapa e na verificação das coordenadas vem do projeto [click_that_hood](https://github.com/codeforgermany/click_that_hood) (arquivo `brazil-states.geojson`).

## Estrutura do repositório

| Arquivo | Descrição |
|---|---|
| `MVP_RODRIGO_SANTANA_PEREIRA_acidentes_prf_2025.ipynb` | Notebook com todo o código, os resultados e as análises |
| `datatran2025.zip` | Cópia do arquivo original da PRF (opcional, usada se o Drive da PRF estiver indisponível) |
| `README.md` | Este arquivo |

## Como executar

1. Abra o notebook no Google Colab (link no início deste arquivo) ou faça upload do `.ipynb` em https://colab.research.google.com.
2. Use **Ambiente de execução > Executar tudo**.
3. O notebook baixa sozinho o arquivo da PRF a partir do Google Drive público da PRF, usando o pacote `gdown`. Não é preciso token, senha nem upload manual.
4. Se o download pelo Drive falhar, preencha a variável `URL_GITHUB` (seção 3.3) com o link *raw* do `datatran2025.zip` deste repositório e execute de novo.

A execução completa leva poucos minutos. A semente aleatória é fixada (`np.random.seed(42)`), embora nenhuma etapa dependa de sorteio.

### Dependências

Todas já vêm instaladas no Colab, exceto o `gdown`, que o próprio notebook instala se faltar.

| Pacote | Versão usada |
|---|---|
| Python | 3.13 |
| pandas | 2.2.3 |
| numpy | 2.4.6 |
| matplotlib | 3.10.0 |
| seaborn | 0.13.2 |
| scipy | 1.16.3 |
| geopandas | 1.2.1 |
| gdown | 5.2.2 |

## Organização do notebook

1. **Problema e perguntas:** contexto, relevância, unidade de observação e hipóteses.
2. **Fonte e significado dos dados:** origem, período, condições de uso e dicionário das variáveis.
3. **Ambiente e carregamento:** importações (3.1), configurações e funções de apoio aos gráficos (3.2) e carga dos dados (3.3).
4. **Análise exploratória:**
   - 4.1 tipos, ausências, duplicidades, inconsistências e valores extremos;
   - 4.2 criação das variáveis usadas na análise (mês, período do dia, chuva, acidente com morte, acidente grave ou fatal);
   - 4.3 estatísticas descritivas e frequências;
   - 4.4 figuras: gravidade e clima (pizza), acidentes por estado, mapa, boxplots por mês, dia da semana e período, testes das hipóteses e rankings de rodovias, municípios e delegacias.
5. **Pré-processamento e decisões:** quatro decisões (D1 a D4) e a conferência da base final.
6. **Respostas e conclusão:** respostas às hipóteses, síntese, próximos passos, referências e declaração de uso de IA.
7. **Checklist de entrega.**

## Decisões de pré-processamento

| Decisão | Problema | O que foi feito |
|---|---|---|
| D1 | 383 coordenadas fora da UF informada | Coordenadas anuladas, registros mantidos (remover tiraria 4,6% dos acidentes do RJ) |
| D2 | `pessoas` menor que a soma das vítimas em 3.823 registros | `pessoas` recalculada como a soma das vítimas; 1 classificação vazia preenchida |
| D3 | Acidentes com muitos veículos (até 82) | Mantidos, porque são coerentes com o número de pessoas registradas |
| D4 | Normalização, padronização e PCA | Não aplicadas, porque a análise compara contagens e percentuais, sem modelos |

Nenhuma linha foi removida. A base original é preservada em `df_original`.

## Principais resultados

- **H1, não confirmada:** com chuva, 6,16% dos acidentes tiveram morte; sem chuva, 7,25% (qui-quadrado, p = 0,0002).
- **H2, confirmada:** 63,3% das colisões frontais tiveram vítima grave ou fatal, contra 25,8% dos demais tipos. Só o atropelamento de pedestre é mais grave (67,2%).
- **H3, confirmada em parte:** Minas Gerais lidera com 9.570 acidentes. A Bahia é só a 7ª em número de acidentes, mas a 3ª em acidentes com morte, com 11,6% de letalidade.
- A BR-101 e a BR-116 concentram 33,1% dos acidentes do país.
- Os acidentes aumentam ao longo do ano e nos fins de semana. A madrugada tem poucos acidentes, mas a maior proporção com morte (12,1%).

## Limitações

- A base cobre apenas rodovias federais atendidas pela PRF.
- Não há dados de volume de tráfego nem de extensão das rodovias, por isso as comparações entre estados e rodovias são em números absolutos ou percentuais dos próprios acidentes, e não em risco por veículo ou por quilômetro.
- Condição do tempo, tipo e causa do acidente são anotados pelo agente no atendimento.
- Os resultados mostram associações, não causas.
