# PRD — Sistema de Geração de Arquivo .SD
### Bolsa de Qualificação Profissional (BQP)

---

## 1. Visão Geral

### 1.1 Contexto
A Secretaria do Trabalho exige que empregadores transmitam, por meio digital, os Requerimentos da Bolsa de Qualificação Profissional (BQP) conforme a **Resolução CODEFAT nº 591/2009**. A transmissão é feita via arquivo de formato posicional com extensão `.SD`, enviado pelo portal **Empregador Web**.

### 1.2 Problema
Atualmente, montar o arquivo `.SD` manualmente é um processo propenso a erros, pois:
- Cada linha tem exatamente **450 caracteres** posicionais (sem delimitadores)
- Há mais de **35 campos** por registro de trabalhador com regras específicas de preenchimento
- Erros de formatação invalidam todo o arquivo
- Empresas com muitos trabalhadores precisam gerar centenas de registros

### 1.3 Solução Proposta
Desenvolver uma **aplicação desktop WPF (.NET Framework 4.8)** que:
1. **Coleta** os dados do empregador e dos trabalhadores via interface amigável e nativa do Windows
2. **Valida** as informações conforme as regras do leiaute, distinguindo erros bloqueantes de avisos
3. **Gera** o arquivo `.SD` formatado corretamente para transmissão
4. **Documenta** visualmente o Design System da empresa por meio de uma POC HTML gerada automaticamente

---

## 2. Objetivos do Produto

| # | Objetivo | Métrica de Sucesso |
|---|----------|--------------------|
| O1 | Eliminar erros de formatação no arquivo .SD | Taxa de rejeição no Empregador Web = 0% |
| O2 | Reduzir tempo de geração do arquivo | < 5 min para até 100 trabalhadores |
| O3 | Garantir conformidade com o leiaute v1 (versão 001) | 100% de campos validados antes da exportação |
| O4 | Permitir reaproveitamento de dados da empresa | Cadastro do empregador salvo localmente |

---

## 3. Escopo

### 3.1 In Scope
- Cadastro dos dados do **empregador** (CNPJ/CEI/CPF)
- Cadastro dos dados dos **trabalhadores** (um ou vários)
- Validação de todos os campos obrigatórios e regras de negócio
- Distinção entre **erros bloqueantes** e **avisos com opção de continuar**
- Geração do arquivo `.SD` com cabeçalho, registros e trailler
- Download/salvamento do arquivo gerado no sistema de arquivos local
- Importação de dados via **JSON** (1 ou N trabalhadores, com ou sem dados do empregador)
- Exportação do estado atual para JSON (salvar sessão / compartilhar com terceiros)
- Importação de dados via planilha (CSV/Excel) — para múltiplos trabalhadores
- **Geração de POC HTML do Design System para documentação visual** dos padrões visuais adotados na interface

### 3.2 Out of Scope (v1)
- Interface web ou responsiva acessível via browser (a aplicação é exclusivamente desktop WPF)
- Transmissão automática ao portal Empregador Web
- Integração direta com sistemas de RH/Folha de Pagamento
- Histórico de arquivos gerados (além da sessão atual)
- Consulta de status do requerimento junto ao governo

---

## 4. Personas

### 4.1 Analista de RH / DP
- Responsável por montar os requerimentos dos trabalhadores
- Tem acesso às informações de folha de pagamento
- Não necessariamente técnico; espera interface intuitiva

### 4.2 Contador / Escritório Contábil
- Atende múltiplas empresas
- Precisa gerar arquivos para diferentes CNPJs
- Valoriza velocidade e reaproveitamento de dados

### 4.3 Empregador Direto (pequeno empresário)
- Pode ser MEI ou empresa com poucos funcionários
- Necessita de orientação clara sobre os campos
- Pode usar CPF como identificador

---

## 5. Requisitos Funcionais

### RF-01 — Cadastro do Empregador
- O sistema deve permitir informar o tipo de identificador: CNPJ, CEI ou CPF
- O campo identificador deve ter 14 dígitos (com zeros à esquerda quando necessário)
- O empregador deve poder salvar/carregar seus dados

### RF-02 — Cadastro de Trabalhadores
- O sistema deve permitir adicionar um ou múltiplos trabalhadores
- Cada trabalhador deve ter todos os campos do Registro de Trabalhador preenchíveis
- Campos obrigatórios devem ser sinalizados visualmente
- O sistema deve suportar importação em lote via planilha (CSV/Excel)

### RF-07 — Importação e Exportação JSON
- O sistema deve importar arquivo `.json` contendo 1 ou N trabalhadores (formato do `dados.json`)
- O JSON pode conter opcionalmente o objeto `empresa`; se presente, substitui o empregador cadastrado
- O sistema deve exportar o estado atual (empregador + trabalhadores) para `.json`, permitindo salvar a sessão
- O roundtrip exportar → reimportar deve preservar todos os dados sem perda
- Conversões automáticas obrigatórias: `meses_suspensao` ↔ `carga_horaria`, valores posicionais ↔ decimais, `caepf: "0"` → ausente

### RF-03 — Validações
- Validar CPF do trabalhador (dígitos verificadores)
- Validar formato de datas (DDMMAAAA)
- Validar CEP (8 dígitos numéricos)
- Validar campos numéricos vs alfanuméricos
- Validar tamanho máximo de cada campo
- Validar valores de campos com lista pré-definida (Sexo, Grau Instrução, Tipo Conta)
- Validar regra de dependência: se Número CTPS informado → Série CTPS e UF CTPS obrigatórios
- Validar regra de dependência: se Código Banco informado → Agência, Conta, DV Conta e Tipo Conta obrigatórios
- Validar CAEPF obrigatório quando Tipo Identificador = CPF

### RF-04 — Geração do Arquivo
- Gerar linha de Cabeçalho (tipo "00") com 450 caracteres
- Gerar uma linha por trabalhador (tipo "01") com 450 caracteres
- Gerar linha de Trailler (tipo "99") com contador de requerimentos
- Exportar o arquivo com extensão `.SD`
- Encoding do arquivo: UTF-8 (conforme exemplo do documento)

### RF-05 — Feedback ao Usuário
- Exibir lista de erros de validação antes de permitir a geração
- Confirmar geração bem-sucedida com contagem de registros

### RF-06 — Geração com Inconsistências
O sistema deve oferecer tratamento diferenciado para problemas detectados na validação, distinguindo dois níveis de severidade:

**Erros bloqueantes** impedem completamente a geração do arquivo. O usuário recebe uma explicação clara de cada erro e não tem a opção de prosseguir até corrigi-los:
- CPF inválido (dígitos verificadores incorretos ou dígitos repetidos)
- Qualquer linha do arquivo que resultaria em tamanho diferente de 450 caracteres
- Tipo de registro inválido

**Avisos** indicam situações potencialmente incorretas mas que permitem geração. O usuário visualiza todos os avisos em um diálogo de confirmação e pode escolher entre corrigir ou gerar mesmo assim:
- Campos opcionais com dependência incompleta (ex: Número CTPS preenchido sem Série CTPS e UF CTPS)
- CTPS parcialmente preenchido (qualquer combinação incompleta dos três campos)
- Código Banco informado sem Agência, Conta, DV Conta ou Tipo Conta
- Campo opcional cujo par dependente foi omitido (ex: penúltimo salário sem mês correspondente)

O diálogo de confirmação para avisos deve:
- Listar todos os avisos encontrados, agrupados por trabalhador
- Exibir botão "Gerar mesmo assim" para prosseguir com a geração
- Exibir botão "Voltar e corrigir" para retornar ao formulário

---

## 6. Requisitos Não Funcionais

| Código | Requisito | Critério |
|--------|-----------|---------|
| RNF-01 | Performance | Geração de arquivo com 500 trabalhadores em < 3s |
| RNF-02 | Usabilidade | Interface WPF intuitiva, seguindo Design System da empresa |
| RNF-03 | Confiabilidade | Zero perda de dados na geração |
| RNF-04 | Compatibilidade | Arquivo aceito pelo portal Empregador Web |
| RNF-05 | Segurança | Dados dos trabalhadores não trafegam para servidores externos (processamento local) |

---

## 7. Restrições Técnicas

- O arquivo `.SD` segue leiaute **posicional fixo** de 450 caracteres por linha
- **Sem separadores** entre campos
- Versão do leiaute: `001`
- Não devem ser transmitidos arquivos duplicados com os mesmos requerimentos
- O empregador ainda deve registrar o Acordo Coletivo no **Mediador** e abrir processo no **SEI**
- **Plataforma obrigatória: .NET Framework 4.8 + WPF** (aplicação desktop Windows)
- Sem dependências de bibliotecas comerciais pagas (AutoMapper, DevExpress, Telerik, etc.)

---

## 8. Dependências

- Tabela FEBRABAN de códigos bancários (para validação do Código Banco)
- Tabela de UFs válidas do Brasil
- Tabela CBO (Classificação Brasileira de Ocupações)

---

## 9. Riscos

| Risco | Probabilidade | Impacto | Mitigação |
|-------|--------------|---------|-----------|
| Mudança de versão do leiaute pelo governo | Baixa | Alto | Arquitetura modular por versão de layout |
| Arquivo duplicado enviado pelo usuário | Média | Alto | Aviso explícito no documento + UI |
| CPF inválido gera rejeição | Alta | Médio | Validação de dígitos verificadores (erro bloqueante) |
| Dados bancários incorretos | Média | Médio | Validação de dependência de campos (aviso) |
| Usuário gera arquivo com avisos e não percebe | Média | Médio | Diálogo de confirmação explícito com lista completa |

---

## 10. Marcos e Fases

| Fase | Entregável | Prazo Sugerido |
|------|-----------|----------------|
| Fase 1 | Spec técnica + Arquitetura WPF definida | Semana 1 |
| Fase 2 | Engine de geração do .SD + validações (RF-03, RF-04, RF-06) | Semana 2 |
| Fase 3 | Interface WPF: formulário de entrada + Design System | Semana 3 |
| Fase 4 | Importação JSON (RF-07) + CSV/Excel + Exportação JSON | Semana 4 |
| Fase 5 | Testes de conformidade + POC HTML Design System | Semana 5 |
| Fase 6 | Ajustes finais e documentação | Semana 6 |
