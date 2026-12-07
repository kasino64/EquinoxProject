# Melhorias — triagem

- **Data da revisão:** 2026-12-07
- **Escopo:** revisão do repositório inteiro, apenas leitura (nada foi alterado). Migração de versão do .NET ficou fora; é outra tarefa.
- **Padrões do projeto** (fonte: `README.md:32-58`): DDD, CQRS, Event Sourcing, Unit of Work, ASP.NET Identity, NetDevPack. Itens marcados com um padrão são corrigidos *dentro* dele, sem trocar o padrão.

## Resumo

| # | Item | Risco | Ganho | Status |
|---|---|---|---|---|
| 1 | `CustomerHistory` estático compartilhado entre requisições | Baixo | Alto | ✅ Aplicada |
| 2 | XSS no modal de histórico | Baixo | Alto | ✅ Aplicada |
| 3 | Código morto do scaffold e `*.db` fora do `.gitignore` | Baixo | Médio | ✅ Aplicada |
| 4 | API em Dev: provider SQLite com connection string de SQL Server | Baixo/Médio | Alto | ⏸️ Adiada (depois da migração) |
| 5 | Update de Id inexistente dá 500; GET por id devolve 200 com `null` | Baixo/Médio | Médio | ⏸️ Adiada (depois da migração) |
| 6 | Testes unitários de handler, validação e normalizer | Nenhum em produção | Alto | ⏸️ Adiada (depois da migração) |
| 7 | Segredo JWT commitado, CORS aberto, Swagger exposto, sem exception handler | Médio | Alto | ⏸️ Adiada sem prazo |
| 8 | Sync-over-async no `JwtBuilder` e no seed | Médio | Médio | ⏸️ Adiada sem prazo |
| 9 | Application → Infra.Data e Infra.Data → Identity | Médio | Médio | ⏸️ Adiada sem prazo |
| 10 | Índice único de e-mail | Médio/Alto | Médio | ❌ Recusada |
| 11 | Migrations só de SQLite com SQL Server fora de Dev | Alto | Alto | ❌ Recusada |
| 12 | Evento gravado no event store antes do commit | Alto | Alto | ❌ Recusada |

## ✅ Aceitas

### 1. `CustomerHistory` estático compartilhado entre requisições
- **Onde:** `src/Equinox.Application/EventSourcedNormalizers/CustomerHistory.cs:11,15,76`
- **Problema:** `HistoryData` é `static` e mutável. Duas requisições de histórico ao mesmo tempo misturam os eventos de clientes diferentes ou dão erro de "Collection was modified".
- **O que fazer:** usar uma lista local e passar ela para o `CustomerHistoryDeserializer`.
- **Risco:** baixo. **Ganho:** alto (acaba com o vazamento de dados entre requisições).
- **Padrão:** —
- **Aplicada em 2026-12-07:** `HistoryData` estático removido; o deserializer devolve uma lista local. Build ok, 7/7 testes.

### 2. XSS no modal de histórico
- **Onde:** `src/Equinox.UI.Web/Views/Customer/Index.cshtml:121-128`
- **Problema:** `name`, `email` e `who` entram na tela via `.html()` sem escape. Um nome como `<img onerror=…>` executa para qualquer pessoa, porque o endpoint de histórico é `AllowAnonymous`.
- **O que fazer:** montar as células com `.text()` ou `document.createElement`, ou escapar os valores antes.
- **Risco:** baixo. **Ganho:** alto (segurança).
- **Padrão:** —
- **Aplicada em 2026-12-07:** células montadas com `$("<td>").text(...)` em vez de concatenar HTML. Build ok, 7/7 testes, sintaxe do script conferida com `node --check`.

### 3. Código morto do scaffold e `*.db` fora do `.gitignore`
- **Onde:** `src/Equinox.UI.Web/Data/ApplicationDbContext.cs`, `src/Equinox.UI.Web/Data/Migrations/*`, `src/Equinox.UI.Web/Areas/Identity/IdentityHostingStartup.cs`, `src/Equinox.UI.Web/ScaffoldingReadMe.txt`, `src/Equinox.Infra.Data/appsettings.json`, `.gitignore`
- **Problema:** código morto que sobrou do scaffold. O `EquinoxProject.db` aparece como não versionado porque nenhuma regra do `.gitignore` pega ele.
- **O que fazer:** apagar esses arquivos e adicionar `*.db` ao `.gitignore`.
- **Risco:** baixo. **Ganho:** médio (menos confusão no onboarding).
- **Padrão:** —
- **Aplicada em 2026-12-07:** os 7 arquivos listados foram apagados; `.gitignore` ganhou `*.db`, `*.db-shm` e `*.db-wal` (os dois últimos são os arquivos de WAL do SQLite, que também apareciam como não versionados). Build ok, 7/7 testes.

## ⏸️ Adiadas — depois da migração do .NET

### 4. API em Dev: provider SQLite com connection string de SQL Server
- **Onde:** `src/Equinox.Infra.CrossCutting.Identity/Configuration/AspNetIdentityConfig.cs:42-46`, `src/Equinox.Services.Api/Configurations/DatabaseConfig.cs:12-16`
- **Problema:** na API em Development, o Identity usa `UseSqlite`, mas a connection string é de SQL Server (`Server=(localdb)...`). Login e registro devem quebrar. Os outros contextos da API usam sempre SQL Server, então o mesmo processo usa dois providers.
- **O que fazer:** centralizar a escolha do provider num único método, usado por todos os contextos e pelos dois hosts.
- **Risco:** baixo/médio. **Ganho:** alto (a API passa a rodar em Dev).
- **Padrão:** Identity

### 5. Update de Id inexistente dá 500; GET por id devolve 200 com `null`
- **Onde:** `src/Equinox.Domain/Commands/CustomerCommandHandler.cs:43-57`, `src/Equinox.Services.Api/Controllers/CustomerController.cs:29-32`
- **Problema:** um update com Id inexistente dá `DbUpdateConcurrencyException`, que vira 500. O `GET /customer/{id}` devolve 200 com `null` em vez de 404.
- **O que fazer:** no handler, checar se o cliente existe com uma consulta `AsNoTracking` (com `FindAsync` o EF reclama de entidade já rastreada). Na API, retornar `NotFound()`.
- **Risco:** baixo/médio. **Ganho:** médio.
- **Padrão:** CQRS (a regra fica no handler)

### 6. Testes unitários de handler, validação e normalizer
- **Onde:** `tests/` (só existe `Equinox.Tests.Architecture`)
- **Problema:** não existe nenhum teste de handler, validação ou normalizer. Mudanças maiores seriam feitas sem rede de segurança.
- **O que fazer:** criar `Equinox.Tests.Unit` com xUnit e mocks do repositório e do mediator, cobrindo `CustomerCommandHandler`, as validações e `CustomerHistory`.
- **Risco:** nenhum em produção (o custo é esforço). **Ganho:** alto.
- **Padrão:** —

## ⏸️ Adiadas sem prazo

### 7. Segredo JWT commitado, CORS aberto, Swagger exposto, sem exception handler
- **Onde:** `src/Equinox.Services.Api/appsettings.Staging.json:15` (e Development/Testing), `src/Equinox.Services.Api/Program.cs:18-23,30`
- **Problema:** o segredo JWT está commitado e é o mesmo em três ambientes. O CORS libera qualquer origem, o Swagger fica exposto em todo ambiente e a API não tem exception handler nem ProblemDetails.
- **O que fazer:** mover o segredo para user-secrets ou variável de ambiente e falhar na inicialização se ele faltar. Usar uma política de CORS nomeada por ambiente, Swagger só fora de produção e `UseExceptionHandler` com ProblemDetails.
- **Risco:** médio (o deploy precisa receber a config). **Ganho:** alto (segurança).
- **Padrão:** Identity/JWT

### 8. Sync-over-async no `JwtBuilder` e no seed
- **Onde:** `src/Equinox.Infra.CrossCutting.Identity/API/JwtBuilder.cs:38,61,69`, `src/Equinox.UI.Web/Configurations/DatabaseConfig.cs:39`
- **Problema:** código assíncrono bloqueado de forma síncrona (`.Result` e `.Wait()`) dentro de requisições. Sob carga, isso esgota o pool de threads.
- **O que fazer:** tornar o `JwtBuilder` assíncrono (`WithEmailAsync` e afins) e usar `await` no seed.
- **Risco:** médio (a API do builder muda e o `AccountController` precisa ser ajustado). **Ganho:** médio.
- **Padrão:** Identity

### 9. Application → Infra.Data e Infra.Data → Identity
- **Onde:** `src/Equinox.Application/Services/CustomerAppService.cs:10`, `src/Equinox.Infra.Data/EventSourcing/SqlEventStore.cs:2`, arquivos `.csproj`
- **Problema:** desvio das próprias camadas do projeto: Application depende de Infra.Data (`IEventStoreRepository`), e Infra.Data depende de Identity (`IAspNetUser`). Os testes de arquitetura não pegam isso.
- **O que fazer:** mover as duas interfaces para `Domain.Core`, tirar as referências de projeto e adicionar regras ao NetArchTest.
- **Risco:** médio. **Ganho:** médio (o padrão passa a ser garantido por teste).
- **Padrão:** DDD/camadas

## ❌ Recusadas

Motivo da recusa não registrado na triagem.

### 10. Índice único de e-mail
- **Onde:** `src/Equinox.Infra.Data/Mappings/CustomerMap.cs:19-22`
- **Problema:** a unicidade do e-mail só é checada no handler, com um "consulta depois grava" sujeito a corrida. Duas requisições simultâneas criam duplicados.
- **O que fazer:** criar `HasIndex(c => c.Email).IsUnique()` com migration e tratar `DbUpdateException` como erro de validação.
- **Risco:** médio/alto (migration; quebra se já houver duplicados). **Ganho:** médio.
- **Padrão:** CQRS

### 11. Migrations só de SQLite com SQL Server fora de Dev
- **Onde:** `src/Equinox.Infra.Data/Migrations/*_SQLite.cs`, `src/Equinox.UI.Web/Configurations/DbMigrationHelpers.cs:30`
- **Problema:** só existem migrations para SQLite, mas fora de Dev o banco é SQL Server. No ambiente "Docker", `MigrateAsync` aplica migrations de SQLite (Guid como `TEXT`) no SQL Server. As pastas `EventStoreSQL` e `EventStoreSql` só diferem na caixa.
- **O que fazer:** escolher um único provider, ou separar as migrations por provider em assemblies distintos. Unificar a pasta.
- **Risco:** alto (mexe no schema e no deploy). **Ganho:** alto.
- **Padrão:** —

### 12. Evento gravado no event store antes do commit
- **Onde:** `src/Equinox.Infra.CrossCutting.Bus/InMemoryBus.cs:18`, `src/Equinox.Infra.Data/Context/EquinoxContext.cs:49-53,74-79`, `src/Equinox.Infra.Data/Repository/EventSourcing/EventStoreSQLRepository.cs:28`
- **Problema:** o evento é gravado no event store (contexto separado, `SaveChanges` síncrono) antes do commit do negócio. Se o commit falhar, o histórico registra uma mudança que não aconteceu. Além disso, `Task.WhenAll` dispara os eventos em paralelo sobre um DbContext que é scoped.
- **O que fazer:** gravar os eventos na mesma transação (outbox ou transação compartilhada) ou depois do commit, usar `SaveChangesAsync` e publicar os eventos em sequência.
- **Risco:** alto. **Ganho:** alto.
- **Padrão:** CQRS + Event Sourcing

## Fora da triagem

- **Versão de .NET:** os Dockerfiles usam imagens `6.0` (`src/Equinox.Services.Api/Dockerfile:3,8` e `src/Equinox.UI.Web/Dockerfile:3,8`) com o projeto em `net9.0`, então `docker build` deve falhar. Fica para a tarefa de migração.
- **Menores, não triados:**
  - `GetUserEmail` lê o claim `sub` antes do e-mail (`src/Equinox.Infra.CrossCutting.Identity/Extensions/ClaimsPrincipalExtensions.cs:29,55`). Hoje funciona por acaso, porque o JwtBearer renomeia o claim `sub`.
  - O nome aceita até 150 caracteres no validator (`src/Equinox.Domain/Commands/Validations/CustomerValidation.cs:12`), mas a coluna é `varchar(100)`.
  - `GetAll` não tem paginação (`src/Equinox.Infra.Data/Repository/CustomerRepository.cs:32`).
