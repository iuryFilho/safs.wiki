# Tutorial de Configurações de Gráfico

## Descrição

Este tutorial fornece um guia passo a passo sobre como adicionar novos parâmetros de configuração para gráficos.
[Data](../Data)
## Arquivos Utilizados

-   `default_data.py`: [`src/data/default_data.py`](../blob/master/src/data/default_data.py)
-   `generation_route.py`: [`src/services/generation_route.py`](../blob/master/src/services/generation_route.py)
-   `generation.jinja`: [`src/templates/generation.jinja`](../blob/master/src/templates/generation.jinja)
-   `mainForm.js`: [`src/static/js/mainForm.js`](../blob/master/src/static/js/mainForm.js)
-   `graph_generation.py`: [`src/services/graph_generation.py`](../blob/master/src/services/graph_generation.py)
-   `plotting.py`: [`src/services/plotting.py`](../blob/master/src/services/plotting.py)

## Adicionando Parâmetros

1. Para o parâmetro a ser adicionado, coloque o valor padrão da sessão em `DEFAULT_SESSION` e o valor padrão das requisições em `DEFAULT_DATA`, ambos localizados em `default_data.py`.
2. Em `index()`, de `generation_route.py`, adicione o valor do parâmetro, obtido com `session['<parametro>']`, à lista de argumentos passados para o template.
3. Adicione um campo para o parâmetro na página de geração, localizado em `generation.jinja`, usando o valor obtido da sessão como valor padrão.
4. Em `generateGraphs()`, de `mainForm.js`, obtenha o valor do parâmetro do campo de entrada e adicione-o ao objeto `body` da requisição. Certifique-se de que o nome do campo corresponda ao nome do parâmetro definido em `default_data.py`.
5. Em `generation_route.py`, obtenha o valor do parâmetro da requisição usando `data['<parametro>']` e salve o valor na sessão junto com os outros parâmetros.
6. Em `graph_generation.py`, adicione o parâmetro à lista de argumentos do método `generate_graphs()` da classe `GraphGenerator` e adicione o valor do parâmetro ao dicionário `graph_config`, que é usado para criar o objeto da classe `GraphPlotter`, localizado em `plotting.py`.
7. Em `plotting.py`, no método `__init__()` da classe `GraphPlotter`, obtenha o valor do parâmetro dentro de `graph_config` e armazene-o como um atributo da classe.
8. Utilize o valor do parâmetro conforme necessário nos métodos da classe `GraphPlotter`.

## Exemplo de Adição de Parâmetro

1. Em `default_data.py`:

```python
DEFAULT_SESSION = {
    ... ,
    "new_parameter": "default_value"
}

DEFAULT_DATA = {
    ... ,
    "new-parameter": "default_value"
}
```

2. Em `generation_route.py`, no método `index()`:

```python
return render_template(
    "generation.jinja",
    ... ,
    new_parameter=session["new_parameter"]
)
```

3. Em `generation.jinja`:

```jinja2
<div class="row mb-2">
...
<!-- Parâmetro do tipo texto -->
{{ input(label='Novo Parâmetro (Padrão: "x"):',
        name="new-parameter", value=new_parameter,
        placeholder="Informe o novo parâmetro", size="form-control-sm", type="text", label_class="fw-medium",
        tooltip="Descrição do novo parâmetro.") }}
...
</div>
```

4. Em `mainForm.js`, no método `generateGraphs()`:

```javascript
const newParameter = document.getElementById("new-parameter").value;
...
body = {
    ... ,
    "new-parameter": newParameter
};
```

5. Em `generation_route.py`, no método `generate_graphs()`:

```python
new_parameter = data['new-parameter']
...
session.update({
    ... ,
    "new_parameter": new_parameter
})
...
ggs.GraphGenerator(...).generate_graphs(
    ... ,
    new_parameter=new_parameter
)
```

6. Em `graph_generation.py`, no método `generate_graphs()` da classe `GraphGenerator`:

```python
def generate_graphs(self, ... , new_parameter: str):
    graph_config = {
        ...,
        "new_parameter": new_parameter
    }
```

7. Em `plotting.py`, no método `__init__()` da classe `GraphPlotter`:

```python
def __init__(self, graph_config: dict):
    ...
    self.new_parameter = graph_config.get("new_parameter", "")
```

8. Utilize `self.new_parameter` conforme necessário nos métodos da classe `GraphPlotter`.

```python
def plot_graph(self, ...):
    ...
    print(f"Novo parâmetro: {self.new_parameter}")
    ...
```
