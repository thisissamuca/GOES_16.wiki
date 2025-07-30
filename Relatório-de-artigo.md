Registro do artigo: Qualificação do Produto FDCF do GOES-16 Utilizando Índices Espectrais para Identificação de Áreas Queimadas no Pantanal no Periódo de 2020 a 2024.

# 13/05/2025

Criação do Fluxograma de trabalho no Figma utilizando várias sessões para organização. Seleção de paleta de cores para o fluxograma. 

Execução do antigo <u>algoritmo 3#</u> para aquisição dos arquivos **.nc** *ABI-L2-CMIPF*. Arquivo 2021/180 está ausente. 

4864 arquivos foram subidos ao diretório do Google Drive. Descrição: 16 arquivos (**M6C01**... **M6C16**) para cada dia no intervalo de 2020 a 2024. Separados por produto, ano e dia. 

Alteração do nome do banco de arquivos para “Samuel”. Remoção de arquivos desnecessários.

Formulação da Hipótese e Objetivo da pesquisa.

# 15/05/2025

O produto *ABI-L2-ACMF* é um arquivo de máscara de nuvem. Os valores originais desses
arquivos é:

$$
\begin{array}{rcl}
1 & = & \text{Nuvem} \\
0 & = & \text{Superfície}
\end{array}
$$

A máscara de nuvem deve ser reclassificada para:

$$
\begin{array}{rcl}
0 & = & \text{Nuvem} \\
1 & = & \text{Superfície}
\end{array}
$$

A aplicação da máscara pós-processamento, ou seja, depois da aplicação dos índices espectrais parece obter melhores resultados.

Execução do antigo <u>algoritmo 3#</u> para aquisição dos arquivos **.nc** *ABI-L2-ACMF*. Arquivo 2021/180 está ausente.

304 arquivos **.nc** foram subidos ao diretório do Google Drive. Descrição: 1 arquivo **M6** para cada dia no intervalo de 2020 a 2024. Separados por produto, ano e dia.

Execução do antigo <u>algoritmo 2#</u> para aquisição dos arquivos **.tif** *ABI-L2-ACMF*. Arquivo 2021/180 está ausente.

304 arquivos **.tif** foram subidos ao diretório do Google. Descrição: 1 arquivo **M6** para cada dia no intervalo de 2020 a 2024. Separados por produto, ano e dia.

# 16/05/2025

Houve um erro no antigo <u>algoritmo</u> de aquisição de arquivos. Os arquivos **.tif** são equivalentes aos arquivos **.nc**, porém, os arquivos diferem-se à outros arquivos de outros produtos *ABI* de mesma data. Por exemplo, arquivos **.tif** e **.nc** dos produtos *ABI-L2-ACMF* são equivalentes, mas em relação aos arquivos do produto *ABI-L2-CMIPF* apresentam diferença de data, mesmo que possuam o mesmo nome no diretório.

Manutenção do banco de arquivos. Foram excluídos todos os arquivos **.tif** e **.nc.**

# 17/05/2025

4864 arquivos **.nc** *ABI-L2-CMIPF* foram subidos ao Google Drive. 304 arquivos *ABI-L2-ACMF* subidos ao Google Drive

Confecção de um novo <u>algoritmo</u> de aquisição de arquivos [Dowload data GOES-16](https://github.com/thisissamuca/GOES_16/blob/main/Download_Data_GOES_16.ipynb)

## Melhorias implementadas

### Algoritmo

Agora é possível selecionar o produto *ABI* desejado e selecionar com precisão e facilidade a data e hora. Código abaixo de um exemplo de aplicação:

```python
# Exemplo de uso:
product = avaliable_products('codes')[9]
files = get_netcdf_data(product, 2020, 2024, 152, 212, '16')[0]
filtered = filter_files(files)
path = '/content'
download_files(product, filtered, path)
```
### Repositório

Além disso, os produtos baixados vão para um repositório sem subpastas, assim, todos os arquivos ficam na mesma pasta. Isso facilitará futuros códigos. Veja um exemplo abaixo:

| Google Drive|
| ----------- |
|...|
| OR\_ABI-L2-CMIPF-M6C03\_G16\_s20242121600209\_e20242121609517\_c20242121609580|
| OR\_ABI-L2-CMIPF-M6C02\_G16\_s20242121600209\_e20242121609517\_c20242121609566|
| OR\_ABI-L2-CMIPF-M6C01\_G16\_s20242121600209\_e20242121609517\_c20242121609580|
|...|

### Formato de arquivo

O antigo <u>algoritmo 2#</u>, que convertia os arquivos **.nc** em arquivos **.tif**, não será mais necessário na pesquisa, uma vez que, todo o processamento pode ser feito com arquivos **.nc**. Isso não só evita mais trabalho desnecessário como também facilita os futuros algoritmos e evita o excesso de dados inúteis no banco de arquivos.

# 19/05/2025

Confecção de um novo <u>algoritmo</u> para adquirir imagens de máscara de nuvem *ABI-L2-ACMF* **binarizadas** [Getting Mask](https://github.com/thisissamuca/GOES_16/blob/main/Getting_Mask.ipynb).

Confecção de um novo <u>algoritmo</u> de aplicação de máscara de nuvem.

304 arquivos de máscara **binarizadas** subidas ao Google Drive

304 arquivos de máscara de nuvem e hídrica subidos ao Google Drive. 

## Explicação - Algoritmo de binarização

De forma resumida, esse algoritmo acessa o arquivo **.nc**, extrai sua matriz em formato *float32*, reclassifica a matriz com base nos parâmetros mencionados no dia 15/05/2022.

## Explicação - Algoritmo de aplicação de máscara

De forma resumida, o algoritmo de aplicação de máscara irá multiplicar as imagens do produto *ABI-L2-CMIPF*_***M6C03*** pela máscara binarizada. Depois de obter o resultado, todos os valores menores que 0.15 irão ser convertidos para ```NaN```. Acredita-se que valores de reflectância menores que 15% estão relacionados à água, obtendo-se, assim, uma máscara híbrida de nuvem e água. O algoritmo multiplica essa matriz resultante pela matriz da imagem, obtendo-se uma imagem apenas com elementos alvos da superfície.

**OBS: A efetividade e a autenticidade dos valores da imagem dado a aplicação da máscara pós processamento é errônea. Experimentos constam que a aplicação da máscara durante a fase de pré processamento resulta em imagens mais fiéis e autenticas. Além disso a velocidade de operação dos algoritmos é amplamente aumentada quando as imagens são pré processadas corretamente, isto é, com exclusão de valores inúteis como nuvem e água.**

# 20/05/2025

Execução do <u>algoritmo</u> de aplicação de máscaras.

4864 arquivos *ABI-L2-CMIPF* subidos ao Google Drive.

Os arquivos estão com pesos reduzidos devido aos valores nulos da matriz terem se transformado em ```NaN```.

# 21/05/2025 

Confecção de um novo <u>algoritmo</u> para o cálculo dos índices espectrais.

Execução do algoritmo de processamento dos índices espectrais.

309 arquivos NBR subidos ao Google Drive.

309 arquivos NDVI subidos ao Google Drive.

309 arquivos NBR2 subidos ao Google Drive.

309 arquivos BAI subidos ao Google Drive.

309 arquivos MIRBI subidos ao Google Drive.

309 arquivos SAVI subidos ao Google Drive.

309 arquivos CSI subidos ao Google Drive.

309 arquivos NDMI subidos ao Google Drive.

## Explicação - Processamento de Imagens

De forma resumida, aplica a morfologia matemática em função dos índices espectrais conhecidos utilizados frequentemente para análise e monitoramento de incêndios. O <u>algoritmo</u> permite operações de até 3 bandas permitindo o usuário escolher quais bandas quer operar. Mas não permite o usuário escolher o índice espectral de operação.

# 22/05/2025

Organização de arquivos no Google Drive: Renomeação e exclusão de arquivos desnecessários.

Organização do Figma.

Organização do GitHub.

# 18/06/2025

Alteração do algoritmo de aquisição e processamento de arquivos. Agora o algoritmo possui um controle dos arquivos que entram e saem. Além disso, há remoção dos arquivos brutos de entrada para não sobrecarregar o sistema.

# 01/07/2025 - 05/08/2025

## Alteração dos algoritmos

### 1) Algoritmo de aquisição de arquivos NetCDF4.

- A aquisição é feita em todos os arquivos (6 arquivos) dos horários estabelecidos (13 a 21 UTM). Antigamente, o algoritmo adquiria somente um arquivo por horário.

### 2) Algoritmo de aquisição de máscaras.

- Adaptado para as mudanças feitas no algoritmo "Algoritmo de aquisição de arquivos NetCDF4".

### 3) Algoritmo de aplicação de máscaras.

- Esse algoritmo trabalha com arquivos NetCDF4 e GeoTIFF, possibilitando a exclusão do algoritmo de conversão para GeoTIFF.

### 4) Algoritmo de recorte.

- Foi desenvolvido um algoritmo que recorta a área de interesse. Este é executado durante a etapa de pre-processamento.

### 5) Algoritmo de aquisição de corpos hídricos.

- Foi desenvolvido um algoritmo que exclui os corpos hídricos com base na banda do NIR. Os valores abaixo de 8% de reflectância são excluídos. Diverge do antigo algoritmo, pois o mesmo exclui-a valores abaixo de 15%.

### 6) Algoritmo de aplicação das máscaras hídricas.

- Foi desenvolvido um algoritmo que aplica o algoritmo "Algoritmo de aquisição de corpos hídricos" em todos os arquivos.