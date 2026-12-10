# AgendaPro

Aplicação web desenvolvida para organizar e gerenciar contatos pessoais e profissionais de forma simples, moderna e intuitiva. Cada contato pode conter telefone, e-mail, categoria, observações e foto.

> **Escopo:** o AgendaPro é um sistema de gerenciamento de contatos, não um calendário de compromissos ou agendamentos.

## 1. Sobre o Projeto

O AgendaPro tem como objetivo facilitar o cadastro, a organização e o gerenciamento de contatos pessoais e profissionais.

### Funcionalidades

- Cadastro e autenticação de usuários.
- Cadastro, visualização, edição e exclusão de contatos.
- Busca de contatos por nome ou e-mail.
- Organização de contatos por categorias: **Pessoal**, **Trabalho** e **Outros**.
- Adição opcional de fotos e observações aos contatos.
- Painel com resumo dos contatos por categoria.
- Área administrativa para visualizar usuários e ativar ou desativar contas.
- Edição de perfil.
- Alteração e recuperação de senha.

## 2. Integrantes

- **João Gabriel Soares Gomes da Silva** — Nº 21.
- **Geirryson Costa Vieira**.

## 3. Tecnologias Utilizadas

As seguintes tecnologias foram utilizadas no desenvolvimento do AgendaPro:

- **PHP 8.3 ou superior:** linguagem de programação.
- **Laravel 13:** framework para desenvolvimento da aplicação.
- **MySQL 8 ou superior:** sistema de gerenciamento de banco de dados.
- **Composer:** gerenciamento de dependências do PHP.
- **Node.js e npm:** gerenciamento de dependências e ferramentas do frontend.
- **Blade:** mecanismo de templates do Laravel.
- **Vite:** ferramenta de compilação dos arquivos do frontend.
- **Tailwind CSS:** framework para estilização da interface.

## 4. Pré-requisitos

Antes de instalar e executar o projeto, é necessário ter os seguintes programas instalados:

- [PHP](https://www.php.net/) 8.3 ou superior, com as extensões necessárias para o Laravel e o driver MySQL (`pdo_mysql`).
- [Composer](https://getcomposer.org/).
- [Node.js](https://nodejs.org/) e npm.
- MySQL 8 ou superior.
- [Git](https://git-scm.com/).
- Um navegador de internet atualizado.

Também é necessário ter acesso a um servidor MySQL em execução.

## 5. Como Rodar o Projeto

Siga os passos abaixo para instalar e executar o AgendaPro em sua máquina.

### 5.1. Clonar o repositório

Abra o terminal e execute:

```bash
git clone https://github.com/joaogb2299-oss/agenda-pro.git
```

### 5.2. Acessar a pasta do projeto

```bash
cd agenda-pro
```

### 5.3. Instalar as dependências do PHP

```bash
composer install
```

### 5.4. Configurar o ambiente

Copie o arquivo de configuração de exemplo:

```bash
cp .env.example .env
```

Gere a chave da aplicação:

```bash
php artisan key:generate
```

### 5.5. Configurar o banco de dados

Crie um banco de dados chamado `agenda-pro` no MySQL ou utilizando o phpMyAdmin.

Em seguida, abra o arquivo `.env`:

```bash
nano .env
```

Localize as configurações do banco de dados e ajuste conforme as credenciais do seu ambiente:

```dotenv
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=agenda-pro
DB_USERNAME=SEU_USUARIO
DB_PASSWORD=SUA_SENHA
```

Substitua `SEU_USUARIO` e `SUA_SENHA` pelas credenciais utilizadas no seu MySQL.

Depois, execute:

```bash
php artisan config:clear
```

> **Importante:** o arquivo `.env` contém configurações privadas e não deve ser enviado ao GitHub. Utilize o `.env.example` como modelo.

### 5.6. Criar as tabelas do banco de dados

Execute as migrations:

```bash
php artisan migrate
```

Esse comando cria as tabelas necessárias para o funcionamento da aplicação.

### 5.7. Instalar as dependências do frontend

```bash
npm install
```

Compile os arquivos do frontend:

```bash
npm run build
```

### 5.8. Configurar o armazenamento de fotos

Execute o comando:

```bash
php artisan storage:link
```

Esse comando cria o link simbólico necessário para disponibilizar os arquivos armazenados publicamente.

### 5.9. Criar o usuário administrador

Execute o seeder:

```bash
php artisan db:seed
```

O sistema disponibiliza uma conta de administrador para demonstração:

| Campo | Credencial |
|---|---|
| E-mail | admin@admin.com |
| Senha | admin123 |

> **Atenção:** essas credenciais são destinadas exclusivamente ao ambiente de desenvolvimento e demonstração. Altere a senha antes de disponibilizar a aplicação em produção. A execução do seeder novamente redefine a senha conforme a configuração existente em `database/seeders/AdminSeeder.php`.

### 5.10. Iniciar a aplicação

Execute:

```bash
php artisan serve
```

Após iniciar o servidor, acesse a aplicação pelo navegador:

**Endereço:** http://127.0.0.1:8000

## 6. Primeiro Acesso

Após iniciar a aplicação:

1. Acesse o sistema pelo navegador.
2. Entre utilizando a conta de administrador de demonstração.
3. Acesse a área **Gestão de Usuários** para visualizar, ativar ou desativar contas.
4. Cadastre um novo usuário pela tela de cadastro.
5. Ative a conta cadastrada utilizando o administrador.
6. Entre com a conta do usuário e comece a cadastrar contatos.

**Observações sobre os contatos:**

- Nome, telefone e categoria são obrigatórios.
- E-mail, observações e foto são opcionais.
- As fotos podem ter até 2 MB.

## 7. Comandos Úteis

Executar os testes automatizados:

```bash
php artisan test
```

Executar migrations pendentes:

```bash
php artisan migrate
```

Compilar os arquivos do frontend:

```bash
npm run build
```

Limpar o cache de configuração:

```bash
php artisan config:clear
```

Limpar os caches da aplicação:

```bash
php artisan optimize:clear
```

## 8. Estrutura do Projeto

A estrutura principal do AgendaPro está organizada da seguinte maneira:

```text
agenda-pro/
├── app/
│   ├── Http/
│   │   ├── Controllers/
│   │   └── Middleware/
│   └── Models/
├── database/
│   ├── migrations/
│   └── seeders/
├── resources/
│   ├── views/
│   ├── css/
│   └── js/
├── routes/
│   ├── web.php
│   └── auth.php
├── tests/
├── public/
├── storage/
├── composer.json
├── package.json
├── artisan
└── README.md
```

## 9. Configurações Adicionais

As configurações de ambiente da aplicação são armazenadas no arquivo `.env`.

O AgendaPro utiliza MySQL como banco de dados principal. Caso seja necessário alterar as configurações do banco de dados ou do serviço de e-mail, modifique as respectivas variáveis no arquivo `.env`.

Para mais informações, consulte a [documentação oficial do Laravel](https://laravel.com/docs).

## 10. Contribuições

Contribuições são bem-vindas!

Caso encontre algum problema ou tenha sugestões de melhorias, abra uma *issue* no repositório. Para contribuir com o código, envie um *pull request* descrevendo as alterações realizadas.

---

**AgendaPro — Organização simples e eficiente dos seus contatos.**
