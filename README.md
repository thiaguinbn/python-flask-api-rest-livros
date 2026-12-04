# Python + Flask — API REST de livros

**Área:** desenvolvimento backend e APIs REST.  
**Ferramentas:** Python, Flask, JSON e HTTP; as requisições podem ser exploradas com Postman.

## Problema e entrega

Como cadastrar e consultar livros por uma interface HTTP? Este exercício implementa **5 operações**: listar, consultar por ID, criar, atualizar e excluir livros. As respostas usam JSON.

A entrega é uma API pequena para estudar rotas, métodos HTTP e manipulação de dados recebidos em uma requisição. A lista fica em memória; não há banco de dados, autenticação ou persistência entre reinicializações.

## Executar

```bash
git clone https://github.com/thiaguinbn/python-flask-api-rest-livros.git
cd python-flask-api-rest-livros
python -m pip install flask
python api.py
```

Requer Python 3 e Flask. O arquivo de entrada é **`api.py`**. O código inicia o servidor de desenvolvimento em `http://localhost:5000` com debug ativado.

## Operações disponíveis

| Método | Rota | Comportamento atual |
| --- | --- | --- |
| GET | `/livros` | Retorna a lista de livros. |
| GET | `/livros/<id>` | Retorna o livro com o ID informado. |
| POST | `/livros` | Adiciona o JSON recebido à lista e retorna a lista. |
| PUT | `/livros/<id>` | Atualiza os campos recebidos e retorna o livro. |
| DELETE | `/livros/<id>` | Remove o livro encontrado e retorna a lista atual. |

Exemplo de criação, com o servidor rodando:

```bash
curl -X POST http://localhost:5000/livros -H "Content-Type: application/json" -d '{"id":4,"titulo":"Livro de exemplo","autor":"Autor de exemplo"}'
```

No Postman, use o método e a rota da tabela; para POST e PUT, envie o corpo como JSON.

## Limites do exercício

- A lista é reiniciada quando o processo para.
- O código não valida o corpo JSON, não impede IDs duplicados e não possui autorização.
- As consultas e atualizações de IDs inexistentes ainda precisam de tratamento explícito de erro.
- A execução é local, pelo servidor de desenvolvimento do Flask.

## Próximos passos

Validação de entrada, respostas de erro, persistência e testes de API. A implementação atual pode ser conferida em [api.py](api.py).

Thiago Barbosa Nepomuceno.
