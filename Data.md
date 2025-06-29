# Documentação do Diretório `src/data/`

## Descrição

A pasta `src/data` armazena dados estáticos e configurações relacionadas à aplicação. O único arquivo atualmente é `src/data/metric_data.py`, responsável por definir as métricas disponíveis e seus agrupamentos.

## Estrutura dos Arquivos

-   ### `metrics_data.py`

    Contém:

    -   O dicionário `FILTERED_METRICS` com as métricas filtradas para cada tipo de agrupamento (`individual` e `grouped`).
    -   O dicionário `METRIC_GROUP_ALIASES` que define abreviações para os grupos de métricas.

-   ### `default_data.py`

    Contém:

    -   O dicionário `DEFAULT_SESSION` com valores padrão para a sessão do usuário.
    -   O dicionário `DEFAULT_DATA` com valores padrão para requisições.

-   ### `translations_data.py`
    Contém:
    -   O dicionário `METRICS_PT` com traduções das métricas e textos usados na aplicação para o português.

## Exemplo de Uso

Os dados definidos em `metric_data.py` são utilizados pelos módulos de serviços, como `src/services/metrics_utils.py`, para filtrar, agrupar e exibir métricas nas interfaces da aplicação.

## Referências

-   [src/data/](../../tree/master/src/data)
-   [src/data/metric_data.py](../../blob/master/src/data/metric_data.py)
-   [src/services/metrics_utils.py](../../blob/master/src/services/metrics_utils.py)
