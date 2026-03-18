# State — Gerador de Arquivo .SD

**Última atualização:** 2026-03-18
**Fase atual:** Especificação e planejamento inicial
**Sessão:** #1 — Criação da estrutura spec-driven

---

## Contexto da Sessão Atual

Projeto iniciado do zero. Documentação de referência disponível em `docs/`:
- `PRD.md` — Requisitos do produto (em atualização para WPF)
- `analise-projeto.md` — Mapeamento completo dos campos do arquivo .SD
- `spec-tecnica.md` — Especificação técnica com pseudocódigo de geração
- `criterios-aceite.md` — Critérios de aceite detalhados (em atualização)
- `fluxos.md` — Fluxogramas do sistema
- `Padroes_Empresa/` — Design System + padrões WPF obrigatórios

---

## Decisões Registradas

| Data | Decisão | Motivo |
|------|---------|--------|
| 2026-03-18 | Desktop WPF (.NET Framework 4.8) ao invés de web | Requisito técnico do usuário |
| 2026-03-18 | Distinção Erro/Aviso na validação | Usuário pode optar por gerar com avisos após confirmação |
| 2026-03-18 | Persistência local JSON para empregador | Dados não saem do computador (RNF-05: processamento local) |
| 2026-03-18 | ClosedXML para Excel, CsvHelper para CSV | Gratuitos, sem restrições comerciais |
| 2026-03-18 | Schema JSON = `dados.json` da skill bolsa-sd-generator | Formato já existente, evita criar novo schema. Arquivo em `.claude/skills/bolsa-sd-generator/scripts/dados.json` |
| 2026-03-18 | JsonImportExportService faz conversão bidirecional (meses_suspensao ↔ CargaHoraria, posicional ↔ decimal) | Manter compatibilidade com o formato usado pela skill Python existente |
| 2026-03-18 | Busca de funcionários em banco = Future Consideration | Requisito registrado pelo usuário para versão futura |
| 2026-03-18 | CommunityToolkit.Mvvm 8.x para MVVM | Padrão obrigatório da empresa |
| 2026-03-18 | Microsoft.Extensions.DependencyInjection | Container DI sem custo, compatível com .NET Framework 4.8 |

---

## Erros Bloqueantes vs Avisos (regra de negócio central)

### Erros (impedem geração):
- CPF inválido (dígitos verificadores)
- Campos obrigatórios não preenchidos (nome, logradouro, CEP, data nascimento, etc.)
- Grau instrução fora do range 01-12
- Sexo fora de {1, 2}
- Carga horária fora de {120, 180, 240, 300}
- Data inválida (31/02, formato errado, etc.)
- Data fim suspensão anterior à data início
- Lista de trabalhadores vazia
- CAEPF ausente quando tipo identificador = CPF (erro crítico)
- Linha gerada com != 450 caracteres (erro de integridade)

### Avisos (gerar com confirmação):
- CTPS parcialmente preenchido (só número sem série/UF, ou vice-versa)
- Dados bancários parcialmente preenchidos
- Mês de salário sem valor correspondente (ou vice-versa)
- Nome ou logradouro com mais de 40 chars (sistema trunca com aviso)
- Data de admissão posterior à data de início de suspensão (situação atípica)

---

## Bloqueadores

Nenhum bloqueador identificado até o momento.

---

## Preferences

- Documentação em português
- Código C# com comentários em português
- Commits em português (Conventional Commits)
- Agentes e skills para tarefas especializadas
