# Tutorial de Gerenciamento de Tipos de Gráficos

## Descrição

Este tutorial fornece um guia passo a passo sobre como adicionar novos tipos de gráficos.

## Arquivos Utilizados

-   `generation.jinja`: [`src/templates/generation.jinja`](../blob/master/src/templates/generation.jinja)
-   `plotting.py`: [`src/services/plotting.py`](../blob/master/src/services/plotting.py)

## Adicionando Tipos de Gráficos

1. Adicione o novo tipo de gráfico ao elemento de seleção de tipos de gráfico em `generation.jinja`.
2. Em `plotting.py`, na classe `GraphPlotter`, crie o método de plotagem correspondente para o novo tipo de gráfico e mapeie o tipo de gráfico para o método correto usando o dicionário `self.PLOTTING_STRATEGIES`. Também é possível fazer qualquer outra modificação necessária para suportar o novo tipo de gráfico dentro do método `plot_graph()`.

## Exemplo de Adição de Tipo de Gráfico

1. No arquivo `generation.jinja`:

```jinja2
{{ select(label="Tipo de Gráfico:",
                        name="graph-type",
                        selected=graph_type,
                        options=[
                        ... ,
                        ["new_graph_type", "Novo Tipo de Gráfico"]
                        ],
                        tooltip="Define o tipo de gráfico a ser gerado.") }}
```

2. Na classe `GraphPlotter` do arquivo `plotting.py`:

```python
def plot_new_graph_type(self, ...):
    # Lógica para plotar o novo tipo de gráfico
    pass

def __init__(self, graph_config: dict):
    ...
    self.PLOTTING_STRATEGIES = {
        ... ,
        "new_graph_type": self.plot_new_graph_type,
    }
    ...

def plot_graph(self, ...):
    ...
    if self.graph_type == "new_graph_type":
        print("Plotting new graph type")
    ...
```
