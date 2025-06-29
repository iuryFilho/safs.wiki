# Estrutura do Projeto

## Descrição

Esta página contém a documentação sobre a estrutura do projeto. Esta documentação descreve a organização dos arquivos e pastas, bem como o propósito de cada um deles.

## Arquivos e Pastas na Raiz

-   `.gitignore`: Arquivos e pastas ignorados pelo Git.
-   `requirements.txt`: Dependências Python necessárias para executar o projeto.
-   `README.md`: Instruções gerais de uso e instalação do SAFS.

## src/

Contém o código-fonte principal da aplicação. Para mais detalhes sobre a aplicação, consulte a página [App](https://github.com/iuryFilho/safs/wiki/App).

-   Arquivos:
    -   `app.py`: Ponto de entrada da aplicação Flask.

### src/data/

Armazena dados estáticos e configurações relacionadas à aplicação. Para mais detalhes sobre os dados, consulte a página [Data](https://github.com/iuryFilho/safs/wiki/Data).

-   **Padrão:** `<nome>_data.py`
-   Arquivos:
    -   `metrics_data.py`: contém dados relacionados a métricas.
    -   `default_data.py`: contém valores padrões para a sessão e para requisições.
    -   `translations_data.py`: contém traduções de strings usadas na aplicação.

### src/routes/

Contém os Blueprints do Flask, responsáveis pelas rotas da aplicação. Para mais detalhes sobre as rotas, consulte a página [Routes](https://github.com/iuryFilho/safs/wiki/Routes).

-   **Padrão:** `<nome_da_rota>_route.py`
-   Arquivos:
    -   `config_route.py`: Rotas para configuração do sistema.
    -   `generation_route.py`: Rotas para geração de gráficos e exportação de resultados.
    -   `home_route.py`: Rota da página inicial.
    -   `tutorial_route.py`: Rota da página de tutorial.

### src/services/

Módulos de serviço e utilitários usados pela aplicação, como manipulação de arquivos, geração de gráficos, exportação de resultados, etc. Para mais detalhes sobre os serviços, consulte a página [Services](https://github.com/iuryFilho/safs/wiki/Services).

-   Arquivos:
    -   `compilation.py`: Compilação e processamento de dados de simulação.
    -   `exportation.py`: Exportação de resultados para XLSX.
    -   `graph_generation.py`: Geração de gráficos a partir dos dados.
    -   `plotting.py`: Plotagem de gráficos.
    -   `utils.py`: Funções utilitárias gerais.
    -   `path_utils.py`: Manipulação de caminhos e arquivos.
    -   `config_utils.py`: Manipulação de configurações de geração (criação, leitura e salvamento de arquivos de configuração em JSON).
    -   `metrics_utils.py`: Manipulação de métricas.
    -   `simulation_utils.py`: Manipulação de resultados de simulações.
    -   `loads_utils.py`: Cálculo e filtragem de cargas.
    -   `data_utils.py`: Manipulação de dados da sessão e de requisições.

### src/static/

Arquivos estáticos utilizados pela aplicação web (JavaScript, CSS, imagens, etc). Para mais detalhes sobre os arquivos estáticos, consulte a página [Static](https://github.com/iuryFilho/safs/wiki/Static).

-   Arquivos:
    -   `forms.js`: Funções utilitárias para formulários.
    -   `navbarForm.js`: Scripts para o formulário da barra de navegação.
    -   `mainForm.js`: Scripts para manipulação do formulário principal da página _Geração_.

### src/templates/

Templates HTML/Jinja2 usados para renderizar as páginas da aplicação. Todos os templates herdam de um template base para manter consistência visual e podem utilizar macros para reutilização de código. Para mais detalhes sobre os templates, consulte a página [Templates](https://github.com/iuryFilho/safs/wiki/Templates).

-   Arquivos:
    -   `home.jinja`: Página inicial.
    -   `generation.jinja`: Página de geração de gráficos e exportação de resultados.
    -   `tutorial.jinja`: Página de tutorial.
    -   `__base__.jinja`: Template base para herança.
    -   `__macros__.jinja`: Macros reutilizáveis para os templates.
