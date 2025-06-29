# Documentação do Diretório `src/templates/`

## Descrição

A pasta `src/templates/` contém todos os arquivos de template utilizados pela aplicação. Os templates são escritos em **Jinja2**, permitindo a criação de páginas HTML dinâmicas e reutilizáveis. Todos os templates herdam de um template base, garantindo consistência visual e facilitando a manutenção. Além disso, foi utilizado o framework **Bootstrap** para estilização e responsividade das páginas.

## Arquivos

-   ### \_\_base\_\_.jinja

    Template base da aplicação. Define a estrutura HTML principal, inclui o Bootstrap, barra de navegação fixa, área de conteúdo (`main`), estilos CSS e scripts comuns. Todos os outros templates herdam deste arquivo.

-   ### \_\_macros\_\_.jinja

    Contém macros reutilizáveis para geração de componentes HTML, como botões, campos de formulário, seções, selects e toasts. Facilita a padronização e reutilização de elementos em diferentes páginas.

-   ### home.jinja

    Página inicial do sistema. Apresenta uma mensagem de boas-vindas e orientações para o usuário iniciar o uso do painel.

-   ### generation.jinja

    Página principal para geração de gráficos e exportação de resultados. Possui um formulário dinâmico para seleção de diretórios, métricas, configurações de gráficos e exportação.

-   ### tutorial.jinja
    Página de tutorial passo a passo, explicando como utilizar as principais funcionalidades do sistema.

## Funcionamento dos Templates

### Herança

Todos os templates de página (`home.jinja`, `generation.jinja`, `tutorial.jinja`) utilizam a diretiva `{% extends "__base__.jinja" %}` para herdar a estrutura principal. Eles sobrescrevem blocos como `title`, `navbarNav` e `content` para inserir conteúdo específico.

### Macros

O arquivo `__macros__.jinja` define funções reutilizáveis, como:

-   `navbarNav(page)`: Gera a barra de navegação com destaque para a página ativa.
-   `toast(name)`: Cria componentes de notificação (toast) para feedback ao usuário.
-   `section(name)`: Cria seções identificáveis na página.
-   `submit`, `button`: Gera botões de ação e submissão de formulários.
-   `input`, `select`, `radio`: Gera campos de formulário padronizados.

Essas macros são importadas nos templates com `{% from "__macros__.jinja" import ... %}` e utilizadas para compor a interface de forma consistente.

### Blocos

Os principais blocos definidos em `__base__.jinja` são:

-   `title`: Título da página.
-   `navbarNav`: Barra de navegação central.
-   `content`: Conteúdo principal da página.
-   `scripts`: Inclusão de scripts JavaScript específicos de cada página.

## Exemplos de Uso

### Exemplo de herança e uso de macros

```jinja2
{% extends "__base__.jinja" %}
{% from "__macros__.jinja" import navbarNav, section %}

{% block title %}
  Início
{% endblock title %}

{% block navbarNav %}
  {{ navbarNav("home") }}
{% endblock navbarNav %}

{% block content %}
  {% call section("welcome") %}
    <h2>Bem-vindo ao SAFS!</h2>
    <p>Use o menu para navegar.</p>
  {% endcall %}
{% endblock content %}
```

## Referências

-   [src/templates/](../../tree/master/src/templates/)
-   [src/templates/\_\_base\_\_.jinja](../../blob/master/src/templates/__base__.jinja)
-   [src/templates/\_\_macros\_\_.jinja](../../blob/master/src/templates/__macros__.jinja)
-   [src/templates/home.jinja](../../blob/master/src/templates/home.jinja)
-   [src/templates/generation.jinja](../../blob/master/src/templates/generation.jinja)
-   [src/templates/tutorial.jinja](../../blob/master/src/templates/tutorial.jinja)

## Mais Informações

-   Documentação do Jinja2: [Jinja2 Documentation](https://jinja.palletsprojects.com/)
-   Documentação do Bootstrap: [Bootstrap Documentation](https://getbootstrap.com/docs/5.3/getting-started/introduction/)
