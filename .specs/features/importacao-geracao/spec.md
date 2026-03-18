# Importação e Geração — Specification

**Feature:** Importação JSON/CSV/Excel e Geração/Download do arquivo .SD
**Milestone:** M3 — Importação e Geração

---

## Problem Statement

Empresas com múltiplos trabalhadores precisam evitar preencher dados um a um. A importação em lote via JSON (formato nativo da aplicação), planilha CSV ou Excel reduz drasticamente o tempo de entrada de dados. O formato JSON é especialmente útil para integração com sistemas externos e para salvar/restaurar sessões de trabalho. Além disso, após validar, o usuário precisa de um fluxo simples e confiável para baixar o arquivo `.SD` gerado.

## Goals

- [ ] Importação JSON com 1 ou N trabalhadores em < 2 segundos
- [ ] Importação de planilha com 100 linhas em < 10 segundos
- [ ] Relatório de importação claro: N importados com sucesso, M com erros (por linha e campo)
- [ ] Arquivo .SD gerado e salvo localmente em < 3 segundos para 500 trabalhadores

## Out of Scope

- Transmissão automática ao portal Empregador Web
- Importação de formatos além de JSON, CSV e XLSX
- Busca de funcionários em banco de dados (previsto para versão futura)

---

## Formato JSON de Importação

O arquivo JSON segue o schema do `dados.json` existente na skill `bolsa-sd-generator`:

```json
{
  "empresa": {
    "tipo_id": "1",
    "identificador": "34042386000116"
  },
  "trabalhadores": [
    {
      "nome": "JOSE PEDRO DA SILVA",
      "nome_mae": "MARIA JOSE DA SILVA",
      "logradouro": "RUA DAS ROSAS",
      "numero": "123",
      "bairro": "CENTRO",
      "complemento": "",
      "ddd": "11",
      "telefone": "999999999",
      "cep": "01310100",
      "cpf": "12345678901",
      "uf_domicilio": "SP",
      "data_nascimento": "15/03/1985",
      "sexo": "1",
      "grau_instrucao": "07",
      "data_admissao": "01/01/2020",
      "data_inicio_suspensao": "01/02/2024",
      "meses_suspensao": 3,
      "mes_ultimo_salario": "01",
      "valor_ultimo_salario": "0000250080",
      "mes_penultimo_salario": "12",
      "valor_penultimo_salario": "0000250080",
      "mes_antepenultimo_salario": "",
      "valor_antepenultimo_salario": "",
      "cbo": "412110",
      "numero_processo": "19966.000001/2024-01",
      "percentual": "100",
      "codigo_banco": "341",
      "tipo_conta": "0",
      "agencia": "6513",
      "dv_agencia": "",
      "conta": "48792",
      "dv_conta": "3",
      "caepf": "0"
    }
  ]
}
```

**Regras do formato:**
- `empresa` é opcional: se presente, sobrescreve o empregador atual; se ausente, mantém o empregador já cadastrado
- `trabalhadores` deve ter pelo menos 1 item
- `meses_suspensao` (2, 3, 4 ou 5) é convertido automaticamente para `carga_horaria` (120, 180, 240, 300)
- `valor_*_salario` aceita tanto formato posicional (`"0000250080"`) quanto decimal (`"2500.80"` ou `2500.80`)
- `caepf: "0"` é tratado como ausente
- Campos ausentes ou `""` são tratados como não preenchidos (seguem as mesmas regras de opcionais)

---

## User Stories

### P1: Importar JSON com 1:N trabalhadores ⭐ MVP

**User Story:** Como sistema externo ou usuário avançado, quero importar um arquivo JSON com os dados do empregador e dos trabalhadores, para carregar dados de outra fonte sem preencher o formulário manualmente.

**Why P1:** É o formato nativo da aplicação (mesma estrutura usada internamente), mais simples que CSV para integrações e permite salvar/restaurar sessões.

**Acceptance Criteria:**

1. WHEN usuário seleciona arquivo `.json` via OpenFileDialog THEN sistema SHALL parsear o JSON e carregar empresa + trabalhadores
2. WHEN JSON tem campo `empresa` THEN dados do empregador SHALL ser substituídos pelo JSON; WHEN ausente THEN empregador atual é mantido
3. WHEN JSON tem `trabalhadores` com 1 item THEN 1 trabalhador é adicionado à lista
4. WHEN JSON tem `trabalhadores` com 50 itens THEN todos 50 são adicionados (respeitando validação individual)
5. WHEN JSON tem trabalhador com `meses_suspensao: 3` THEN `CargaHoraria` SHALL ser convertido para `180`
6. WHEN JSON tem `valor_ultimo_salario: "0000250080"` THEN valor SHALL ser deserializado como `2500.80` (centavos → reais)
7. WHEN JSON tem `caepf: "0"` THEN campo SHALL ser tratado como ausente
8. WHEN arquivo não é JSON válido THEN erro amigável SHALL ser exibido
9. WHEN JSON tem campos obrigatórios ausentes THEN trabalhador é importado mas com status de erro na lista
10. WHEN importação conclui THEN resumo SHALL mostrar "N importados (M com inconsistências)"

**Independent Test:** Importar `dados.json` → empregador carregado + 1 trabalhador na lista com dados corretos.

---

### P1: Exportar JSON com estado atual ⭐ MVP

**User Story:** Como analista de RH, quero salvar o estado atual (empregador + trabalhadores) em JSON para reutilizar em outra sessão ou compartilhar com outra pessoa.

**Acceptance Criteria:**

1. WHEN usuário clica "Exportar JSON" THEN `SaveFileDialog` abre com extensão `.json` e nome sugerido `bqp_YYYYMMDD.json`
2. WHEN arquivo é salvo THEN JSON gerado segue exatamente o mesmo schema do formato de importação
3. WHEN JSON é reimportado THEN dados são idênticos aos originais

**Independent Test:** Adicionar 2 trabalhadores → exportar JSON → importar o mesmo JSON → lista tem os 2 trabalhadores com dados idênticos.

---

### P1: Importar planilha CSV ⭐ MVP

**User Story:** Como analista de RH, quero importar um arquivo CSV com os dados dos trabalhadores para não preencher um a um.

**Acceptance Criteria:**

1. WHEN usuário seleciona arquivo CSV via OpenFileDialog THEN sistema SHALL ler as colunas pelo nome do header
2. WHEN planilha tem colunas obrigatórias ausentes THEN sistema SHALL exibir erro listando as colunas faltantes
3. WHEN linhas têm dados inválidos (CPF errado, data inválida) THEN sistema SHALL importar as válidas e listar as inválidas com número de linha + campo + motivo
4. WHEN importação conclui THEN sistema SHALL exibir resumo: "N importados, M com erros"
5. WHEN usuário confirma THEN trabalhadores válidos são adicionados à lista principal

**Independent Test:** Importar CSV com 3 linhas (2 válidas + 1 CPF inválido) → lista tem 2, relatório mostra 1 erro na linha 3.

---

### P1: Importar planilha Excel (.xlsx) ⭐ MVP

**User Story:** Como contador, quero importar uma planilha Excel com dados de múltiplos trabalhadores.

**Acceptance Criteria:**

1. WHEN usuário seleciona arquivo .xlsx THEN sistema SHALL processar a primeira aba (Sheet1)
2. WHEN arquivo tem mais de 500 linhas THEN sistema SHALL processar com indicador de progresso
3. WHEN arquivo não é um Excel válido THEN sistema SHALL exibir erro amigável

**Independent Test:** Importar .xlsx com 50 linhas válidas → lista mostra 50 trabalhadores.

---

### P1: Gerar e salvar arquivo .SD ⭐ MVP

**User Story:** Como analista de RH, quero gerar o arquivo .SD e salvá-lo no computador para transmitir ao portal.

**Acceptance Criteria:**

1. WHEN "Gerar Arquivo" é clicado (sem erros) THEN `SaveFileDialog` abre com nome sugerido `bolsa_qualificacao_YYYYMMDD.SD`
2. WHEN usuário confirma local de salvamento THEN arquivo .SD é gravado com encoding UTF-8 e CRLF
3. WHEN arquivo é salvo com sucesso THEN mensagem SHALL informar caminho completo + contagem de registros
4. WHEN usuário clica "Gerar mesmo assim" (com avisos) e confirma THEN arquivo é gerado normalmente
5. WHEN salvamento falha (sem permissão, disco cheio) THEN erro amigável é exibido sem travar a aplicação

**Independent Test:** Gerar com 3 trabalhadores → abrir arquivo gerado em editor de texto → 5 linhas (1+3+1), cada uma com 450 chars.

---

### P2: Template de planilha para download

**User Story:** Como usuário novo, quero baixar um template de planilha com as colunas corretas para preencher.

**Acceptance Criteria:**

1. WHEN usuário clica "Baixar Template" THEN arquivo CSV ou XLSX é salvo com headers corretos e linha de exemplo
2. WHEN template é aberto THEN todas as colunas obrigatórias e opcionais estão presentes

**Independent Test:** Baixar template → abrir em Excel → verificar colunas conforme `docs/spec-tecnica.md` seção 6.

---

### P3: Preview de dados antes de confirmar importação

**User Story:** Como contador, quero ver um preview dos dados importados antes de confirmar, para verificar se o mapeamento está correto.

**Acceptance Criteria:**

1. WHEN importação é processada THEN DataGrid mostra as primeiras 5 linhas dos dados antes de confirmar
2. WHEN usuário cancela o preview THEN nenhum dado é adicionado à lista

---

## Mapeamento Critérios de Aceite → Testes

| ID | Critério de Aceite | Tipo de Teste | Classe Esperada |
|----|-------------------|---------------|-----------------|
| JSON-01 | JSON válido → empresa + trabalhadores carregados | Unitário | `JsonImportServiceTests` |
| JSON-02 | JSON sem campo empresa → empregador mantido | Unitário | `JsonImportServiceTests` |
| JSON-03 | `meses_suspensao: 3` → `CargaHoraria = 180` | Unitário | `JsonImportServiceTests` |
| JSON-04 | `valor_*_salario` posicional → decimal correto | Unitário | `JsonImportServiceTests` |
| JSON-05 | `caepf: "0"` → tratado como ausente | Unitário | `JsonImportServiceTests` |
| JSON-06 | JSON inválido → erro amigável sem crash | Unitário | `JsonImportServiceTests` |
| JSON-07 | Exportar + reimportar → dados idênticos | Integração | `JsonRoundtripTests` |
| IMP-01 | CSV lido pelo nome do header | Unitário | `CsvImportServiceTests` |
| IMP-02 | Colunas ausentes → erro com lista | Unitário | `CsvImportServiceTests` |
| IMP-03 | Linhas inválidas isoladas do relatório | Unitário | `CsvImportServiceTests` |
| IMP-04 | Excel primeira aba processada | Unitário | `ExcelImportServiceTests` |
| GER-01 | SaveFileDialog com nome sugerido | Unitário (mock dialog) | `GeracaoViewModelTests` |
| GER-02 | Arquivo gerado com 450 chars/linha | Integração | `GeracaoIntegrationTests` |
| GER-03 | Encoding UTF-8 + CRLF | Integração | `GeracaoIntegrationTests` |

---

## Success Criteria

- [ ] Importação de 100 linhas CSV em < 10 segundos
- [ ] Geração de arquivo com 500 trabalhadores em < 3 segundos
- [ ] Arquivo gerado aceito pelo portal Empregador Web (0% rejeição por formatação)
