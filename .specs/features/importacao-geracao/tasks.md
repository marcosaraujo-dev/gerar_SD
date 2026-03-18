# Importação e Geração — Tasks

**Status:** Approved
**Depende de:** Feature `motor-sd` completa + Feature `interface-wpf` completa

---

## Execution Plan

```
Phase 1 (G1 Contratos):
  T42 → T43

Phase 2 (G2 Testes — paralelo):
  T43 completo:
    ├── T44 [P] Testes JsonImportExportService
    ├── T45 [P] Testes CsvImportService
    ├── T46 [P] Testes ExcelImportService
    └── T47 [P] Testes GeracaoViewModel

Phase 3 (G3 Implementação — paralelo):
  T44..T47 completos:
    ├── T48 [P] Implementar JsonImportExportService
    ├── T49 [P] Implementar CsvImportService
    ├── T50 [P] Implementar ExcelImportService
    └── T51 [P] Implementar GeracaoViewModel

Phase 4 (G3 Views + G4 Integração):
  T48..T51 completos:
    ├── T52 [P] Criar ImportacaoView.xaml (JSON + CSV + Excel unificado)
    └── T53 [P] Criar botão/fluxo de geração na MainWindow
    T52+T53 → T54 Integração + Testes finais
```

---

## Task Breakdown

### T42: Criar IImportService, IJsonExportService e IGeracaoService · G1-Contratos · ⏱️ 1h30

**Onde:** `src/GeradorSD.Application/Interfaces/`

**Depende de:** T04 (interfaces base)

**Feito quando:**
- [ ] `IImportService` com `ImportarAsync(caminhoArquivo): Task<ResultadoImportacao>` — usado para CSV, Excel e JSON
- [ ] `ResultadoImportacao` com `TrabalhadorImportados`, `EmpregadorImportado` (nullable), `Erros` (índice + campo + motivo)
- [ ] `IJsonExportService` com `ExportarAsync(empregador, trabalhadores, caminho): Task` e `ImportarAsync(caminho): Task<ResultadoImportacao>`
- [ ] `IGeracaoService` com `GerarAsync(empregador, trabalhadores, caminhoDestino): Task<Result<int>>`
- [ ] `BqpJsonDto` e `TrabalhadorJsonDto` — DTOs que espelham o schema do `dados.json` (com todos os campos snake_case)
- [ ] `dotnet build` → 0 erros

---

### T43: Criar template CSV de referência · G1-Contratos · ⏱️ 30min

**Onde:** `docs/template-importacao.csv`

**Depende de:** Nenhuma

**Feito quando:**
- [ ] CSV com headers das colunas obrigatórias (conforme `docs/spec-tecnica.md` seção 6.1)
- [ ] CSV com headers das colunas opcionais (seção 6.2)
- [ ] Linha de exemplo com dados fictícios válidos

---

### T44: Testes JsonImportExportService · G2-Testes · ⏱️ 2h [P]

**Onde:** `tests/GeradorSD.Domain.Tests/Import/JsonImportExportServiceTests.cs`

**Depende de:** T42

**Feito quando:**
- [ ] Teste: importar `dados.json` → `EmpregadorImportado` com CNPJ correto + 1 trabalhador
- [ ] Teste: JSON sem campo `empresa` → `EmpregadorImportado == null`
- [ ] Teste: `meses_suspensao: 3` → `CargaHoraria = CargaHoraria.H180`
- [ ] Teste: `meses_suspensao: 2` → `CargaHoraria = CargaHoraria.H120`
- [ ] Teste: `valor_ultimo_salario: "0000302930"` → `ValorUltimoSalario == 3029.30m`
- [ ] Teste: `valor_ultimo_salario: "2500.80"` (decimal) → `ValorUltimoSalario == 2500.80m`
- [ ] Teste: `caepf: "0"` → `Caepf == null`
- [ ] Teste: JSON com 5 trabalhadores → `Importados.Count == 5`
- [ ] Teste: JSON malformado → `ResultadoImportacao` com erro descritivo, sem exception não tratada
- [ ] Teste roundtrip: exportar + reimportar → propriedades idênticas (JSON-07)
- [ ] `dotnet build tests/` → compila

**Verify:** `dotnet build tests/` → 0 erros; `dotnet test --filter JsonImport` → falhas esperadas (red)

---

### T45: Testes CsvImportService · G2-Testes · ⏱️ 2h [P]

**Onde:** `tests/GeradorSD.Domain.Tests/Import/CsvImportServiceTests.cs`

**Depende de:** T42

**Feito quando:**
- [ ] Teste: CSV válido com 3 linhas → `Importados.Count == 3`
- [ ] Teste: CSV com coluna obrigatória ausente → erro de estrutura
- [ ] Teste: CSV com 2 linhas válidas + 1 CPF inválido → `Importados.Count == 2`, `Erros.Count == 1`
- [ ] Teste: CSV vazio (apenas header) → `Importados.Count == 0`
- [ ] `dotnet build tests/` → compila

---

### T46: Testes ExcelImportService · G2-Testes · ⏱️ 1h30 [P]

**Onde:** `tests/GeradorSD.Domain.Tests/Import/ExcelImportServiceTests.cs`

**Depende de:** T42

**Feito quando:**
- [ ] Teste com arquivo .xlsx de teste (fixture) com 5 linhas válidas
- [ ] Teste com .xlsx com header incorreto → erro de estrutura
- [ ] `dotnet build tests/` → compila

---

### T47: Testes GeracaoViewModel · G2-Testes · ⏱️ 1h [P]

**Onde:** `tests/GeradorSD.Domain.Tests/WPF/GeracaoViewModelTests.cs`

**Depende de:** T42, T26

**Feito quando:**
- [ ] Teste: `GerarCommand.CanExecute` false quando `GeracaoBloqueada`
- [ ] Teste: `GerarCommand.CanExecute` true quando `PodeGerarDiretamente`
- [ ] Teste: `GerarComAvisosCommand.CanExecute` true quando `PodeGerarComConfirmacao`
- [ ] `dotnet build tests/` → compila

---

### T48: Implementar JsonImportExportService · G3-Implementação · ⏱️ 2h30 [P]

**Onde:** `src/GeradorSD.Application/Services/JsonImportExportService.cs`

**Depende de:** T44

**Conversões obrigatórias ao importar:**
- `meses_suspensao` → `CargaHoraria`: 2→120, 3→180, 4→240, 5→300
- `valor_*_salario` string posicional (`"0000302930"`) → decimal (`3029.30m`): `long.Parse(s) / 100m`
- `valor_*_salario` string decimal (`"2500.80"`) → `decimal.Parse(s)`
- `caepf: "0"` ou `""` → `null`
- `ddd: "00"` → `null`
- `uf_domicilio` → `UfCTPS` quando `UsarCtpsDigital = true`

**Conversões ao exportar (inverso):**
- `decimal` → string posicional com zfill(10): `(valor * 100).ToString("D10")`
- `CargaHoraria` → `meses_suspensao`: H120→2, H180→3, H240→4, H300→5
- `null` → `""` para strings opcionais

**Feito quando:**
- [ ] Implementa `IJsonExportService`
- [ ] `ImportarAsync`: deserializa JSON, mapeia `BqpJsonDto` → `Empregador` + `List<Trabalhador>` com todas as conversões
- [ ] `ExportarAsync`: serializa estado atual de volta para o schema `dados.json`
- [ ] Tratamento de JSON malformado com mensagem amigável (não propaga `JsonException` crua)
- [ ] `dotnet test --filter "JsonImport"` → todos verdes ✅

---

### T49: Implementar CsvImportService · G3-Implementação · ⏱️ 2h [P]

**Onde:** `src/GeradorSD.Application/Services/CsvImportService.cs`

**Depende de:** T45
**Package:** CsvHelper (instalar em GeradorSD.Application)

**Feito quando:**
- [ ] Implementa `IImportService` para CSV
- [ ] Lê colunas pelo nome do header (case-insensitive)
- [ ] Valida cada linha via `IValidationEngine.ValidarTrabalhador`
- [ ] Retorna `ResultadoImportacao` com válidos e erros por linha
- [ ] `dotnet test --filter "CsvImportService"` → verdes ✅

---

### T50: Implementar ExcelImportService · G3-Implementação · ⏱️ 2h [P]

**Onde:** `src/GeradorSD.Application/Services/ExcelImportService.cs`

**Depende de:** T46
**Package:** ClosedXML (instalar em GeradorSD.Application)

**Feito quando:**
- [ ] Implementa `IImportService` para .xlsx
- [ ] Lê primeira aba da planilha
- [ ] Mesma lógica de mapeamento e validação do CSV
- [ ] `dotnet test --filter "ExcelImportService"` → verdes ✅

---

### T51: Implementar GeracaoViewModel · G3-Implementação · ⏱️ 2h [P]

**Onde:** `src/GeradorSD.WPF/ViewModels/GeracaoViewModel.cs`

**Depende de:** T47, T34

**Feito quando:**
- [ ] `GerarCommand` abre `SaveFileDialog` com filtro ".SD" e nome sugerido
- [ ] Chama `ISdFileEngine.MontarArquivo` e grava bytes no caminho escolhido
- [ ] `LoadingService.Show()/Hide()` em bloco try/finally
- [ ] Exibe mensagem de sucesso com caminho e contagem de registros
- [ ] `GerarComAvisosCommand` exibe diálogo de confirmação com lista de avisos
- [ ] `dotnet test --filter "GeracaoViewModel"` → verdes ✅

---

### T52: Criar ImportacaoView.xaml · G3-Implementação · ⏱️ 2h30 [P]

**Onde:** `src/GeradorSD.WPF/Views/ImportacaoView.xaml`

**Depende de:** T25, T48, T49, T50

**Skill:** `wpf-create-view`

**Feito quando:**
- [ ] 3 botões de importação: "Importar JSON", "Importar CSV", "Importar Excel" — cada um com ícone e ToolTip
- [ ] Botão "Exportar JSON" com ícone de download
- [ ] Indicador de progresso (ProgressBar) durante importação
- [ ] DataGrid preview com primeiras 5 linhas após importação
- [ ] Lista de erros por índice (campo + motivo) com estilo de alerta
- [ ] Alerta informativo quando JSON tem campo `empresa`: "Os dados do empregador serão substituídos. Confirmar?"
- [ ] Botão "Confirmar Importação" habilitado apenas quando há importados válidos
- [ ] Code-behind apenas `InitializeComponent()`
- [ ] `dotnet build` → 0 erros

---

### T53: Integrar botão de geração na MainWindow · G4-Integração · ⏱️ 1h [P]

**Onde:** `src/GeradorSD.WPF/MainWindow.xaml`, `src/GeradorSD.WPF/ViewModels/MainViewModel.cs`

**Depende de:** T51, T39

**Feito quando:**
- [ ] Botão "Gerar Arquivo .SD" na toolbar principal com `Command="{Binding GerarCommand}"`
- [ ] Botão "Importar Planilha" na toolbar com navegação para ImportacaoView
- [ ] Estado desabilitado de "Gerar" quando `GeracaoBloqueada` com tooltip explicativo
- [ ] `dotnet build` → 0 erros

---

### T54: Testes de integração de importação e geração · G5-Validação · ⏱️ 2h30

**Onde:** `tests/GeradorSD.Domain.Tests/Integration/`

**Depende de:** T52, T53

**Feito quando:**
- [ ] Integração JSON → geração: importar `dados.json` → gerar .SD → verificar 450 chars por linha
- [ ] Integração CSV → geração: importar CSV de teste → gerar .SD → verificar integridade
- [ ] Integração Excel → geração: importar .xlsx → gerar .SD → verificar integridade
- [ ] Roundtrip JSON: exportar estado atual → reimportar → dados idênticos (JSON-07)
- [ ] Teste de geração com avisos: confirmar que arquivo é gerado mesmo com avisos
- [ ] `dotnet test --filter "Integration"` → todos verdes ✅

**Verify:** `dotnet test` → 100% green; fluxo completo funciona end-to-end

---

## Estimativa (Importação e Geração)

| Grupo | Tasks | Horas |
|-------|-------|-------|
| G1 | T42–T43 | ~2h |
| G2 | T44–T47 | ~6h30 (paralelo → ~2h) |
| G3 | T48–T52 | ~11h (paralelo → ~4h) |
| G4 | T53 | ~1h |
| G5 | T54 | ~2h30 |
| **Total** | **13 tasks** | **~23h / ~11h com paralelismo** |
