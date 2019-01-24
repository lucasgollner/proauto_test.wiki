Aplicação de teste para empresa PROAUTO. (PHP / Laravel)

**Requisitos:**
- Criar sistema de autenticação
- Autenticação deve utilizar como fatores o CPF e PLACA DO CARRO do usuário
- Deve haver uma tela de visualização das informações do usuário:
 + Nome completo
 + Placa do carro
 + CPF
 + Endereço
- Usuário deve ter acesso apenas a alterar o Endereço

**Readme:**
+ Sistema desenvolvido em:
+ UBUNTU 18.04.1 LTS
+ MYSQL 5.7.24
+ PHP 7.2.10
+ LARAVEL 5.7.24 (Framework)

1) Baixar projeto
2) Instalar COMPOSER
3) Baixar dependências do projeto, comando: composer update
4) Instalar dependências, comando: composer install
5) Criar banco PROAUTO no SGBD
6) Gerar tabelas do banco, comando: php artisan migrate
7) Rodar aplicação, comando: php artisan serve
