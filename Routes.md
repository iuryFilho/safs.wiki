# Documentação do Diretório `src/routes/`

## Descrição

A aplicação SAFS utiliza o padrão **Blueprint** do Flask para organizar suas rotas em módulos separados, facilitando a manutenção e a escalabilidade. Cada blueprint corresponde a um conjunto de funcionalidades da aplicação, agrupando rotas relacionadas em arquivos distintos dentro de `src/routes/`.

## Estrutura dos Arquivos

-   **`home_route.py`**  
    Rota da página inicial. Exibe a tela de boas-vindas e orientações básicas.

-   **`config_route.py`**  
    Rotas para configuração do sistema, manipulação de diretórios, arquivos de configuração e parâmetros de execução.

-   **`generation_route.py`**  
    Rotas para geração de gráficos e exportação de resultados. Responsável por processar os dados enviados pelo formulário principal.

-   **`tutorial_route.py`**  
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

-   **GET /**  
    Renderiza a página inicial.  
    **Função:** `index()`  
    **Template:** `home.jinja`

### Configuração (`config_route.py`)

-   **POST /config/clear-session**  
    Limpa todos os dados da sessão.
    **Função:** `clear_session()`

-   **POST /config/load-directory**  
    Carrega os diretórios de simulação a partir do diretório base informado.  
    **Função:** `load_directory()`
    **Data:**

    -   `base-directory` (diretório base para carregar as simulações)
    -   `metric-type` (tipo de métrica a ser carregada)
    -   `use-custom-loads` (booleano para indicar se deve usar cargas personalizadas)

-   **POST /config/load-config**  
    Carrega uma configuração salva de um arquivo.  
    **Função:** `load_config()`
    **Data:**

    -   `input-config` (caminho do arquivo de configuração a ser carregado)

-   **POST /config/save-config**  
    Salva a configuração atual em um arquivo.  
    **Função:** `save_config()`
    **Data:**

    -   `output-config` (caminho do arquivo onde a configuração será salva)

-   **POST /config/update-metric-type**  
    Atualiza o tipo de métrica selecionado.  
    **Função:** `update_metric_type()`
    **Data:**

    -   `metric-type` (tipo de métrica a ser atualizado)

-   **POST /config/update-use-custom-loads**  
    Alterna entre cargas automáticas e personalizadas.  
    **Função:** `update_use_custom_loads()`
    **Data:**
    -   `use-custom-loads` (booleano para indicar se deve usar cargas personalizadas)

### Geração de Gráficos (`generation_route.py`)

-   **GET /generation/**  
    Renderiza a página principal de geração de gráficos.  
    **Função:** `index()`  
    **Template:** `generation.jinja`

-   **POST /generation/generate-graphs**  
    Gera os gráficos com base nas configurações enviadas pelo formulário.  
    **Função:** `generate_graphs()`  
    **Data:**

    -   `directory-list` (lista de diretórios selecionados)
    -   `directory-labels` (lista de rótulos para os diretórios)
    -   `metric-list` (lista de métricas selecionadas)
    -   `graph-type` (tipo de gráfico: "line", "bar" ou "scatter")
    -   `language` (idioma, ex: "pt")
    -   `overwrite` (booleano: sobrescrever arquivos existentes)
    -   `figure-width` (largura da figura, ex: 10)
    -   `figure-height` (altura da figura, ex: 5)
    -   `graph-font-size` (tamanho da fonte do gráfico, ex: "medium")
    -   `legend-font-size` (tamanho da fonte da legenda, ex: "medium")
    -   `anchor-x` (posição x do âncora da legenda, ex: 0.5)
    -   `anchor-y` (posição y do âncora da legenda, ex: -0.15)
    -   `legend-position` (posição da legenda, ex: "upper center")
    -   `max-columns` (máximo de colunas nos gráficos, ex: 5)
    -   `frameon` (booleano: exibir moldura na legenda)
    -   `loads` (dicionário de cargas personalizadas, ex: {"1": "100", "2": "200", ...})
    -   `load-points-filter` (opcional, filtro para pontos de carga, ex: "", "1-5,7-10", "-1,3-")

-   **POST /generation/export-results**  
    Exporta os resultados em formato XLSX.  
    **Função:** `export_results()`
    **Data:**
    -   `directory-list` (lista de diretórios selecionados, data.get("directory-list"))
    -   `directory-labels` (lista de rótulos para os diretórios, data.get("directory-labels"))
    -   `metric-list` (lista de métricas selecionadas, data.get("metric-list"))
    -   `loads` (dicionário de cargas personalizadas, data.get("loads"))
    -   `overwrite` (booleano: sobrescrever arquivos existentes, data.get("overwrite"))

### Tutorial (`tutorial_route.py`)

-   **GET /tutorial/**  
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
        Data: JSON.stringify(bodyData),
        headers: { "Content-Type": "application/json" },
    });
    ```

## Referências

-   [src/routes/](../../blob/master/src/routes/)
-   [src/routes/home_route.py](../../blob/master/src/routes/home_route.py)
-   [src/routes/config_route.py](../../blob/master/src/routes/config_route.py)
-   [src/routes/generation_route.py](../../blob/master/src/routes/generation_route.py)
-   [src/routes/tutorial_route.py](../../blob/master/src/routes/tutorial_route.py)

## Mais Informações

-   Documentação do Flask: [Flask Documentation](https://flask.palletsprojects.com/)
