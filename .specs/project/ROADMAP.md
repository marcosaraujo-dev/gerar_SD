# Roadmap — Gerador de Arquivo .SD

**Current Milestone:** M1 — Motor e Validação
**Status:** Planning

---

## M1 — Fundação e Motor SD

**Goal:** Engine de geração do .SD funcionando com testes, sem UI
**Target:** Código compilável, testes verdes, geração correta do arquivo posicional

### Features

**Infraestrutura do Projeto** - PLANNED

- Setup do projeto WPF (.NET Framework 4.8)
- Configuração de DI (Microsoft.Extensions.DependencyInjection)
- Theme/ com tokens do Design System (Colors, Typography, Spacing, All)
- Controls/ com estilos de botões, inputs, DataGrid, alertas
- ViewModelBase herdando de ObservableObject (CommunityToolkit.Mvvm)
- Configuração do Serilog para logging em arquivo

**Motor de Geração .SD** - PLANNED

- Modelos de domínio: `Empregador`, `Trabalhador`, `ArquivoSD`
- Value Objects: `IdentificadorEmpresa`, `CpfTrabalhador`, `ValorSalarial`
- `SdFileEngine`: geração das linhas posicionais (cabeçalho, trabalhador, trailler)
- Formatadores: `CampoNumerico.Formatar()`, `CampoAlfanumerico.Formatar()`, `ValorMonetario.Converter()`
- Testes unitários cobrindo todos os campos e alinhamentos

**Motor de Validação** - PLANNED

- `ValidationEngine` com distinção `ErroValidacao` (bloqueia) vs `AvisoValidacao` (confirmar)
- Validadores por domínio: `CpfValidator`, `DataValidator`, `DependenciaCtpsValidator`, `DependenciaBancariaValidator`
- `ResultadoValidacao` com lista de erros e avisos agrupados por trabalhador
- Testes unitários cobrindo todos os cenários dos critérios de aceite

---

## M2 — Interface WPF

**Goal:** UI completa seguindo Design System da empresa, MVVM estrito

### Features

**Tela Principal (Shell)** - PLANNED

- MainWindow com navegação entre seções
- Menu lateral ou breadcrumb de navegação
- StatusBar com contador de trabalhadores e estado atual
- Aplicação do Theme/ em toda a janela

**Cadastro do Empregador** - PLANNED

- `EmpregadorView` + `EmpregadorViewModel`
- Campos: tipo identificador (ComboBox), número identificador, CAEPF (condicional)
- Persistência local em JSON (salvar/carregar automaticamente)
- Validação em tempo real com feedback visual

**Gestão de Trabalhadores** - PLANNED

- `TrabalhadorListView` com DataGrid (listagem, seleção, ações)
- `TrabalhadorFormView` com formulário completo (35+ campos em seções)
- Edição inline / modal de formulário
- Indicador visual de erro/aviso por trabalhador na lista

**Painel de Inconsistências** - PLANNED

- `InconsistenciasView` com lista agrupada por trabalhador
- Distinção visual: ícone vermelho (erro) vs amarelo (aviso)
- Botão "Gerar mesmo assim" habilitado somente quando há apenas avisos
- Diálogo de confirmação listando todos os avisos antes de gerar

---

## M3 — Importação e Geração

**Goal:** Importação em lote e geração/download do arquivo .SD

### Features

**Importação JSON** - PLANNED

- Importação de arquivo `.json` com 1 ou N trabalhadores (schema do `dados.json`)
- Campo `empresa` opcional no JSON: substitui empregador atual se presente
- Conversão automática: `meses_suspensao` → `CargaHoraria`, valores posicionais → decimal
- Exportação do estado atual para JSON (salvar sessão / compartilhar)
- Roundtrip garantido: exportar + reimportar = dados idênticos

**Importação CSV/Excel** - PLANNED

- Seleção de arquivo via OpenFileDialog
- Suporte a .csv (CsvHelper) e .xlsx (ClosedXML)
- Mapeamento automático de colunas pelo nome do header
- Relatório de importação: N importados, M com erros (por linha + campo + motivo)
- Preview dos dados antes de confirmar importação

**Geração e Download** - PLANNED

- Botão "Gerar Arquivo .SD" na toolbar principal
- Validação final antes de gerar (bloquear se erros, confirmar se avisos)
- Progresso visual para arquivos grandes (LoadingService)
- SaveFileDialog com nome sugerido: `bolsa_qualificacao_YYYYMMDD.SD`
- Confirmação pós-geração com contagem de registros

---

## M4 — Qualidade e POC HTML

**Goal:** Cobertura de testes adequada e documentação visual

### Features

**POC HTML Design System** - PLANNED

- Página HTML estática demonstrando o Design System aplicado
- Paleta de cores, tipografia, botões, formulários, badges, alertas
- Exemplo visual do formulário de trabalhador

**Testes de Integração e E2E** - PLANNED

- Testes de integração: geração completa de arquivo com dados reais
- Verificação de integridade: todas as linhas com 450 chars
- Testes de importação CSV/Excel com planilha de exemplo

---

## Future Considerations

- Histórico de sessões (reabrir último arquivo gerado)
- Templates de trabalhador (preencher campos comuns)
- **Busca de funcionários em banco de dados**: conectar a um banco SQL/Btrieve para pesquisar e importar dados de funcionários diretamente do sistema de folha, evitando reentrada de dados
- Integração com sistemas de folha (importação automática via API ou arquivo exportado)
- Versão web complementar para acesso remoto
- Suporte a múltiplas versões do leiaute (caso governo atualize)
