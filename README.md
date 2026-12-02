# UMA ANÁLISE DE MEMES OFENSIVOS E DE CUNHO POLÍTICO NO CONTEXTO DA ELEIÇÃO BRASILEIRA DE 2022

Dados em formato de tabela pronto para processamento (.csv) podem ser encontrados no diretório ```/dados```. Cada linha dos arquivos ```dados/memeteca.csv``` e ```dados/dados_refinados.csv``` corresponde a uma instância de meme rotulado. ```dados/dados_refinados.csv``` possui alguns campos adicionais resultantes de análise com base em contexto linguístico e sociopoítico. Os dados completos para visualização podem ser encontrados no seguinte link: [website](https://interfaces-ufscar.github.io/memes-ofensivos-2022/).

# Dados

Ambos os arquivos contém as seguintes colunas:

| Coluna                                         | Definição                                                                                           | Tipo                         |
|------------------------------------------------|-----------------------------------------------------------------------------------------------------|-----------------------------:|
| ID_MEME                                        | Identificador do meme usado para relacionar registros entre os arquivos. No CSV refinado, o cabeçalho é `ID_Meme`. | string                       |
| URL                                            | Endereço direto da imagem do meme, hospedada no serviço de mídia do Twitter.                        | string                       |
| ENTIDADE NOMEADA                               | Entidades identificadas no meme, como pessoas, grupos, instituições, personagens ou símbolos. O campo pode conter mais de uma entidade. No CSV refinado, o cabeçalho é `Entidade Nomeada`. | string                       |

<br>

```dados/memeteca.csv``` também contem as seguintes colunas:

| Coluna                                         | Definição                                                                                           | Tipo                         |
|------------------------------------------------|-----------------------------------------------------------------------------------------------------|-----------------------------:|
| Rótulo                                         | Classificação atribuída ao item na Memeteca. Os valores são `Ofensivo`, `Não ofensivo` e `Não é meme`. | string                       |
| CONTEXTO                                       | Descrição do conteúdo do meme e das referências que ajudam a interpretá-lo, como eventos, personagens ou elementos do contexto político e cultural. | string                       |

<br>

```dados/dados_refinados.csv``` também contem as seguintes colunas:

| Coluna                                         | Definição                                                                                           | Tipo                         |
|------------------------------------------------|-----------------------------------------------------------------------------------------------------|-----------------------------:|
| Taxonomia                                      | Categoria principal atribuída ao meme na análise refinada, como `Piada personagem`, `Lugar comum` ou `Piadas situacionais`. | string                       |
| Espectro Político                              | Posicionamento político atribuído ao meme na análise. Os valores são `Direita`, `Esquerda`, `Neutro` e `Não identificado`. | string                       |
| Adendos                                        | Categoria complementar registrada na revisão taxonômica, quando aplicável. Os valores observados são `Moral`, `Fake news`, `Acusação` e `Violência`. | string                       |
| Recorrências                                   | Contagem de ocorrências registrada para o meme na base refinada. Na versão atual do CSV, todos os registros têm valor `1`. | number                       |

<br>

# Visualização

A [página](https://interfaces-ufscar.github.io/memes-ofensivos-2022/) oferece a navegação dos dados em forma de planilha, incluindo funcionalidades de seleção e filtro, através da utilização de menus suspensos, e também contém análises e recortes em forma de gráficos e tabelas focais.

# Licença
<p xmlns:cc="http://creativecommons.org/ns#" ><a rel="cc:attributionURL" href="https://github.com/Interfaces-UFSCAR/Dataset-FakeNews">This work</a> by <a rel="cc:attributionURL dct:creator" property="cc:attributionName" href="http:// dgp.cnpq.br/dgp/espelhogrupo/5226786888084066">Interfaces - Núcleo de Estudos Sociopolíticos dos Algoritmos e da Inteligência Artificial</a> is licensed under <a href="https://creativecommons.org/licenses/by-nc-sa/4.0/?ref=chooser-v1" target="_blank" rel="license noopener noreferrer" style="display:inline-block;">CC BY-NC-SA 4.0<img style="height:22px!important;margin-left:3px;vertical-align:text-bottom;" src="https://mirrors.creativecommons.org/presskit/icons/cc.svg?ref=chooser-v1" alt=""><img style="height:22px!important;margin-left:3px;vertical-align:text-bottom;" src="https://mirrors.creativecommons.org/presskit/icons/by.svg?ref=chooser-v1" alt=""><img style="height:22px!important;margin-left:3px;vertical-align:text-bottom;" src="https://mirrors.creativecommons.org/presskit/icons/nc.svg?ref=chooser-v1" alt=""><img style="height:22px!important;margin-left:3px;vertical-align:text-bottom;" src="https://mirrors.creativecommons.org/presskit/icons/sa.svg?ref=chooser-v1" alt=""></a></p>
