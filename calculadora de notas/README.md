# API da calculadora de notas

Veja [instalação e funcionamento](../README.md) no README principal.

| Método | Caminho | Uso |
| --- | --- | --- |
| POST | `/backend/api/cadastro.php` | Criar usuário |
| POST | `/backend/api/login.php` | Entrar |
| POST | `/backend/api/logout.php` | Sair |
| GET | `/backend/api/sessao.php` | Consultar a sessão |
| GET | `/backend/api/alunos.php` | Listar alunos permitidos ao usuário |
| POST | `/backend/api/alunos.php` | Cadastrar aluno e três notas |

As requisições autenticadas precisam do cookie de sessão. O POST de alunos recebe `nome`, `nota1`, `nota2` e `nota3`.

O cadastro permite escolher o perfil administrativo. Antes de disponibilizar a aplicação a outras pessoas, restrinja essa escolha, implemente proteção CSRF e limite tentativas de login.
