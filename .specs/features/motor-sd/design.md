# Motor SD — Design

**Spec:** `.specs/features/motor-sd/spec.md`
**Status:** Draft

---

## Arquitetura da Camada de Domínio

```
GeradorSD.Domain/
├── Models/
│   ├── Empregador.cs              ← Dados do empregador (CNPJ/CEI/CPF)
│   ├── Trabalhador.cs             ← Dados completos do trabalhador
│   └── ArquivoSD.cs               ← Representa o arquivo gerado (bytes + metadata)
│
├── ValueObjects/
│   ├── IdentificadorEmpresa.cs    ← CNPJ/CEI/CPF com validação
│   ├── CpfTrabalhador.cs          ← CPF com validação de dígitos verificadores
│   ├── ValorSalarial.cs           ← Valor monetário com conversão para posicional
│   ├── DataBqp.cs                 ← Data com formato DDMMAAAA
│   └── CamposPosicionais.cs       ← Utilitários: zfill, ljust, validar tamanho
│
├── Validation/
│   ├── ErroValidacao.cs           ← Erro bloqueante (campo, mensagem, código)
│   ├── AvisoValidacao.cs          ← Aviso não-bloqueante (campo, mensagem, código)
│   ├── ResultadoValidacao.cs      ← Coleção de erros e avisos + flags de status
│   ├── ValidationEngine.cs        ← Orquestrador: valida empregador + todos trabalhadores
│   ├── Validators/
│   │   ├── EmpregadorValidator.cs
│   │   ├── TrabalhadorValidator.cs
│   │   ├── CpfValidator.cs
│   │   ├── DataValidator.cs
│   │   ├── DependenciaCtpsValidator.cs
│   │   ├── DependenciaBancariaValidator.cs
│   │   └── UfValidator.cs
│   └── CtpsDigitalCalculator.cs   ← Calcula CTPS a partir do CPF
│
└── Engine/
    ├── SdFileEngine.cs            ← Orquestrador da geração (cabecalho + trabalhadores + trailler)
    ├── CabecalhoBuilder.cs        ← Gera linha tipo "00"
    ├── TrabalhadorBuilder.cs      ← Gera linha tipo "01" (450 chars)
    ├── TraillerBuilder.cs         ← Gera linha tipo "99"
    └── FormataçãoCampo.cs         ← zfill(N), ljust(N), converterData, converterValor
```

---

## Contratos Principais

### `IValidationEngine`

```csharp
public interface IValidationEngine
{
    ResultadoValidacao ValidarTudo(Empregador empregador, IReadOnlyList<Trabalhador> trabalhadores);
    ResultadoValidacao ValidarEmpregador(Empregador empregador);
    ResultadoValidacao ValidarTrabalhador(Trabalhador trabalhador, TipoIdentificador tipoEmpregador);
}
```

### `ISdFileEngine`

```csharp
public interface ISdFileEngine
{
    string GerarCabecalho(Empregador empregador);
    string GerarRegistroTrabalhador(Trabalhador trabalhador);
    string GerarTrailler(int totalTrabalhadores);
    ArquivoSD MontarArquivo(Empregador empregador, IReadOnlyList<Trabalhador> trabalhadores);
}
```

### `ResultadoValidacao`

```csharp
public class ResultadoValidacao
{
    public IReadOnlyList<ErroValidacao> Erros { get; }
    public IReadOnlyList<AvisoValidacao> Avisos { get; }

    // Flags de decisão
    public bool PodeGerarDiretamente => !Erros.Any() && !Avisos.Any();
    public bool PodeGerarComConfirmacao => !Erros.Any() && Avisos.Any();
    public bool GeracaoBloqueada => Erros.Any();

    // Agrupamento por trabalhador para exibição na UI
    public IReadOnlyDictionary<string, IReadOnlyList<ErroValidacao>> ErrosPorTrabalhador { get; }
    public IReadOnlyDictionary<string, IReadOnlyList<AvisoValidacao>> AvisosPorTrabalhador { get; }
}
```

### `ErroValidacao` e `AvisoValidacao`

```csharp
public record ErroValidacao(string Campo, string Mensagem, string Codigo, string? NomeTrabalhador = null);
public record AvisoValidacao(string Campo, string Mensagem, string Codigo, string? NomeTrabalhador = null);
```

---

## Regras de Formatação Posicional

```csharp
// FormataçãoCampo — métodos estáticos
public static string Numerico(string valor, int tamanho)
    => (valor ?? "").PadLeft(tamanho, '0').Substring(0, tamanho);  // zfill

public static string Alfanumerico(string valor, int tamanho)
    => (valor ?? "").ToUpperInvariant().PadRight(tamanho, ' ')[..tamanho];  // ljust + truncate

public static string Filler(int tamanho)
    => new string(' ', tamanho);

public static string ConverterData(DateTime data)
    => data.ToString("ddMMyyyy");

public static string ConverterValorMonetario(decimal valor)
{
    // 2500.80 → centavos → 250080 → zfill(10)
    var centavos = (long)Math.Round(valor * 100);
    return centavos.ToString().PadLeft(10, '0');
}
```

---

## Mapa Posicional Completo (linha de trabalhador)

```
Posição  Tam  Campo                      Tipo  Regra
001-002    2  TipoRegistro               N     "01" fixo
003-042   40  NomeTrabalhador            A     ljust(40), UPPERCASE
043-082   40  NomeMae                    A     ljust(40), UPPERCASE
083-122   40  Logradouro                 A     ljust(40), UPPERCASE
123-127    5  NumeroLogradouro           A     zfill(5) ← numérico excepcionalmente
128-187   60  Bairro                     A     ljust(60), UPPERCASE
188-199   12  Complemento                A     ljust(12), UPPERCASE
200-201    2  DddTelefone                N     zfill(2) ou "  " (espaços)
202-210    9  NumeroTelefone             N     zfill(9) ou "         " (espaços)
211-218    8  Cep                        N     zfill(8)
219-229   11  Filler                     A     " " * 11
230-237    8  NumeroCTPS                 N     zfill(8) ou "        " (espaços)
238-242    5  SerieCTPS                  N     zfill(5) ou "     " (espaços)
243-244    2  UfCTPS                     A     ljust(2) ou "  " (espaços)
245-255   11  CPF                        N     zfill(11)
256-263    8  DataNascimento             N     DDMMAAAA
264-264    1  Sexo                       N     "1" ou "2"
265-266    2  GrauInstrucao              N     zfill(2)
267-274    8  DataAdmissao               N     DDMMAAAA
275-282    8  DataInicioSuspensao        N     DDMMAAAA
283-290    8  DataFimSuspensao           N     DDMMAAAA
291-292    2  MesUltimoSalario           N     zfill(2)
293-302   10  ValorUltimoSalario         N     zfill(10), 2 dec implícitas
303-304    2  MesPenultimoSalario        N     zfill(2) ou "  "
305-314   10  ValorPenultimoSalario      N     zfill(10) ou "0000000000"
315-316    2  MesAntepenultimoSalario    N     zfill(2) ou "  "
317-326   10  ValorAntepenultimoSalario  N     zfill(10) ou "0000000000"
327-332    6  CBO                        N     zfill(6)
333-355   23  NumeroProcesso             A     ljust(23) (espaços à direita)
356-365   10  CargaHoraria               N     zfill(10)
366-368    3  Percentual                 N     zfill(3)
369-371    3  CodigoBanco                N     zfill(3) ou "   "
372-372    1  TipoConta                  N     "0" ou "1" ou " "
373-376    4  AgenciaBancaria            N     zfill(4) ou "    "
377-377    1  DvAgencia                  A     char ou " "
378-389   12  ContaBancaria              N     zfill(12) ou "            "
390-390    1  DvContaBancaria            A     char ou " "
391-404   14  CAEPF                      N     zfill(14) ou "              "
405-450   46  Filler                     A     " " * 46

TOTAL: 450 chars
```

---

## Modelo de Domínio

```csharp
public class Empregador
{
    public TipoIdentificador TipoIdentificador { get; set; }  // CNPJ=1, CEI=2, CPF=3
    public string Identificador { get; set; }  // 14 chars, zeros à esq.
}

public enum TipoIdentificador { CNPJ = 1, CEI = 2, CPF = 3 }

public class Trabalhador
{
    // Identificação
    public Guid Id { get; set; } = Guid.NewGuid();

    // Dados pessoais
    public string Nome { get; set; }
    public string NomeMae { get; set; }
    public string Cpf { get; set; }
    public DateTime DataNascimento { get; set; }
    public Sexo Sexo { get; set; }
    public int GrauInstrucao { get; set; }  // 1-12

    // Endereço
    public string Logradouro { get; set; }
    public string NumeroLogradouro { get; set; }
    public string Bairro { get; set; }
    public string? Complemento { get; set; }
    public string Cep { get; set; }
    public string? DddTelefone { get; set; }
    public string? NumeroTelefone { get; set; }

    // CTPS
    public string? NumeroCTPS { get; set; }
    public string? SerieCTPS { get; set; }
    public string? UfCTPS { get; set; }
    public bool UsarCtpsDigital { get; set; }

    // Profissional
    public DateTime DataAdmissao { get; set; }
    public DateTime DataInicioSuspensao { get; set; }
    public DateTime DataFimSuspensao { get; set; }
    public string Cbo { get; set; }
    public string NumeroProcesso { get; set; }
    public CargaHoraria CargaHoraria { get; set; }  // 120, 180, 240 ou 300
    public int Percentual { get; set; }

    // Salários
    public int MesUltimoSalario { get; set; }
    public decimal ValorUltimoSalario { get; set; }
    public int? MesPenultimoSalario { get; set; }
    public decimal? ValorPenultimoSalario { get; set; }
    public int? MesAntepenultimoSalario { get; set; }
    public decimal? ValorAntepenultimoSalario { get; set; }

    // Dados bancários
    public string? CodigoBanco { get; set; }
    public TipoConta? TipoConta { get; set; }
    public string? AgenciaBancaria { get; set; }
    public string? DvAgencia { get; set; }
    public string? ContaBancaria { get; set; }
    public string? DvContaBancaria { get; set; }
    public string? Caepf { get; set; }
}

public enum Sexo { Masculino = 1, Feminino = 2 }
public enum CargaHoraria { H120 = 120, H180 = 180, H240 = 240, H300 = 300 }
public enum TipoConta { Corrente = 0, Poupanca = 1 }
```

---

## Estrutura de Projetos

```
GeradorSD.sln
├── src/
│   ├── GeradorSD.Domain/          ← Modelos, ValueObjects, Engine, Validation
│   │   └── GeradorSD.Domain.csproj  (Class Library, .NET Framework 4.8)
│   │
│   ├── GeradorSD.Application/     ← Services de aplicação, DTOs, casos de uso
│   │   └── GeradorSD.Application.csproj
│   │
│   └── GeradorSD.WPF/             ← Projeto WPF (startup)
│       ├── App.xaml
│       ├── Views/
│       ├── ViewModels/
│       ├── Services/              ← Serviços de UI (LoadingService, AlertService, etc.)
│       ├── Converters/
│       ├── Theme/                 ← Colors.xaml, Typography.xaml, Spacing.xaml, All.xaml
│       └── Controls/              ← Buttons.xaml, Inputs.xaml, DataGrid.xaml
│
└── tests/
    ├── GeradorSD.Domain.Tests/    ← xUnit, testes unitários de domínio
    └── GeradorSD.Application.Tests/
```
