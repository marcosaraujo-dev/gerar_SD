# Interface WPF — Tasks

**Design:** `.specs/features/motor-sd/design.md` (estrutura de projetos)
**Status:** Approved
**Depende de:** Feature `motor-sd` completa (T01–T23)

---

## Execution Plan

### Phase 1: Foundation — Sequential

```
T24 → T25 → T26
```

### Phase 2: Testes ViewModels — Paralelo

```
T26 completo, em paralelo:
  ├── T27 [P] Testes EmpregadorViewModel
  ├── T28 [P] Testes TrabalhadorViewModel
  ├── T29 [P] Testes TrabalhadorListViewModel
  └── T30 [P] Testes PainelInconsistenciasViewModel
```

### Phase 3: Implementação — Parcialmente paralelo

```
T27..T30 completos:
  ├── T31 [P] Implementar EmpregadorViewModel
  ├── T32 [P] Implementar TrabalhadorViewModel
  ├── T33 [P] Implementar TrabalhadorListViewModel
  └── T34 [P] Implementar PainelInconsistenciasViewModel

  Em paralelo com ViewModels:
  ├── T35 [P] Criar EmpregadorView.xaml
  ├── T36 [P] Criar TrabalhadorFormView.xaml
  ├── T37 [P] Criar TrabalhadorListView.xaml
  └── T38 [P] Criar PainelInconsistenciasView.xaml
```

### Phase 4: Integração + Validação

```
T31..T38 completos:
  T39 → T40 → T41
```

---

## Task Breakdown

### T24: Criar Theme/ com tokens do Design System · G1-Contratos · ⏱️ 3h

**Descrição:** Criar os arquivos XAML de tema com todos os tokens do Design System da empresa. Esta é a base de toda a interface — sem ela, todas as Views violariam os padrões.

**Onde:** `src/GeradorSD.WPF/Theme/`

**Depende de:** T01 (estrutura de projetos)

**Referência obrigatória:** `docs/Padroes_Empresa/01-Fundamentos/` e `docs/Padroes_Empresa/WPF/README.md`

**Build após conclusão:** `dotnet build` passa

**Feito quando:**
- [ ] `Theme/Colors.xaml`: PrimaryColor, SuccessColor, ErrorColor, WarningColor, BorderColor, TextPrimary, TextSecondary, BackgroundColor, DataGridRowHoverBrush, DataGridRowSelectedBrush, DataGridRowHoverSelectedBrush
- [ ] `Theme/Typography.xaml`: Styles PageTitle, SectionTitle, FieldLabel, BodyText, Caption, HelpText
- [ ] `Theme/Spacing.xaml`: Padding.Card, Padding.Form, Padding.Section, Height.Button.Medium, CornerRadius.Large, BorderThickness.Thin
- [ ] `Theme/All.xaml`: MergedDictionaries importando Colors, Typography e Spacing
- [ ] `App.xaml` referencia `Theme/All.xaml` como ResourceDictionary global
- [ ] Sem valores hardcoded (nenhum hex, nenhum FontSize numérico direto)
- [ ] `dotnet build src/GeradorSD.WPF/` → 0 erros

**Verify:** Abrir designer XAML — todos os StaticResource resolvem sem erro (linha tracejada)

---

### T25: Criar Controls/ com estilos padronizados · G1-Contratos · ⏱️ 3h

**Descrição:** Criar os estilos de controles reutilizáveis seguindo os padrões da empresa.

**Onde:** `src/GeradorSD.WPF/Controls/`

**Depende de:** T24

**Referência obrigatória:** `docs/Padroes_Empresa/02-Componentes/` e `docs/Padroes_Empresa/WPF/`

**Feito quando:**
- [ ] `Controls/Buttons.xaml`: `MediumPrimaryButton`, `MediumSecondaryButton`, `DangerButton`, `SmallGhostButton`
- [ ] `Controls/Inputs.xaml`: TextBox arredondado, ComboBox (`RoundedComboBox`), DatePicker, estilos de validação
- [ ] `Controls/DataGrid.xaml`: estilo base com RowStyle para hover/seleção usando tokens
- [ ] `Controls/Alerts.xaml`: estilos de alerta Success, Warning, Error, Info
- [ ] `Controls/Cards.xaml`: estilo de Border com sombra, CornerRadius, Padding
- [ ] `Controls/Badges.xaml`: estilos de badge para status (Erro, Aviso, Ok)
- [ ] `Theme/All.xaml` referencia todos os Controls/ via MergedDictionaries
- [ ] `dotnet build` → 0 erros

**Verify:** `dotnet build src/GeradorSD.WPF/` → 0 erros; designer mostra estilos aplicados

---

### T26: Criar ViewModelBase, LoadingService e AlertService · G1-Contratos · ⏱️ 2h

**Descrição:** Criar a infraestrutura base de UI que todos os ViewModels e Views usarão.

**Onde:** `src/GeradorSD.WPF/ViewModels/ViewModelBase.cs`, `src/GeradorSD.WPF/Services/`

**Depende de:** T24

**Referência:** `docs/Padroes_Empresa/WPF/01-MVVM.md`, `docs/Padroes_Empresa/WPF/06-Templates.md`

**Feito quando:**
- [ ] `ViewModelBase` herda de `ObservableObject` (CommunityToolkit.Mvvm)
- [ ] `ViewModelBase` tem propriedades `IsBusy` e `StatusMessage` com SetProperty()
- [ ] `ILoadingService` com `Show(mensagem)` e `Hide()`
- [ ] `LoadingService` implementa `ILoadingService` via overlay na MainWindow
- [ ] `IAlertService` com `ShowSuccess(msg)`, `ShowError(msg)`, `ShowWarning(msg)`, `ShowConfirmation(msg): bool`
- [ ] `AlertService` implementa `IAlertService` usando controles padronizados (não MessageBox nativo)
- [ ] Registrados no DI (T22 será atualizado para incluí-los)
- [ ] `dotnet build` → 0 erros

**Verify:** `dotnet build src/GeradorSD.WPF/` → 0 erros

---

### T27: Criar EmpregadorViewModelTests · G2-Testes · ⏱️ 1h30 [P]

**Descrição:** Testes unitários para o ViewModel do cadastro do empregador.

**Onde:** `tests/GeradorSD.Domain.Tests/WPF/EmpregadorViewModelTests.cs`

**Depende de:** T26

**Feito quando:**
- [ ] Teste: tipo CNPJ → CAEPF não aparece
- [ ] Teste: tipo CPF → CAEPF aparece como obrigatório
- [ ] Teste: identificador com letras → HasErrors == true
- [ ] Teste: `SalvarCommand.CanExecute` false quando campos inválidos
- [ ] Teste: `CarregarAsync` popula propriedades com dados do repository mock
- [ ] `dotnet build tests/` → compila; testes falham (red — correto)

**Verify:** `dotnet build tests/` → 0 erros de compilação

---

### T28: Criar TrabalhadorViewModelTests · G2-Testes · ⏱️ 2h [P]

**Descrição:** Testes unitários para o ViewModel do formulário de trabalhador.

**Onde:** `tests/GeradorSD.Domain.Tests/WPF/TrabalhadorViewModelTests.cs`

**Depende de:** T26

**Feito quando:**
- [ ] Teste: CTPS Digital marcado → NumeroCTPS e SerieCTPS calculados e somente-leitura
- [ ] Teste: qualquer campo bancário preenchido → outros ficam obrigatórios
- [ ] Teste: `SalvarCommand.CanExecute` false quando campos obrigatórios vazios
- [ ] Teste: `SalvarCommand.CanExecute` true quando todos obrigatórios preenchidos corretamente
- [ ] Teste: modo edição popula campos com trabalhador existente
- [ ] `dotnet build tests/` → compila

**Verify:** `dotnet build tests/` → 0 erros

---

### T29: Criar TrabalhadorListViewModelTests · G2-Testes · ⏱️ 1h [P]

**Descrição:** Testes para o ViewModel da lista de trabalhadores.

**Onde:** `tests/GeradorSD.Domain.Tests/WPF/TrabalhadorListViewModelTests.cs`

**Depende de:** T26

**Feito quando:**
- [ ] Teste: adicionar trabalhador → `Trabalhadores.Count` incrementa
- [ ] Teste: remover com confirmação "sim" → `Trabalhadores.Count` decrementa
- [ ] Teste: remover com confirmação "não" → lista inalterada
- [ ] Teste: `RemoverCommand.CanExecute` false quando nenhum selecionado
- [ ] Teste: status por trabalhador atualiza quando validação muda
- [ ] `dotnet build tests/` → compila

**Verify:** `dotnet build tests/` → 0 erros

---

### T30: Criar PainelInconsistenciasViewModelTests · G2-Testes · ⏱️ 1h [P]

**Descrição:** Testes para o ViewModel do painel de inconsistências.

**Onde:** `tests/GeradorSD.Domain.Tests/WPF/PainelInconsistenciasViewModelTests.cs`

**Depende de:** T26

**Feito quando:**
- [ ] Teste: resultado com erros → `GerarCommand.CanExecute` false
- [ ] Teste: resultado com apenas avisos → `GerarComAvisosCommand.CanExecute` true
- [ ] Teste: resultado limpo → `GerarCommand.CanExecute` true
- [ ] Teste: erros agrupados por trabalhador em `InconsistenciasPorTrabalhador`
- [ ] `dotnet build tests/` → compila

**Verify:** `dotnet build tests/` → 0 erros

---

### T31: Implementar EmpregadorViewModel · G3-Implementação · ⏱️ 2h [P]

**Descrição:** ViewModel para o cadastro e persistência do empregador.

**Onde:** `src/GeradorSD.WPF/ViewModels/EmpregadorViewModel.cs`

**Depende de:** T27, T26

**Feito quando:**
- [ ] Herda de `ViewModelBase`
- [ ] Propriedades: `TipoIdentificador`, `Identificador`, `Caepf`, `MostrarCaepf`
- [ ] `MostrarCaepf` calculado via `TipoIdentificador == CPF`
- [ ] `SalvarCommand` (IAsyncRelayCommand) com LoadingService.Show()/Hide() no finally
- [ ] `CarregarCommand` (IAsyncRelayCommand) carrega do repository
- [ ] Validação inline via IDataErrorInfo ou DataAnnotations
- [ ] `dotnet test --filter "EmpregadorViewModel"` → todos verdes ✅

**Verify:** `dotnet test --filter "EmpregadorViewModelTests"` → verdes

---

### T32: Implementar TrabalhadorViewModel · G3-Implementação · ⏱️ 3h [P]

**Descrição:** ViewModel para o formulário completo de trabalhador (35+ campos, seções, validações condicionais).

**Onde:** `src/GeradorSD.WPF/ViewModels/TrabalhadorViewModel.cs`

**Depende de:** T28, T26

**Feito quando:**
- [ ] Herda de `ViewModelBase`
- [ ] Todas as propriedades dos 35+ campos com SetProperty()
- [ ] `UsarCtpsDigital` ao mudar → recalcula `NumeroCTPS` e `SerieCTPS`
- [ ] Qualquer campo bancário preenchido → `CamposBancariosObrigatorios = true`
- [ ] `SalvarCommand` valida antes de salvar e exibe erros inline
- [ ] `CancelarCommand` descarta alterações
- [ ] Suporte a modo novo e modo edição
- [ ] `dotnet test --filter "TrabalhadorViewModel"` → verdes ✅

**Verify:** `dotnet test --filter "TrabalhadorViewModelTests"` → verdes

---

### T33: Implementar TrabalhadorListViewModel · G3-Implementação · ⏱️ 2h [P]

**Descrição:** ViewModel para a lista de trabalhadores com ações de add/edit/remove.

**Onde:** `src/GeradorSD.WPF/ViewModels/TrabalhadorListViewModel.cs`

**Depende de:** T29, T26

**Feito quando:**
- [ ] Herda de `ViewModelBase`
- [ ] `ObservableCollection<TrabalhadorItemViewModel> Trabalhadores`
- [ ] `AdicionarCommand` abre formulário vazio
- [ ] `EditarCommand` abre formulário pré-preenchido (só quando `SelectedTrabalhador != null`)
- [ ] `RemoverCommand` exibe confirmação via `IAlertService.ShowConfirmation`
- [ ] `StatusDoTrabalhador` (Ok/Aviso/Erro) calculado por trabalhador
- [ ] `dotnet test --filter "TrabalhadorListViewModel"` → verdes ✅

**Verify:** `dotnet test --filter "TrabalhadorListViewModelTests"` → verdes

---

### T34: Implementar PainelInconsistenciasViewModel · G3-Implementação · ⏱️ 2h [P]

**Descrição:** ViewModel para o painel de inconsistências com resultado de validação.

**Onde:** `src/GeradorSD.WPF/ViewModels/PainelInconsistenciasViewModel.cs`

**Depende de:** T30, T26

**Feito quando:**
- [ ] Herda de `ViewModelBase`
- [ ] `ResultadoValidacao` binding-friendly (ObservableCollection de inconsistências)
- [ ] `GerarCommand` habilitado apenas quando `PodeGerarDiretamente`
- [ ] `GerarComAvisosCommand` habilitado quando `PodeGerarComConfirmacao`
- [ ] `GerarComAvisosCommand` exibe diálogo listando todos os avisos antes de confirmar
- [ ] `dotnet test --filter "PainelInconsistencias"` → verdes ✅

**Verify:** `dotnet test --filter "PainelInconsistenciasViewModelTests"` → verdes

---

### T35: Criar EmpregadorView.xaml · G3-Implementação · ⏱️ 2h [P]

**Descrição:** View do formulário do empregador com bindings corretos e Design System aplicado.

**Onde:** `src/GeradorSD.WPF/Views/EmpregadorView.xaml` + `EmpregadorView.xaml.cs`

**Depende de:** T25, T31

**Skill:** `wpf-create-view`

**Feito quando:**
- [ ] ComboBox tipo identificador com `Style="{StaticResource RoundedComboBox}"`, `Mode=TwoWay`, `TextSearch.TextPath`
- [ ] TextBox identificador com `UpdateSourceTrigger=PropertyChanged`
- [ ] Campo CAEPF visível/invisível via `Visibility="{Binding MostrarCaepf, Converter={StaticResource BoolToVisibility}}"`
- [ ] Botão Salvar com `Style="{StaticResource MediumPrimaryButton}"` e `Command="{Binding SalvarCommand}"`
- [ ] `HorizontalScrollBarVisibility="Disabled"` no ScrollViewer
- [ ] Zero valores hardcoded (nenhum hex, nenhum FontSize numérico)
- [ ] Code-behind tem apenas `InitializeComponent()` — máximo 5 linhas
- [ ] `dotnet build` → 0 erros; designer sem erros de binding

**Verify:** `dotnet build src/GeradorSD.WPF/` → 0 erros; abrir app → tela renderiza corretamente

---

### T36: Criar TrabalhadorFormView.xaml · G3-Implementação · ⏱️ 4h [P]

**Descrição:** View do formulário completo de trabalhador com todas as seções e 35+ campos.

**Onde:** `src/GeradorSD.WPF/Views/TrabalhadorFormView.xaml`

**Depende de:** T25, T32

**Skill:** `wpf-create-view`

**Feito quando:**
- [ ] Seções organizadas com `Style="{StaticResource SectionTitle}"` para cada grupo
- [ ] Checkbox "CTPS Digital" que habilita/desabilita campos CTPS
- [ ] Campos bancários com indicação condicional de obrigatoriedade
- [ ] Campos de data com DatePicker do Controls/Inputs.xaml
- [ ] Campos de moeda formatados com máscara (converter ou behavior)
- [ ] Campos obrigatórios marcados visualmente (asterisco ou borda vermelha)
- [ ] `ScrollViewer` com `HorizontalScrollBarVisibility="Disabled"`
- [ ] Code-behind apenas `InitializeComponent()`
- [ ] Zero hardcode; todos os estilos via StaticResource

**Verify:** `dotnet build` → 0 erros; formulário navega com Tab em ordem lógica

---

### T37: Criar TrabalhadorListView.xaml · G3-Implementação · ⏱️ 2h [P]

**Descrição:** View da lista de trabalhadores com DataGrid e ações.

**Onde:** `src/GeradorSD.WPF/Views/TrabalhadorListView.xaml`

**Depende de:** T25, T33

**Skill:** `wpf-create-view`

**Feito quando:**
- [ ] `DataGrid` com `Style="{StaticResource BaseDataGrid}"` e RowStyle para hover/seleção
- [ ] Colunas: Nome, CPF, Status (badge colorido), Ações (ícones Editar/Remover)
- [ ] Botões de ação com ToolTip obrigatório (ícone sem texto)
- [ ] Estado vazio: `<TextBlock>` com mensagem quando lista vazia (visível via Trigger)
- [ ] Toolbar com botão "Adicionar Trabalhador" e contador
- [ ] `VirtualizingStackPanel.IsVirtualizing="True"` para performance com 50+ itens
- [ ] Code-behind apenas `InitializeComponent()`

**Verify:** `dotnet build` → 0 erros; lista exibe 10+ itens sem scroll horizontal

---

### T38: Criar PainelInconsistenciasView.xaml · G3-Implementação · ⏱️ 2h [P]

**Descrição:** View do painel de inconsistências com erros e avisos agrupados por trabalhador.

**Onde:** `src/GeradorSD.WPF/Views/PainelInconsistenciasView.xaml`

**Depende de:** T25, T34

**Skill:** `wpf-create-view`

**Feito quando:**
- [ ] Lista agrupada por trabalhador (GroupStyle no ItemsControl ou DataGrid)
- [ ] Ícone vermelho ❌ para erros, amarelo ⚠️ para avisos (usando ícone Segoe MDL2 Assets ou emoji)
- [ ] Badges de status usando `Style="{StaticResource ErrorBadge}"` / `WarningBadge`
- [ ] Botão "Gerar Arquivo" com `Command="{Binding GerarCommand}"`
- [ ] Botão "Gerar mesmo assim" com `Command="{Binding GerarComAvisosCommand}"`, visível apenas quando `PodeGerarComConfirmacao`
- [ ] Tooltip em "Gerar Arquivo" quando desabilitado: "Corrija os erros antes de gerar"
- [ ] Code-behind apenas `InitializeComponent()`

**Verify:** `dotnet build` → 0 erros; painel exibe erros e avisos corretamente agrupados

---

### T39: Criar MainWindow e navegação principal · G4-Integração · ⏱️ 2h

**Descrição:** Montar a janela principal com navegação entre as seções do sistema.

**Onde:** `src/GeradorSD.WPF/MainWindow.xaml`, `src/GeradorSD.WPF/ViewModels/MainViewModel.cs`

**Depende de:** T35, T36, T37, T38

**Feito quando:**
- [ ] MainWindow com ContentControl navegável entre seções
- [ ] Navegação por abas ou menu lateral seguindo `docs/Padroes_Empresa/03-Layout/`
- [ ] StatusBar na parte inferior com contadores e estado
- [ ] `MainViewModel` orquestra navegação entre ViewModels
- [ ] Inicialização do DI e carregamento automático do empregador salvo
- [ ] `dotnet build` → 0 erros; aplicação inicia sem erros de DI

**Verify:** Aplicação inicia, navega entre seções, empregador carregado automaticamente

---

### T40: Validação visual e accessibility pass · G4-Integração · ⏱️ 1h30

**Descrição:** Revisão final de todas as Views para garantir conformidade com Design System e acessibilidade.

**Onde:** Todas as Views em `src/GeradorSD.WPF/Views/`

**Depende de:** T39

**Skill:** `wpf-validate-patterns`

**Feito quando:**
- [ ] Zero valores hardcoded de cor, fonte ou tamanho em qualquer View
- [ ] Todo botão de ícone tem ToolTip
- [ ] Tab order correto em todos os formulários
- [ ] `AutomationProperties.Name` definido em botões de ação
- [ ] Todos os ScrollViewers de formulário com `HorizontalScrollBarVisibility="Disabled"`
- [ ] Todos os ComboBox com `TextSearch.TextPath` definido

**Verify:** Executar skill `wpf-validate-patterns` e `wpf-check-antipatterns` → 0 bloqueadores

---

### T41: Testes de ViewModel completos · G5-Validação · ⏱️ 1h30

**Descrição:** Executar a suite completa de testes e validar resultados.

**Depende de:** T40

**Feito quando:**
- [ ] `dotnet test --filter "ViewModel"` → todos verdes ✅
- [ ] `dotnet test` (suite completa) → todos verdes ✅
- [ ] Skill `wpf-review-code` executado nas Views principais → sem bloqueadores
- [ ] Aplicação funciona end-to-end: adicionar empregador → adicionar trabalhador → validar → ver painel

**Verify:** `dotnet test` → 100% green; app funciona manualmente conforme critérios de aceite

---

## Estimativa Total (Interface WPF)

| Grupo | Tasks | Horas estimadas |
|-------|-------|-----------------|
| G1 - Foundation | T24–T26 | ~8h |
| G2 - Testes VM | T27–T30 | ~6h (paralelo → ~2h) |
| G3 - Implementação | T31–T38 | ~19h (paralelo → ~7h) |
| G4 - Integração | T39–T40 | ~3h30 |
| G5 - Validação | T41 | ~1h30 |
| **Total** | **18 tasks** | **~38h estimadas / ~15h com paralelismo** |

---

## Skills por Task

| Task | Skill |
|------|-------|
| T24, T25 | `wpf-apply-design-system` |
| T26 | `wpf-create-viewmodel` |
| T31–T34 | `wpf-create-viewmodel` |
| T35–T38 | `wpf-create-view` |
| T40 | `wpf-validate-patterns` + `wpf-check-antipatterns` |
| T41 | `wpf-review-code` + `code-review` |
