# API-Com-JWT

API em ASP.NET Core para gerenciamento de tarefas, com cadastro de usuários e estrutura de autenticação JWT.

O projeto está em desenvolvimento: a base da API, os modelos e os serviços já existem, e a geração do token JWT ainda está sendo finalizada (veja [Estado atual](#estado-atual)).

## Tecnologias

- .NET 10 / ASP.NET Core
- Entity Framework Core + SQLite
- OpenAPI + Scalar (documentação da API em desenvolvimento)
- Serilog (logs em console e em arquivo)

## Funcionalidades

- Cadastro de usuário (`POST /api/Usuario/novo-usuario`)
- Exclusão da própria conta (`DELETE /api/Usuario/me`)
- Modelo de tarefas, com título, descrição, data de vencimento e status de conclusão
- Validação de login por e-mail e senha (`LoginDTO`)
- Logs com Serilog, mantidos por 14 dias em `Logs/`

## Estrutura do projeto

```
.
├── Controller/
│   ├── UsuarioController.cs    # Cadastro e exclusão de usuário
│   └── TerafaController.cs     # Controller de tarefas (sem endpoints ainda)
├── Service/
│   ├── AuthService.cs          # Validação de login
│   ├── UsuarioService.cs
│   └── TarefaService.cs
├── Interface/
│   ├── IAuthService.cs
│   ├── IUsuarioService.cs
│   └── ITarefaService.cs
├── Models/
│   ├── Usuario.cs              # Id, Nome, Email, Senha, Tarefas
│   └── Tarefa.cs               # Id, Titulo, Descricao, Concluida, DataVencimento, UsuarioId
├── DTOs/
│   └── LoginDTO.cs              # Email e Senha
├── Data/
│   └── AppDbContext.cs         # DbSets Usuario e Tarefa, com validações de tamanho
├── Migrations/
├── Program.cs
├── appsettings.json
└── ApiJwt.csproj
```

## Banco de dados

SQLite, com Entity Framework Core.

A connection string está em `appsettings.json`:

```json
"ConnectionStrings": {
  "DefaultConnection": "Data Source=TaskManager.db"
}
```

O banco é criado a partir das migrations do projeto.

## Como rodar

Pré-requisito: [.NET 10 SDK](https://dotnet.microsoft.com/download).

```bash
dotnet restore
dotnet run
```

Em ambiente de desenvolvimento, a documentação da API fica disponível em:

- Scalar: `/scalar`
- OpenAPI: `/openapi`

## Endpoints

| Método | Rota | Descrição |
| ------ | ---- | --------- |
| POST | `/api/Usuario/novo-usuario` | Cria um usuário com e-mail, senha e nome |
| DELETE | `/api/Usuario/me` | Exclui o usuário autenticado |

Os dois endpoints de usuário estão marcados com `[Authorize]`.

Exemplo de criação de usuário:

```http
POST /api/Usuario/novo-usuario?email=exemplo@email.com&senha=123456&nome=Carlos
```

## Estado atual

- ✅ Modelos `Usuario` e `Tarefa` e `AppDbContext` com validações
- ✅ Serviços e interfaces para usuário, tarefas e autenticação
- ✅ `UsuarioController` com criação e exclusão de usuário
- ⏳ `TerafaController` ainda não tem endpoints
- ⏳ `AuthService.ValidarLoginAsync` valida e-mail e senha, mas a geração do token JWT ainda é um placeholder
- ⏳ A autenticação JWT ainda precisa ser configurada no `Program.cs` (registro dos controllers, autenticação e autorização)

## Próximos passos

1. Gerar o token JWT de verdade no `AuthService`
2. Configurar autenticação/autorização e `MapControllers()` no `Program.cs`
3. Implementar os endpoints de tarefas no `TerafaController`
4. Adicionar testes

## Autor

Geraldo Carlos Montes Silva — [github.com/zerotoonecarlos-a11y](https://github.com/zerotoonecarlos-a11y)
