# Concursos Dashboard

Plataforma fullstack para monitoramento de concursos públicos no Brasil, com foco em busca pública, filtros flexíveis, links para editais oficiais e alertas semanais.

## Objetivo

O sistema foi pensado para qualquer pessoa acompanhar concursos públicos em um único painel, com possibilidade de filtrar por:

- Estado (UF)
- Escolaridade
- Faixa salarial
- Órgão
- Cargo/área
- Situação do concurso
- Prazo final de inscrição

Além disso, a aplicação terá:

- Dashboard público com busca e filtros
- Tela de login e cadastro
- Favoritos e alertas personalizados
- Links diretos para edital e inscrição
- Histórico consolidado de concursos

## Stack

### Back-end
- NestJS
- TypeORM
- PostgreSQL
- @nestjs/schedule
- class-validator
- class-transformer

### Front-end
- React
- Vite
- TypeScript

### Infra
- Docker Compose
- PostgreSQL

## Estrutura do projeto

```txt
concursos-dashboard/
├── backend/
├── frontend/
├── docker-compose.yml
├── README.md
└── .env.example
```

## Versionamento

A recomendação inicial é manter **frontend e backend no mesmo repositório**, mas separados por pastas. Isso facilita:

- Evolução fullstack em uma única branch
- Alterações coordenadas entre API e interface
- Versionamento centralizado de documentação e infraestrutura
- Deploy separado por serviço no futuro

## Como rodar localmente

### 1. Subir o banco

Na raiz do projeto:

```bash
docker compose up -d
```

### 2. Rodar o back-end

```bash
cd backend
npm install
npm run start:dev
```

### 3. Rodar o front-end

```bash
cd frontend
npm install
npm run dev
```

### Autor

@FelipeDevRec