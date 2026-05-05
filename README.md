# 📚 API de Livros com Flask

Uma API REST simples desenvolvida com Flask para gerenciamento de livros.
Permite realizar operações de CRUD (Create, Read, Update, Delete).

---

## 🚀 Funcionalidades

* 📖 Listar todos os livros
* 🔍 Buscar livro por ID
* ➕ Adicionar novo livro
* ✏️ Atualizar livro existente
* ❌ Remover livro

---

## 🛠️ Tecnologias utilizadas

* Python
* Flask
* JSON

---

## 📦 Estrutura do projeto

```
projeto/
 ├── app.py
 └── README.md
```

---

## ▶️ Como executar o projeto

### 1. Clone o repositório

```bash
git clone https://github.com/seu-usuario/seu-repositorio.git
cd seu-repositorio
```

### 2. Instale as dependências

```bash
pip install flask
```

### 3. Execute a aplicação

```bash
python app.py
```

O servidor será iniciado em:

```
http://localhost:5000
```

---

## 📌 Endpoints da API

### 🔹 Listar todos os livros

```
GET /livros
```

📥 Resposta:

```json
[
  {
    "id": 1,
    "titulo": "o senhor dos aneis",
    "autor": "j.r.r tolkien"
  }
]
```

---

### 🔹 Buscar livro por ID

```
GET /livros/{id}
```

---

### 🔹 Adicionar novo livro

```
POST /livros
```

📤 Exemplo de requisição:

```json
{
  "id": 4,
  "titulo": "novo livro",
  "autor": "autor exemplo"
}
```

---

### 🔹 Atualizar livro

```
PUT /livros/{id}
```

📤 Exemplo:

```json
{
  "titulo": "titulo atualizado"
}
```

---

### 🔹 Deletar livro

```
DELETE /livros/{id}
```

---

## 🧪 Como testar a API

Você pode utilizar ferramentas como:

* Postman
* Insomnia

Ou o próprio navegador para requisições GET.

---

## ⚠️ Observações

* Os dados são armazenados em memória
* Ao reiniciar o servidor, os dados são perdidos
* Não há banco de dados integrado
* Não possui autenticação

---

## 📈 Melhorias futuras

* Integração com banco de dados (SQLite, PostgreSQL)
* Validação de dados
* Tratamento de erros mais robusto
* Autenticação (JWT)
* Deploy em nuvem

---

## 👨‍💻 Autor

Thiago Barbosa Nepomuceno

