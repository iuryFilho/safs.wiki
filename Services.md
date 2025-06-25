# Documentação do Diretório `src/services/`

## Descrição

O diretório `src/services/` centraliza a lógica de negócio e utilitários do sistema SAFS, organizando funções essenciais para manipulação de dados, geração de gráficos, exportação de resultados, configuração, métricas, cargas, caminhos de arquivos e simulações. Abaixo, detalhamos cada módulo, suas principais classes, funções e métodos.

## Visão Geral dos Módulos

-   **`__init__.py`**: Inicializa o pacote.
-   **`compilation.py`**: Compilação e processamento dos dados de simulação para geração de médias e erros.
-   **`config_utils.py`**: Utilitários para criação, leitura e gravação de arquivos de configuração.
-   **`exportation.py`**: Exportação dos resultados das simulações para arquivos Excel.
-   **`generation.py`**: Geração de gráficos a partir dos resultados das simulações.
-   **`loads_utils.py`**: Cálculo e filtragem de pontos de carga.
-   **`metrics_utils.py`**: Manipulação e agrupamento de métricas.
-   **`path_utils.py`**: Manipulação de caminhos de diretórios e arquivos.
-   **`plotting.py`**: Lógica de plotagem de gráficos (linha, barra, empilhado).
-   **`simulation_utils.py`**: Utilitários para manipulação dos dados de simulação.
-   **`utils.py`**: Funções auxiliares e utilitários gerais.

## Detalhamento dos Principais Módulos

### `compilation.py`

-   **Classe `DataCompiler`**
    -   `__init__(metric_type, load_points)`: Inicializa o compilador para tipo individual ou agrupado.
    -   `compile_data()`: Compila dados de simulação, filtrando métricas e pontos de carga, e calcula médias e erros padrão.
    -   `set_simulation_results(simulation_results)`: Define os resultados de simulação.
    -   `set_metrics(metrics)`: Define as métricas a serem compiladas.
    -   `reset_data()`: Limpa os dados internos.

### `config_utils.py`

-   **Funções**
    -   `create_config_structure(data)`: Cria a estrutura de configuração a partir dos dados recebidos.
    -   `load_config(path)`: Carrega uma configuração de um arquivo JSON.
    -   `save_config(config, path)`: Salva a configuração em um arquivo JSON.

### `exportation.py`

-   **Classe `ResultExporter`**
    -   `export_results(...)`: Exporta resultados das simulações para arquivos `.xlsx`.
    -   `write_to_excel(metric_group)`: Escreve os dados em uma planilha Excel.
    -   `set_table_format(metric_type)`: Define o formato da tabela conforme o tipo de métrica.
    -   `set_full_dirs(base_directory, directories)`: Define os diretórios completos.
    -   `get_float_loads(loads)`: Converte cargas para float.
    -   `get_int_load_points(load_points)`: Converte pontos de carga para int.
    -   `set_tables_individual(metrics, simulation_results, labels)`: Monta tabelas para métricas individuais.
    -   `set_tables_grouped(metrics, simulation_results, labels)`: Monta tabelas para métricas agrupadas.
-   **Classe `TableFormatter`**
    -   `initialize_table_list(headers)`: Inicializa a lista de tabelas.
    -   `append_table()`: Adiciona a tabela atual à lista.
    -   `set_table(results)`: Monta a tabela a partir dos resultados.
    -   `add_table_title(column_name, title)`: Adiciona título à tabela.
    -   `append_empty_row()`: Adiciona linha vazia.

### `generation.py`

-   **Classe `GraphGenerator`**
    -   `__init__(...)`: Inicializa o gerador de gráficos.
    -   `generate_graphs(...)`: Gera gráficos conforme as configurações.
    -   `set_generation_strategy(metric_type)`: Define a estratégia de geração.
    -   `set_filename_prefix(base_directory, graph_type, metric_type)`: Define prefixo dos arquivos.
    -   `set_dir_labels(dir_labels, directories)`: Define rótulos dos diretórios.
    -   `set_full_dirs(base_directory, directories)`: Define caminhos completos.
    -   `generate_individual(metrics, simulation_results)`: Gera gráficos individuais.
    -   `generate_grouped(metrics, simulation_results)`: Gera gráficos agrupados.

### `loads_utils.py`

-   **Funções**
    -   `calculate_loads(base_directory, directory, load_points_filter, precision)`: Calcula pontos de carga a partir dos arquivos de simulação.
    -   `get_number_of_load_points(base_path)`: Obtém o número de pontos de carga.
    -   `get_number_of_nodes(base_path)`: Obtém o número de nós.
    -   `filter_request_generators(traffic)`: Filtra geradores de requisição.
    -   `filter_loads(total_loads, load_points_num, load_points_filter)`: Aplica filtro customizado nos pontos de carga.

### `metrics_utils.py`

-   **Funções**
    -   `get_metric_names(path)`: Obtém nomes das métricas de um arquivo.
    -   `group_metrics(file_paths)`: Agrupa métricas por arquivos.
    -   `extract_metric_group_names(file_paths)`: Extrai nomes de grupos de métricas.
    -   `filter_chosen_metrics(grouped_metrics, chosen_metrics)`: Filtra métricas escolhidas.
    -   `get_metric_suffix(filename)`: Extrai sufixo da métrica.
    -   `get_metric_root(metric)`: Extrai raiz da métrica.
    -   `get_metrics_components(metrics)`: Extrai componentes das métricas.

### `path_utils.py`

-   **Funções**
    -   `get_simulations_dirs_paths(base_directory)`: Lista diretórios de simulação.
    -   `get_full_paths(base_directory, directories)`: Monta caminhos completos.
    -   `get_csv_paths(simulation_directory)`: Lista arquivos CSV.
    -   `get_csv_paths_by_metric_group(simulation_directories, metric_group)`: Lista arquivos CSV por grupo de métrica.
    -   `get_basename(path)`: Retorna o nome base do caminho.
    -   `ensure_unique_filename(filename, overwrite)`: Garante nome de arquivo único.

### `plotting.py`

-   **Classe `GraphPlotter`**
    -   `__init__(graph_config)`: Inicializa o plotter com configurações.
    -   `initialize_graphs_data(loads, labels, x_label, y_label)`: Inicializa dados para plotagem.
    -   `set_colors()`: Define paleta de cores.
    -   `plot_graph(dataframes, output_file, x_label, y_label)`: Plota o gráfico conforme o tipo.
    -   `plot_line_graph(dataframes)`: Plota gráfico de linha.
    -   `plot_bar_graph(dataframes)`: Plota gráfico de barras.
    -   `plot_stacked_bar_graph(dataframes)`: Plota gráfico de barras empilhadas.
    -   `get_color(idx)`: Retorna cor para índice.

### `simulation_utils.py`

-   **Funções**
    -   `calculate_standard_error(data_list, number_of_reps)`: Calcula erro padrão.
    -   `get_number_of_repetitions(results_data)`: Obtém número de repetições.
    -   `calculate_average(results_data)`: Calcula média dos resultados.
    -   `load_simulation_results(directory_paths, metric_group)`: Carrega resultados de simulação.
    -   `filter_result_list_by_metric(metric, simulation_results)`: Filtra resultados por métrica.
    -   `filter_result_by_metric_list(metrics, simulation_result)`: Filtra DataFrame por lista de métricas.
    -   `extract_load_points(simulation_result)`: Extrai pontos de carga.
    -   `extract_repetitions(simulation_results)`: Extrai dados de repetições.

### `utils.py`

-   **Classe `ExtractionError`**: Exceção customizada para erros de extração.
-   **Classe `Logger`**: Logger simples para debug.
-   **Funções**
    -   `to_json(obj)`: Converte dicionário para JSON.
    -   `to_float(*values)`: Converte strings para floats.
    -   `get_separator(path)`: Descobre separador de CSV.
    -   `extract_labels(directories, raw_labels)`: Extrai rótulos de diretórios.
    -   `get_prefix(graph_type: str, metric_type: str)`: Obtém um prefixo a partir do tipo do gráfico e do tipo da métrica.

## Fluxo Típico de Uso

1. **Configuração**: Carregamento e salvamento de configurações via `config_utils.py`.
2. **Coleta de Dados**: Identificação de diretórios e arquivos de simulação com `path_utils.py`.
3. **Processamento**: Compilação dos dados de simulação com `compilation.py` e manipulação de métricas com `metrics_utils.py`.
4. **Geração de Gráficos**: Uso de `generation.py` e `plotting.py` para criar gráficos.
5. **Exportação**: Exportação dos resultados para Excel com `exportation.py`.

## Referências

-   [src/services/](../../tree/master/src/services)
-   [src/services/compilation.py](../../blob/master/src/services/compilation.py)
-   [src/services/config_utils.py](../../blob/master/src/services/config_utils.py)
-   [src/services/exportation.py](../../blob/master/src/services/exportation.py)
-   [src/services/generation.py](../../blob/master/src/services/generation.py)
-   [src/services/loads_utils.py](../../blob/master/src/services/loads_utils.py)
-   [src/services/metrics_utils.py](../../blob/master/src/services/metrics_utils.py)
-   [src/services/path_utils.py](../../blob/master/src/services/path_utils.py)
-   [src/services/plotting.py](../../blob/master/src/services/plotting.py)
-   [src/services/simulation_utils.py](../../blob/master/src/services/simulation_utils.py)
-   [src/services/utils.py](../../blob/master/src/services/utils.py)

## Mais Informações

-   Documentação do Matplotlib: [Matplotlib Documentation](https://matplotlib.org/stable/contents.html)
-   Documentação do Pandas: [Pandas Documentation](https://pandas.pydata.org/docs/)
-   Documentação do NumPy: [NumPy Documentation](https://numpy.org/doc/stable/)
-   Documentação do SciPy: [SciPy Documentation](https://docs.scipy.org/doc/scipy/)
