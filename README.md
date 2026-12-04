# AgendaPro

Aplicação web para organizar contatos pessoais e profissionais em uma agenda simples, moderna e visual. Cada contato pode ter telefone, e-mail, categoria, observações e foto.

> **Escopo:** o AgendaPro gerencia contatos; não é um calendário de compromissos ou agendamentos.

## Integrantes

- João Gabriel Soares Gomes da Silva — Nº 21
- Geirryson Costa Vieira

## Recursos

- Cadastro e acesso de usuários.
- Agenda de contatos com criação, consulta, edição e exclusão.
- Busca de contatos por nome ou e-mail.
- Categorias de contato: **Pessoal**, **Trabalho** e **Outros**.
- Foto e observações opcionais para cada contato.
- Painel com resumo dos contatos por categoria.
- Área administrativa para acompanhar usuários e ativar ou desativar contas.
- Edição de perfil, alteração de senha e recuperação de senha.

## Tecnologias

- PHP 8.3 ou superior.
- Laravel 13.
- MySQL 8 ou superior.
- Composer.
- Node.js e npm.
- Blade, Vite e Tailwind CSS.

## Requisitos

Antes de começar, instale:

- [PHP](https://www.php.net/) 8.3 ou superior, com as extensões exigidas pelo Laravel e pelo driver MySQL (`pdo_mysql`).
- [Composer](https://getcomposer.org/).
- [Node.js](https://nodejs.org/) e npm.
- MySQL 8 ou superior.
- Git.

## Instalação passo a passo

### 1. Clone o repositório

```bash
git clone https://github.com/joaogb2299-oss/agenda-pro.git
```

### 2. Acesse a pasta do projeto

```bash
cd agenda-pro
```

### 3. Instale as dependências do PHP

```bash
composer install
```

### 4. Configure o ambiente

Copie o arquivo de exemplo:

```bash
cp .env.example .env
```

Gere a chave da aplicação:

```bash
php artisan key:generate
```

### 5. Configure o banco de dados MySQL

Crie um banco de dados chamado `agenda-pro` no MySQL ou pelo phpMyAdmin.

Depois, abra o arquivo `.env`:

```bash
nano .env
```

Configure as seguintes variáveis:

```dotenv
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=agenda-pro
DB_USERNAME=SEU_USUARIO
DB_PASSWORD=SUA_SENHA
```

Substitua `SEU_USUARIO` e `SUA_SENHA` pelas credenciais do MySQL configuradas no computador.

Salve o arquivo e limpe o cache de configuração:

```bash
php artisan config:clear
```

**Importante:** o arquivo `.env` contém informações privadas e não deve ser enviado ao GitHub. O arquivo `.env.example` deve conter apenas valores de exemplo, sem senhas reais.

### 6. Execute as migrations

```bash
php artisan migrate
```

Esse comando cria as tabelas necessárias para o funcionamento da aplicação no banco MySQL.

### 7. Instale as dependências do frontend

```bash
npm install
```

Compile os arquivos:

```bash
npm run build
```

### 8. Crie o link para as fotos

```bash
php artisan storage:link
```

### 9. Crie o usuário administrador de demonstração

```bash
php artisan db:seed
```

O seeder cria ou atualiza esta conta:

| E-mail | Senha |
|---|---|
| `admin@admin.com` | `admin123` |

**Importante:** essas credenciais são somente para desenvolvimento local. Altere a senha antes de disponibilizar a aplicação. Executar o seeder novamente redefine a senha para o valor configurado em `database/seeders/AdminSeeder.php`.

### 10. Inicie a aplicação

```bash
php artisan serve
```

Acesse no navegador:

```text
http://127.0.0.1:8000
```

## Primeiro acesso

1. Entre com a conta de demonstração de administrador.
2. No painel, acesse **Gestão de Usuários** para ativar ou desativar contas.
3. Crie uma conta pela tela de cadastro para testar o fluxo de usuário.
4. Contas recém-cadastradas ficam inativas até serem ativadas por um administrador.
5. Depois da ativação, entre com a conta do usuário e adicione contatos à agenda.

Para cada contato, o nome, o telefone e a categoria são obrigatórios. E-mail, observações e foto são opcionais. As fotos podem ter até 2 MB.

## Comandos úteis

Executar os testes automatizados:

```bash
php artisan test
```

Compilar os arquivos do frontend:

```bash
npm run build
```

Executar migrations pendentes:

```bash
php artisan migrate
```

Limpar o cache de configuração:

```bash
php artisan config:clear
```

Limpar os caches da aplicação:

```bash
php artisan optimize:clear
```

## Estrutura do projeto

```text
app/
  Http/
    Controllers/
    Middleware/
  Models/
database/
  migrations/
  seeders/
resources/
  views/
  css/
  js/
routes/
  web.php
  auth.php
tests/
```

## Configuração adicional

As configurações de ambiente ficam no arquivo `.env`, que não deve ser enviado ao GitHub.

O AgendaPro utiliza MySQL como banco de dados. Para utilizar outro banco ou configurar um serviço de e-mail, ajuste as variáveis correspondentes no `.env` e consulte a documentação oficial do Laravel.

## Contribuições

Contribuições são bem-vindas. Abra uma *issue* para relatar problemas ou sugerir melhorias. Para contribuir com código, envie um *pull request* descrevendo as alterações.
