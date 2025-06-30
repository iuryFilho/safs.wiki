# Tutorial de Tradução

## Descrição

Este tutorial fornece um guia passo a passo sobre como adicionar novas traduções para elementos da interface do usuário para o idioma português.

## Arquivos Utilizados

-   `translations_data.py`: [`src/data/translations_data.py`](../blob/master/src/data/translations_data.py)

## Adicionando Traduções

1. Em `translations_data.py`, adicione a nova tradução a algum dicionário com a chave correspondente em inglês. Certifique-se de seguir o formato existente. Caso o dicionário não exista, crie um novo dicionário para a categoria apropriada. Para traduções de métricas em português, utilize o dicionário `METRICS_PT`.

## Exemplo de Adição de Traduções

1. Em `translations_data.py`:

```python
METRICS_PT = {
    ... ,
    "New metric": "Nova métrica",
    "New metric by X": "Nova métrica por X"
}
TRANSLATIONS_PT = {
    ... ,
    "New button": "Novo botão",
    "New label": "Novo rótulo"
}
```
