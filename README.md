# UMA ANÁLISE DE MEMES OFENSIVOS E DE CUNHO POLÍTICO NO CONTEXTO DA ELEIÇÃO BRASILEIRA DE 2022

Dados em formato de tabela pronto para processamento (.csv) podem ser encontrados no diretório ```/dados```. Cada linha dos arquivos ```dados/memeteca.csv``` e ```dados/dados_refinados.csv``` corresponde a uma instância de meme rotulado. ```dados/dados_refinados.csv``` possui alguns campos adicionais resultantes de análise com base em contexto linguístico e sociopoítico. Os dados completos para visualização podem ser encontrados no seguinte link: [website](https://interfaces-ufscar.github.io/memes-ofensivos-2022/).

# Dados

Ambos os arquivos contém as seguintes colunas:

| Coluna                                         | Definição                                                                                           | Tipo                         |
|------------------------------------------------|-----------------------------------------------------------------------------------------------------|-----------------------------:|
| ID_MEME                                        | Nome da checagem (atribuído pela agência)                                                           | string                       |
| URL                                            | Data (mês/dia/ano) em que foi realizada a checagem                                                  | string                       |
| ENTIDADE NOMEADA                               | Veracidade da notícia checada (Falsa, Verdadeira, Parcialmente verdadeira, etc.), segundo a agência | string                       |

<br>

```dados/memeteca.csv``` também contem as seguintes colunas:

| Coluna                                         | Definição                                                                                           | Tipo                         |
|------------------------------------------------|-----------------------------------------------------------------------------------------------------|-----------------------------:|
| Rótulo                                         | Nome da checagem (atribuído pela agência)                                                           | string                       |
| CONTEXTO                                       | Data (mês/dia/ano) em que foi realizada a checagem                                                  | string                       |

<br>

```dados/dados_refinados.csv``` também contem as seguintes colunas:

| Coluna                                         | Definição                                                                                           | Tipo                         |
|------------------------------------------------|-----------------------------------------------------------------------------------------------------|-----------------------------:|
| Taxonomia                                      | Nome da checagem (atribuído pela agência)                                                           | string                       |
| Espectro Político                              | Data (mês/dia/ano) em que foi realizada a checagem                                                  | string                       |
| Adendos                                        | Data (mês/dia/ano) em que foi realizada a checagem                                                  | string                       |
| Recorrências                                   | Data (mês/dia/ano) em que foi realizada a checagem                                                  | number                       |

<br>

# Visualização

A [página](https://interfaces-ufscar.github.io/memes-ofensivos-2022/) oferece a navegação dos dados em forma de planilha, incluindo funcionalidades de seleção e filtro, através da utilização de menus suspensos, e também contém análises e recortes em forma de gráficos e tabelas focais.

# Licença
<p xmlns:cc="http://creativecommons.org/ns#" ><a rel="cc:attributionURL" href="https://github.com/Interfaces-UFSCAR/Dataset-FakeNews">This work</a> by <a rel="cc:attributionURL dct:creator" property="cc:attributionName" href="http:// dgp.cnpq.br/dgp/espelhogrupo/5226786888084066">Interfaces - Núcleo de Estudos Sociopolíticos dos Algoritmos e da Inteligência Artificial</a> is licensed under <a href="https://creativecommons.org/licenses/by-nc-sa/4.0/?ref=chooser-v1" target="_blank" rel="license noopener noreferrer" style="display:inline-block;">CC BY-NC-SA 4.0<img style="height:22px!important;margin-left:3px;vertical-align:text-bottom;" src="https://mirrors.creativecommons.org/presskit/icons/cc.svg?ref=chooser-v1" alt=""><img style="height:22px!important;margin-left:3px;vertical-align:text-bottom;" src="https://mirrors.creativecommons.org/presskit/icons/by.svg?ref=chooser-v1" alt=""><img style="height:22px!important;margin-left:3px;vertical-align:text-bottom;" src="https://mirrors.creativecommons.org/presskit/icons/nc.svg?ref=chooser-v1" alt=""><img style="height:22px!important;margin-left:3px;vertical-align:text-bottom;" src="https://mirrors.creativecommons.org/presskit/icons/sa.svg?ref=chooser-v1" alt=""></a></p>
