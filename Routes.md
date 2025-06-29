# Documentação do Diretório `src/routes/`

## Descrição

A aplicação SAFS utiliza o padrão **Blueprint** do Flask para organizar suas rotas em módulos separados, facilitando a manutenção e a escalabilidade. Cada blueprint corresponde a um conjunto de funcionalidades da aplicação, agrupando rotas relacionadas em arquivos distintos dentro de `src/routes/`.

## Arquivos

-   ### home_route.py

    Rota da página inicial. Exibe a tela de boas-vindas e orientações básicas.

-   ### config_route.py

    Rotas para configuração do sistema, manipulação de diretórios, arquivos de configuração e parâmetros de execução.

-   ### generation_route.py

    Rotas para geração de gráficos e exportação de resultados. Responsável por processar os dados enviados pelo formulário principal.

-   ### tutorial_route.py
    Rota para a página de tutorial, explicando o uso do sistema passo a passo.

## Blueprints Registrados

| Prefixo de URL | Arquivo               | Descrição                                      |
| -------------- | --------------------- | ---------------------------------------------- |
| `/`            | `home_route.py`       | Página inicial                                 |
| `/config`      | `config_route.py`     | Configuração do sistema                        |
| `/generation`  | `generation_route.py` | Geração de gráficos e exportação de resultados |
| `/tutorial`    | `tutorial_route.py`   | Página de tutorial                             |

## Detalhamento das Rotas

### Home (`home_route.py`)

-   #### GET /

    Renderiza a página inicial.

    **Função:** `index()`

    **Template:** `home.jinja`

### Configuração (`config_route.py`)

-   #### POST /config/clear-session

    Limpa todos os dados da sessão.

    **Função:** `clear_session()`

    **Fluxo:**

    1. Limpa todos os dados da sessão.

-   #### POST /config/load-directory

    Carrega os diretórios de simulação a partir do diretório base informado.

    **Função:** `load_directory()`

    **Requisição:**

    -   `base-directory` (diretório base para carregar as simulações)
    -   `metric-type` (tipo de métrica a ser carregada)
    -   `use-custom-loads` (booleano para indicar se deve usar cargas personalizadas)

    **Fluxo:**

    1. Recebe o diretório base e o tipo de métrica via POST.
    2. Se o diretório base estiver vazio, não processa a requisição.
    3. Processa os diretórios, o tipo de métrica e a quantidade de cargas.
    4. Se não usar cargas personalizadas, processa as cargas.
    5. Se não houver erro ao carregar os diretórios, atualiza a sessão com os diretórios, rótulos e métricas carregadas.
    6. Se houver erro ao carregar os diretórios, salva uma mensagem de erro na sessão.

-   #### POST /config/load-config

    Carrega uma configuração salva de um arquivo.

    **Função:** `load_config()`

    **Requisição:**

    -   `input-config` (caminho do arquivo de configuração a ser carregado)

    **Fluxo:**

    1. Recebe o caminho do arquivo de configuração via POST.
    2. Tenta carregar os dados do arquivo.
    3. Atualiza a sessão com as informações de configuração.

-   #### POST /config/save-config

    Salva a configuração atual em um arquivo.

    **Função:** `save_config()`

    **Requisição:**

    -   `output-config` (caminho do arquivo onde a configuração será salva)
    -   `directory-list` (lista de diretórios selecionados)
    -   `labels` (lista de rótulos para os diretórios)
    -   `grouped-metrics` (métricas selecionadas agrupadas)
    -   `graph-config` (configurações do gráfico, como cargas personalizadas e filtro de pontos de carga)

    **Fluxo:**

    1. Recebe os dados da requisição via POST.
    2. Salva o caminho do arquivo de configuração na sessão.
    3. Se o caminho for vazio, não processa a requisição.
    4. Processa os diretórios e rótulos.
    5. Processa as métricas agrupadas.
    6. Processa as configurações do gráfico.
    7. Salva a configuração no arquivo especificado.

-   #### POST /config/update-metric-type

    Atualiza o tipo de métrica selecionado.

    **Função:** `update_metric_type()`

    **Requisição:**

    -   `metric-type` (tipo de métrica a ser atualizado)

    **Fluxo:**

    1. Recebe os dados da requisição via POST.
    2. Atualiza o valor de `metric_type` na sessão.

-   #### POST /config/update-use-custom-loads

    Alterna entre cargas automáticas e personalizadas.

    **Função:** `update_use_custom_loads()`

    **Requisição:**

    -   `use-custom-loads` (booleano para indicar se deve usar cargas personalizadas)

    **Fluxo:**

    1. Recebe os dados da requisição via POST.
    2. Atualiza o valor de `use_custom_loads` na sessão.

### Geração de Gráficos (`generation_route.py`)

-   #### GET /generation/

    Renderiza a página principal de geração de gráficos.

    **Função:** `index()`

    **Template:** `generation.jinja`

    **Fluxo:**

    1. Retorna o template com os dados da sessão.

-   #### POST /generation/generate-graphs

    Gera os gráficos com base nas configurações enviadas pelo formulário.

    **Função:** `generate_graphs()`

    **Requisição:**

    -   `directory-list` (lista de diretórios selecionados)
    -   `labels` (lista de rótulos para os diretórios)
    -   `grouped-metrics` (métricas selecionadas agrupadas)
    -   `graph-type` (tipo de gráfico: "line", "bar" ou "scatter")
    -   `language` (idioma, ex: "pt")
    -   `overwrite` (sobrescrever arquivos existentes, ex: "true" ou "false")
    -   `use-grid` (exibir grade no gráfico, ex: "true" ou "false")
    -   `ylim-low` (limite inferior do eixo Y, ex: "1e-5")
    -   `ylim-up` (limite superior do eixo Y, ex: "1e-1")
    -   `x-axis-direction` (direção dos valores do eixo X, ex: "horizontal" ou "vertical")
    -   `title` (título do gráfico, ex: "Topologia X")
    -   `xlabel` (rótulo personalizado do eixo X)
    -   `ylabel` (rótulo personalizado do eixo Y)
    -   `figure-width` (largura da figura, ex: 10)
    -   `figure-height` (altura da figura, ex: 6)
    -   `graph-font-size` (tamanho da fonte do gráfico, ex: "medium")
    -   `legend-font-size` (tamanho da fonte da legenda, ex: "medium")
    -   `anchor-x` (ajuste da posição da âncora da legenda no eixo X, ex: 0.5)
    -   `anchor-y` (ajuste da posição da âncora da legenda no eixo Y, ex: -0.15)
    -   `legend-position` (posição da âncora da legenda, ex: "upper center")
    -   `max-columns` (máximo de colunas nos gráficos, ex: 5)
    -   `frameon` (exibir moldura na legenda, ex: "true" ou "false")
    -   `loads` (dicionário de cargas personalizadas, ex: {"1": "100", "2": "200", ...})
    -   `load-points-filter` (opcional, filtro para pontos de carga, ex: "", "1-5,7-10", "-1,3-")

    **Fluxo:**

    1. Recebe os dados da requisição via POST.
    2. Processa os diretórios e rótulos.
    3. Processa as cargas e os pontos de carga.
    4. Salva os dados da sessão.
    5. Gera os gráficos com base nas configurações enviadas.

-   #### POST /generation/export-results

    Exporta os resultados em formato XLSX.

    **Função:** `export_results()`

    **Requisição:**

    -   `directory-list` (lista de diretórios selecionados)
    -   `labels` (lista de rótulos para os diretórios)
    -   `grouped-metrics` (métricas selecionadas agrupadas)
    -   `overwrite` (booleano: sobrescrever arquivos existentes, ex: "true" ou "false")
    -   `loads` (dicionário de cargas personalizadas, ex: {"1": "100", "2": "200", ...})
    -   `load-points-filter` (opcional, filtro para pontos de carga, ex: "", "1-5,7-10", "-1,3-")

    **Fluxo:**

    1. Recebe os dados da requisição via POST.
    2. Processa os diretórios e rótulos.
    3. Processa as cargas e os pontos de carga.
    4. Salva os dados da sessão.
    5. Exporta os resultados em formato XLSX.

### Tutorial (`tutorial_route.py`)

-   #### GET /tutorial/

    Renderiza a página de tutorial.

    **Função:** `index()`

    **Template:** `tutorial.jinja`

## Exemplo de Registro dos Blueprints

```python
from routes.home_route import blueprint as home_blueprint
from routes.config_route import blueprint as config_blueprint
from routes.generation_route import blueprint as generation_blueprint
from routes.tutorial_route import blueprint as tutorial_blueprint

def create_app():
    app = Flask(__name__)
    app.register_blueprint(home_blueprint)
    app.register_blueprint(config_blueprint, url_prefix="/config")
    app.register_blueprint(generation_blueprint, url_prefix="/generation")
    app.register_blueprint(tutorial_blueprint, url_prefix="/tutorial")
    return app
```

## Exemplos de Uso

-   Para limpar a sessão via JavaScript:

    ```js
    fetch("/config/clear-session", { method: "POST" });
    ```

-   Para gerar gráficos:
    ```js
    fetch("/generation/generate-graphs", {
        method: "POST",
        Requisição: JSON.stringify(bodyData),
        headers: { "Content-Type": "application/json" },
    });
    ```

## Referências

-   [src/routes/](../tree/master/src/routes/)
-   [src/routes/home_route.py](../blob/master/src/routes/home_route.py)
-   [src/routes/config_route.py](../blob/master/src/routes/config_route.py)
-   [src/routes/generation_route.py](../blob/master/src/routes/generation_route.py)
-   [src/routes/tutorial_route.py](../blob/master/src/routes/tutorial_route.py)

## Mais Informações

-   [Documentação do Flask](https://flask.palletsprojects.com/)
