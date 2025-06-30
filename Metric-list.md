# Tutorial de Gerenciamento de Lista de Métricas

## Descrição

Este tutorial fornece um guia passo a passo sobre como adicionar novas métricas à lista de métricas.

## Arquivos Utilizados

-   `metrics_data.py`: [`src/data/metrics_data.py`](../blob/master/src/data/metrics_data.py)
-   `translations_data.py`: [`src/data/translations_data.py`](../blob/master/src/data/translations_data.py)

## Adicionando Métricas

1. Em `metrics_data.py`, adicione o nome da nova métrica ao dicionário `FILTERED_METRICS` de acordo com o tipo e o grupo da métrica. As métricas são divididas em duas categorias: `individual` e `grouped`. Caso o grupo da métrica não exista, crie um novo grupo.
2. Se um novo grupo for criado, crie um _alias_ para o grupo no dicionário `METRIC_GROUP_ALIASES`.
3. Em `translations_data.py`, adicione a tradução para português da nova métrica no dicionário `METRICS_PT` para que ela seja exibida corretamente na interface do usuário de acordo com o idioma selecionado.

## Exemplo de Adição de Métrica

1. Em `metrics_data.py`:

```python
FILTERED_METRICS = {
    "individual": {
        ... ,
        "NewMetricGroup": [
            ... ,
            "New metric",
            "New metric by X"
        ]
    },
    "grouped": {
        ... ,
        "NewMetricGroup": [
            ... ,
            "New metric by X"
        ]
    }
}
```

2. Em `metrics_data.py`:

```python
METRIC_GROUP_ALIASES = {
    ... ,
    "NewMetricGroup": "NMG"
}
```

3. Em `translations_data.py`:

```python
METRICS_PT = {
    ... ,
    "New metric": "Nova métrica",
    "New metric by X": "Nova métrica por X"
}
```
