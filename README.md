# 📦 Sistema de Gestão de Inventários — FIDB

![Interface da aplicação](screenshot.png)

## 📖 Sobre o projeto

Este repositório contém o **Sistema de Gestão de Inventários**, desenvolvido como parte da **Formação Inicial de Desenvolvimento Backend** — Módulo 9: Fundamentos da Arquitectura MVC aplicados ao PHP.

O sistema permite gerir o inventário de uma organização, com uma **área administrativa protegida por sessão** para utilizadores autenticados.

A aplicação suporta três perfis de utilizador:

- **Administrador** — acesso total ao sistema: gerir produtos, categorias, movimentos e utilizadores
- **Operador** — pode registar movimentos e consultar produtos e categorias
- **Visualizador** — acesso apenas de leitura ao inventário e ao histórico de movimentos

---

## 🎯 Objetivo do projeto

Implementar o **backend de um sistema de gestão de inventários**, utilizando **PHP puro e MySQL**, seguindo a arquitectura **MVC**.

Este projecto tem como objectivo praticar:

- Arquitectura **MVC** com separação clara entre Model, View e Controller
- **Front Controller** com Router personalizado (`public/index.php`)
- Manipulação de dados com **PDO** e **prepared statements**
- Uso de **formulários HTML** e **superglobais** (`$_POST`, `$_GET`, `$_SESSION`)
- Autenticação e **protecção de sessão** em todas as rotas privadas
- **Regras de negócio** encapsuladas nos Models
- Alertas automáticos de **stock baixo**
- Actualização de stock via registo de movimentos

---

## 🖥️ Interface da aplicação

### Área Pública — Login

| Página                  | Descrição                  |
| ----------------------- | -------------------------- |
| `login.html` → `entrar` | Autenticação do utilizador |

### Área Administrativa — `admin/` (PHP + sessão protegida)

Acessível apenas a utilizadores autenticados:

| Página / Pasta  | Descrição                                          |
| --------------- | -------------------------------------------------- |
| `dashboard`     | Painel principal com métricas e alertas de stock   |
| `produtos/`     | Gestão de produtos (listar, criar, editar, apagar) |
| `categorias/`   | Gestão de categorias                               |
| `movimentos/`   | Registo e histórico de entradas e saídas de stock  |
| `utilizadores/` | Gestão de contas de acesso ao sistema              |

---

## 🗄️ Base de dados

**Nome:** `bd_inventario`
**Motor:** MySQL — 4 tabelas

### Modelo lógico

#### Tabela `utilizadores`

| Campo     | Tipo                                              |
| --------- | ------------------------------------------------- |
| id        | int (PK, AUTO_INCREMENT)                          |
| nome      | varchar(100)                                      |
| email     | varchar(150) UNIQUE                               |
| senha     | varchar(255) — hash bcrypt                        |
| perfil    | enum('administrador', 'operador', 'visualizador') |
| estado    | enum('ativo', 'inativo')                          |
| criado_em | timestamp                                         |

#### Tabela `categorias`

| Campo | Tipo                     |
| ----- | ------------------------ |
| id    | int (PK, AUTO_INCREMENT) |
| nome  | varchar(100) UNIQUE      |

#### Tabela `produtos`

| Campo             | Tipo                     |
| ----------------- | ------------------------ |
| id                | int (PK, AUTO_INCREMENT) |
| nome              | varchar(150)             |
| descricao         | text                     |
| preco             | decimal(10,2)            |
| quantidade        | int — stock actual       |
| quantidade_minima | int — limiar de alerta   |
| categoria_id      | int (FK → categorias)    |
| criado_em         | timestamp                |

#### Tabela `movimentos`

| Campo         | Tipo                     |
| ------------- | ------------------------ |
| id            | int (PK, AUTO_INCREMENT) |
| produto_id    | int (FK → produtos)      |
| tipo          | enum('entrada', 'saida') |
| quantidade    | int                      |
| observacao    | varchar(255)             |
| utilizador_id | int (FK → utilizadores)  |
| criado_em     | timestamp                |

---

## 📁 Estrutura do projecto

```
inventario/
│
├── public/
│   ├── index.php           # Front Controller — único ponto de entrada
│   └── css/
│       └── style.css
│
├── app/
│   ├── controllers/
│   │   ├── AuthController.php
│   │   ├── DashboardController.php
│   │   ├── ProdutoController.php
│   │   ├── CategoriaController.php
│   │   ├── MovimentoController.php
│   │   └── UtilizadorController.php
│   │
│   ├── models/
│   │   ├── UtilizadorModel.php
│   │   ├── ProdutoModel.php
│   │   ├── CategoriaModel.php
│   │   └── MovimentoModel.php
│   │
│   └── views/
│       ├── partials/
│       │   ├── header.php
│       │   ├── nav.php
│       │   └── footer.php
│       ├── auth/
│       │   └── login.php
│       ├── dashboard/
│       │   └── index.php
│       ├── produtos/
│       │   ├── lista.php
│       │   ├── formulario.php
│       │   └── apagar.php
│       ├── categorias/
│       │   ├── lista.php
│       │   ├── formulario.php
│       │   └── apagar.php
│       ├── movimentos/
│       │   ├── lista.php
│       │   └── formulario.php
│       ├── utilizadores/
│       │   ├── lista.php
│       │   ├── formulario.php
│       │   ├── senha.php
│       │   └── apagar.php
│       └── erro.php
│
├── config/
│   └── database.php        # Ligação PDO à base de dados
│
├── router.php              # Router com suporte a parâmetros dinâmicos
│
└── .htaccess               # Redireciona tudo para public/index.php
```

---

## 🔀 Tabela de rotas

| Método | URL                        | Controller           | Action        |
| ------ | -------------------------- | -------------------- | ------------- |
| GET    | `/login`                   | AuthController       | loginForm     |
| POST   | `/login`                   | AuthController       | login         |
| GET    | `/logout`                  | AuthController       | logout        |
| GET    | `/`                        | DashboardController  | index         |
| GET    | `/produtos`                | ProdutoController    | index         |
| GET    | `/produtos/novo`           | ProdutoController    | create        |
| POST   | `/produtos`                | ProdutoController    | store         |
| GET    | `/produtos/:id/editar`     | ProdutoController    | edit          |
| POST   | `/produtos/:id`            | ProdutoController    | update        |
| GET    | `/produtos/:id/apagar`     | ProdutoController    | deleteConfirm |
| POST   | `/produtos/:id/apagar`     | ProdutoController    | delete        |
| GET    | `/categorias`              | CategoriaController  | index         |
| GET    | `/categorias/nova`         | CategoriaController  | create        |
| POST   | `/categorias`              | CategoriaController  | store         |
| GET    | `/categorias/:id/editar`   | CategoriaController  | edit          |
| POST   | `/categorias/:id`          | CategoriaController  | update        |
| GET    | `/categorias/:id/apagar`   | CategoriaController  | deleteConfirm |
| POST   | `/categorias/:id/apagar`   | CategoriaController  | delete        |
| GET    | `/movimentos`              | MovimentoController  | index         |
| GET    | `/movimentos/novo`         | MovimentoController  | create        |
| POST   | `/movimentos`              | MovimentoController  | store         |
| GET    | `/utilizadores`            | UtilizadorController | index         |
| GET    | `/utilizadores/novo`       | UtilizadorController | create        |
| POST   | `/utilizadores`            | UtilizadorController | store         |
| GET    | `/utilizadores/:id/editar` | UtilizadorController | edit          |
| POST   | `/utilizadores/:id`        | UtilizadorController | update        |
| GET    | `/utilizadores/:id/senha`  | UtilizadorController | senhaForm     |
| POST   | `/utilizadores/:id/senha`  | UtilizadorController | updateSenha   |
| GET    | `/utilizadores/:id/apagar` | UtilizadorController | deleteConfirm |
| POST   | `/utilizadores/:id/apagar` | UtilizadorController | delete        |

---

## ⚙️ Funcionalidades

### 🔐 Autenticação

- Login com `email` e `senha` (verificada com `password_verify`)
- Sessão protegida em todas as rotas privadas
- Redirecionamento automático para `/login` se não autenticado
- Logout com destruição de sessão

### 📊 Dashboard

- Total de produtos em stock
- Total de categorias
- Produtos com stock abaixo do mínimo (alerta)
- Total de movimentos do mês corrente
- Tabela dos 5 produtos com stock mais baixo
- Tabela dos 5 últimos movimentos registados

### 📦 Gestão de produtos

- Listar com pesquisa por nome e filtro por categoria
- Criar, editar e apagar produtos
- Definir quantidade mínima para alerta de stock
- Indicador visual de stock baixo na listagem

### 🗂️ Gestão de categorias

- Listar, criar, editar e apagar categorias
- Indicação do número de produtos por categoria

### 🔄 Gestão de movimentos

- Registar entradas e saídas de stock
- Actualização automática da quantidade do produto
- Histórico com filtro por tipo e categoria
- Movimentos não são editáveis — apenas registados

### 👥 Gestão de utilizadores

- Criar e gerir contas de acesso ao sistema
- Definir perfil (`administrador`, `operador`, `visualizador`)
- Activar e desactivar utilizadores
- Alteração de senha em página dedicada
- O utilizador logado não pode apagar a própria conta

---

## 🏗️ Plano de laboratório

| Sessão | O que se constrói                                                  | Duração |
| ------ | ------------------------------------------------------------------ | ------- |
| Lab 1  | Estrutura de pastas, `.htaccess`, Router, Front Controller         | 60 min  |
| Lab 2  | Config BD, Auth (login / logout / sessão), middleware de protecção | 60 min  |
| Lab 3  | CategoriaModel + CategoriaController + Views CRUD                  | 60 min  |
| Lab 4  | ProdutoModel + ProdutoController + Views CRUD + alerta de stock    | 90 min  |
| Lab 5  | MovimentoModel + MovimentoController + actualização de stock       | 60 min  |
| Lab 6  | UtilizadorModel + UtilizadorController + Views CRUD + senha        | 60 min  |
| Lab 7  | Dashboard — queries de resumo + Views com métricas                 | 60 min  |
| Lab 8  | Revisão, testes manuais, correcção de bugs em conjunto             | 60 min  |

---

## 📌 Regras do projecto

- ✔️ PHP puro, sem frameworks
- ✔️ Arquitectura **MVC** com Front Controller e Router
- ✔️ Base de dados **MySQL** com PDO e prepared statements
- ✔️ Sessões PHP para autenticação
- ✔️ Senhas armazenadas com **bcrypt** (`password_hash` / `password_verify`)
- ✔️ Regras de negócio encapsuladas nos **Models**
- ✔️ Views sem lógica de negócio nem acesso directo à BD
- ✔️ Validação de dados nos Controllers

---

## 🚀 Como executar

1. Clonar o repositório:

```bash
git clone https://github.com/seu-utilizador/inventario-mvc.git
```

2. Criar a base de dados MySQL com o nome `bd_inventario` e importar o script SQL do projecto.

3. Configurar as credenciais da base de dados em `config/database.php`:

```php
define('DB_HOST', 'localhost');
define('DB_NAME', 'bd_inventario');
define('DB_USER', 'root');
define('DB_PASS', '');
```

4. Colocar o projecto numa pasta servida pelo PHP (ex: `htdocs` no XAMPP).

5. Aceder no browser:

```
http://localhost/inventario/public/
```

---

## 👨‍💻 Tecnologias utilizadas

- PHP 8.x
- MySQL
- HTML + CSS
- PDO (PHP Data Objects)
- Sessões PHP

---

## 👤 Autor

**Capacita - CFTI**
[capacitacfti.apedrodevelopers.ao](https://capacitacfti.apedrodevelopers.ao)
