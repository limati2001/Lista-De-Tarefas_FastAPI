# Lista-De-Tarefas_FastAPI
API de inserção de dados (itens) - FastAPI com Pydantic

Uma API REST básica construída com FastAPI para gerenciar uma lista de itens em memória.

🚀 Funcionalidades

Retorna uma mensagem principal na rota raiz

Cria novos itens

Lista itens com limite configurável

Busca item por ID

Validação automática com Pydantic

Tratamento de erro 404 para itens inexistentes

▶️ Como Executar

Instale as dependências:

pip install fastapi uvicorn

Execute o servidor:

uvicorn main:app --reload

Acesse a documentação automática:

Swagger UI → http://127.0.0.1:8000/docs

ReDoc → http://127.0.0.1:8000/redoc
