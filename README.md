<div align="center">

# Vote System

> Sistema de eleição online para CIPA com painel administrativo completo.

![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=flat-square&logo=bootstrap&logoColor=white)

</div>

---

## Sobre o Projeto

Sistema web de votação desenvolvido em **PHP + MySQL** para gerenciar eleições de **CIPA** (Comissão Interna de Prevenção de Acidentes). Conta com painel administrativo para gerenciar candidatos, cédulas e configurações, e interface pública para os votantes.

---

## Funcionalidades

- Cadastro e gerenciamento de candidatos (foto, dados)
- Criação e controle de cédulas (ballot)
- Configuração de parâmetros da eleição
- Interface de votação para usuários
- Painel administrativo completo

---

## Estrutura

```
votesystem/
├── admin/
│   ├── home.php
│   ├── candidates.php        # Listagem de candidatos
│   ├── candidates_add.php    # Cadastrar candidato
│   ├── candidates_edit.php   # Editar candidato
│   ├── candidates_delete.php
│   ├── candidates_photo.php  # Upload de foto
│   ├── ballot.php            # Gerenciar cédulas
│   ├── config.ini
│   ├── config_save.php
│   └── includes/
│       ├── conn.php          # Conexão com banco
│       ├── header.php
│       ├── footer.php
│       └── menubar.php
├── db/
│   └── votesystem.sql        # Script do banco de dados
└── bower_components/         # Dependências front-end
```

---

## Como Instalar

### Requisitos

- PHP 7+
- MySQL / MariaDB
- Servidor web (Apache/Nginx) ou XAMPP/WAMP

### Passo a passo

```bash
# 1. Clone o repositório na pasta do seu servidor web
git clone https://github.com/LucaScripts/votesystem.git

# 2. Importe o banco de dados
mysql -u root -p < db/votesystem.sql

# 3. Configure a conexão em admin/includes/conn.php
#    Defina host, usuário, senha e nome do banco

# 4. Acesse no navegador
http://localhost/votesystem/admin/
```

---

## Tecnologias

- **PHP** — lógica de back-end e controle de sessão
- **MySQL** — banco de dados relacional
- **Bootstrap** — interface responsiva
- **Bower** — gerenciamento de dependências front-end

---

<div align="center">

*Feito por [LucaScripts](https://github.com/LucaScripts)*

</div>
