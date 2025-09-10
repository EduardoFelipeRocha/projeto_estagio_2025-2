📦 CRUD com Django, Docker e PostgreSQL

Um projetinho simples de CRUD (Create, Read, Update, Delete) feito com Django, rodando em containers Docker e usando PostgreSQL como banco de dados.
Perfeito para aprender, testar ou até mesmo servir de base para algo maior.

🔧 Tecnologias

🐍 Django → backend rápido e prático

🐘 PostgreSQL → banco de dados robusto

🐳 Docker & Docker Compose → pra subir tudo de forma organizada

🚀 O que o projeto faz

Criar, listar, editar e excluir registros

Interface administrativa nativa do Django

Configuração pronta para rodar em Docker (sem dor de cabeça 😎)

📁 Estrutura
.
├── app/                # Código do Django
├── docker/             # Configurações extras (nginx, postgres, etc)
├── .env                # Variáveis de ambiente
├── docker-compose.yml  # Orquestração com Docker
├── Dockerfile          # Build da imagem do Django
└── README.md           # Este arquivo

▶️ Como rodar

Clone o repositório:

git clone https://github.com/seu-usuario/nome-do-repo.git
cd nome-do-repo


Copie o arquivo de exemplo de variáveis de ambiente:

cp .env.example .env


Suba os containers:

docker-compose up --build


Abra no navegador:
👉 http://localhost:8000

🧪 Comandos úteis

Criar um superusuário:

docker-compose exec web python manage.py createsuperuser


Rodar migrações:

docker-compose exec web python manage.py migrate

🛠️ Status

O projeto ainda está em desenvolvimento.
Se quiser contribuir, sugerir melhorias ou usar como base, fique à vontade! 🤝

📄 Licença

Licenciado sob a MIT License.
