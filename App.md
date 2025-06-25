# Documentação de `src/app.py`

## Descrição

O arquivo `src/app.py` é o ponto de entrada principal da aplicação SAFS. Ele é responsável por criar e configurar a aplicação Flask, registrar os blueprints das rotas e iniciar o servidor web.

## Estrutura do Arquivo

-   **Função `create_app`**  
    Cria e configura a instância do Flask, registra os blueprints das rotas principais (`home`, `config`, `generation`, `tutorial`) e define a chave secreta da sessão.

-   **Função `main`**  
    Faz o parsing dos argumentos de linha de comando (porta e modo debug), instancia a aplicação com os blueprints e executa o servidor Flask.

-   **Execução direta**  
    Se o arquivo for executado diretamente (`python src/app.py`), a função `main` é chamada.

## Blueprints Registrados

| Prefixo de URL | Arquivo               | Descrição                                      |
| -------------- | --------------------- | ---------------------------------------------- |
| `/`            | `home_route.py`       | Página inicial                                 |
| `/config`      | `config_route.py`     | Configuração do sistema                        |
| `/generation`  | `generation_route.py` | Geração de gráficos e exportação de resultados |
| `/tutorial`    | `tutorial_route.py`   | Página de tutorial                             |

## Parâmetros de Execução

-   `--port`: Porta em que o servidor Flask será executado (padrão: 5000).
-   `--no-debug`: Desativa o modo de depuração (padrão: False). O modo de depuração permite recarregar automaticamente o servidor ao fazer alterações no código e exibe erros detalhados no navegador.

## Exemplos de Execução

```bash
python src/app.py
```

```bash
python src/app.py --port 8000
```

```bash
python src/app.py --port 8000 --no-debug
```

## Referências

-   [src/app.py](../../blob/master/src/app.py)
-   [src/routes/home_route.py](../../blob/master/src/routes/home_route.py)
-   [src/routes/config_route.py](../../blob/master/src/routes/config_route.py)
-   [src/routes/generation_route.py](../../blob/master/src/routes/generation_route.py)
-   [src/routes/tutorial_route.py](../../blob/master/src/routes/tutorial_route.py)

## Mais Informações

- Documentação do Flask: [Flask Documentation](https://flask.palletsprojects.com/)