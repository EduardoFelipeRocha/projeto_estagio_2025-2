# 📦 Projeto CRUD com Django, Docker e PostgreSQL

Este é um projeto simples de CRUD (Create, Read, Update, Delete) desenvolvido com **Django**, utilizando **Docker** para conteinerização e **PostgreSQL** como banco de dados. Ideal para estudos, testes ou como base para projetos maiores.

## 🔧 Tecnologias Utilizadas

- 🐍 Django (backend)
- 🐘 PostgreSQL (banco de dados)
- 🐳 Docker & Docker Compose (infraestrutura)
- ⚙️ Gunicorn + Nginx (opcional para produção)

## 🚀 Funcionalidades

- Cadastro, visualização, edição e exclusão de registros
- Interface administrativa do Django
- Configuração pronta para ambiente de desenvolvimento com Docker

## 📁 Estrutura do Projeto

.
├── app/ # Código do projeto Django
├── docker/ # Configurações de Docker (nginx, postgres, etc)
├── .env # Variáveis de ambiente
├── docker-compose.yml # Orquestração com Docker Compose
├── Dockerfile # Build da imagem do Django
└── README.md # Este arquivo

bash
Copiar código

## ▶️ Como rodar o projeto

1. **Clone o repositório:**

```bash
git clone https://github.com/seu-usuario/nome-do-repo.git
cd nome-do-repo
Crie o arquivo .env com base no .env.example:

bash
Copiar código
cp .env.example .env
Suba os containers com Docker Compose:

bash
Copiar código
docker-compose up --build
Acesse o projeto no navegador:

arduino
Copiar código
http://localhost:8000
🧪 Comandos úteis
Criar superusuário:

bash
Copiar código
docker-compose exec web python manage.py createsuperuser
Rodar migrações:

bash
Copiar código
docker-compose exec web python manage.py migrate
🛠️ Em desenvolvimento
Este projeto ainda está em desenvolvimento. Contribuições, sugestões e melhorias são bem-vindas!

📄 Licença
Este projeto está licenciado sob a MIT License.

