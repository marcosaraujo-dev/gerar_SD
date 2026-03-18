# Arquitetura — Gerador de Arquivo .SD
### Bolsa de Qualificação Profissional

**Versão:** 1.0
**Data:** 2026-03-18
**Tecnologia:** .NET Framework 4.8 + WPF + MVVM

---

## Indice

1. [Visao Geral da Arquitetura](#1-visao-geral-da-arquitetura)
2. [Decisoes Arquiteturais (ADRs)](#2-decisoes-arquiteturais-adrs)
3. [Estrutura de Projetos e Namespaces](#3-estrutura-de-projetos-e-namespaces)
4. [Camadas da Aplicacao](#4-camadas-da-aplicacao)
5. [Modelo de Dominio](#5-modelo-de-dominio)
6. [Fluxo de Dados](#6-fluxo-de-dados)
7. [Componentes Principais](#7-componentes-principais)
8. [Estrutura de Pastas](#8-estrutura-de-pastas)
9. [Padrao de Validacao](#9-padrao-de-validacao)
10. [Estrategia de Testes](#10-estrategia-de-testes)
11. [Design System WPF](#11-design-system-wpf)
12. [Observabilidade e Logging](#12-observabilidade-e-logging)
13. [Mapeamento Use Cases para Arquitetura](#13-mapeamento-use-cases-para-arquitetura)

---

## 1. Visao Geral da Arquitetura

### 1.1 Diagrama da Solucao

```
+------------------------------------------------------------------+
|            Cgs.GeradorSd  (Solucao Visual Studio)               |
+------------------------------------------------------------------+
|                                                                  |
|  +------------------------+   +------------------------------+   |
|  | Cgs.GeradorSd.Domain   |   | Cgs.GeradorSd.Application   |   |
|  |                        |   |                              |   |
|  | Entidades:             |   | Casos de Uso:                |   |
|  |   Empregador           |   |   GerarArquivoSdUseCase      |   |
|  |   Trabalhador          |   |   ValidarDadosUseCase        |   |
|  |   ArquivoSd            |   |   ImportarTrabalhadores      |   |
|  |   ResultadoValidacao   |   |   SalvarSessaoUseCase        |   |
|  |                        |   |   CarregarSessaoUseCase      |   |
|  | Value Objects:         |   |                              |   |
|  |   Cpf                  |   | Services:                    |   |
|  |   IdentificadorEmpresa |   |   ValidationEngine           |   |
|  |   ValorMonetario       |   |   SdFileEngine               |   |
|  |   DataSd               |   |                              |   |
|  |   DadosBancarios       |   | Interfaces:                  |   |
|  |   DadosCtps            |   |   IValidationEngine          |   |
|  |                        |   |   ISdFileEngine              |   |
|  | Interfaces:            |   |   IEmpregadorRepository      |   |
|  |   IEmpregadorRepo      |   |   IWorkerImportService       |   |
|  |   ILoggingService      |   |   ILoggingService            |   |
|  |   IArquivoSdService    |   |   IDialogService             |   |
|  |                        |   |                              |   |
|  | Enums:                 |   | DTOs:                        |   |
|  |   TipoIdentificador    |   |   EmpregadorDto              |   |
|  |   TipoConta            |   |   TrabalhadorDto             |   |
|  |   SeveridadeInconsist. |   |   ResultadoValidacaoDto      |   |
|  |   CargaHoraria         |   |   ImportacaoResultadoDto     |   |
|  |   Sexo                 |   |                              |   |
|  +------------------------+   +------------------------------+   |
|            ^                               |                     |
|            |  depende de                   | depende de          |
|            |                               v                     |
|  +------------------------+   +------------------------------+   |
|  | Cgs.GeradorSd.Infrastr.|   | Cgs.GeradorSd.Presentation  |   |
|  |                        |   |                              |   |
|  | Repositorios:          |   | Views (XAML):                |   |
|  |   EmpregadorRepository |   |   MainWindow                 |   |
|  |   SessaoJsonRepository |   |   TrabalhadorFormView        |   |
|  |                        |   |   InconsistenciasView        |   |
|  | Servicos:              |   |   ImportacaoView             |   |
|  |   WorkerImportService  |   |   ConfiguracaoView           |   |
|  |   FileDialogService    |   |                              |   |
|  |   LoggingService       |   | ViewModels:                  |   |
|  |   LoadingService       |   |   MainViewModel              |   |
|  |                        |   |   TrabalhadorFormViewModel   |   |
|  | Persistencia:          |   |   InconsistenciasViewModel   |   |
|  |   sessao.json          |   |   ImportacaoViewModel        |   |
|  |   logs/                |   |                              |   |
|  +------------------------+   | Converters:                  |   |
|                               |   BoolToVisibility           |   |
|  +-----------------------------+  SeveridadeToColor          |   |
|  | Cgs.GeradorSd.Shared        |  SeveridadeToIcon           |   |
|  |                             |                              |   |
|  | Constants, Extensions,      +------------------------------+   |
|  | Helpers, Validators base    |                                  |
|  +-----------------------------+                                  |
+------------------------------------------------------------------+
```

### 1.2 Regra de Dependencia

```
Presentation --> Application --> Domain <-- Infrastructure
```

- **Domain**: nenhuma dependencia externa. Nucleo imutavel.
- **Application**: depende apenas de Domain (interfaces). Sem WPF, sem IO.
- **Infrastructure**: implementa as interfaces do Domain. Depende de Domain.
- **Presentation**: depende de Application (Use Cases e DTOs). Depende de Infrastructure (via DI).
- **Shared**: utilitarios sem dependencias de camada.

### 1.3 Classificacao de Complexidade

```
Decision Tree:

Regras de negocio complexas?            SIM  (RN-01 a RN-09, interdependencias)
Multiplos contextos?                    NAO  (contexto unico: geracao SD)
Comunicacao assincrona?                 NAO  (aplicacao desktop local)
Equipe > 10 devs?                       NAO
Alta volumetria?                        NAO

Resultado: 1 SIM de 5 --> ARQUITETURA EM CAMADAS SIMPLES
           Sem Domain Events, sem CQRS, sem Message Broker
```

---

## 2. Decisoes Arquiteturais (ADRs)

### ADR-001: Tecnologia de Interface — WPF (.NET Framework 4.8)

**Status:** Aceito
**Contexto:** Aplicacao desktop Windows para uso interno por operadores de RH.
**Decisao:** WPF com .NET Framework 4.8.
**Use Cases suportados:** Todos os UCs (UC-01 a UC-05).
**Alternativas consideradas:** WinForms (sem MVVM nativo), WPF .NET 8 (incompativel com ambiente legado), Blazor Desktop (MAUI — sobrecarga desnecessaria).
**Consequencias positivas:** Suporte a databinding bidirecional, MVVM nativo, DatePicker, DataGrid, FileDialog nativos. Ambiente .NET Framework 4.8 amplamente compativel com parque corporativo.
**Consequencias negativas:** Nao portavel para Linux/Mac (nao e requisito).

---

### ADR-002: Padrao de Apresentacao — MVVM com CommunityToolkit.Mvvm

**Status:** Aceito
**Contexto:** WPF exige separacao entre UI e logica para testabilidade.
**Decisao:** MVVM com CommunityToolkit.Mvvm 8.x. ViewModels herdam de `ViewModelBase`. Properties com `SetProperty()`. Commands com `IAsyncRelayCommand` e `IRelayCommand`.
**Use Cases suportados:** Todos.
**Alternativas consideradas:** Caliburn.Micro (pago em versoes avancadas), Prism (sobrecarga para app de contexto unico).
**Consequencias positivas:** Source generators reduzem boilerplate. INotifyPropertyChanged automatico. Testabilidade total dos ViewModels sem instanciar UI.
**Consequencias negativas:** Versao 8.x requer NuGet adicional.

---

### ADR-003: Persistencia Local — JSON (System.Text.Json)

**Status:** Aceito
**Contexto:** Sistema desktop sem servidor. Dados do empregador devem persistir entre sessoes.
**Decisao:** Persistencia em arquivo `sessao.json` via `System.Text.Json` (built-in no .NET).
**Use Cases suportados:** UC-04 (salvar sessao), UC-05 (retomar sessao).
**Alternativas consideradas:** SQLite (sobrecarga para volume pequeno), Newtonsoft.Json (pago para licencas comerciais — evitado por padrao da empresa).
**Consequencias positivas:** Zero dependencias extras. Legivel pelo usuario. Backup manual simples.
**Consequencias negativas:** Sem transacoes. Arquivo pode ser corrompido em queda de energia (mitigado com escrita atomica via arquivo temporario + rename).

---

### ADR-004: Logging — Serilog com sink de arquivo

**Status:** Aceito
**Contexto:** Regra obrigatoria do projeto (02-logging-and-observability.md).
**Decisao:** Serilog com `Serilog.Sinks.File`. Arquivo rotacionado diariamente. Retencao de 30 dias.
**Use Cases suportados:** Todos (observabilidade transversal).
**Alternativas consideradas:** NLog (configuracao mais verbosa), log customizado (reinventar a roda).
**Consequencias positivas:** Structured logging. Rolling file automatico. Zero custo.

---

### ADR-005: Importacao de Planilha — CsvHelper + ClosedXml

**Status:** Aceito
**Contexto:** UC-03 exige importacao de CSV e Excel.
**Decisao:** `CsvHelper` para CSV, `ClosedXML` para XLSX. Ambos gratuitos (MIT/MIT).
**Use Cases suportados:** UC-03 (importar trabalhadores em lote).
**Alternativas consideradas:** EPPlus (licenca comercial — proibida pelo padrao da empresa), ExcelDataReader (apenas leitura, sem escrita — suficiente aqui).
**Consequencias positivas:** CsvHelper tem mapeamento por colunas nomeadas. ClosedXML e amplamente usado na comunidade .NET.
**Consequencias negativas:** Duas dependencias para suporte completo.

---

### ADR-006: Validacao — Dois niveis (Erro vs Aviso)

**Status:** Aceito
**Contexto:** Requisito de negocio: usuario pode gerar arquivo com avisos, mas nao com erros criticos.
**Decisao:** `InconsistenciaValidacao` tem propriedade `Severidade` com dois valores: `Erro` (bloqueia geracao) e `Aviso` (exige confirmacao). Engine retorna lista acumulada. ViewModel decide o fluxo com base nas severidades presentes.
**Use Cases suportados:** UC-02 (validar dados), UC-01 (gerar arquivo com confirmacao).
**Alternativas consideradas:** Apenas erros (perde flexibilidade exigida pelo negocio), excecoes por campo (fail-fast — viola o padrao do projeto).
**Consequencias positivas:** Usuario ve todos os problemas de uma vez. Aviso nao impede trabalho. Consistente com o Result Pattern do projeto.

---

### ADR-007: Sem AutoMapper — Mapeamento Manual

**Status:** Aceito
**Contexto:** AutoMapper e pago para uso comercial (proibido pelo padrao 00-project-standards.md).
**Decisao:** Mapeamento manual via metodos estaticos em classes `Mapper` por dominio (ex: `TrabalhadorMapper`).
**Consequencias positivas:** Zero dependencias pagas. Mapeamento explicito e rastreavel.
**Consequencias negativas:** Mais codigo boilerplate (mitigado com metodos de extensao).

---

## 3. Estrutura de Projetos e Namespaces

```
Solucao: Cgs.GeradorSd

Projetos:
+------------------------------------------+------------------+
| Projeto                                  | Framework        |
+------------------------------------------+------------------+
| Cgs.GeradorSd.Domain                     | .NET Std 2.0 (*)  |
| Cgs.GeradorSd.Application                | .NET Std 2.0 (*) |
| Cgs.GeradorSd.Infrastructure             | .NET Fwk 4.8     |
| Cgs.GeradorSd.Presentation               | .NET Fwk 4.8 WPF |
| Cgs.GeradorSd.Shared                     | .NET Std 2.0 (*) |
| Cgs.GeradorSd.Domain.Tests               | .NET Fwk 4.8     |
| Cgs.GeradorSd.Application.Tests          | .NET Fwk 4.8     |
+------------------------------------------+------------------+

(*) .NET Standard 2.0 e compativel com .NET Framework 4.8,
    garante que Domain e Application nao adquiram dependencias WPF.
```

### Referencias entre Projetos

```
Presentation  --> Application, Infrastructure, Shared
Application   --> Domain, Shared
Infrastructure--> Domain, Shared
Domain        --> Shared (apenas tipos basicos)
Shared        --> (sem referencias internas)

Tests:
Domain.Tests       --> Domain, Shared
Application.Tests  --> Application, Domain, Shared
```

---

## 4. Camadas da Aplicacao

### 4.1 Domain Layer — `Cgs.GeradorSd.Domain`

Nucleo do sistema. Nenhuma dependencia de framework ou biblioteca externa.

**Responsabilidades:**
- Definir as entidades de negocio e seus invariantes
- Definir Value Objects com validacao interna
- Definir interfaces que a Infrastructure deve implementar
- Definir enums do dominio

**O que NAO entra aqui:**
- Nenhuma referencia a WPF, System.IO, Entity Framework, Json, etc.
- Nenhuma logica de persistencia ou apresentacao

### 4.2 Application Layer — `Cgs.GeradorSd.Application`

Orquestra os casos de uso. Depende apenas do Domain.

**Responsabilidades:**
- Implementar os Use Cases como classes dedicadas
- Validar entradas antes de chamar o Domain
- Acumular inconsistencias usando o Result Pattern
- Definir DTOs de entrada e saida
- Definir interfaces de servicos externos (IDialogService, ILoggingService)

**O que NAO entra aqui:**
- Nenhuma implementacao de repositorio ou IO
- Nenhuma referencia a WPF ou controles UI

### 4.3 Infrastructure Layer — `Cgs.GeradorSd.Infrastructure`

Implementa as interfaces definidas no Domain e na Application.

**Responsabilidades:**
- `EmpregadorRepository`: persistencia em JSON local
- `WorkerImportService`: leitura de CSV e Excel
- `LoggingService`: wrapper do Serilog
- `FileDialogService`: abertura de SaveFileDialog e OpenFileDialog
- `LoadingService`: gerencia overlay de carregamento

### 4.4 Presentation Layer — `Cgs.GeradorSd.Presentation`

Interface WPF. Depende da Application via injecao de dependencia.

**Responsabilidades:**
- Views XAML com data binding
- ViewModels herdam de `ViewModelBase`
- Converters de valor para a UI
- Bootstrapping da aplicacao e composicao de DI (App.xaml.cs)
- Recursos visuais: Theme/, Controls/

### 4.5 Shared Layer — `Cgs.GeradorSd.Shared`

Utilitarios sem pertencimento a camada especifica.

**Responsabilidades:**
- Constantes globais (UFs validas, valores de carga horaria, etc.)
- Metodos de extensao (string, decimal)
- Helpers de formatacao posicional

---

## 5. Modelo de Dominio

### 5.1 Entidades

```csharp
// Raiz de agregado: representa o empregador que solicita a bolsa
public class Empregador
{
    public TipoIdentificador TipoIdentificador { get; private set; }
    public IdentificadorEmpresa Identificador  { get; private set; }

    // Invariante: identificador deve ser compativel com o tipo
    public static Result<Empregador> Criar(int tipoIdentificador, string identificador);
}

// Entidade: um trabalhador por registro tipo 01 no arquivo SD
public class Trabalhador
{
    public Guid Id                       { get; private set; }
    public string Nome                   { get; private set; } // max 40
    public string NomeMae                { get; private set; } // max 40
    public Cpf Cpf                       { get; private set; }
    public DataSd DataNascimento         { get; private set; }
    public Sexo Sexo                     { get; private set; }
    public int GrauInstrucao             { get; private set; } // 01-12
    public Endereco Endereco             { get; private set; }
    public Telefone? Telefone            { get; private set; }
    public DadosCtps? DadosCtps         { get; private set; }
    public DataSd DataAdmissao           { get; private set; }
    public PeriodoSuspensao Suspensao    { get; private set; }
    public string Cbo                    { get; private set; } // 6 digitos
    public string NumeroProcesso         { get; private set; } // max 23
    public CargaHoraria CargaHoraria     { get; private set; }
    public int Percentual                { get; private set; }
    public Salario UltimoSalario         { get; private set; }
    public Salario? PenultimoSalario     { get; private set; }
    public Salario? AntepenultimoSalario { get; private set; }
    public DadosBancarios? Banco         { get; private set; }
    public string? Caepf                 { get; private set; } // 14 digitos

    public static Result<Trabalhador> Criar(TrabalhadorDto dto);
}

// Representa o arquivo SD pronto para escrita em disco
public class ArquivoSd
{
    public Empregador Empregador         { get; private set; }
    public IReadOnlyList<Trabalhador> Trabalhadores { get; private set; }
    public string Conteudo               { get; private set; } // texto final 450 chars/linha
    public int TotalLinhas               { get; private set; }

    // Invariante: toda linha tem exatamente 450 chars
    public static Result<ArquivoSd> Montar(Empregador emp, IList<Trabalhador> trabalhadores);
}
```

### 5.2 Value Objects

```csharp
// CPF com validacao de digitos verificadores
public class Cpf : ValueObject
{
    public string Numero { get; }   // 11 digitos, sem formatacao

    public static Result<Cpf> Criar(string valor);
    public string FormatarPosicional() => Numero.PadLeft(11, '0');
}

// Identificador do empregador (CNPJ/CEI/CPF) — sempre 14 chars com zeros
public class IdentificadorEmpresa : ValueObject
{
    public string Numero { get; }   // 14 digitos

    public static Result<IdentificadorEmpresa> Criar(string valor, TipoIdentificador tipo);
    public string FormatarPosicional() => Numero;
}

// Data no formato SD: DDMMAAAA — com validacao de data real
public class DataSd : ValueObject
{
    public DateTime Valor { get; }

    public static Result<DataSd> Criar(string ddmmaaaa);
    public static Result<DataSd> CriarDeDateTime(DateTime data);
    public string FormatarPosicional() => Valor.ToString("ddMMyyyy");
}

// Valor monetario com conversao para centavos implicitos
public class ValorMonetario : ValueObject
{
    public decimal Reais { get; }

    public static Result<ValorMonetario> Criar(decimal valor);
    // 2500.80 -> "0000250080"
    public string FormatarPosicional() =>
        ((long)(Reais * 100)).ToString().PadLeft(10, '0');
}

// Par (mes, valor) para salarios
public class Salario : ValueObject
{
    public int Mes        { get; } // 01-12
    public ValorMonetario Valor { get; }

    public static Result<Salario> Criar(int mes, decimal valor);
}

// Tres campos CTPS interdependentes (RN-01)
public class DadosCtps : ValueObject
{
    public string Numero { get; }  // 8 digitos
    public string Serie  { get; }  // 5 digitos
    public string Uf     { get; }  // 2 chars

    // Invariante: os tres campos sao obrigatorios entre si
    public static Result<DadosCtps> Criar(string numero, string serie, string uf);
}

// Cinco campos bancarios interdependentes (RN-02)
public class DadosBancarios : ValueObject
{
    public string CodigoBanco  { get; }  // 3 digitos
    public TipoConta TipoConta { get; }  // 0=corrente, 1=poupanca
    public string Agencia      { get; }  // 4 digitos
    public string DvAgencia    { get; }  // 1 char, pode ser branco
    public string Conta        { get; }  // 12 digitos
    public string DvConta      { get; }  // 1 char

    // Invariante: todos obrigatorios entre si (RN-02); conta salario proibida (RN-05)
    public static Result<DadosBancarios> Criar(
        string banco, int tipo, string agencia, string dvAgencia,
        string conta, string dvConta);
}

// Periodo de suspensao com validacao fim >= inicio
public class PeriodoSuspensao : ValueObject
{
    public DataSd Inicio { get; }
    public DataSd Fim    { get; }

    public static Result<PeriodoSuspensao> Criar(DataSd inicio, DataSd fim);
}

// Endereco completo do trabalhador
public class Endereco : ValueObject
{
    public string Logradouro       { get; }  // max 40
    public string NumeroLogradouro { get; }  // max 5 (zeros a esq. no SD)
    public string Bairro           { get; }  // max 60
    public string? Complemento    { get; }  // max 12
    public string Cep              { get; }  // 8 digitos numericos

    public static Result<Endereco> Criar(
        string logradouro, string numero, string bairro,
        string? complemento, string cep);
}
```

### 5.3 Enums

```csharp
public enum TipoIdentificador
{
    Cnpj = 1,
    Cei  = 2,
    Cpf  = 3
}

public enum TipoConta
{
    Corrente  = 0,
    Poupanca  = 1
}

public enum Sexo
{
    Masculino = 1,
    Feminino  = 2
}

public enum CargaHoraria
{
    DoisMeses    = 120,
    TresMeses    = 180,
    QuatroMeses  = 240,
    CincoMeses   = 300
}

// Classifica cada inconsistencia encontrada pela ValidationEngine
public enum SeveridadeInconsistencia
{
    Erro,   // Bloqueia a geracao do arquivo
    Aviso   // Exige confirmacao do usuario, mas nao bloqueia
}
```

### 5.4 Interfaces do Domain

```csharp
// Persistencia do empregador e da sessao de trabalho atual
public interface IEmpregadorRepository
{
    Task<Empregador?> CarregarAsync();
    Task SalvarAsync(Empregador empregador);
}

// Persistencia da lista de trabalhadores da sessao atual
public interface ISessaoRepository
{
    Task<IList<TrabalhadorDto>> CarregarTrabalhadoressAsync();
    Task SalvarTrabalhadoressAsync(IList<TrabalhadorDto> trabalhadores);
    Task LimparAsync();
}

// Logging estruturado
public interface ILoggingService
{
    Task LogInfoAsync(string source, string action, string message, object? details = null);
    Task LogWarningAsync(string source, string action, string message, object? details = null);
    Task LogErrorAsync(string source, Exception ex, string message);
}
```

### 5.5 Diagrama de Relacionamentos

```
Empregador
    |
    +-- IdentificadorEmpresa (VO)
    +-- TipoIdentificador (Enum)

ArquivoSd
    |
    +-- Empregador (1)
    +-- Trabalhador (0..N)
    |       |
    |       +-- Cpf (VO)
    |       +-- DataSd (VO) [nascimento, admissao]
    |       +-- Sexo (Enum)
    |       +-- Endereco (VO)
    |       |       +-- Cep
    |       +-- Telefone? (VO)
    |       +-- DadosCtps? (VO)  ← RN-01
    |       +-- PeriodoSuspensao (VO)
    |       |       +-- DataSd inicio
    |       |       +-- DataSd fim
    |       +-- Salario (VO) [ultimo, penultimo?, antepenultimo?]
    |       |       +-- ValorMonetario (VO) ← RN-08
    |       +-- DadosBancarios? (VO) ← RN-02, RN-05
    |       +-- Caepf? ← RN-03
    |       +-- CargaHoraria (Enum) ← RN-09
    |
    +-- Conteudo: string (450 chars/linha, CRLF, UTF-8)
```

---

## 6. Fluxo de Dados

### 6.1 Fluxo de Validacao e Geracao

```
[Usuario clica "Gerar Arquivo"]
         |
         v
+--------------------+
| MainViewModel      |
| .GerarArquivoAsync |
+--------------------+
         |
         v
+------------------------------+
| LoadingService.Show()        |
+------------------------------+
         |
         v
+------------------------------+
| GerarArquivoSdUseCase        |
|   .ExecutarAsync()           |
+------------------------------+
         |
         +---------> ValidarDadosUseCase.ExecutarAsync()
         |                    |
         |                    v
         |           +---------------------------+
         |           | ValidationEngine          |
         |           |   ValidarEmpregador()     |
         |           |   ValidarTrabalhadores()  |
         |           |     Para cada trabalhador:|
         |           |       Cpf.Criar()         |
         |           |       DataSd.Criar()      |
         |           |       DadosCtps.Criar()   |
         |           |       DadosBancarios.Criar|
         |           |       ...                 |
         |           +---------------------------+
         |                    |
         |                    v
         |           +---------------------------+
         |           | List<InconsistenciaValidacao> |
         |           | (Severidade: Erro | Aviso) |
         |           +---------------------------+
         |                    |
         |          +---------+----------+
         |          |                    |
         |      tem Erros?           tem Avisos apenas?
         |          |                    |
         |          v                    v
         |    [Retornar Falha]    [Mostrar dialogo
         |    [Exibir erros]       de confirmacao]
         |                               |
         |                      Usuario confirma?
         |                        |          |
         |                       SIM        NAO
         |                        |          |
         |                        |     [Abortar]
         |                        |
         v<-----------------------+
+------------------------------+
| SdFileEngine                 |
|   .GerarConteudo()           |
|     GerarLinhaCabecalho()    |
|     Para cada trabalhador:   |
|       GerarLinhaTrabalhador()|
|     GerarLinhaTrailler()     |
|     VerificarIntegridade()   |
+------------------------------+
         |
         v
+------------------------------+
| FileDialogService            |
|   .SalvarArquivoAsync()      |
|   (SaveFileDialog WPF)       |
+------------------------------+
         |
         v
+------------------------------+
| LoggingService               |
|   .LogInfoAsync("ArquivoSD", |
|    "ArquivoGerado", ...)     |
+------------------------------+
         |
         v
+------------------------------+
| LoadingService.Hide()        |
| MainViewModel atualiza       |
| StatusMessage                |
+------------------------------+
```

### 6.2 Fluxo de Importacao em Lote

```
[Usuario clica "Importar Planilha"]
         |
         v
+------------------------------+
| ImportacaoViewModel          |
| .ImportarAsync               |
+------------------------------+
         |
         v
+------------------------------+
| FileDialogService            |
|   .AbrirArquivoAsync()       |
|   (OpenFileDialog)           |
+------------------------------+
         |
         v
+------------------------------+
| WorkerImportService          |
|   .ImportarAsync(caminho)    |
|     DetectarFormato()        |  ← .csv ou .xlsx
|     LerColunas()             |
|     ValidarColunas()         |
|     Para cada linha:         |
|       MapearParaDto()        |
|       ValidarDto()           |
|       Classificar: ok/erro   |
+------------------------------+
         |
         v
+--------------------------------------------+
| ImportacaoResultadoDto                     |
|   TrabalhadoressImportados: List<Trab.Dto> |
|   Erros: List<ErrroImportacaoDto>          |
|   TotalLinhas: int                         |
|   TotalImportados: int                     |
|   TotalComErro: int                        |
+--------------------------------------------+
         |
         v
+------------------------------+
| ImportacaoViewModel          |
|   Exibe resumo na tela       |
|   Usuario confirma           |
|   Adiciona a lista principal |
+------------------------------+
```

### 6.3 Diagrama de Estados da UI

```
[INICIAL]
   Empregador nao configurado
   BotaoGerarArquivo: desabilitado
   BotaoImportar: desabilitado
         |
         | Usuario preenche dados do empregador
         v
[EMPREGADOR CONFIGURADO]
   BotaoGerarArquivo: desabilitado (sem trabalhadores)
   BotaoImportar: habilitado
         |
         | Usuario adiciona trabalhador ou importa planilha
         v
[TRABALHADORES ADICIONADOS]
   BotaoGerarArquivo: habilitado
         |
         | Usuario clica "Validar" ou "Gerar Arquivo"
         v
[VALIDANDO]
   Loading overlay visivel
         |
         +-- tem Erros ---------> [ESTADO DE ERRO]
         |                            Painel de inconsistencias visivel
         |                            Badge vermelho com contagem
         |                            Botao gerar desabilitado
         |                                |
         |                            Usuario corrige
         |                                |
         |                                v
         |                        [TRABALHADORES ADICIONADOS] (loop)
         |
         +-- tem Avisos apenas -> [CONFIRMACAO DE AVISOS]
         |                            Dialogo modal com lista de avisos
         |                            "Deseja gerar mesmo assim?"
         |                                |
         |                            Usuario confirma
         |                                |
         +-- sem inconsistencias ---------+
                                          v
                                  [GERANDO ARQUIVO]
                                  Loading overlay visivel
                                          |
                                          v
                                  [ARQUIVO GERADO]
                                  Mensagem de sucesso
                                  Caminho do arquivo exibido
```

---

## 7. Componentes Principais

### 7.1 SdFileEngine — Motor de Geracao do Arquivo Posicional

**Namespace:** `Cgs.GeradorSd.Application.Services`
**Interface:** `ISdFileEngine`

**Responsabilidade:** Converter entidades de dominio em linhas de texto posicional de 450 caracteres.

```
ISdFileEngine
    |
    +-- GerarConteudo(Empregador, IList<Trabalhador>) : Result<string>
    |       |
    |       +-- GerarLinhaCabecalho(Empregador) : string
    |       |       Pos 1-2:   "00"
    |       |       Pos 3:     tipoIdentificador
    |       |       Pos 4-17:  identificador.PadLeft(14,'0')
    |       |       Pos 18-20: "001"
    |       |       Pos 21-450: ' '.Repeat(430)
    |       |
    |       +-- GerarLinhaTrabalhador(Trabalhador) : string
    |       |       Aplica zfill e ljust por campo conforme spec-tecnica.md
    |       |       Verifica len == 450 antes de retornar
    |       |
    |       +-- GerarLinhaTrailler(int total) : string
    |       |       Pos 1-2: "99"
    |       |       Pos 3-7: total.ToString().PadLeft(5,'0')
    |       |       Pos 8-450: ' '.Repeat(443)
    |       |
    |       +-- VerificarIntegridade(List<string> linhas) : bool
    |               Todas as linhas tem 450 chars?
    |               Linha 0 comeca com "00"?
    |               Ultima linha comeca com "99"?
    |               Contagem do trailler bate com len(linhas) - 2?
```

**Invariante critica:** Cada linha deve ter exatamente 450 caracteres. O metodo lanca `DomainException` se a verificacao falhar (indica bug de implementacao, nao erro de usuario).

**Transformacoes posicionais:**
```
Tipo N (numerico)   -> valor.ToString().PadLeft(tamanho, '0')
Tipo A (alfanum.)   -> valor.PadRight(tamanho, ' ')  [exceto Nro Logradouro: PadLeft('0')]
Filler              -> new string(' ', tamanho)
Data                -> DataSd.FormatarPosicional()   (DDMMAAAA)
Valor monetario     -> ValorMonetario.FormatarPosicional() (centavos implicitos, zfill 10)
```

---

### 7.2 ValidationEngine — Motor de Validacao Acumulada

**Namespace:** `Cgs.GeradorSd.Application.Services`
**Interface:** `IValidationEngine`

**Responsabilidade:** Executar todas as regras de negocio (RN-01 a RN-09) e acumular inconsistencias sem fail-fast.

```
IValidationEngine
    |
    +-- ValidarAsync(Empregador, IList<TrabalhadorDto>)
    |       : Task<List<InconsistenciaValidacao>>
    |
    +-- ValidarEmpregador(Empregador)
    |       : List<InconsistenciaValidacao>
    |       Regras: tipo valido, identificador numerico, tamanho 14
    |
    +-- ValidarTrabalhador(TrabalhadorDto, TipoIdentificador tipoEmpregador)
    |       : List<InconsistenciaValidacao>
    |       Regras: todos os campos, RN-01 a RN-09
    |
    +-- (privado) ValidarDependenciaCtps()     ← RN-01
    +-- (privado) ValidarDependenciaBancaria() ← RN-02
    +-- (privado) ValidarCaepf()               ← RN-03
    +-- (privado) ValidarCtpsDigital()         ← RN-04 (apenas aviso)
    +-- (privado) ValidarContaSalario()        ← RN-05 (aviso, nao detectavel)
    +-- (privado) ValidarValoresMonetarios()   ← RN-08
    +-- (privado) ValidarCargaHoraria()        ← RN-09
```

**Modelo de Inconsistencia:**

```csharp
public class InconsistenciaValidacao
{
    public string Campo          { get; init; }  // nome do campo afetado
    public string Mensagem       { get; init; }  // descricao em portugues
    public string Codigo         { get; init; }  // ex: "RN-01", "CPF_INVALIDO"
    public SeveridadeInconsistencia Severidade { get; init; }  // Erro | Aviso
    public int? IndiceTrabalh.   { get; init; }  // null = empregador; 0..N = trabalhador
    public string? NomeTrabalhador { get; init; } // para exibicao na lista
}
```

**Classificacao Erro vs Aviso:**

```
ERROS (bloqueiam geracao):
  - Campo obrigatorio vazio
  - CPF invalido
  - Data invalida ou inconsistente
  - Sexo/Grau instrucao/Mes fora do dominio
  - CEP nao numerico ou tamanho errado
  - Carga horaria invalida (RN-09)
  - Dependencia CTPS incompleta (RN-01)
  - Dependencia bancaria incompleta (RN-02)
  - CAEPF ausente quando tipo CPF (RN-03)
  - Valor monetario negativo ou nao numerico (RN-08)

AVISOS (geram confirmacao):
  - Nome truncado para 40 caracteres
  - CTPS digital detectada: numero = 8 digitos do CPF (RN-04, informativo)
  - Campo opcional com formato estranho mas tecnicamente valido
  - Penultimo salario sem mes correspondente (aviso de consistencia)
```

---

### 7.3 WorkerImportService — Importacao de CSV e Excel

**Namespace:** `Cgs.GeradorSd.Infrastructure.Services`
**Interface:** `IWorkerImportService` (definida em Application)

**Responsabilidade:** Ler planilha (CSV ou XLSX), mapear colunas para `TrabalhadorDto`, validar cada linha.

```
IWorkerImportService
    |
    +-- ImportarAsync(string caminhoPlanilha)
    |       : Task<Result<ImportacaoResultadoDto>>
    |
    +-- (privado) DetectarFormato(string extensao)
    +-- (privado) ImportarCsv(string caminho)    ← usa CsvHelper
    +-- (privado) ImportarXlsx(string caminho)   ← usa ClosedXML
    +-- (privado) MapearLinha(IDictionary<string,string> colunas, int nrLinha)
    +-- (privado) ValidarColunasobrigatorias(IList<string> headers)
```

**Colunas obrigatorias esperadas na planilha:**

```
nome_trabalhador, nome_mae, cpf, data_nascimento, sexo, grau_instrucao,
logradouro, numero_logradouro, bairro, cep, data_admissao,
data_inicio_suspensao, data_fim_suspensao, mes_ultimo_salario,
valor_ultimo_salario, cbo, numero_processo, carga_horaria, percentual
```

**Comportamento em erros de linha:**

Linhas invalidas NAO interrompem a importacao. Sao acumuladas em `ImportacaoResultadoDto.Erros` com numero da linha e descricao. Linhas validas sao adicionadas ao resultado. Usuario vê o resumo e confirma a importacao parcial ou cancela.

---

### 7.4 EmpregadorRepository — Persistencia Local

**Namespace:** `Cgs.GeradorSd.Infrastructure.Repositories`
**Interface:** `IEmpregadorRepository` (definida em Domain)

**Responsabilidade:** Persistir e recuperar dados do empregador entre sessoes.

```
Arquivo: %AppData%\Cgs\GeradorSd\sessao.json

Estrutura JSON:
{
  "empregador": {
    "tipoIdentificador": 1,
    "identificador": "12345678000195"
  },
  "trabalhadores": [
    { ... TrabalhadorDto ... }
  ],
  "ultimaAtualizacao": "2026-03-18T10:30:00Z"
}
```

**Escrita atomica (evitar corrupcao):**
1. Serializar para string
2. Escrever em `sessao.json.tmp`
3. Renomear para `sessao.json` (operacao atomica no Windows)
4. Se `sessao.json.tmp` existir no proximo inicio: indica falha anterior, descartar

---

## 8. Estrutura de Pastas

```
Cgs.GeradorSd/
|
+-- Cgs.GeradorSd.sln
|
+-- src/
|   |
|   +-- Cgs.GeradorSd.Domain/
|   |   +-- Entities/
|   |   |   +-- Empregador.cs
|   |   |   +-- Trabalhador.cs
|   |   |   +-- ArquivoSd.cs
|   |   +-- ValueObjects/
|   |   |   +-- Cpf.cs
|   |   |   +-- IdentificadorEmpresa.cs
|   |   |   +-- DataSd.cs
|   |   |   +-- ValorMonetario.cs
|   |   |   +-- Salario.cs
|   |   |   +-- DadosBancarios.cs
|   |   |   +-- DadosCtps.cs
|   |   |   +-- PeriodoSuspensao.cs
|   |   |   +-- Endereco.cs
|   |   |   +-- Telefone.cs
|   |   |   +-- ValueObject.cs           (base abstrata)
|   |   +-- Enums/
|   |   |   +-- TipoIdentificador.cs
|   |   |   +-- TipoConta.cs
|   |   |   +-- Sexo.cs
|   |   |   +-- CargaHoraria.cs
|   |   |   +-- SeveridadeInconsistencia.cs
|   |   +-- Interfaces/
|   |   |   +-- IEmpregadorRepository.cs
|   |   |   +-- ISessaoRepository.cs
|   |   |   +-- ILoggingService.cs
|   |   +-- Exceptions/
|   |   |   +-- DomainException.cs
|   |   |   +-- IntegridadeArquivoException.cs
|   |   +-- Common/
|   |       +-- Result.cs                (Result<T> pattern)
|   |       +-- InconsistenciaValidacao.cs
|   |
|   +-- Cgs.GeradorSd.Application/
|   |   +-- UseCases/
|   |   |   +-- GerarArquivoSdUseCase.cs
|   |   |   +-- ValidarDadosUseCase.cs
|   |   |   +-- ImportarTrabalhadores.UseCase.cs
|   |   |   +-- SalvarSessaoUseCase.cs
|   |   |   +-- CarregarSessaoUseCase.cs
|   |   +-- Services/
|   |   |   +-- SdFileEngine.cs
|   |   |   +-- ValidationEngine.cs
|   |   +-- Interfaces/
|   |   |   +-- ISdFileEngine.cs
|   |   |   +-- IValidationEngine.cs
|   |   |   +-- IWorkerImportService.cs
|   |   |   +-- IFileDialogService.cs
|   |   |   +-- ILoadingService.cs
|   |   |   +-- IDialogService.cs
|   |   +-- DTOs/
|   |   |   +-- EmpregadorDto.cs
|   |   |   +-- TrabalhadorDto.cs
|   |   |   +-- ResultadoValidacaoDto.cs
|   |   |   +-- ImportacaoResultadoDto.cs
|   |   |   +-- ErroImportacaoDto.cs
|   |   +-- Mappers/
|   |       +-- TrabalhadorMapper.cs
|   |       +-- EmpregadorMapper.cs
|   |
|   +-- Cgs.GeradorSd.Infrastructure/
|   |   +-- Repositories/
|   |   |   +-- EmpregadorRepository.cs
|   |   |   +-- SessaoRepository.cs
|   |   +-- Services/
|   |   |   +-- WorkerImportService.cs
|   |   |   +-- FileDialogService.cs
|   |   |   +-- LoggingService.cs
|   |   |   +-- LoadingService.cs
|   |   |   +-- DialogService.cs
|   |   +-- Configuration/
|   |       +-- LoggingConfiguration.cs
|   |
|   +-- Cgs.GeradorSd.Presentation/
|   |   +-- App.xaml
|   |   +-- App.xaml.cs                  (bootstrapping + DI)
|   |   +-- Views/
|   |   |   +-- MainWindow.xaml
|   |   |   +-- MainWindow.xaml.cs
|   |   |   +-- TrabalhadorFormView.xaml
|   |   |   +-- TrabalhadorFormView.xaml.cs
|   |   |   +-- InconsistenciasView.xaml
|   |   |   +-- InconsistenciasView.xaml.cs
|   |   |   +-- ImportacaoView.xaml
|   |   |   +-- ImportacaoView.xaml.cs
|   |   +-- ViewModels/
|   |   |   +-- ViewModelBase.cs
|   |   |   +-- MainViewModel.cs
|   |   |   +-- TrabalhadorFormViewModel.cs
|   |   |   +-- InconsistenciasViewModel.cs
|   |   |   +-- ImportacaoViewModel.cs
|   |   +-- Converters/
|   |   |   +-- BoolToVisibilityConverter.cs
|   |   |   +-- SeveridadeToColorConverter.cs
|   |   |   +-- SeveridadeToIconConverter.cs
|   |   |   +-- InverseBoolConverter.cs
|   |   |   +-- NullToVisibilityConverter.cs
|   |   +-- Theme/
|   |   |   +-- Colors.xaml
|   |   |   +-- Typography.xaml
|   |   |   +-- Spacing.xaml
|   |   |   +-- All.xaml                 (mescla os outros tres)
|   |   +-- Controls/
|   |   |   +-- Buttons.xaml
|   |   |   +-- Inputs.xaml
|   |   |   +-- DataGrid.xaml
|   |   |   +-- Alerts.xaml
|   |   |   +-- Badges.xaml
|   |   |   +-- Cards.xaml
|   |   |   +-- Loading.xaml
|   |   +-- Resources/
|   |       +-- Icons/                   (icones SVG/PNG)
|   |
|   +-- Cgs.GeradorSd.Shared/
|       +-- Constants/
|       |   +-- UfsValidas.cs
|       |   +-- CargasHorariasValidas.cs
|       |   +-- GrausInstrucao.cs
|       |   +-- LayoutSd.cs              (posicoes e tamanhos dos campos)
|       +-- Extensions/
|       |   +-- StringExtensions.cs      (PadLeftZero, PadRightSpace, etc.)
|       |   +-- DecimalExtensions.cs     (ToValorSd)
|       |   +-- DateTimeExtensions.cs    (ToDataSd)
|       +-- Helpers/
|           +-- CpfHelper.cs             (algoritmo dos digitos verificadores)
|           +-- PosicionalHelper.cs      (montagem e verificacao de linhas)
|
+-- tests/
    |
    +-- Cgs.GeradorSd.Domain.Tests/
    |   +-- ValueObjects/
    |   |   +-- CpfTests.cs
    |   |   +-- DataSdTests.cs
    |   |   +-- ValorMonetarioTests.cs
    |   |   +-- DadosBancariosTests.cs
    |   |   +-- DadosCtpsTests.cs
    |   +-- Entities/
    |       +-- TrabalhadorTests.cs
    |       +-- EmpregadorTests.cs
    |
    +-- Cgs.GeradorSd.Application.Tests/
        +-- Services/
        |   +-- SdFileEngineTests.cs
        |   +-- ValidationEngineTests.cs
        +-- UseCases/
            +-- GerarArquivoSdUseCaseTests.cs
            +-- ValidarDadosUseCaseTests.cs
            +-- ImportarTrabalhad.UseCaseTests.cs
```

---

## 9. Padrao de Validacao

### 9.1 Result Pattern

Todo service e use case retorna `Result<T>`. Nunca lancam excecao para erros de negocio.

```csharp
// Em Cgs.GeradorSd.Domain.Common

public class Result<T>
{
    public bool IsSuccess        { get; }
    public T? Data               { get; }
    public IReadOnlyList<InconsistenciaValidacao> Inconsistencias { get; }
    public string? ErroInterno   { get; }    // para excecoes tecnicas
    public DateTime Timestamp    { get; }

    public bool HasErros  => Inconsistencias.Any(i => i.Severidade == SeveridadeInconsistencia.Erro);
    public bool HasAvisos => Inconsistencias.Any(i => i.Severidade == SeveridadeInconsistencia.Aviso);

    public static Result<T> Sucesso(T data) { ... }
    public static Result<T> ComInconsistencias(IList<InconsistenciaValidacao> inconsistencias) { ... }
    public static Result<T> FalhaInterna(string mensagem) { ... }
}
```

### 9.2 Acumulo de Inconsistencias (NotificationContext)

```csharp
// Dentro da ValidationEngine — nao retorna no primeiro erro
public List<InconsistenciaValidacao> ValidarTrabalhador(
    TrabalhadorDto dto, int indice, TipoIdentificador tipoEmpregador)
{
    var inconsistencias = new List<InconsistenciaValidacao>();

    // Todos os campos sao validados antes de retornar
    if (string.IsNullOrWhiteSpace(dto.Nome))
        inconsistencias.Add(Erro("Nome", "Nome do Trabalhador e obrigatorio", "NOME_OBRIG", indice));

    if (dto.Nome?.Length > 40)
        inconsistencias.Add(Aviso("Nome", "Nome sera truncado para 40 caracteres", "NOME_TRUNC", indice));

    var cpfResult = Cpf.Criar(dto.Cpf);
    if (!cpfResult.IsSuccess)
        inconsistencias.Add(Erro("Cpf", "CPF invalido", "CPF_INVALIDO", indice));

    // ... todos os demais campos ...

    // RN-01: Dependencia CTPS
    inconsistencias.AddRange(ValidarDependenciaCtps(dto, indice));

    // RN-02: Dependencia bancaria
    inconsistencias.AddRange(ValidarDependenciaBancaria(dto, indice));

    // RN-03: CAEPF
    if (tipoEmpregador == TipoIdentificador.Cpf && string.IsNullOrWhiteSpace(dto.Caepf))
        inconsistencias.Add(Erro("Caepf", "CAEPF obrigatorio para empregador CPF", "CAEPF_OBRIG", indice));

    return inconsistencias;
}
```

### 9.3 Fluxo no ViewModel

```csharp
// MainViewModel.cs

public async Task GerarArquivoAsync()
{
    IsBusy = true;
    _loadingService.Show("Validando dados...");

    try
    {
        var resultadoValidacao = await _validarDadosUseCase.ExecutarAsync(
            _empregadorDto, Trabalhadores.ToList());

        if (resultadoValidacao.HasErros)
        {
            // Exibir painel de inconsistencias — usuario deve corrigir
            InconsistenciasViewModel.Carregar(resultadoValidacao.Inconsistencias);
            PainelInconsistenciasVisivel = true;
            return;
        }

        if (resultadoValidacao.HasAvisos)
        {
            // Dialogo de confirmacao para avisos
            var confirmar = await _dialogService.ConfirmarAsync(
                "Existem avisos",
                "Foram encontrados avisos. Deseja gerar o arquivo mesmo assim?",
                resultadoValidacao.Inconsistencias.Where(i =>
                    i.Severidade == SeveridadeInconsistencia.Aviso).ToList());

            if (!confirmar)
                return;
        }

        _loadingService.Show("Gerando arquivo...");

        var resultadoGeracao = await _gerarArquivoUseCase.ExecutarAsync(
            _empregadorDto, Trabalhadores.ToList());

        if (!resultadoGeracao.IsSuccess)
        {
            StatusMessage = "Erro ao gerar arquivo. Verifique o log.";
            return;
        }

        StatusMessage = $"Arquivo gerado com sucesso: {resultadoGeracao.Data}";
        PainelInconsistenciasVisivel = false;
    }
    finally
    {
        IsBusy = false;
        _loadingService.Hide();
    }
}
```

### 9.4 Apresentacao de Inconsistencias na UI

```
+-------------------------------------------------------+
| [!] 3 erros encontrados  [!] 2 avisos                 |
+-------------------------------------------------------+
| ERROS — corrija antes de gerar                        |
+-------------------------------------------------------+
| [X] Trabalhador 1 - Jose Silva                        |
|     Campo: CPF                                        |
|     CPF invalido (digitos verificadores incorretos)   |
|     Codigo: CPF_INVALIDO                              |
+-------------------------------------------------------+
| [X] Trabalhador 3 - Maria Costa                       |
|     Campo: DadosBancarios.Conta                       |
|     Conta bancaria obrigatoria quando banco informado |
|     Codigo: RN-02                                     |
+-------------------------------------------------------+
| AVISOS — pode gerar com confirmacao                   |
+-------------------------------------------------------+
| [!] Trabalhador 2 - Pedro Lima                        |
|     Campo: Nome                                       |
|     Nome sera truncado de 45 para 40 caracteres       |
|     Codigo: NOME_TRUNC                                |
+-------------------------------------------------------+
| [Corrigir]              [Gerar com avisos] (disabled) |
+-------------------------------------------------------+
```

O botao "Gerar com avisos" so fica habilitado quando o filtro de Erros estiver vazio. Com erros presentes, o botao permanece desabilitado.

---

## 10. Estrategia de Testes

### 10.1 Cobertura por Camada

```
Domain Layer        > 95%  (critico: Value Objects e invariantes)
Application Layer   > 80%  (Use Cases e ValidationEngine)
Infrastructure      > 60%  (repositorios com arquivo real)
Presentation        > 70%  (ViewModels via xUnit)
```

### 10.2 Testes de Domain (xUnit + FluentAssertions)

**Foco:** Garantir invariantes dos Value Objects e regras de negocio.

```csharp
// CpfTests.cs

[Fact]
public void Cpf_ComDadosValidos_DeveRetornarSucesso()
{
    var result = Cpf.Criar("52998224725");
    result.IsSuccess.Should().BeTrue();
}

[Fact]
public void Cpf_ComDigitosVerificadoresErrados_DeveRetornarFalha()
{
    var result = Cpf.Criar("52998224724");  // digito errado
    result.IsSuccess.Should().BeFalse();
    result.Inconsistencias.Should().Contain(i => i.Codigo == "CPF_INVALIDO");
}

[Theory]
[InlineData("11111111111")]
[InlineData("00000000000")]
[InlineData("99999999999")]
public void Cpf_ComTodosDigitosIguais_DeveRetornarFalha(string cpf)
{
    var result = Cpf.Criar(cpf);
    result.IsSuccess.Should().BeFalse();
}
```

```csharp
// DadosCtpsTests.cs — RN-01

[Fact]
public void DadosCtps_SemNenhunCampo_NaoDeveInstanciar()
{
    // Nao e possivel criar DadosCtps vazio — use null no dominio
    // Sem campo = DadosCtps? = null na entidade
}

[Fact]
public void DadosCtps_ComApenasNumero_DeveRetornarFalha()
{
    var result = DadosCtps.Criar("12345678", null, null);
    result.IsSuccess.Should().BeFalse();
    result.Inconsistencias.Should().Contain(i => i.Codigo == "RN-01");
}

[Fact]
public void DadosCtps_ComTodosCampos_DeveRetornarSucesso()
{
    var result = DadosCtps.Criar("12345678", "00123", "SP");
    result.IsSuccess.Should().BeTrue();
}
```

```csharp
// ValorMonetarioTests.cs — RN-08

[Theory]
[InlineData(2500.80, "0000250080")]
[InlineData(1000.00, "0000100000")]
[InlineData(500.50,  "0000050050")]
[InlineData(0.00,    "0000000000")]
public void ValorMonetario_FormatarPosicional_DeveConverterCorretamente(
    decimal valor, string esperado)
{
    var vm = ValorMonetario.Criar(valor);
    vm.IsSuccess.Should().BeTrue();
    vm.Data!.FormatarPosicional().Should().Be(esperado);
}

[Fact]
public void ValorMonetario_Negativo_DeveRetornarFalha()
{
    var result = ValorMonetario.Criar(-100m);
    result.IsSuccess.Should().BeFalse();
}
```

### 10.3 Testes de Application (xUnit + Moq + FluentAssertions)

**Foco:** Garantir que o SdFileEngine gera linhas corretas e que o ValidationEngine acumula todas as inconsistencias.

```csharp
// SdFileEngineTests.cs

public class SdFileEngineTests
{
    private readonly SdFileEngine _engine = new SdFileEngine();

    [Fact]
    public void GerarLinhaCabecalho_DeveTer450Chars()
    {
        var emp = CriarEmpregadorValido(TipoIdentificador.Cnpj, "12345678000195");
        var linha = _engine.GerarLinhaCabecalho(emp);
        linha.Should().HaveLength(450);
    }

    [Fact]
    public void GerarLinhaCabecalho_DeveComecarCom00()
    {
        var emp = CriarEmpregadorValido(TipoIdentificador.Cnpj, "12345678000195");
        var linha = _engine.GerarLinhaCabecalho(emp);
        linha.Substring(0, 2).Should().Be("00");
    }

    [Fact]
    public void GerarLinhaTrailler_DeveConterContagem()
    {
        var linha = _engine.GerarLinhaTrailler(5);
        linha.Substring(2, 5).Should().Be("00005");
        linha.Should().HaveLength(450);
    }

    [Fact]
    public void GerarLinhaTrabalhador_DeveTer450Chars()
    {
        var trabalhador = CriarTrabalhadorValido();
        var linha = _engine.GerarLinhaTrabalhador(trabalhador);
        linha.Should().HaveLength(450);
    }

    [Fact]
    public void GerarLinhaTrabalhador_CpfNaPosicaoCorreta()
    {
        var trabalhador = CriarTrabalhadorComCpf("52998224725");
        var linha = _engine.GerarLinhaTrabalhador(trabalhador);
        // CPF: posicoes 245-255 (base 1) = indices 244-254 (base 0)
        linha.Substring(244, 11).Should().Be("52998224725");
    }

    [Fact]
    public void GerarConteudo_ComUmTrabalhador_DeveTer3Linhas()
    {
        var result = _engine.GerarConteudo(CriarEmpregadorValido(), new[] { CriarTrabalhadorValido() });
        result.IsSuccess.Should().BeTrue();
        var linhas = result.Data!.Split(new[] { "\r\n" }, StringSplitOptions.RemoveEmptyEntries);
        linhas.Should().HaveCount(3);
    }
}
```

```csharp
// ValidationEngineTests.cs

public class ValidationEngineTests
{
    private readonly ValidationEngine _engine;

    public ValidationEngineTests()
    {
        var loggerMock = new Mock<ILoggingService>();
        _engine = new ValidationEngine(loggerMock.Object);
    }

    [Fact]
    public async Task Validar_DeveAcumularTodosOsErros_SemFail_Fast()
    {
        // Arrange: trabalhador com CPF invalido E banco incompleto
        var dto = TrabalhadorDtoBuilder.Invalido()
            .ComCpf("11111111111")
            .ComBancoSemConta("001")
            .Build();

        // Act
        var result = await _engine.ValidarAsync(EmpregadorValido(), new[] { dto });

        // Assert: AMBOS os erros devem estar presentes
        result.Should().Contain(i => i.Codigo == "CPF_INVALIDO");
        result.Should().Contain(i => i.Codigo == "RN-02");
    }

    [Fact]
    public async Task Validar_CtpsIncompleto_DeveGerarErroRn01()
    {
        var dto = TrabalhadorDtoBuilder.Valido()
            .ComCTPS(numero: "12345678", serie: null, uf: null)
            .Build();

        var result = await _engine.ValidarAsync(EmpregadorValido(), new[] { dto });

        result.Should().Contain(i =>
            i.Codigo == "RN-01" &&
            i.Severidade == SeveridadeInconsistencia.Erro);
    }

    [Fact]
    public async Task Validar_CaepfAusenteParaCpf_DeveGerarErro()
    {
        var empregador = EmpregadorDto.Cpf("12345678901");
        var dto = TrabalhadorDtoBuilder.Valido().SemCaepf().Build();

        var result = await _engine.ValidarAsync(empregador, new[] { dto });

        result.Should().Contain(i => i.Codigo == "CAEPF_OBRIG");
    }

    [Theory]
    [InlineData(100)]
    [InlineData(150)]
    [InlineData(60)]
    public async Task Validar_CargaHorariaInvalida_DeveGerarErro(int cargaHoraria)
    {
        var dto = TrabalhadorDtoBuilder.Valido()
            .ComCargaHoraria(cargaHoraria)
            .Build();

        var result = await _engine.ValidarAsync(EmpregadorValido(), new[] { dto });

        result.Should().Contain(i => i.Codigo == "RN-09");
    }
}
```

### 10.4 Testes de ViewModel (xUnit + Moq)

```csharp
// MainViewModelTests.cs

public class MainViewModelTests
{
    private readonly Mock<IGerarArquivoSdUseCase> _gerarMock;
    private readonly Mock<IValidarDadosUseCase> _validarMock;
    private readonly Mock<IDialogService> _dialogMock;
    private readonly Mock<ILoggingService> _loggerMock;
    private readonly Mock<ILoadingService> _loadingMock;
    private readonly MainViewModel _viewModel;

    public MainViewModelTests()
    {
        _gerarMock   = new Mock<IGerarArquivoSdUseCase>();
        _validarMock = new Mock<IValidarDadosUseCase>();
        _dialogMock  = new Mock<IDialogService>();
        _loggerMock  = new Mock<ILoggingService>();
        _loadingMock = new Mock<ILoadingService>();

        _viewModel = new MainViewModel(
            _gerarMock.Object,
            _validarMock.Object,
            _dialogMock.Object,
            _loggerMock.Object,
            _loadingMock.Object);
    }

    [Fact]
    public async Task GerarArquivo_ComErros_DeveExibirPainelInconsistencias()
    {
        // Arrange
        _validarMock.Setup(x => x.ExecutarAsync(It.IsAny<EmpregadorDto>(),
                                                 It.IsAny<IList<TrabalhadorDto>>()))
            .ReturnsAsync(Result<ResultadoValidacaoDto>.ComInconsistencias(
                new[] { new InconsistenciaValidacao
                {
                    Campo = "Cpf",
                    Mensagem = "CPF invalido",
                    Codigo = "CPF_INVALIDO",
                    Severidade = SeveridadeInconsistencia.Erro
                }}));

        // Act
        await _viewModel.GerarArquivoCommand.ExecuteAsync(null);

        // Assert
        _viewModel.PainelInconsistenciasVisivel.Should().BeTrue();
        _gerarMock.Verify(x => x.ExecutarAsync(
            It.IsAny<EmpregadorDto>(),
            It.IsAny<IList<TrabalhadorDto>>()), Times.Never);
    }

    [Fact]
    public async Task GerarArquivo_ComApenasAvisosEConfirmacao_DeveGerarArquivo()
    {
        // Arrange
        _validarMock.Setup(x => x.ExecutarAsync(It.IsAny<EmpregadorDto>(),
                                                 It.IsAny<IList<TrabalhadorDto>>()))
            .ReturnsAsync(Result<ResultadoValidacaoDto>.ComInconsistencias(
                new[] { new InconsistenciaValidacao
                {
                    Severidade = SeveridadeInconsistencia.Aviso,
                    Codigo = "NOME_TRUNC"
                }}));

        _dialogMock.Setup(x => x.ConfirmarAsync(
                It.IsAny<string>(), It.IsAny<string>(), It.IsAny<object>()))
            .ReturnsAsync(true);  // usuario confirma

        _gerarMock.Setup(x => x.ExecutarAsync(It.IsAny<EmpregadorDto>(),
                                               It.IsAny<IList<TrabalhadorDto>>()))
            .ReturnsAsync(Result<string>.Sucesso("C:\\arquivo.SD"));

        // Act
        await _viewModel.GerarArquivoCommand.ExecuteAsync(null);

        // Assert
        _gerarMock.Verify(x => x.ExecutarAsync(
            It.IsAny<EmpregadorDto>(),
            It.IsAny<IList<TrabalhadorDto>>()), Times.Once);
        _viewModel.StatusMessage.Should().Contain("sucesso");
    }

    [Fact]
    public void GerarArquivoCommand_SemTrabalhadores_DeveEstarDesabilitado()
    {
        _viewModel.Trabalhadores.Clear();
        _viewModel.GerarArquivoCommand.CanExecute(null).Should().BeFalse();
    }

    [Fact]
    public void GerarArquivoCommand_ComTrabalhadores_DeveEstarHabilitado()
    {
        _viewModel.Trabalhadores.Add(new TrabalhadorItemViewModel());
        _viewModel.GerarArquivoCommand.CanExecute(null).Should().BeTrue();
    }
}
```

### 10.5 Ferramentas de Teste

```
xUnit              -> framework de testes (gratuito)
Moq                -> mock de interfaces (gratuito)
FluentAssertions   -> assertions legiveis (gratuito)
Bogus              -> geracao de dados de teste (gratuito)
```

---

## 11. Design System WPF

### 11.1 Organizacao dos Recursos

```
App.xaml
  MergedDictionaries:
    +-- Theme/Colors.xaml      (paleta de cores)
    +-- Theme/Typography.xaml  (estilos de texto)
    +-- Theme/Spacing.xaml     (tokens de espaco)
    +-- Controls/Buttons.xaml
    +-- Controls/Inputs.xaml
    +-- Controls/DataGrid.xaml
    +-- Controls/Alerts.xaml
    +-- Controls/Badges.xaml
    +-- Controls/Cards.xaml
    +-- Controls/Loading.xaml
```

### 11.2 Tokens de Cor (Theme/Colors.xaml)

```xml
<!-- Paleta principal conforme Design System da empresa -->

<!-- Backgrounds -->
<Color x:Key="BackgroundColor">#F5F5F5</Color>
<Color x:Key="SurfaceColor">#FFFFFF</Color>

<!-- Primaria -->
<Color x:Key="PrimaryColor">#184194</Color>
<Color x:Key="PrimaryHoverColor">#0F2D6B</Color>
<Color x:Key="PrimaryTextColor">#FFFFFF</Color>

<!-- Sucesso -->
<Color x:Key="SuccessColor">#28A745</Color>

<!-- Perigo (Erro) -->
<Color x:Key="DangerColor">#DC3545</Color>

<!-- Aviso -->
<Color x:Key="WarningColor">#FFC107</Color>
<Color x:Key="WarningTextColor">#212529</Color>

<!-- Texto -->
<Color x:Key="TextPrimaryColor">#495057</Color>
<Color x:Key="TextSecondaryColor">#6C757D</Color>

<!-- Badge Erro -->
<Color x:Key="BadgeErrorBackground">#F8D7DA</Color>
<Color x:Key="BadgeErrorText">#721C24</Color>

<!-- Badge Aviso -->
<Color x:Key="BadgeWarningBackground">#FFF3CD</Color>
<Color x:Key="BadgeWarningText">#856404</Color>

<!-- Alert Erro -->
<Color x:Key="AlertDangerBackground">#F8D7DA</Color>
<Color x:Key="AlertDangerBorder">#DC3545</Color>
<Color x:Key="AlertDangerText">#721C24</Color>

<!-- Alert Aviso -->
<Color x:Key="AlertWarningBackground">#FFF3CD</Color>
<Color x:Key="AlertWarningBorder">#FFC107</Color>
<Color x:Key="AlertWarningText">#856404</Color>
```

### 11.3 Aplicacao dos Tokens — Regras Obrigatorias

```xml
<!-- CERTO: sempre StaticResource -->
<Border Background="{StaticResource SurfaceColor}"
        BorderBrush="{StaticResource BorderColor}"
        BorderThickness="1"
        CornerRadius="6">

    <TextBlock Text="Dados do Empregador"
               Style="{StaticResource SectionTitle}"/>
</Border>

<!-- ERRADO: nunca hardcoded -->
<!-- Background="#FFFFFF" BorderBrush="#DEE2E6" -->
```

### 11.4 Mapeamento Severidade para Cores na UI

```csharp
// SeveridadeToColorConverter.cs

public class SeveridadeToColorConverter : IValueConverter
{
    public object Convert(object value, Type targetType, object parameter, CultureInfo culture)
    {
        if (value is SeveridadeInconsistencia severidade)
        {
            return severidade == SeveridadeInconsistencia.Erro
                ? Application.Current.FindResource("DangerColor")
                : Application.Current.FindResource("WarningColor");
        }
        return DependencyProperty.UnsetValue;
    }
}
```

### 11.5 Estilos dos Componentes de Inconsistencia

```
Erro:  Icone [X], fundo #F8D7DA, texto #721C24, borda #DC3545
Aviso: Icone [!], fundo #FFF3CD, texto #856404, borda #FFC107
```

### 11.6 Estados de Loading

```csharp
// LoadingService.cs — overlay sobre a janela principal

public interface ILoadingService
{
    void Show(string mensagem = "Aguarde...");
    void Hide();
}
```

O overlay usa `Canvas.ZIndex` alto para cobrir toda a janela. A mensagem e atualizada via binding. Nenhuma operacao async exibe resultado sem chamar `Hide()` no `finally`.

### 11.7 Hierarquia Visual da MainWindow

```
MainWindow
+-- Grid (root)
    |
    +-- StackPanel (top: dados do empregador)
    |   +-- Card (SurfaceColor, borda, sombra leve)
    |       +-- SectionTitle "Dados do Empregador"
    |       +-- Grid (2 colunas: tipo, identificador)
    |
    +-- Grid (meio: lista de trabalhadores)
    |   +-- Card
    |       +-- Header: SectionTitle + botoes (Adicionar, Importar)
    |       +-- DataGrid (estilo DataGrid.xaml)
    |           Colunas: Nome, CPF, Situacao (Badge), Acoes
    |
    +-- Expander (inconsistencias - visivel apenas quando houver)
    |   Estilo: AlertDanger quando ha erros / AlertWarning apenas avisos
    |   +-- ListView de InconsistenciaValidacao
    |       +-- ItemTemplate: Campo, Mensagem, Badge(Severidade)
    |
    +-- StackPanel (rodape: botoes de acao)
    |   +-- Button "Validar"    (estilo SecondaryButton)
    |   +-- Button "Gerar .SD"  (estilo PrimaryButton, disabled se HasErros)
    |
    +-- LoadingOverlay (Canvas ZIndex=99, visivel via ILoadingService)
```

---

## 12. Observabilidade e Logging

### 12.1 Estrutura de Logs

```
%AppData%\Cgs\GeradorSd\logs\
+-- app-2026-03-18.txt      (INFO, WARNING — retencao 30 dias)
+-- errors-2026-03-18.txt   (ERROR — retencao 30 dias)
+-- audit-2026-03-18.txt    (acoes criticas — retencao 90 dias)
```

### 12.2 Eventos a Logar

```
SEMPRE logar:
  GerarArquivoIniciado    (INFO)  : empregador, qtd trabalhadores
  ArquivoGerado           (INFO)  : caminho, tamanho, qtd linhas
  ValidacaoExecutada      (INFO)  : qtd erros, qtd avisos
  ImportacaoIniciada      (INFO)  : caminho, formato
  ImportacaoConcluida     (INFO)  : qtd importados, qtd erros
  SessaoSalva             (INFO)  : qtd trabalhadores
  SessaoCarregada         (INFO)  : qtd trabalhadores
  InconsistenciaEncontrada(WARN)  : campo, codigo, severidade

NUNCA logar:
  Valores de CPF completo
  Dados bancarios (conta, agencia)
  Qualquer dado sensivel do trabalhador
```

### 12.3 Formato Estruturado

```json
{
  "timestamp": "2026-03-18T10:30:00.123Z",
  "level": "INFO",
  "source": "GerarArquivoSdUseCase",
  "action": "ArquivoGerado",
  "message": "Arquivo .SD gerado com sucesso",
  "details": {
    "totalTrabalhadores": 15,
    "totalLinhas": 17,
    "caminho": "C:\\Users\\...\\bolsa.SD"
  }
}
```

---

## 13. Mapeamento Use Cases para Arquitetura

### UC-01: Gerar Arquivo .SD

**Ator:** Operador de RH
**Regras aplicadas:** RN-01 a RN-09

**Domain Layer:**
- Entidades: `Empregador`, `Trabalhador`, `ArquivoSd`
- Value Objects: todos (Cpf, DataSd, ValorMonetario, DadosBancarios, DadosCtps, etc.)
- Invariantes: cada VO valida sua propria consistencia

**Application Layer:**
- Use Case: `GerarArquivoSdUseCase`
- Orquestracao: chama `ValidarDadosUseCase` -> `SdFileEngine` -> `FileDialogService`
- Tratamento de avisos: retorna resultado com `HasAvisos = true` para o ViewModel decidir

**Infrastructure Layer:**
- `FileDialogService`: abre SaveFileDialog, escreve arquivo com StreamWriter(UTF-8, CRLF)

**Presentation Layer:**
- `MainViewModel.GerarArquivoCommand`: IAsyncRelayCommand
- Trata confirmacao de avisos via `IDialogService`

**Excecoes suportadas:**
- Lista vazia: retorna Result com erro "LISTA_VAZIA"
- Erros de validacao: retorna Result com lista de inconsistencias
- Falha ao escrever arquivo: loga erro, exibe mensagem generica

---

### UC-02: Validar Dados

**Ator:** Operador de RH (disparado automaticamente antes de gerar)
**Regras aplicadas:** RN-01 a RN-09

**Domain Layer:**
- Cada Value Object tem metodo estatico `Criar()` que retorna Result

**Application Layer:**
- Use Case: `ValidarDadosUseCase`
- Service: `ValidationEngine` — acumula TODAS as inconsistencias

**Presentation Layer:**
- `InconsistenciasViewModel`: lista com badge de severidade por item
- `InconsistenciasView.xaml`: painel expansivel com scroll

---

### UC-03: Importar Trabalhadores em Lote

**Ator:** Operador de RH
**Regras aplicadas:** RN-01 a RN-09 (aplicados linha a linha)

**Application Layer:**
- Use Case: `ImportarTrabalhad.UseCase`
- Interface: `IWorkerImportService`

**Infrastructure Layer:**
- `WorkerImportService`: detecta CSV vs XLSX, usa CsvHelper e ClosedXML

**Presentation Layer:**
- `ImportacaoViewModel`: mostra resumo (N importados, M erros)
- `ImportacaoView.xaml`: lista de erros com numero de linha e campo

**Excecoes suportadas:**
- Arquivo nao encontrado: erro direto
- Colunas obrigatorias ausentes: erro com lista de colunas faltantes
- Linhas invalidas: importacao parcial com relatorio de erros

---

### UC-04: Salvar Sessao

**Ator:** Sistema (automatico ao modificar dados)
**Objetivo:** Nao perder dados entre reinicializacoes

**Application Layer:**
- Use Case: `SalvarSessaoUseCase`

**Infrastructure Layer:**
- `SessaoRepository`: serializa para JSON, escrita atomica

---

### UC-05: Retomar Sessao

**Ator:** Operador de RH (ao abrir o sistema)

**Application Layer:**
- Use Case: `CarregarSessaoUseCase`

**Infrastructure Layer:**
- `SessaoRepository`: deserializa JSON se arquivo existir

**Presentation Layer:**
- `MainViewModel` carrega sessao no construtor via `InitializeAsync()`

---

## Checklist Arquitetural

### Domain
- [ ] Cada RN (RN-01 a RN-09) tem correspondencia em VO ou invariante de entidade
- [ ] Value Objects sao imutaveis (private set, criacao via metodo estatico)
- [ ] Nenhuma referencia a WPF, IO ou Json no Domain

### Application
- [ ] Cada Use Case retorna `Result<T>`
- [ ] ValidationEngine acumula TODOS os erros antes de retornar (sem fail-fast)
- [ ] Interfaces de infraestrutura definidas em Application ou Domain
- [ ] SdFileEngine verifica integridade de 450 chars em toda linha

### Infrastructure
- [ ] EmpregadorRepository usa escrita atomica
- [ ] LoggingService nao loga dados sensiveis
- [ ] WorkerImportService trata CSV e XLSX com encoding correto

### Presentation
- [ ] Todos os ViewModels herdam de ViewModelBase
- [ ] Commands usam IAsyncRelayCommand para operacoes async
- [ ] Todos os tokens de cor e espacamento via StaticResource
- [ ] LoadingService.Show/Hide em todo bloco async com finally
- [ ] Distinicao visual clara entre Erro (vermelho) e Aviso (amarelo)

### Testes
- [ ] Domain.Tests cobre todos os Value Objects com cenarios validos e invalidos
- [ ] Application.Tests verifica acumulo de multiplas inconsistencias
- [ ] Application.Tests verifica todas as RNs individualmente
- [ ] Presentation.Tests verifica CanExecute dos Commands
- [ ] Nenhum teste acessa disco real (mock de IEmpregadorRepository, ISessaoRepository)
