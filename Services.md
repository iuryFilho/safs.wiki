# Documentação do Diretório `src/services/`

## Descrição

O diretório `src/services/` centraliza a lógica de negócio e utilitários do sistema SAFS, organizando funções essenciais para manipulação de dados, geração de gráficos, exportação de resultados, configuração, métricas, cargas, caminhos de arquivos e simulações. Abaixo, detalhamos cada módulo, suas principais classes, funções e métodos.

## Visão Geral dos Arquivos

-   **`compilation.py`**: Compilação e processamento dos dados de simulação para geração de médias e erros.
-   **`exportation.py`**: Exportação dos resultados das simulações para arquivos Excel.
-   **`graph_generation.py`**: Geração de gráficos a partir dos resultados das simulações.
-   **`plotting.py`**: Plotagem de gráficos (linha, barra, empilhado).
-   **`utils.py`**: Funções auxiliares e utilitários gerais.
-   **`loads_utils.py`**: Cálculo e filtragem de pontos de carga.
-   **`metrics_utils.py`**: Manipulação e agrupamento de métricas.
-   **`path_utils.py`**: Manipulação de caminhos de diretórios e arquivos.
-   **`simulation_utils.py`**: Utilitários para manipulação dos dados de simulação.
-   **`config_utils.py`**: Utilitários para criação, leitura e gravação de arquivos de configuração.
-   **`data_utils.py`**: Funções auxiliares para manipulação de dados da sessão e das requisições.

## Detalhamento dos Arquivos

### Arquivo `compilation.py`

#### Classe `DataCompiler`

-   `__init__(metric_type, load_points)`:

    1. Define uma função de filtragem e de tamanho de acordo com o tipo de métrica.
    2. Inicializa variáveis internas para armazenar dados.

-   `compile_data()`: Compila dados de simulação, filtrando métricas e pontos de carga, e calcula médias e erros padrão.

    1. Obtém tamanho usando a função de tamanho.
    2. Filtra os dados de simulação conforme as métricas e pontos de carga usando a função de filtragem.
    3. Extrai repetições.
    4. Calcula médias e erros padrão para as métricas filtradas.
    5. Retorna uma lista de DataFrames com os resultados compilados.

-   `set_simulation_results(simulation_results)`: Define os resultados de simulação para compilação.
-   `set_metrics(metrics)`: Define as métricas para compilação.
-   `reset_data()`: Limpa os resultados de simulação e métricas armazenados.

### Arquivo `exportation.py`

#### Classe `ResultExporter`

-   `export_results(...)`:

    1. Define o formato da tabela conforme o tipo de métrica.
    2. Define o nome do arquivo.
    3. Define os diretórios completos.
    4. Converte cargas e pontos de carga para os tipos corretos.
    5. Instancia `DataCompiler` para compilar os dados e `TableFormatter` para formatar as tabelas.
    6. Se `overwrite` e o arquivo já existir, obtém o conteúdo do arquivo existente.
    7. Para cada grupo de métricas:
        1. Carrega os resultados de simulação.
        2. Monta tabelas usando o formato definido.
        3. Exporta os dados na planilha.

-   `write_to_excel(metric_group)`:
    1. Obtém o _alias_ do grupo de métricas a partir do dicionário de _aliases_.
    2. Junta todas as tabelas geradas em um único DataFrame.
    3. Exporta esse DataFrame para uma aba da planilha, nomeando a aba conforme o _alias_ do grupo de métricas.
-   `set_table_format(metric_type)`: Define o formato da tabela conforme o tipo de métrica.
-   `set_full_dirs(base_directory, directories)`: Define os diretórios completos.
-   `get_float_loads(loads)`: Converte cargas para float.
-   `get_int_load_points(load_points)`: Converte pontos de carga para int.
-   `set_tables_individual(metrics, simulation_results, labels)`:
    1. Inicializa a lista de tabelas do formatador e define os rótulos como cabeçalhos.
    2. Define os resultados de simulação do compilador.
    3. Para cada métrica fornecida:
        1. Define a métrica do compilador.
        2. Compila os dados.
        3. Monta a tabela com os resultados compilados.
        4. Adiciona a métrica como título da tabela na coluna "metric".
        5. Adiciona a tabela à lista de tabelas do formatador.
        6. Adiciona uma linha vazia após a tabela.
    4. Salva a lista de tabelas do formatador em uma variável de instância.
-   `set_tables_grouped(metrics, simulation_results, labels)`:

    1. Inicializa a lista de tabelas do formatador e define as métricas como cabeçaalhos.
    2. Define as métricas do compilador.
    3. Para cada par de rótulo e resultado de simulação:
        1. Define o resultado de simulação do compilador.
        2. Compila os dados.
        3. Monta a tabela com os resultados compilados.
        4. Adiciona o rótulo como título da tabela na coluna "solution".
        5. Adiciona a tabela à lista de tabelas do formatador.
        6. Adiciona uma linha vazia após a tabela.
    4. Salva a lista de tabelas do formatador em uma variável de instância.

### Classe `TableFormatter`

-   `__init__(table_format, float_loads, int_load_points)`: Define as listas de cargas e de pontos de carga.
-   `initialize_table_list(headers)`: Inicializa a lista de tabelas e define os cabeçalhos.
-   `append_table()`: Adiciona a tabela atual à lista.
    1. Cria uma lista de colunas com as tuplas `("", "point")` e `("", "load")`.
    2. Inicializa a lista de dados com os pontos de carga inteiros e as cargas em float.
    3. Para cada par de cabeçalho e resultado:
        1. Adiciona à lista de colunas as tuplas para média (`("header", "mean")`) e erro (`("header", "error")`).
        2. Inclui na lista de dados os valores correspondentes de média e erro.
    4. Cria um DataFrame a partir de um dicionário formado pelo pareamento das colunas e dados.
    5. Define o índice das colunas do DataFrame como um MultiIndex a partir das tuplas de colunas.
-   `add_table_title(column_name, title)`: Adiciona um título à coluna especificada na tabela atual.
-   `append_empty_row()`: Adiciona linha vazia à lista de tabelas.

### `graph_generation.py`

#### Classe `GraphGenerator`

-   `__init__(base_directory, metric_type, language, graph_type, directories, dir_labels, grouped_metrics, loads, load_points)`:
    1. Define a estratégia de geração conforme o tipo de métrica, o tipo de gráfico, o idioma, o rótulo padrão do eixo X, o prefixo dos arquivos, os diretórios completos, os rótulos dos diretórios, as cargas e os pontos de carga.
    2. Inicializa o compilador.
-   `generate_graphs(...configurações do gráfico...)`:

    1. Inicializa o _plotter_ com as configurações do gráfico.
    2. Para cada grupo de métricas:
        1. Define o _alias_ do grupo de métricas.
        2. Carrega os resultados de simulação.
        3. Gera gráficos individuais ou agrupados conforme a estratégia definida.

-   `set_generation_strategy(metric_type)`: Define a estratégia de geração.
-   `set_filename_prefix(base_directory, graph_type, metric_type)`: Define prefixo dos arquivos.
-   `set_dir_labels(dir_labels, directories)`: Define rótulos dos diretórios.
-   `set_full_dirs(base_directory, directories)`: Define caminhos completos.
-   `generate_individual(metrics, simulation_results)`:
    1. Define os resultados de simulação do compilador.
    2. Inicializa o _plotter_ usando as cargas, os rótulos dos diretórios como rótulos e o rótulo padrão do eixo X.
    3. Para cada métrica:
        1. Define a métrica do compilador.
        2. Compila os dados.
        3. Define o nome do arquivo.
        4. Define a métrica como rótulo do eixo Y.
        5. Plota o gráfico conforme o tipo definido.
    4. Reseta os dados do compilador.
-   `generate_grouped(metrics, simulation_results)`:
    1. Define as métricas do compilador.
    2. Define a raíz da primeira métrica como rótulo do eixo Y.
    3. Inicializa o _plotter_ usando as cargas, os componentes das métricas como rótulos, o rótulo padrão do eixo X e o rótulo do eixo Y.
    4. Para cada par de rótulo e resultado de simulação:
        1. Define o resultado de simulação do compilador.
        2. Compila os dados.
        3. Define o nome do arquivo.
        4. Plota o gráfico conforme o tipo definido.
    5. Reseta os dados do compilador.

### `plotting.py`

#### Classe `GraphPlotter`

-   `__init__(graph_config)`: Inicializa o plotter com as configurações do gráfico, aqui são definidos os rótulos personalizados dos eixos.
-   `initialize_graphs_data(loads, labels, x_label, y_label)`: Define as cargas, as posições das cargas, os rótulos, o número de rótulos, as cores que serão usadas nos gráficos e os rótulos dos eixos.
-   `set_colors()`: Define a paleta de cores e o número de cores de acordo com o número de rótulos.
-   `plot_graph(dataframes, output_file, x_label, y_label)`:

    1. Cria uma figura de acordo com o tamanho fornecido.
    2. Determina o título do gráfico, caso haja.
    3. Se o gráfico for de linha, determina a escala do eixo Y entre logarítmica e linear.
    4. Determina a função de plotagem conforme o tipo de gráfico.
    5. Plota os dados de cada DataFrame.
    6. Define os limites do eixo Y, se houver.
    7. Usa a seguinte lógica para definir os rótulos dos eixos, usando o tamanho de fonte fornecido:
        - Se o rótulo personalizado do eixo for fornecido, usa-o.
        - Se o rótulo for fornecido nessa função, usa o.
        - Caso contrário, usa o definido na inicialização.
    8. Usa linhas de grade, se especificado.
    9. Define o sentido dos vales do eixo X, se especificado (horizontal ou vertical).
    10. Define a legenda com os parâmetros fornecidos.
    11. Salva o gráfico no arquivo de saída.

-   `plot_line_graph(dataframes)`: Para cada DataFrame:

    1. Extrai as médias e erros.
    2. Se a escala for linear e tiver mais de 2 pontos com média 0. Para cada ponto com valor diferente de 0 e o último ponto com valor 0:
        - Se o erro for maior que 0, plota o ponto com erro.
        - Se o erro for 0, plota apenas o ponto.
    3. Caso contrário:
        - Se o erro for maior que 0, plota o ponto com erro.
        - Se o erro for 0, plota apenas o ponto.
    4. Plota as linhas.
    5. Define as cargas como valores do eixo X.
    6. Define a fonte dos eixos usando o tamanho fornecido.

-   `plot_bar_graph(dataframes)`: Para cada DataFrame:
    1. Extrai as médias e erros.
    2. Plota as barras com os valores das médias e dos erros.
    3. Define as cargas como valores do eixo X.
    4. Define a fonte dos eixos usando o tamanho fornecido.
-   `plot_stacked_bar_graph(dataframes)`: Para cada DataFrame:
    1. Extrai as médias e erros.
    2. Plota as barras empilhadas com os valores das médias e dos erros.
    3. Define as cargas como valores do eixo X.
    4. Define a fonte dos eixos usando o tamanho fornecido.
-   `get_color(idx)`: Retorna a cor correspondente ao índice fornecido, usando a paleta de cores definida. O índice é ajustado para evitar erros de índice fora do intervalo.

### `utils.py`

#### Funções

-   `to_json(obj)`: Converte dicionário para JSON indentado.
-   `to_float(*values)`: Converte strings para floats.
-   `get_separator(path)`: Retorna separador do arquivo CSV.
-   `extract_labels(directories, raw_labels)`: Extrai rótulos a partir dos diretórios de simulação e dos rótulos brutos. Para cada diretório, se um rótulo bruto correspondente for fornecido, ele é utilizado; caso contrário, o nome do diretório é usado como rótulo. Retorna uma lista de rótulos e um dicionário mapeando diretórios para rótulos.

#### Funções

-   `calculate_loads(base_directory, directory, load_points_filter, precision)`: Calcula pontos de carga a partir dos arquivos de simulação.
-   `get_number_of_load_points(base_path)`: Obtém o número de pontos de carga.
-   `get_number_of_nodes(base_path)`: Obtém o número de nós.
-   `filter_request_generators(traffic)`: Filtra geradores de requisição.
-   `filter_loads(total_loads, load_points_num, load_points_filter)`: Aplica filtro customizado nos pontos de carga.

### `metrics_utils.py`

#### Funções

-   `get_metric_root(metric)`: Extrai raiz da métrica do tipo 'grouped'. Ou seja, a parte da métrica após 'by'.
-   `get_metrics_components(metrics, language)`: Retorna uma lista de componentes de métricas de acordo com o separador determinado pelo idioma. Se a métrica tiver o separador, adiciona a parte da direita da métrica separada. Caso contrário, adiciona a métrica completa.
-   `translate_metric(metric, language)`: Traduz a métrica para o idioma especificado.

### `path_utils.py`

#### Funções

-   `get_simulations_dirs_paths(base_directory)`: Lista diretórios de simulação dentro do diretório base.
-   `get_full_paths(base_directory, directories)`: Monta caminhos completos.
-   `get_csv_paths(simulation_directories, metric_group)`: Lista arquivos CSV dentro dos diretórios de simulação que correspondem ao grupo de métricas especificado.
-   `get_basename(path)`: Retorna o nome base normalizado do caminho.
-   `ensure_unique_filename(filename, overwrite)`: Garante nome de arquivo único.

### `simulation_utils.py`

#### Funções

-   `calculate_standard_error(data_list, number_of_reps)`: Calcula erro padrão.
-   `get_number_of_repetitions(results_data)`: Obtém número de repetições.
-   `calculate_average(results_data)`: Calcula média dos resultados.
-   `load_simulation_results(directory_paths, metric_group)`: Carrega resultados de simulação.
-   `filter_result_list_by_metric(metric, simulation_results)`: Retorna lista de DataFrames, onde cada DataFrame contém um dos resultados filtrado pela métrica especificada.
-   `filter_result_by_metric_list(metrics, simulation_result)`: Retorna lista de DataFrames, onde cada DataFrame contém o resultado filtrado pela lista de métricas especificada.
-   `extract_repetitions(simulation_results)`: Extrai dados de repetições.

### `config_utils.py`

#### Funções

-   `create_config_structure(data)`: Cria a estrutura de configuração a partir dos dados recebidos.
-   `load_config(path)`: Carrega uma configuração de um arquivo JSON.
-   `save_config(config, path)`: Salva a configuração em um arquivo JSON.

## `data_utils.py`

#### Classe `Session`

-   `__getitem__(self, key)`: Retorna o valor associado à chave na sessão, o valor padrão dado por `DEFAULT_SESSION` ou `None` se a chave não existir.
-   `update(data)`: Atualiza a sessão com os dados fornecidos por um dicionário, sobrescrevendo os valores existentes.
-   `clear_session()`: Limpa todos os dados da sessão, removendo todas as chaves e valores.

#### Classe `Data`

-   `__init__(self)`: Inicializa uma instância interna dos dados de uma requisição.
-   `__getitem__(self, key)`: Retorna o valor associado à chave na requisição, o valor padrão dado por `DEFAULT_DATA` ou `None` se a chave não existir.

## Referências

-   [src/services/](../tree/master/src/services)
-   [src/services/compilation.py](../blob/master/src/services/compilation.py)
-   [src/services/config_utils.py](../blob/master/src/services/config_utils.py)
-   [src/services/exportation.py](../blob/master/src/services/exportation.py)
-   [src/services/graph_generation.py](../blob/master/src/services/graph_generation.py)
-   [src/services/loads_utils.py](../blob/master/src/services/loads_utils.py)
-   [src/services/metrics_utils.py](../blob/master/src/services/metrics_utils.py)
-   [src/services/path_utils.py](../blob/master/src/services/path_utils.py)
-   [src/services/plotting.py](../blob/master/src/services/plotting.py)
-   [src/services/simulation_utils.py](../blob/master/src/services/simulation_utils.py)
-   [src/services/utils.py](../blob/master/src/services/utils.py)
-   [src/services/data_utils.py](../blob/master/src/services/data_utils.py)

## Mais Informações

-   [Documentação do Matplotlib](https://matplotlib.org/stable/contents.html)
-   [Documentação do Pandas](https://pandas.pydata.org/docs/)
-   [Documentação do NumPy](https://numpy.org/doc/stable/)
-   [Documentação do SciPy](https://docs.scipy.org/doc/scipy/)
