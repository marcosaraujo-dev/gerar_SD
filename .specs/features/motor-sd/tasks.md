# Motor SD — Tasks

**Design:** `.specs/features/motor-sd/design.md`
**Status:** Approved

---

## Execution Plan

### Phase 1: Foundation — Sequential (G1 Contratos)

```
T01 → T02 → T03 → T04 → T05
```

### Phase 2: Testes — Paralelo OK (G2 — antes de qualquer implementação)

```
T05 completo, então em paralelo:
  ├── T06 [P] — Testes SdFileEngine
  ├── T07 [P] — Testes ValidationEngine
  ├── T08 [P] — Testes Validators individuais
  └── T09 [P] — Testes Value Objects
```

### Phase 3: Implementação Core — Parcialmente paralelo (G3)

```
T06..T09 completos, então:
  ├── T10 [P] — Implementar FormataçãoCampo
  ├── T11 [P] — Implementar Value Objects
  T10+T11 completos, então:
  ├── T12 [P] — Implementar CabecalhoBuilder
  ├── T13 [P] — Implementar TrabalhadorBuilder
  ├── T14 [P] — Implementar TraillerBuilder
  T12..T14 completos, então:
  └── T15 — Implementar SdFileEngine (orquestrador)
  Em paralelo com T12..T14:
  ├── T16 [P] — Implementar CpfValidator
  ├── T17 [P] — Implementar DataValidator + UfValidator
  ├── T18 [P] — Implementar DependenciaCtpsValidator
  ├── T19 [P] — Implementar DependenciaBancariaValidator
  T16..T19 completos, então:
  └── T20 — Implementar ValidationEngine (orquestrador)
```

### Phase 4: Integração e Validação (G4 + G5)

```
T15 + T20 completos, então:
  T21 → T22 → T23
```

---

## Task Breakdown

### T01: Criar estrutura de projetos e solução · G1-Contratos · ⏱️ 1h

**Descrição:** Criar a solução .NET com os projetos necessários. Esta é a tarefa zero — sem ela nenhuma outra pode existir. Inclui configurar NuGet packages e referenciar projetos.

**Onde:** `/GeradorSD.sln`, `/src/GeradorSD.Domain/`, `/src/GeradorSD.Application/`, `/src/GeradorSD.WPF/`, `/tests/GeradorSD.Domain.Tests/`

**Depende de:** Nenhuma

**Build após conclusão:** `dotnet build` deve compilar sem erros

**Packages (Domain.Tests):**
- xunit 2.x
- xunit.runner.visualstudio
- Moq 4.x
- FluentAssertions 6.x

**Feito quando:**
- [ ] Solução criada com todos os projetos
- [ ] Referências entre projetos configuradas (WPF → Application → Domain)
- [ ] xUnit, Moq, FluentAssertions instalados em Domain.Tests
- [ ] CommunityToolkit.Mvvm 8.x instalado em WPF
- [ ] Microsoft.Extensions.DependencyInjection instalado em WPF
- [ ] Serilog + Serilog.Sinks.File instalado em WPF
- [ ] `dotnet build GeradorSD.sln` passa sem erros

**Verify:** `dotnet build GeradorSD.sln` → sem erros, sem warnings críticos

---

### T02: Criar enums e constantes do domínio · G1-Contratos · ⏱️ 30min

**Descrição:** Definir todos os tipos enumerados e constantes usados no domínio. São a base para todos os modelos e validators.

**Onde:** `src/GeradorSD.Domain/Enums/`

**Depende de:** T01

**Build após conclusão:** Compilar sem erros

**Feito quando:**
- [ ] `TipoIdentificador.cs` com valores CNPJ=1, CEI=2, CPF=3
- [ ] `Sexo.cs` com Masculino=1, Feminino=2
- [ ] `CargaHoraria.cs` com H120=120, H180=180, H240=240, H300=300
- [ ] `TipoConta.cs` com Corrente=0, Poupanca=1
- [ ] `TipoValidacao.cs` com Erro e Aviso
- [ ] `dotnet build` passa

**Verify:** `dotnet build src/GeradorSD.Domain/` → 0 erros

---

### T03: Criar modelos de domínio (Empregador e Trabalhador) · G1-Contratos · ⏱️ 2h

**Descrição:** Criar as classes de domínio `Empregador` e `Trabalhador` com todos os campos mapeados do leiaute .SD. São os objetos centrais que transitam por toda a aplicação.

**Onde:** `src/GeradorSD.Domain/Models/Empregador.cs`, `src/GeradorSD.Domain/Models/Trabalhador.cs`

**Depende de:** T02

**Build após conclusão:** Compilar sem erros

**Feito quando:**
- [ ] `Empregador.cs` com `TipoIdentificador`, `Identificador` e `Caepf` global (opcional)
- [ ] `Trabalhador.cs` com TODOS os 35+ campos mapeados conforme `docs/analise-projeto.md`
- [ ] `Trabalhador` tem `Id` (Guid) para referência única na UI
- [ ] `Trabalhador` tem flag `UsarCtpsDigital`
- [ ] Campos opcionais declarados como `nullable` (string?, int?, decimal?, DateTime?)
- [ ] `ArquivoSD.cs` com `byte[] Conteudo`, `int TotalTrabalhadores`, `DateTime GeradoEm`
- [ ] `dotnet build` passa

**Verify:** `dotnet build src/GeradorSD.Domain/` → 0 erros

---

### T04: Criar interfaces ISdFileEngine e IValidationEngine · G1-Contratos · ⏱️ 1h

**Descrição:** Definir os contratos das duas engines principais. As interfaces permitem que os testes (G2) sejam escritos com mocks antes das implementações existirem.

**Onde:** `src/GeradorSD.Domain/Interfaces/`

**Depende de:** T03

**Build após conclusão:** Compilar sem erros

**Feito quando:**
- [ ] `ISdFileEngine.cs` com `GerarCabecalho`, `GerarRegistroTrabalhador`, `GerarTrailler`, `MontarArquivo`
- [ ] `IValidationEngine.cs` com `ValidarTudo`, `ValidarEmpregador`, `ValidarTrabalhador`
- [ ] `ResultadoValidacao.cs` com `Erros`, `Avisos`, `PodeGerarDiretamente`, `PodeGerarComConfirmacao`, `GeracaoBloqueada`
- [ ] `ErroValidacao.cs` record com Campo, Mensagem, Codigo, NomeTrabalhador
- [ ] `AvisoValidacao.cs` record com Campo, Mensagem, Codigo, NomeTrabalhador
- [ ] `dotnet build` passa

**Verify:** `dotnet build src/GeradorSD.Domain/` → 0 erros

---

### T05: Criar IWorkspaceService e IEmpregadorRepository · G1-Contratos · ⏱️ 30min

**Descrição:** Interfaces de persistência que a UI vai usar para salvar/carregar dados do empregador localmente.

**Onde:** `src/GeradorSD.Domain/Interfaces/`

**Depende de:** T03

**Build após conclusão:** Compilar sem erros

**Feito quando:**
- [ ] `IEmpregadorRepository.cs` com `Salvar(Empregador)`, `Carregar(): Empregador?`
- [ ] `dotnet build` passa

**Verify:** `dotnet build src/GeradorSD.Domain/` → 0 erros

---

### T06: Criar testes SdFileEngine (classes de teste) · G2-Testes · ⏱️ 3h [P]

**Descrição:** Escrever os testes unitários para a engine de geração do arquivo .SD. Os testes DEVEM FALHAR agora (red) — isso é esperado. A implementação vem depois (T12-T15).

**Onde:** `tests/GeradorSD.Domain.Tests/Engine/SdFileEngineTests.cs`

**Depende de:** T04

**Build após conclusão:** Compilar (testes podem falhar — correto nesta fase)

**Feito quando:**
- [ ] `CabecalhoTests`: verifica 450 chars, tipo "00", posições do identificador, filler
- [ ] `TrabalhadorTests`: verifica 450 chars, tipo "01", posições de cada campo-chave
  - Nome em posições 3-42 com ljust
  - CPF em posições 245-255
  - Valor salarial em posições 293-302 com conversão de centavos
  - Data em posições 256-263 no formato DDMMAAAA
  - Filler em posições 219-229 com 11 espaços
  - Filler final em posições 405-450 com 46 espaços
- [ ] `TraillerTests`: verifica 450 chars, tipo "99", contador com zfill(5)
- [ ] `ArquivoCompletoTests`: verifica CRLF, UTF-8, estrutura cabeçalho+trabalhadores+trailler
- [ ] `PerformanceTests`: verifica geração de 500 trabalhadores em < 3s
- [ ] `dotnet build tests/` passa
- [ ] `dotnet test` mostra falhas esperadas (não implementado ainda)

**Verify:** `dotnet build tests/GeradorSD.Domain.Tests/` → compila; `dotnet test` → testes failing (correto)

---

### T07: Criar testes ValidationEngine · G2-Testes · ⏱️ 3h [P]

**Descrição:** Escrever testes para o motor de validação cobrindo todos os cenários dos critérios de aceite.

**Onde:** `tests/GeradorSD.Domain.Tests/Validation/ValidationEngineTests.cs`

**Depende de:** T04

**Build após conclusão:** Compilar (testes falham — correto)

**Feito quando:**
- [ ] `ErrosTests`:
  - CPF inválido → `Erros.Count == 1`
  - Data inválida (31/02) → `Erros.Count == 1`
  - Data fim anterior à início → `Erros.Count == 1`
  - Carga horária 100 → `Erros.Count == 1`
  - Campos obrigatórios em branco → múltiplos erros
  - CAEPF ausente com tipo CPF → `Erros.Count == 1`
  - Múltiplos campos inválidos → TODOS os erros acumulados
- [ ] `AvisosTests`:
  - CTPS parcial (só número) → `Avisos.Count == 1`, `Erros.Count == 0`
  - Bancário parcial → `Avisos.Count == 1`, `Erros.Count == 0`
- [ ] `StatusTests`:
  - Só erros → `GeracaoBloqueada == true`
  - Só avisos → `PodeGerarComConfirmacao == true`
  - Sem problemas → `PodeGerarDiretamente == true`
- [ ] `dotnet build` + `dotnet test` → falhas esperadas

**Verify:** `dotnet build tests/` → compila sem erro de compilação

---

### T08: Criar testes dos Validators individuais · G2-Testes · ⏱️ 2h [P]

**Descrição:** Testes unitários para cada validator individual (CPF, datas, UF, dependências).

**Onde:** `tests/GeradorSD.Domain.Tests/Validation/Validators/`

**Depende de:** T04

**Feito quando:**
- [ ] `CpfValidatorTests`: CPF válido, inválido, dígitos iguais, < 11 chars, com formatação
- [ ] `DataValidatorTests`: data válida, 31/02, formato errado, nascimento futuro
- [ ] `UfValidatorTests`: UF válida, inválida, null/vazio
- [ ] `DependenciaCtpsValidatorTests`: nenhum campo, só número, só série, todos preenchidos
- [ ] `DependenciaBancariaValidatorTests`: nenhum campo, só banco, todos preenchidos
- [ ] `CtpsDigitalCalculatorTests`: CPF → número CTPS e série CTPS corretos
- [ ] `dotnet build tests/` → compila

**Verify:** `dotnet build tests/GeradorSD.Domain.Tests/` → 0 erros de compilação

---

### T09: Criar testes Value Objects · G2-Testes · ⏱️ 1h30 [P]

**Descrição:** Testes para os value objects de formatação posicional.

**Onde:** `tests/GeradorSD.Domain.Tests/ValueObjects/`

**Depende de:** T04

**Feito quando:**
- [ ] `FormataçãoCampoTests`: zfill(5) com "123" → "00123", ljust(40) com "ABC" → "ABC" + 37 espaços
- [ ] `ValorMonetarioTests`: 2500.80 → "0000250080", 0 → "0000000000", negativo → exception
- [ ] `DataBqpTests`: 15/03/1990 → "15031990"
- [ ] `dotnet build tests/` → compila

**Verify:** `dotnet build tests/GeradorSD.Domain.Tests/` → 0 erros

---

### T10: Implementar FormataçãoCampo · G3-Implementação · ⏱️ 1h [P]

**Descrição:** Utilitários estáticos de formatação posicional. São os blocos fundamentais de todos os builders.

**Onde:** `src/GeradorSD.Domain/Engine/FormataçãoCampo.cs`

**Depende de:** T06 (testes escritos)

**Build após conclusão:** Deve compilar + testes de FormataçãoCampoTests passando

**Feito quando:**
- [ ] `Numerico(valor, tamanho)` → PadLeft com '0', trunca se maior
- [ ] `Alfanumerico(valor, tamanho)` → ToUpperInvariant + PadRight com ' ', trunca se maior
- [ ] `Filler(tamanho)` → `new string(' ', tamanho)`
- [ ] `ConverterData(DateTime)` → "ddMMyyyy"
- [ ] `ConverterValorMonetario(decimal)` → centavos com zfill(10)
- [ ] `dotnet test` → `FormataçãoCampoTests` e `ValorMonetarioTests` verdes ✅

**Verify:** `dotnet test --filter "FormataçãoCampo|ValorMonetario"` → todos verdes

---

### T11: Implementar Value Objects · G3-Implementação · ⏱️ 1h30 [P]

**Descrição:** Implementar os value objects do domínio com lógica de validação embutida.

**Onde:** `src/GeradorSD.Domain/ValueObjects/`

**Depende de:** T10

**Feito quando:**
- [ ] `CpfTrabalhador`: parsing, validação de dígitos verificadores, ToString() limpo
- [ ] `DataBqp`: parse de DateTime, ToString() em DDMMAAAA
- [ ] `ValorSalarial`: decimal para string posicional
- [ ] `dotnet test --filter ValueObjects` → todos verdes ✅

**Verify:** `dotnet test --filter "ValueObjects"` → verdes

---

### T12: Implementar CabecalhoBuilder · G3-Implementação · ⏱️ 1h [P]

**Descrição:** Gerar a linha de cabeçalho (tipo "00") com 450 caracteres exatos.

**Onde:** `src/GeradorSD.Domain/Engine/CabecalhoBuilder.cs`

**Depende de:** T10, T11

**Feito quando:**
- [ ] Linha começa com "00"
- [ ] Posição 3: tipo identificador (1, 2 ou 3)
- [ ] Posições 4-17: identificador com zfill(14)
- [ ] Posições 18-20: "001"
- [ ] Posições 21-450: filler de 430 espaços
- [ ] `Assert(linha.Length == 450)` interno
- [ ] `dotnet test --filter "CabecalhoTests"` → verdes ✅

**Verify:** `dotnet test --filter "CabecalhoTests"` → todos verdes

---

### T13: Implementar TrabalhadorBuilder · G3-Implementação · ⏱️ 4h [P]

**Descrição:** Gerar a linha de trabalhador (tipo "01") com todos os 35+ campos nas posições corretas. Tarefa mais complexa do motor.

**Onde:** `src/GeradorSD.Domain/Engine/TrabalhadorBuilder.cs`

**Depende de:** T10, T11

**Referência:** Mapa posicional completo em `design.md`

**Feito quando:**
- [ ] Todos os 35+ campos mapeados conforme posições do design
- [ ] Campos opcionais ausentes preenchidos com espaços/zeros conforme tipo
- [ ] Campos bancários ausentes → espaços nas posições corretas
- [ ] CTPS ausente → espaços/zeros nas posições corretas
- [ ] Assert interno: `linha.Length == 450`
- [ ] `dotnet test --filter "TrabalhadorTests"` → verdes ✅

**Verify:** `dotnet test --filter "TrabalhadorTests"` → todos verdes

---

### T14: Implementar TraillerBuilder · G3-Implementação · ⏱️ 30min [P]

**Descrição:** Gerar a linha de trailler (tipo "99") com o contador de requerimentos.

**Onde:** `src/GeradorSD.Domain/Engine/TraillerBuilder.cs`

**Depende de:** T10

**Feito quando:**
- [ ] Linha começa com "99"
- [ ] Posições 3-7: total com zfill(5)
- [ ] Posições 8-450: filler de 443 espaços
- [ ] `Assert(linha.Length == 450)` interno
- [ ] `dotnet test --filter "TraillerTests"` → verdes ✅

**Verify:** `dotnet test --filter "TraillerTests"` → todos verdes

---

### T15: Implementar SdFileEngine (orquestrador) · G3-Implementação · ⏱️ 2h

**Descrição:** Orquestrar cabeçalho + N trabalhadores + trailler, montar o arquivo com CRLF e encoding UTF-8.

**Onde:** `src/GeradorSD.Domain/Engine/SdFileEngine.cs`

**Depende de:** T12, T13, T14

**Feito quando:**
- [ ] Implementa `ISdFileEngine`
- [ ] `MontarArquivo` gera linhas separadas por CRLF
- [ ] Arquivo encodificado em UTF-8
- [ ] `ArquivoSD` retornado com metadata (total, data geração)
- [ ] `ArgumentException` quando lista vazia
- [ ] `dotnet test --filter "SdFileEngineTests"` → todos verdes ✅

**Verify:** `dotnet test --filter "SdFileEngineTests"` → todos verdes incluindo performance

---

### T16: Implementar CpfValidator · G3-Implementação · ⏱️ 1h [P]

**Descrição:** Algoritmo oficial de validação do CPF com dígitos verificadores.

**Onde:** `src/GeradorSD.Domain/Validation/Validators/CpfValidator.cs`

**Depende de:** T08

**Feito quando:**
- [ ] Remove formatação (pontos e traço)
- [ ] Valida tamanho == 11
- [ ] Rejeita todos os dígitos iguais
- [ ] Calcula 1º e 2º dígitos verificadores
- [ ] `dotnet test --filter "CpfValidatorTests"` → todos verdes ✅

**Verify:** `dotnet test --filter "CpfValidatorTests"` → verdes

---

### T17: Implementar DataValidator e UfValidator · G3-Implementação · ⏱️ 1h30 [P]

**Descrição:** Validação de datas (formato + data real + regras de negócio) e UF (lista válida).

**Onde:** `src/GeradorSD.Domain/Validation/Validators/`

**Depende de:** T08

**Feito quando:**
- [ ] `DataValidator`: parse de DateTime, rejeita datas inválidas, valida data fim >= início
- [ ] `UfValidator`: lista de 27 UFs válidas, case-insensitive
- [ ] `dotnet test --filter "DataValidatorTests|UfValidatorTests"` → verdes ✅

**Verify:** `dotnet test --filter "DataValidator|UfValidator"` → verdes

---

### T18: Implementar DependenciaCtpsValidator · G3-Implementação · ⏱️ 1h [P]

**Descrição:** Valida a dependência entre os campos CTPS (número, série e UF). Se um está preenchido, todos devem estar.

**Onde:** `src/GeradorSD.Domain/Validation/Validators/DependenciaCtpsValidator.cs`

**Depende de:** T08

**Feito quando:**
- [ ] Nenhum campo → válido sem avisos
- [ ] Algum campo sem todos → `AvisoValidacao` (não `ErroValidacao`)
- [ ] Todos os três preenchidos → válido
- [ ] Calcula CTPS Digital quando `UsarCtpsDigital = true`
- [ ] `dotnet test --filter "DependenciaCtps"` → verdes ✅

**Verify:** `dotnet test --filter "DependenciaCtps"` → verdes

---

### T19: Implementar DependenciaBancariaValidator · G3-Implementação · ⏱️ 1h [P]

**Descrição:** Valida dependência entre campos bancários (banco, tipo, agência, conta, DV).

**Onde:** `src/GeradorSD.Domain/Validation/Validators/DependenciaBancariaValidator.cs`

**Depende de:** T08

**Feito quando:**
- [ ] Nenhum campo → válido sem avisos
- [ ] Algum campo sem todos obrigatórios → `AvisoValidacao`
- [ ] Todos os obrigatórios preenchidos → válido
- [ ] `dotnet test --filter "DependenciaBancaria"` → verdes ✅

**Verify:** `dotnet test --filter "DependenciaBancaria"` → verdes

---

### T20: Implementar ValidationEngine (orquestrador) · G3-Implementação · ⏱️ 2h

**Descrição:** Orquestrar todos os validators, acumular TODOS os erros e avisos (não fail-fast), retornar `ResultadoValidacao` com status correto.

**Onde:** `src/GeradorSD.Domain/Validation/ValidationEngine.cs`

**Depende de:** T16, T17, T18, T19

**Feito quando:**
- [ ] Implementa `IValidationEngine`
- [ ] Acumula erros e avisos de todos os validators (não para no primeiro)
- [ ] `ValidarTrabalhador` agrupa problemas por trabalhador
- [ ] `ValidarTudo` valida empregador + cada trabalhador
- [ ] Flags de status calculadas corretamente
- [ ] `dotnet test --filter "ValidationEngineTests"` → todos verdes ✅

**Verify:** `dotnet test --filter "ValidationEngine"` → todos verdes

---

### T21: Implementar EmpregadorRepository (JSON local) · G4-Integração · ⏱️ 1h

**Descrição:** Persistência local do empregador em arquivo JSON na pasta AppData do usuário.

**Onde:** `src/GeradorSD.Application/Repositories/EmpregadorRepository.cs`

**Depende de:** T05, T15, T20

**Feito quando:**
- [ ] Implementa `IEmpregadorRepository`
- [ ] Salva em `%AppData%\GeradorSD\empregador.json`
- [ ] `Carregar()` retorna `null` se arquivo não existe
- [ ] Serialização/deserialização JSON correta
- [ ] `dotnet build` passa

**Verify:** `dotnet build src/GeradorSD.Application/` → 0 erros

---

### T22: Configurar DI container no App.xaml.cs · G4-Integração · ⏱️ 1h

**Descrição:** Registrar todas as dependências no container de DI. ViewModels, Services, Engines e Repositories.

**Onde:** `src/GeradorSD.WPF/App.xaml.cs`, `src/GeradorSD.WPF/DependencyInjection/ServiceLocator.cs`

**Depende de:** T21

**Feito quando:**
- [ ] `ISdFileEngine` → `SdFileEngine` registrado como Singleton
- [ ] `IValidationEngine` → `ValidationEngine` registrado como Singleton
- [ ] `IEmpregadorRepository` → `EmpregadorRepository` registrado como Singleton
- [ ] ViewModels registrados como Transient
- [ ] LoadingService e AlertService registrados como Singleton
- [ ] `dotnet build src/GeradorSD.WPF/` → 0 erros

**Verify:** Aplicação inicializa sem erros de DI

---

### T23: Suite de testes de integração · G5-Validação · ⏱️ 2h

**Descrição:** Testes de integração que exercitam o fluxo completo: dados → validação → geração de arquivo → verificação de integridade.

**Onde:** `tests/GeradorSD.Domain.Tests/Integration/GeracaoArquivoIntegrationTests.cs`

**Depende de:** T15, T20

**Feito quando:**
- [ ] Teste com empregador CNPJ + 3 trabalhadores válidos → arquivo gerado com 5 linhas (1+3+1)
- [ ] Verificar que cada linha tem exatamente 450 chars
- [ ] Verificar encoding UTF-8
- [ ] Verificar separadores CRLF
- [ ] Teste com trabalhador com CPF inválido → `GeracaoBloqueada == true`
- [ ] Teste com CTPS parcial → `PodeGerarComConfirmacao == true`
- [ ] `dotnet test --filter "Integration"` → todos verdes ✅

**Verify:** `dotnet test --filter "Integration"` → todos verdes

---

## Parallel Execution Map

```
Phase 1 — Sequential (G1):
  T01 → T02 → T03 → T04 → T05

Phase 2 — Parallel (G2, após T04):
  T04 ──┬──→ T06 [P] SdFileEngine Tests
        ├──→ T07 [P] ValidationEngine Tests
        ├──→ T08 [P] Validators Tests
        └──→ T09 [P] Value Objects Tests

Phase 3 — Core Implementation (G3, após G2):
  T06..T09 ──┬──→ T10 [P] FormataçãoCampo
             └──→ T11 [P] Value Objects (impl)

  T10+T11 ───┬──→ T12 [P] CabecalhoBuilder
             ├──→ T13 [P] TrabalhadorBuilder (maior)
             └──→ T14 [P] TraillerBuilder

  Em paralelo com T12..T14:
             ├──→ T16 [P] CpfValidator
             ├──→ T17 [P] DataValidator + UfValidator
             ├──→ T18 [P] DependenciaCtpsValidator
             └──→ T19 [P] DependenciaBancariaValidator

  T12..T14 completos → T15 SdFileEngine (orquestrador)
  T16..T19 completos → T20 ValidationEngine (orquestrador)

Phase 4 — Integração + Validação (G4+G5):
  T15 + T20 → T21 → T22 → T23
```

---

## Estimativa Total

| Grupo | Tasks | Horas estimadas |
|-------|-------|-----------------|
| G1 - Contratos | T01–T05 | ~5h |
| G2 - Testes | T06–T09 | ~10h (paralelo → ~3h reais) |
| G3 - Implementação | T10–T20 | ~18h (paralelo → ~8h reais) |
| G4 - Integração | T21–T22 | ~2h |
| G5 - Validação | T23 | ~2h |
| **Total** | **23 tasks** | **~37h estimadas / ~15h com paralelismo** |

---

## Skills Sugeridas por Task

| Task | Skill |
|------|-------|
| T01 | `senior-backend-developer-csharp` |
| T03 | `senior-backend-developer-csharp` |
| T06–T09 | `senior-backend-developer-csharp` + `clean-code-review` |
| T10–T20 | `senior-backend-developer-csharp` |
| T23 | `qa-tester-engineer` |
| Ao finalizar cada G3 | `code-review` |
