🏋️‍♂️ Workout API

API RESTful desenvolvida durante o Bootcamp Santander 2025 - Back-end com Python na Digital Innovation One (DIO).
O projeto simula a gestão de uma academia, permitindo o cadastro e controle de atletas, categorias e centros de treinamento.

Este repositório foi expandido com boas práticas de arquitetura, autenticação, testes e automação para tornar o sistema mais próximo de um projeto de produção.




🚀 Tecnologias Utilizadas

Python 3.11+

FastAPI (framework web)

SQLAlchemy + Alembic (ORM e migrações)

SQLite (banco de dados local)

Pydantic / pydantic-settings (validação e configs)

Uvicorn (servidor ASGI)

JWT (python-jose) para autenticação

pytest + httpx para testes

Black, Ruff, isort, pre-commit (qualidade e padronização de código)

Makefile (atalhos de automação)




📂 Estrutura do Projeto
workout_api/
├── atleta/              # Módulo de atletas (rotas, modelos, serviços)
├── auth/                # Autenticação JWT (demo)
├── categoria/           # Módulo de categorias
├── centro_treinamento/  # Módulo de centros de treinamento
├── configs/             # Configuração de DB e variáveis de ambiente
├── main.py              # Entrada da aplicação FastAPI
tests/                   # Testes automatizados
scripts/                 # Scripts utilitários (ex: seed de dados)




⚙️ Como Rodar o Projeto
1. Clonar o repositório
git clone https://github.com/seu-usuario/workout_api.git
cd workout_api

2. Criar e ativar ambiente virtual
python -m venv venv
source venv/bin/activate  # Linux/Mac
venv\Scripts\activate     # Windows

3. Instalar dependências
pip install -r requirements.txt

4. Configurar variáveis de ambiente

Copie .env.example para .env e ajuste conforme necessário.

5. Executar migrações
alembic upgrade head

6. Popular o banco com dados iniciais
make seed

7. Rodar a aplicação
make run


Acesse em: http://localhost:8000/docs




🔑 Autenticação (Demo)

Foi implementado um fluxo básico de login com JWT.
Usuário fake disponível para testes:

username: admin

password: admin

Obtenha o token:

curl -X POST -d 'username=admin&password=admin' http://localhost:8000/auth/token


Use o token como Bearer nas rotas protegidas.

🧪 Testes

Execute os testes automatizados:

make test

🛠️ Qualidade de Código

Formatação, lint e import sorting:

make format
make lint


Pre-commit hooks (ativar após pip install pre-commit):

pre-commit install




✅ Melhorias Implementadas (além do desafio original)

🔹 Healthcheck em /health

🔹 Service Layer para separar regras de negócio

🔹 Autenticação com JWT

🔹 Configuração via .env com pydantic-settings

🔹 Scripts de seed de dados

🔹 Testes automatizados com pytest

🔹 Automação com Makefile

🔹 Qualidade de código (Black, Ruff, isort, pre-commit)

🔹 README profissional com instruções completas




🚧 Próximos Passos (Roadmap)

 Implementar autenticação com usuários reais (tabela usuarios)

 Criar dependências get_current_user para proteger rotas

 Expandir Service/Repository para Categorias e Centros

 Adicionar logging estruturado

 Configurar CI/CD com GitHub Actions





👨‍💻 Autor

Projeto desenvolvido por Odir Neto durante o Bootcamp Santander 2025, tendo como base o projeto https://github.com/digitalinnovationone/workout_api (DIO).
Refatorado e ampliado com foco em boas práticas e profissionalização para portfólio.