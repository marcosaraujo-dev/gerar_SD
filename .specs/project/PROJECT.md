# Gerador de Arquivo .SD — BQP

**Vision:** Aplicação desktop WPF que permite a analistas de RH, contadores e empregadores preencher os dados da Bolsa de Qualificação Profissional e gerar o arquivo `.SD` posicional exigido pelo portal Empregador Web, com validação completa e feedback claro sobre inconsistências.

**For:** Analistas de RH/DP, contadores/escritórios contábeis, empregadores (MEI e pequenas empresas)

**Solves:** Montagem manual do arquivo `.SD` é propensa a erros — 450 caracteres posicionais por linha, 35+ campos com regras específicas, sem separadores. Um único campo fora de posição invalida todo o arquivo e gera rejeição no portal.

---

## Goals

- **G1** — Eliminar rejeições por erro de formatação: taxa de rejeição no Empregador Web = 0% para arquivos gerados pelo sistema
- **G2** — Reduzir tempo de geração: < 5 minutos para até 100 trabalhadores (vs. montagem manual que pode levar horas)
- **G3** — Validação transparente: usuário vê TODOS os problemas antes de gerar — erros bloqueantes e avisos com opção de continuar
- **G4** — Reaproveitamento de dados: cadastro do empregador salvo localmente para reuso em novas gerações

---

## Tech Stack

**Core:**
- Framework: .NET Framework 4.8
- UI: WPF (Windows Presentation Foundation)
- Padrão: MVVM com CommunityToolkit.Mvvm 8.x
- Persistência local: JSON (System.Text.Json ou Newtonsoft.Json)
- Logging: Serilog

**Key dependencies:**
- CommunityToolkit.Mvvm 8.x (IRelayCommand, ObservableObject, ViewModelBase)
- ClosedXML (leitura de Excel .xlsx — gratuito)
- CsvHelper (leitura de CSV — gratuito)
- Serilog + Serilog.Sinks.File (logging estruturado)
- Microsoft.Extensions.DependencyInjection (container DI)

---

## Scope

**v1 inclui:**
- Cadastro e persistência local do empregador (CNPJ/CEI/CPF)
- Cadastro manual de trabalhadores (formulário completo com todos os 35+ campos)
- Importação em lote via CSV ou Excel
- Validação completa com distinção Erro (bloqueia) / Aviso (confirmar para continuar)
- Exibição de todas as inconsistências agrupadas por trabalhador
- Geração do arquivo `.SD` com download via SaveFileDialog
- Interface WPF seguindo Design System da empresa (tokens, MVVM, padrões obrigatórios)
- POC HTML do Design System para documentação visual do projeto

**Explicitamente fora do escopo (v1):**
- Transmissão automática ao portal Empregador Web
- Integração direta com sistemas de RH/Folha de Pagamento
- Histórico de arquivos gerados (além da sessão atual)
- Consulta de status do requerimento junto ao governo
- Versões multi-usuário ou acesso remoto
- Autenticação/login

---

## Constraints

- **Técnico**: .NET Framework 4.8 obrigatório (não .NET 5+)
- **Técnico**: Apenas bibliotecas gratuitas (sem AutoMapper, DevExpress, Telerik, ComponentOne)
- **Padrão**: Seguir Design System da empresa (docs/Padroes_Empresa/) — tokens StaticResource, sem valores hardcoded
- **Padrão**: MVVM estrito — nenhuma lógica de negócio no code-behind
- **Domínio**: Arquivo .SD deve ter exatamente 450 chars por linha (CRLF, UTF-8)
- **Domínio**: Versão do leiaute: "001" (Resolução CODEFAT nº 591/2009)
