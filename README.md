# Course Service - NextLevel E-Learning System

## 📚 Visão Geral

O **Course Service** é um microserviço do sistema NextLevel E-Learning, responsável pelo gerenciamento completo de cursos, módulos, materiais educacionais e categorias. Desenvolvido com TypeScript e Node.js, este serviço fornece uma API RESTful robusta para a criação, atualização, consulta e gerenciamento de conteúdos educacionais.

## 🎯 Principais Funcionalidades

### Gerenciamento de Cursos
- **Criação e edição** de cursos com informações detalhadas (título, descrição, categoria, instrutor)
- **Duplicação** de cursos existentes
- **Controle de status** (ativo/inativo)
- **Níveis de dificuldade**: Iniciante, Intermediário, Avançado
- **Sistema de XP**: Pontos de experiência oferecidos por curso
- **Pré-requisitos**: Definição de cursos necessários antes de iniciar
- **Estatísticas**: Total de inscrições, conclusões e taxa de sucesso

### Gerenciamento de Módulos
- Criação de módulos com ordem definida
- Módulos obrigatórios e opcionais
- Sistema de XP por módulo
- Conteúdo e tipo de conteúdo personalizáveis
- Visualização completa de módulos com materiais e avaliações

### Gerenciamento de Materiais
- Adicionar materiais aos módulos
- Listagem de materiais por módulo
- Exclusão de materiais
- Suporte para diferentes tipos de conteúdo

### Gerenciamento de Categorias
- Criação e edição de categorias de cursos
- Listagem de categorias
- Associação de cursos às categorias

## 🛠 Tecnologias Utilizadas

### Backend Framework
- **Node.js** (v22+) com TypeScript
- **Express.js** - Framework web
- **TypeScript** - Tipagem estática

### Banco de Dados
- **PostgreSQL** - Banco de dados relacional
- **pg** - Driver PostgreSQL para Node.js

### Validação e Segurança
- **Zod** - Validação de schemas
- **CORS** - Controle de origens
- **Cookie Parser** - Gerenciamento de cookies

### Documentação e Logs
- **Swagger UI Express** - Documentação interativa da API
- **OpenAPI** - Especificação de API
- **Pino** - Logger de alta performance

### Mensageria e Armazenamento
- **AMQP (RabbitMQ)** - Sistema de mensageria
- **AWS S3** - Armazenamento de arquivos (SDK v3)
  - Client S3
  - S3 Request Presigner

### Desenvolvimento
- **ts-node-dev** - Hot reload durante desenvolvimento
- **ESLint** - Linter para TypeScript
- **Prettier** - Formatação de código

## 📁 Estrutura do Projeto

```
course-service/
├── src/
│   ├── config/          # Configurações (logger, OpenAPI)
│   ├── controllers/     # Controllers das rotas
│   │   ├── courseController.ts
│   │   ├── moduleController.ts
│   │   ├── materialController.ts
│   │   ├── categoryController.ts
│   │   └── moduloCompostoController.ts
│   ├── repositories/    # Camada de acesso ao banco de dados
│   │   ├── courseRepository.ts
│   │   ├── moduleRepository.ts
│   │   ├── materialRepository.ts
│   │   ├── categoryRepository.ts
│   │   └── moduloCompostoRepository.ts
│   ├── services/        # Lógica de negócios
│   │   ├── courseService.ts
│   │   ├── moduleService.ts
│   │   ├── materialService.ts
│   │   └── categoryService.ts
│   ├── routes/          # Definição de rotas
│   │   └── courseRoutes.ts
│   ├── types/           # Definições de tipos TypeScript
│   │   ├── domain.ts
│   │   └── moduloComposto.ts
│   ├── utils/           # Utilitários
│   │   ├── storageClient.ts
│   │   └── prerequisites.ts
│   ├── validation/      # Schemas de validação Zod
│   │   └── courseSchemas.ts
│   ├── docs/            # Documentação OpenAPI
│   ├── db.ts           # Configuração do banco de dados
│   ├── server.ts       # Configuração do servidor Express
│   └── index.ts        # Entry point da aplicação
├── .devcontainer/       # Configuração de container de desenvolvimento
├── .github/             # CI/CD workflows
├── Dockerfile           # Container de produção
├── package.json         # Dependências e scripts
└── tsconfig.json        # Configuração TypeScript
```

## 🚀 API Endpoints

### Categorias
- `GET /courses/v1/categorias` - Listar todas as categorias
- `POST /courses/v1/categorias` - Criar nova categoria
- `PUT /courses/v1/categorias/:codigo` - Atualizar categoria
- `DELETE /courses/v1/categorias/:codigo` - Deletar categoria

### Cursos
- `GET /courses/v1/` - Listar todos os cursos (com filtros por role)
- `POST /courses/v1/` - Criar novo curso
- `GET /courses/v1/:codigo` - Obter detalhes de um curso
- `PATCH /courses/v1/:codigo` - Atualizar curso
- `PATCH /courses/v1/:codigo/active` - Ativar/desativar curso
- `POST /courses/v1/:codigo/duplicar` - Duplicar curso

### Módulos
- `POST /courses/v1/:codigo/modulos` - Adicionar módulo ao curso
- `GET /courses/v1/:codigo/modulos` - Listar módulos do curso
- `PATCH /courses/v1/:codigo/modulos/:moduloId` - Atualizar módulo
- `DELETE /courses/v1/modulos/:moduloId` - Deletar módulo
- `GET /courses/v1/modulos/:id/completo` - Obter módulo completo (com materiais)

### Materiais
- `POST /courses/v1/modulos/:moduloId/materiais` - Adicionar material ao módulo
- `GET /courses/v1/modulos/:moduloId/materiais` - Listar materiais do módulo
- `DELETE /courses/v1/materiais/:materialId` - Deletar material

### Documentação
- `GET /openapi.json` - Especificação OpenAPI da API

## ⚙️ Variáveis de Ambiente

```bash
# Servidor
PORT=3333

# Banco de Dados
DATABASE_URL=postgresql://user:password@host:port/database
PG_SCHEMA=course_service  # Schema opcional do PostgreSQL

# CORS
ALLOW_ALL_ORIGINS=false  # true para permitir todas as origens
CORS_ORIGINS=http://localhost:3000,http://localhost:3001  # Lista de origens permitidas

# AWS S3 (para armazenamento de arquivos)
AWS_ACCESS_KEY_ID=your_access_key
AWS_SECRET_ACCESS_KEY=your_secret_key
AWS_REGION=us-east-1
AWS_S3_BUCKET=your_bucket_name

# RabbitMQ (opcional para mensageria)
RABBITMQ_URL=amqp://user:password@host:port
```

## 🔧 Instalação e Desenvolvimento

### Pré-requisitos
- Node.js 22+
- PostgreSQL
- npm ou yarn

### Instalação

1. Clone o repositório:
```bash
git clone https://github.com/NextLevel-E-learning-System/course-service.git
cd course-service
```

2. Instale as dependências:
```bash
npm install
```

3. Configure as variáveis de ambiente:
```bash
cp .env.example .env
# Edite o arquivo .env com suas configurações
```

4. Execute o serviço em modo desenvolvimento:
```bash
npm run dev
```

### Scripts Disponíveis

```bash
# Desenvolvimento com hot reload
npm run dev

# Build do projeto TypeScript
npm run build

# Executar versão de produção
npm start

# Linting
npm run lint

# Linting com correção automática
npm run lint:fix

# Formatação de código
npm run format
```

## 🐳 Docker

O projeto inclui um Dockerfile otimizado para produção:

```bash
# Build da imagem
docker build -t course-service .

# Executar container
docker run -p 3333:3333 --env-file .env course-service
```

## 📊 Tipos de Dados Principais

### Course (Curso)
- `codigo`: Identificador único do curso
- `titulo`: Nome do curso
- `descricao`: Descrição detalhada
- `categoria_id`: ID da categoria
- `instrutor_id`: ID do instrutor
- `duracao_estimada`: Duração em minutos
- `xp_oferecido`: Pontos de XP ao completar
- `nivel_dificuldade`: Iniciante, Intermediário ou Avançado
- `ativo`: Status do curso
- `pre_requisitos`: Array de códigos de cursos pré-requisitos

### Module (Módulo)
- `id`: Identificador único
- `titulo`: Nome do módulo
- `ordem`: Posição no curso
- `obrigatorio`: Se é obrigatório completar
- `xp`: Pontos de XP ao completar
- `conteudo`: Conteúdo do módulo
- `tipo_conteudo`: Tipo do conteúdo

## 🔒 Segurança

- Validação de entrada com Zod em todas as rotas
- CORS configurável
- Suporte a cookies seguros
- Sanitização de dados
- Timezone configurado para America/Sao_Paulo

## 📝 Logs

O serviço utiliza Pino para logging estruturado de alta performance, facilitando o debug e monitoramento em produção.

## 🤝 Contribuindo

1. Faça fork do projeto
2. Crie uma branch para sua feature (`git checkout -b feature/NovaFuncionalidade`)
3. Commit suas mudanças (`git commit -m 'Adiciona nova funcionalidade'`)
4. Push para a branch (`git push origin feature/NovaFuncionalidade`)
5. Abra um Pull Request

## 📄 Licença

Este projeto faz parte do sistema NextLevel E-Learning System.

## 🏗 Arquitetura

O serviço segue uma arquitetura em camadas:
- **Routes**: Define os endpoints da API
- **Controllers**: Recebe requisições, valida e chama serviços
- **Services**: Contém a lógica de negócios
- **Repositories**: Gerencia acesso ao banco de dados
- **Types**: Definições de tipos TypeScript compartilhadas

Esta separação garante manutenibilidade, testabilidade e escalabilidade do código.