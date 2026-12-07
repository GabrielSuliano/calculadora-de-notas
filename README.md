# Calculadora de notas

Projeto acadêmico para cadastrar alunos e calcular a média de três notas. Cada usuário consulta seus próprios alunos; o perfil administrativo consegue consultar todos.

Foi desenvolvido em PHP e MySQL, com sessão de login e uma API para cadastro e consulta de alunos. Média a partir de 7 indica aprovação; de 5 a menos de 7, recuperação; abaixo de 5, reprovação.

## Executar no XAMPP

1. Copie a pasta `calculadora de notas` para `C:\xampp\htdocs\calculadora-notas`.
2. Inicie Apache e MySQL.
3. Configure `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER` e `DB_PASS` no ambiente do PHP, usando [.env.example](.env.example) como referência. O banco padrão é `calculadora_notas`.
4. Importe `calculadora de notas/backend/database.sql` em uma instância local.
5. Abra `http://localhost/calculadora-notas/login.php`.

As variáveis são lidas com `getenv`; o projeto não carrega `.env` automaticamente. Requer PHP 8 ou superior, PDO MySQL e mbstring.

## Código

A interface fica em `calculadora de notas/` e os endpoints em `backend/api/`, dentro dessa pasta. O cadastro de aluno recebe `nome`, `nota1`, `nota2` e `nota3`.

[Lista de endpoints](<calculadora de notas/README.md>).

## Cadastro de administradores

O cadastro atual permite escolher o perfil de administrador. Essa regra precisa ser restringida antes de disponibilizar a aplicação a outras pessoas. Os endpoints também precisam de proteção CSRF e limite de tentativas de login.
