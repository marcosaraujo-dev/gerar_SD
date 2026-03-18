# Especificação Técnica — Geração do Arquivo .SD
### Bolsa de Qualificação Profissional

---

## 1. Especificação do Arquivo

### 1.1 Propriedades Gerais

```
Extensão:       .SD
Encoding:       UTF-8
Line Ending:    CRLF (\r\n)
Tamanho/Linha:  450 bytes (sem contar o CRLF)
Versão Layout:  001
```

### 1.2 Estrutura de Linhas

```
Linha 1:        Cabeçalho  (Tipo 00) — 1 linha obrigatória
Linhas 2..N+1:  Trabalhador (Tipo 01) — N linhas (1 por trabalhador)
Linha N+2:      Trailler   (Tipo 99) — 1 linha obrigatória
```

---

## 2. Especificação por Registro

### 2.1 Registro de Cabeçalho — Tipo `00`

```
┌─────────────────────────┬───────┬─────┬──────┬──────┬────────────────────────────────────────┐
│ Campo                   │ Início│ Fim │ Tam  │ Tipo │ Regra de Preenchimento                 │
├─────────────────────────┼───────┼─────┼──────┼──────┼────────────────────────────────────────┤
│ Tipo Registro           │   1   │  2  │   2  │  N   │ Fixo: "00"                             │
│ Tipo Identificador      │   3   │  3  │   1  │  N   │ 1=CNPJ | 2=CEI | 3=CPF                │
│ Identificador Empresa   │   4   │ 17  │  14  │  N   │ zfill(14) — zeros à esquerda           │
│ Versão Layout           │  18   │ 20  │   3  │  N   │ Fixo: "001"                            │
│ Filler                  │  21   │ 450 │ 430  │  A   │ ' ' * 430                              │
└─────────────────────────┴───────┴─────┴──────┴──────┴────────────────────────────────────────┘
TOTAL: 450
```

**Pseudocódigo de geração:**
```python
def gerar_cabecalho(tipo_ident, identificador):
    linha  = "00"                          # pos 1-2
    linha += str(tipo_ident)               # pos 3
    linha += str(identificador).zfill(14)  # pos 4-17
    linha += "001"                         # pos 18-20
    linha += " " * 430                     # pos 21-450
    assert len(linha) == 450
    return linha
```

---

### 2.2 Registro de Trabalhador — Tipo `01`

#### Grupo 1: Identificação do Registro
```
Campo              │ Tam │ Pos   │ Tipo │ Regra
───────────────────┼─────┼───────┼──────┼──────────────
Tipo Registro      │   2 │  1- 2 │  N   │ Fixo "01"
```

#### Grupo 2: Dados Pessoais
```
Campo              │ Tam │ Pos   │ Tipo │ Obrig│ Regra
───────────────────┼─────┼───────┼──────┼──────┼──────────────────────────────
Nome Trabalhador   │  40 │  3-42 │  A   │ SIM  │ ljust(40) — espaços à direita
Nome Mãe           │  40 │ 43-82 │  A   │ SIM  │ ljust(40)
CPF                │  11 │245-255│  N   │ SIM  │ zfill(11), validar dígitos
Data Nascimento    │   8 │256-263│  N   │ SIM  │ DDMMAAAA
Sexo               │   1 │264    │  N   │ SIM  │ 1=M, 2=F
Grau Instrução     │   2 │265-266│  N   │ SIM  │ zfill(2), valores 01-12
```

#### Grupo 3: Endereço
```
Campo              │ Tam │ Pos     │ Tipo │ Obrig│ Regra
───────────────────┼─────┼─────────┼──────┼──────┼────────────────────────
Logradouro         │  40 │  83-122 │  A   │ SIM  │ ljust(40)
Nº Logradouro      │   5 │ 123-127 │  A   │ SIM  │ zfill(5) ← atenção: zeros
Bairro             │  60 │ 128-187 │  A   │ SIM  │ ljust(60)
Complemento        │  12 │ 188-199 │  A   │ NÃO  │ ljust(12)
CEP                │   8 │ 211-218 │  N   │ SIM  │ zfill(8), só números
Filler             │  11 │ 219-229 │  A   │ ---  │ ' ' * 11
```

#### Grupo 4: Telefone (opcional)
```
Campo              │ Tam │ Pos     │ Tipo │ Obrig│ Regra
───────────────────┼─────┼─────────┼──────┼──────┼────────────────────────
DDD Telefone       │   2 │ 200-201 │  N   │ NÃO  │ zfill(2)
Número Telefone    │   9 │ 202-210 │  N   │ NÃO  │ zfill(9)
```

#### Grupo 5: Documentos (CTPS — interdependente)
```
Campo              │ Tam │ Pos     │ Tipo │ Obrig│ Regra
───────────────────┼─────┼─────────┼──────┼──────┼────────────────────────
Número CTPS        │   8 │ 230-237 │  N   │ COND │ zfill(8); obrig. se série ou UF preenchidos
Série CTPS         │   5 │ 238-242 │  N   │ COND │ zfill(5); obrig. se número ou UF preenchidos
UF CTPS            │   2 │ 243-244 │  A   │ COND │ UF válida; obrig. se número ou série preenchidos
```

#### Grupo 6: Dados Profissionais
```
Campo              │ Tam │ Pos     │ Tipo │ Obrig│ Regra
───────────────────┼─────┼─────────┼──────┼──────┼────────────────────────
Data Admissão      │   8 │ 267-274 │  N   │ SIM  │ DDMMAAAA
CBO                │   6 │ 327-332 │  N   │ SIM  │ zfill(6)
Nº Processo        │  23 │ 333-355 │  A   │ SIM  │ ljust(23) ← espaços à direita
Carga Horária      │  10 │ 356-365 │  N   │ SIM  │ zfill(10); valores: 120/180/240/300
Percentual         │   3 │ 366-368 │  N   │ SIM  │ zfill(3)
```

#### Grupo 7: Suspensão
```
Campo              │ Tam │ Pos     │ Tipo │ Obrig│ Regra
───────────────────┼─────┼─────────┼──────┼──────┼────────────────────────
Data Início Susp.  │   8 │ 275-282 │  N   │ SIM  │ DDMMAAAA
Data Fim Susp.     │   8 │ 283-290 │  N   │ SIM  │ DDMMAAAA
```

#### Grupo 8: Salários
```
Campo                    │ Tam │ Pos     │ Tipo │ Obrig│ Regra
─────────────────────────┼─────┼─────────┼──────┼──────┼────────────────────────
Mês Último Salário       │   2 │ 291-292 │  N   │ SIM  │ 01-12
Valor Último Salário     │  10 │ 293-302 │  N   │ SIM  │ zfill(10); 2 dec. implícitas
Mês Penúltimo Salário    │   2 │ 303-304 │  N   │ NÃO  │ 01-12
Valor Penúltimo Salário  │  10 │ 305-314 │  N   │ NÃO  │ zfill(10); 2 dec. implícitas
Mês Antepenúlt. Salário  │   2 │ 315-316 │  N   │ NÃO  │ 01-12
Valor Antepenúlt.Salário │  10 │ 317-326 │  N   │ NÃO  │ zfill(10); 2 dec. implícitas
```

#### Grupo 9: Dados Bancários (todos interdependentes)
```
Campo              │ Tam │ Pos     │ Tipo │ Obrig│ Regra
───────────────────┼─────┼─────────┼──────┼──────┼────────────────────────
Código Banco       │   3 │ 369-371 │  N   │ COND │ zfill(3), tabela FEBRABAN
Tipo Conta         │   1 │ 372     │  N   │ COND │ 0=corrente, 1=poupança
Agência Bancária   │   4 │ 373-376 │  N   │ COND │ zfill(4)
DV Agência         │   1 │ 377     │  A   │ NÃO  │ pode ser branco
Conta Bancária     │  12 │ 378-389 │  N   │ COND │ zfill(12); sem código op. CEF
DV Conta Bancária  │   1 │ 390     │  A   │ COND │
```

#### Grupo 10: CAEPF e Filler
```
Campo              │ Tam │ Pos     │ Tipo │ Obrig│ Regra
───────────────────┼─────┼─────────┼──────┼──────┼────────────────────────
CAEPF              │  14 │ 391-404 │  N   │ COND │ Obrig. quando Tipo Ident = CPF
Filler             │  46 │ 405-450 │  A   │ ---  │ ' ' * 46
```

---

### 2.3 Registro Trailler — Tipo `99`

```
┌──────────────────────┬───────┬─────┬──────┬──────┬──────────────────────────────────┐
│ Campo                │ Início│ Fim │ Tam  │ Tipo │ Regra                            │
├──────────────────────┼───────┼─────┼──────┼──────┼──────────────────────────────────┤
│ Tipo Registro        │   1   │  2  │   2  │  N   │ Fixo: "99"                       │
│ Total Requerimentos  │   3   │  7  │   5  │  N   │ zfill(5) = len(trabalhadores)    │
│ Filler               │   8   │ 450 │ 443  │  A   │ ' ' * 443                        │
└──────────────────────┴───────┴─────┴──────┴──────┴──────────────────────────────────┘
TOTAL: 450
```

---

## 3. Especificação de Conversão de Dados

### 3.1 Campos de Valor Monetário

```
Entrada do usuário: R$ 2.500,80
Processamento:
  1. Remover formatação: "2500.80" ou "2500,80"
  2. Converter para centavos inteiros: 250080
  3. Formatar com zfill(10): "0000250080"

Casos especiais:
  - R$ 1.000,00  → 0000100000
  - R$ 500,50    → 0000050050
  - R$ 10.000,00 → 0001000000
```

### 3.2 Campos de Data

```
Entrada do usuário: DD/MM/YYYY ou objeto Date
Saída no arquivo: DDMMAAAA

Exemplos:
  - 15/03/1990 → "15031990"
  - 01/01/2024 → "01012024"
```

### 3.3 Alinhamento de Campos

```
Tipo Numérico  → zfill(N)  → "0000" + valor
Tipo Alfanum.  → ljust(N)  → valor + "    " (exceto: Nº Logradouro usa zfill)
Campo Filler   → " " * N
```

---

## 4. Especificação de Validações

### 4.1 Validação de CPF

```
Algoritmo:
  1. Remover formatação (pontos e traço)
  2. Verificar tamanho == 11
  3. Verificar que não são todos iguais (111...111, 222...222, etc.)
  4. Calcular 1º dígito verificador:
     soma = sum(int(cpf[i]) * (10 - i) for i in range(9))
     r = (soma * 10) % 11
     d1 = 0 if r >= 10 else r
  5. Calcular 2º dígito verificador:
     soma = sum(int(cpf[i]) * (11 - i) for i in range(10))
     r = (soma * 10) % 11
     d2 = 0 if r >= 10 else r
  6. Verificar cpf[9] == d1 e cpf[10] == d2
```

### 4.2 Validação de Data

```
Regras:
  - Deve ser uma data real (ex: 31/02 não existe)
  - Ano deve ser razoável (1900–2100)
  - Para datas de nascimento: data <= hoje
  - Para data admissão: deve ser <= data início suspensão
  - Para datas de suspensão: fim >= início
```

### 4.3 Validação de UF

```
UFs válidas: AC, AL, AP, AM, BA, CE, DF, ES, GO, MA, MT, MS,
             MG, PA, PB, PR, PE, PI, RJ, RN, RS, RO, RR, SC,
             SP, SE, TO
```

### 4.4 Validação de Dependências

```
Dependência CTPS:
  campos = [numero_ctps, serie_ctps, uf_ctps]
  if any(campos):
    assert all(campos), "Todos os campos CTPS são obrigatórios"

Dependência Bancária:
  campos_banc = [cod_banco, tipo_conta, agencia, conta, dv_conta]
  if any([cod_banco, tipo_conta, agencia, conta]):
    assert all([cod_banco, tipo_conta, agencia, conta, dv_conta]), 
           "Todos dados bancários são obrigatórios"

Dependência CAEPF:
  if tipo_identificador == 3 (CPF):
    assert caepf, "CAEPF obrigatório para empregador CPF"
```

---

## 5. Especificação do Modelo de Dados

### 5.1 Entidade Empregador

```typescript
interface Empregador {
  tipoIdentificador: 1 | 2 | 3;        // 1=CNPJ, 2=CEI, 3=CPF
  identificador: string;                // 14 dígitos (com zeros à esq.)
}
```

### 5.2 Entidade Trabalhador

```typescript
interface Trabalhador {
  // Dados Pessoais
  nome: string;                         // max 40
  nomeMae: string;                      // max 40
  cpf: string;                          // 11 dígitos
  dataNascimento: Date | string;        // DDMMAAAA
  sexo: 1 | 2;
  grauInstrucao: 1|2|3|4|5|6|7|8|9|10|11|12;

  // Endereço
  logradouro: string;                   // max 40
  numeroLogradouro: string;             // max 5
  bairro: string;                       // max 60
  complemento?: string;                 // max 12
  cep: string;                          // 8 dígitos
  dddTelefone?: string;                 // 2 dígitos
  numeroTelefone?: string;              // 9 dígitos

  // Documentos
  numeroCTPS?: string;                  // 8 dígitos
  serieCTPS?: string;                   // 5 dígitos
  ufCTPS?: string;                      // 2 chars

  // Profissional
  dataAdmissao: Date | string;
  dataInicioSuspensao: Date | string;
  dataFimSuspensao: Date | string;
  cbo: string;                          // 6 dígitos
  numeroProcesso: string;               // max 23

  // Salários
  mesUltimoSalario: string;             // 01-12
  valorUltimoSalario: number;           // em reais (ex: 2500.80)
  mesPenultimoSalario?: string;
  valorPenultimoSalario?: number;
  mesAntepenultimoSalario?: string;
  valorAntepenultimoSalario?: number;

  // Curso/Bolsa
  cargaHoraria: 120 | 180 | 240 | 300;
  percentual: number;                   // 3 dígitos

  // Dados Bancários (todos opcionais, mas interdependentes)
  codigoBanco?: string;                 // 3 dígitos
  tipoConta?: 0 | 1;
  agenciaBancaria?: string;             // 4 dígitos
  dvAgencia?: string;                   // 1 char
  contaBancaria?: string;               // 12 dígitos
  dvContaBancaria?: string;             // 1 char

  // CEF
  caepf?: string;                       // 14 dígitos
}
```

---

## 6. Especificação da Planilha de Importação

### 6.1 Colunas Obrigatórias (ordem recomendada)

| Coluna | Nome Header | Exemplo |
|--------|------------|---------|
| A | nome_trabalhador | JOSE PEDRO |
| B | nome_mae | MARIA JOSE |
| C | cpf | 12345678901 |
| D | data_nascimento | 15/03/1985 |
| E | sexo | 1 |
| F | grau_instrucao | 07 |
| G | logradouro | RUA DAS ROSAS |
| H | numero_logradouro | 123 |
| I | bairro | CENTRO |
| J | cep | 01310100 |
| K | data_admissao | 01/01/2020 |
| L | data_inicio_suspensao | 01/02/2024 |
| M | data_fim_suspensao | 30/04/2024 |
| N | mes_ultimo_salario | 01 |
| O | valor_ultimo_salario | 2500.80 |
| P | cbo | 412110 |
| Q | numero_processo | 19966.000001/2024-01 |
| R | carga_horaria | 120 |
| S | percentual | 100 |

### 6.2 Colunas Opcionais

| Coluna | Nome Header | Exemplo |
|--------|------------|---------|
| T | complemento | APTO 12 |
| U | ddd_telefone | 11 |
| V | numero_telefone | 999999999 |
| W | numero_ctps | 12345678 |
| X | serie_ctps | 00123 |
| Y | uf_ctps | SP |
| Z | mes_penultimo_salario | 12 |
| AA | valor_penultimo_salario | 2500.80 |
| AB | mes_antepenultimo_salario | 11 |
| AC | valor_antepenultimo_salario | 2500.80 |
| AD | codigo_banco | 001 |
| AE | tipo_conta | 0 |
| AF | agencia_bancaria | 1234 |
| AG | dv_agencia | 5 |
| AH | conta_bancaria | 000012345678 |
| AI | dv_conta_bancaria | 9 |
| AJ | caepf | 12345678000195 |
