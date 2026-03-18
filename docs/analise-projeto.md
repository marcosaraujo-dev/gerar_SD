# Análise do Projeto — Sistema Gerador de Arquivo .SD
### Bolsa de Qualificação Profissional

---

## 1. Análise do Documento Base

### 1.1 Natureza do Arquivo
O arquivo `.SD` é um **arquivo de texto posicional** (fixed-width flat file), formato legado amplamente utilizado em sistemas governamentais brasileiros. Suas principais características:

- Extensão: `.SD`
- Encoding: UTF-8
- Quebra de linha: Windows (CRLF — `\r\n`) conforme print do Notepad no documento
- Tamanho fixo por linha: **450 caracteres**
- Sem delimitadores entre campos
- 3 tipos de registro: `00` (cabeçalho), `01` (trabalhador), `99` (trailler)

---

## 2. Mapeamento Completo dos Registros

### 2.1 Registro de Cabeçalho (Tipo 00)

| Campo | Pos. Início | Pos. Fim | Tamanho | Tipo | Obrig. | Regra |
|-------|------------|---------|---------|------|--------|-------|
| Tipo Registro | 1 | 2 | 2 | N | SIM | Fixo: "00" |
| Tipo Identificador | 3 | 3 | 1 | N | SIM | 1=CNPJ, 2=CEI, 3=CPF |
| Identificador Empresa | 4 | 17 | 14 | N | SIM | CNPJ/CEI/CPF, zeros à esq. |
| Versão Layout | 18 | 20 | 3 | N | SIM | Fixo: "001" |
| Filler | 21 | 450 | 430 | A | SIM | Espaços em branco |
| **TOTAL** | | | **450** | | | |

### 2.2 Registro de Trabalhador (Tipo 01)

| Campo | Pos. Início | Pos. Fim | Tamanho | Tipo | Obrig. | Regra |
|-------|------------|---------|---------|------|--------|-------|
| Tipo Registro | 1 | 2 | 2 | N | SIM | Fixo: "01" |
| Nome Trabalhador | 3 | 42 | 40 | A | SIM | Nome completo, max 40 |
| Nome Mãe | 43 | 82 | 40 | A | SIM | Nome completo, max 40 |
| Logradouro | 83 | 122 | 40 | A | SIM | Endereço, max 40 |
| Número Logradouro | 123 | 127 | 5 | A | SIM | Zeros à esq. |
| Bairro | 128 | 187 | 60 | A | SIM | Max 60 |
| Complemento | 188 | 199 | 12 | A | NÃO | |
| DDD Telefone | 200 | 201 | 2 | N | NÃO | Só números |
| Número Telefone | 202 | 210 | 9 | N | NÃO | Zeros à esq. |
| CEP | 211 | 218 | 8 | N | SIM | Só números |
| Filler | 219 | 229 | 11 | A | NÃO | Espaços |
| Número CTPS | 230 | 237 | 8 | N | NÃO | Zeros à esq. / 8 primeiros dígitos CPF (CTPS digital) |
| Série CTPS | 238 | 242 | 5 | N | NÃO | Zeros à esq. / 4 últimos dígitos CPF + zero (CTPS digital) |
| UF CTPS | 243 | 244 | 2 | A | NÃO | UF válida |
| CPF | 245 | 255 | 11 | N | SIM | Validação de CPF |
| Data Nascimento | 256 | 263 | 8 | N | SIM | DDMMAAAA |
| Sexo | 264 | 264 | 1 | N | SIM | 1=M, 2=F |
| Grau Instrução | 265 | 266 | 2 | N | SIM | 01 a 12 |
| Data Admissão | 267 | 274 | 8 | N | SIM | DDMMAAAA |
| Data Início Suspensão | 275 | 282 | 8 | N | SIM | DDMMAAAA |
| Data Fim Suspensão | 283 | 290 | 8 | N | SIM | DDMMAAAA |
| Mês Último Salário | 291 | 292 | 2 | N | SIM | 01 a 12 |
| Valor Último Salário | 293 | 302 | 10 | N | SIM | Zeros à esq., 2 dec. implícitas |
| Mês Penúltimo Salário | 303 | 304 | 2 | N | NÃO | 01 a 12 |
| Valor Penúltimo Salário | 305 | 314 | 10 | N | NÃO | Zeros à esq., 2 dec. implícitas |
| Mês Antepenúltimo Salário | 315 | 316 | 2 | N | NÃO | 01 a 12 |
| Valor Antepenúltimo Salário | 317 | 326 | 10 | N | NÃO | Zeros à esq., 2 dec. implícitas |
| CBO | 327 | 332 | 6 | N | SIM | Zeros à esq. |
| Número Processo | 333 | 355 | 23 | A | SIM | Espaços à dir. se menor |
| Carga Horária | 356 | 365 | 10 | N | SIM | Zeros à esq. (120/180/240/300) |
| Percentual | 366 | 368 | 3 | N | SIM | Zeros à esq. |
| Código Banco | 369 | 371 | 3 | N | NÃO | FEBRABAN, zeros à esq. |
| Tipo Conta | 372 | 372 | 1 | N | NÃO | 0=corrente, 1=poupança |
| Agência Bancária | 373 | 376 | 4 | N | NÃO | Zeros à esq. |
| DV Agência | 377 | 377 | 1 | A | NÃO | Pode ser branco |
| Conta Bancária | 378 | 389 | 12 | N | NÃO | Zeros à esq. |
| DV Conta Bancária | 390 | 390 | 1 | A | NÃO | |
| CAEPF | 391 | 404 | 14 | N | NÃO | Obrig. se Tipo Ident. = CPF |
| Filler | 405 | 450 | 46 | A | NÃO | Espaços |
| **TOTAL** | | | **450** | | | |

### 2.3 Registro Trailler (Tipo 99)

| Campo | Pos. Início | Pos. Fim | Tamanho | Tipo | Obrig. | Regra |
|-------|------------|---------|---------|------|--------|-------|
| Tipo Registro | 1 | 2 | 2 | N | SIM | Fixo: "99" |
| Total Requerimentos | 3 | 7 | 5 | N | SIM | Zeros à esq. |
| Filler | 8 | 450 | 443 | A | SIM | Espaços |
| **TOTAL** | | | **450** | | | |

---

## 3. Regras de Negócio Identificadas

### RN-01: Dependência CTPS
> Se qualquer campo (Número CTPS, Série CTPS ou UF CTPS) for preenchido, os outros dois se tornam **obrigatórios**.

### RN-02: Dependência Dados Bancários
> Se qualquer campo bancário (Código Banco, Tipo Conta, Agência, Conta, DV Conta) for preenchido, todos os demais tornam-se **obrigatórios**.

### RN-03: CAEPF
> O CAEPF é obrigatório quando o **Tipo Identificador = 3 (CPF)**.

### RN-04: CTPS Digital
> Para trabalhadores com somente CTPS Digital:
> - Número CTPS = 8 primeiros dígitos do CPF
> - Série CTPS = 4 últimos dígitos do CPF + zero à esquerda
> - UF CTPS = UF de domicílio do trabalhador

### RN-05: Conta Salário Proibida
> A conta informada para recebimento **não pode ser conta salário**, conforme restrição do Banco Central.

### RN-06: CEF — Código de Operação
> Para contas da Caixa Econômica Federal, os códigos de operação (013, 001, 023) **não fazem parte** do número da conta e devem ser ignorados.

### RN-07: Não Duplicidade
> Não devem ser transmitidos novos arquivos com os mesmos requerimentos (risco de duplicação no sistema).

### RN-08: Valor Salarial
> Valores monetários têm 2 casas decimais implícitas.
> Exemplo: R$ 2.500,80 → `0000250080`

### RN-09: Carga Horária
> Valores aceitos: 120, 180, 240 ou 300 horas (correspondendo a 2, 3, 4 ou 5 meses de suspensão).
> Nota: Lei 14.020/2020 limita a 3 meses na prática, mas os valores acima devem ser informados mesmo assim.

---

## 4. Análise de Complexidade

### 4.1 Campos com Lógica Complexa

| Campo | Complexidade | Motivo |
|-------|-------------|--------|
| CPF | Alta | Validação de dígitos verificadores |
| Dados Bancários | Alta | 5 campos interdependentes |
| CTPS | Média | Dependência entre 3 campos + regra CTPS Digital |
| Valores Salariais | Média | Conversão de decimal implícita |
| Número Processo | Média | Alinhamento à esquerda com espaços à direita |
| Datas | Baixa | Formato DDMMAAAA + validação de data |

### 4.2 Campos de Preenchimento Automático

Os seguintes campos podem ser gerados automaticamente pelo sistema:
- **Tipo Registro**: definido pelo tipo de linha (00/01/99)
- **Versão Layout**: sempre "001"
- **Fillers**: sempre espaços
- **Total Requerimentos**: contagem automática dos registros de trabalhador

---

## 5. Pontos de Atenção

1. **Encoding**: Manter UTF-8 conforme exemplo do documento
2. **Line endings**: Usar CRLF (Windows) conforme mostrado no Notepad
3. **Alinhamento numérico**: Zeros à esquerda (`zfill`)
4. **Alinhamento alfanumérico**: Espaços à direita (ljust) — exceto Número Logradouro que é zeros à esq.
5. **Sem separadores**: Nenhum caractere entre campos
6. **Tamanho total**: Cada linha deve ter exatamente 450 caracteres (verificar antes de salvar)
7. **Conta CEF**: Tratamento especial para Caixa Econômica Federal

---

## 6. Dados Necessários para Coleta

### Do Empregador
- Tipo de identificador (CNPJ/CEI/CPF)
- Número do identificador

### De Cada Trabalhador
**Dados Pessoais**
- Nome completo
- Nome da mãe
- CPF
- Data de nascimento
- Sexo
- Grau de instrução

**Endereço**
- Logradouro, número, complemento, bairro, CEP

**Contato** (opcional)
- DDD + telefone

**Documentos**
- CTPS (número, série, UF) — opcional se tiver CTPS Digital

**Dados Profissionais**
- Data de admissão
- CBO
- Data início e fim de suspensão
- Mês e valor do último salário (obrigatório)
- Mês e valor do penúltimo salário (opcional)
- Mês e valor do antepenúltimo salário (opcional)

**Processo**
- Número do processo SEI
- Carga horária do curso
- Percentual

**Dados Bancários** (opcional)
- Código banco, tipo conta, agência, DV agência, conta, DV conta
