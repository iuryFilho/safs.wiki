# Documentação do Diretório `src/static/`

## Descrição

A pasta `src/static/` contém arquivos estáticos utilizados pela aplicação web SAFS. Esses arquivos incluem scripts JavaScript responsáveis pela interação dinâmica dos formulários, manipulação da barra de navegação, funcionalidades do frontend e recursos visuais.

## Arquivos

-   ### forms.js  
    Funções utilitárias reutilizáveis em toda a aplicação web:

    -   `getElementValue(id)`: Retorna o valor de um elemento pelo ID.
    -   `getRadioValue(name)`: Retorna o valor do radio selecionado de um grupo.
    -   `getListValues(name)`: Retorna uma lista com os valores de todos os elementos com o mesmo nome.
    -   `getCheckedValues(name)`: Retorna os valores dos checkboxes marcados de um grupo.
    -   `getCheckedValue(id)`: Retorna se um checkbox está marcado.
    -   `assignSubmitFunction(id, func)`: Associa uma função a um botão pelo ID.
    -   `selectAllCheckboxes(listName)`: Marca todos os checkboxes de um grupo.
    -   `deselectAllCheckboxes(listName)`: Desmarca todos os checkboxes de um grupo.
    -   `selectAllTextCheckboxes(listName, prefix)`: Marca todos os checkboxes e habilita os campos de texto associados.
    -   `deselectAllTextCheckboxes(listName, prefix)`: Desmarca todos os checkboxes e desabilita os campos de texto associados.
    -   `createToastFunction(id)`: Cria uma função para exibir mensagens toast.
    -   `getGroupedMetrics()`: Retorna métricas agrupadas.
    -   `getLoads(graphConfig)`: Extrai e organiza os valores de cargas do formulário.
    -   `setLoads(graphConfig)`: Preenche os campos de carga do formulário a partir de uma configuração.

-   ### navbarForm.js  
    Responsável pelo comportamento do formulário da barra de navegação:

    -   Intercepta o submit do formulário para evitar recarregamento da página.
    -   `clearSession()`: Exibe confirmação, envia requisição POST para `/config/clear-session` e recarrega a página ao limpar a sessão.
    -   Usa `assignSubmitFunction` para associar o botão "Limpar Sessão" à função `clearSession`.

-   ### mainForm.js
    Script principal da página de geração de gráficos:

    -   Atualiza a saída de depuração (`debug-output`) em tempo real conforme o formulário é alterado.
    -   Gerencia eventos de submit para:
        -   Carregar diretório (`/config/load-directory`)
        -   Carregar configuração (`/config/load-config`)
        -   Salvar configuração (`/config/save-config`)
        -   Gerar gráficos (`/generation/generate-graphs`)
        -   Exportar resultados (`/generation/export-results`)
    -   Habilita/desabilita campos de rótulo conforme seleção de diretórios.
    -   Permite selecionar/desmarcar todos os diretórios ou métricas (por grupo ou geral).
    -   `loadConfig()`: Carrega configurações de um arquivo e preenche o formulário.
    -   `saveConfig()`: Salva a configuração atual do formulário em arquivo.
    -   `updateMetricType()`: Atualiza o tipo de métrica selecionado e recarrega a página.
    -   `updateUseCustomLoads()`: Alterna entre cargas automáticas e personalizadas.
    -   `generateGraphs()`: Envia os dados do formulário para gerar gráficos.
    -   `exportResults()`: Envia os dados do formulário para exportar resultados XLSX.
    -   Usa funções auxiliares de `forms.js` para manipulação dos campos e feedback ao usuário.

## Referências

-   [src/static/](../../tree/master/src/static/)
-   [src/static/forms.js](../../blob/master/src/static/forms.js)
-   [src/static/navbarForm.js](../../blob/master/src/static/navbarForm.js)
-   [src/static/mainForm.js](../../blob/master/src/static/mainForm.js)
