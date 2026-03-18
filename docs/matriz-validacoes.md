# Matriz de Validações — Sistema Gerador de Arquivo .SD
### Bolsa de Qualificação Profissional (BQP)

---

## Convenções

| Símbolo | Significado |
|---------|------------|
| **ERRO** | Bloqueante — geração impedida até correção |
| **AVISO** | Não bloqueante — usuário pode confirmar e gerar mesmo assim |
| **AUTO** | Campo preenchido automaticamente pelo sistema, sem validação manual |
| Obrig. = SIM | Campo sempre obrigatório |
| Obrig. = NÃO | Campo opcional; validações se aplicam apenas quando preenchido |
| Obrig. = COND | Obrigatoriedade condicional conforme regra de negócio |

---

## 1. Dados do Empregador (Cabeçalho)

| Campo | Obrig. | Tipo de Validação | Severidade | Mensagem de Erro | Mensagem de Aviso |
|-------|--------|-------------------|------------|------------------|-------------------|
| Tipo Identificador | SIM | Valor deve ser CNPJ, CEI ou CPF | ERRO | "Selecione o tipo de identificador do empregador." | — |
| Identificador Empresa | SIM | Apenas dígitos numéricos; tamanho 14 com zeros à esquerda | ERRO | "O identificador deve conter apenas números." | — |
| Versão Layout | AUTO | Fixo "001", gerado pelo sistema | AUTO | — | — |

---

## 2. Registro de Trabalhador — Campos Obrigatórios

Todos os campos desta seção bloqueiam a geração quando ausentes ou inválidos.

| Campo | Pos. | Tam. | Validação | Severidade | Mensagem de Erro |
|-------|------|------|-----------|------------|-----------------|
| Tipo Registro | 1–2 | 2 | Fixo "01", gerado automaticamente | AUTO | — |
| Nome Trabalhador | 3–42 | 40 | Obrigatório; máximo 40 caracteres alfanuméricos | ERRO | "Nome do Trabalhador é obrigatório." / "Nome deve ter no máximo 40 caracteres." |
| Nome Mãe | 43–82 | 40 | Obrigatório; máximo 40 caracteres alfanuméricos | ERRO | "Nome da Mãe é obrigatório." / "Nome da Mãe deve ter no máximo 40 caracteres." |
| Logradouro | 83–122 | 40 | Obrigatório; máximo 40 caracteres | ERRO | "Logradouro é obrigatório." / "Logradouro deve ter no máximo 40 caracteres." |
| Número Logradouro | 123–127 | 5 | Obrigatório; máximo 5 caracteres; zeros à esquerda | ERRO | "Número do logradouro é obrigatório." |
| Bairro | 128–187 | 60 | Obrigatório; máximo 60 caracteres | ERRO | "Bairro é obrigatório." / "Bairro deve ter no máximo 60 caracteres." |
| CEP | 211–218 | 8 | Obrigatório; exatamente 8 dígitos numéricos | ERRO | "CEP é obrigatório." / "CEP deve conter exatamente 8 dígitos numéricos." |
| CPF | 245–255 | 11 | Obrigatório; 11 dígitos; dígitos verificadores válidos; sem dígitos todos iguais | ERRO | "CPF é obrigatório." / "CPF inválido — verifique os dígitos." / "CPF com todos os dígitos iguais não é válido." |
| Data Nascimento | 256–263 | 8 | Obrigatório; data válida; formato DDMMAAAA | ERRO | "Data de Nascimento é obrigatória." / "Data de Nascimento inválida." |
| Sexo | 264 | 1 | Obrigatório; valor 1 (masculino) ou 2 (feminino) | ERRO | "Sexo é obrigatório." / "Sexo inválido — use 1 para masculino ou 2 para feminino." |
| Grau Instrução | 265–266 | 2 | Obrigatório; valor entre 01 e 12 | ERRO | "Grau de Instrução é obrigatório." / "Grau de Instrução inválido — use valores de 01 a 12." |
| Data Admissão | 267–274 | 8 | Obrigatório; data válida; anterior à Data Início Suspensão | ERRO | "Data de Admissão é obrigatória." / "Data de Admissão inválida." / "Data de Admissão deve ser anterior ao início da suspensão." |
| Data Início Suspensão | 275–282 | 8 | Obrigatório; data válida; posterior à Data Admissão | ERRO | "Data de Início da Suspensão é obrigatória." / "Data de Início da Suspensão inválida." |
| Data Fim Suspensão | 283–290 | 8 | Obrigatório; data válida; posterior à Data Início Suspensão | ERRO | "Data de Fim da Suspensão é obrigatória." / "Data de Fim da Suspensão inválida." / "Data de Fim deve ser posterior à Data de Início da Suspensão." |
| Mês Último Salário | 291–292 | 2 | Obrigatório; valor entre 01 e 12 | ERRO | "Mês do Último Salário é obrigatório." / "Mês inválido — use valores de 01 a 12." |
| Valor Último Salário | 293–302 | 10 | Obrigatório; valor positivo; 2 casas decimais implícitas | ERRO | "Valor do Último Salário é obrigatório." / "Valor deve ser positivo." |
| CBO | 327–332 | 6 | Obrigatório; 6 dígitos numéricos; zeros à esquerda | ERRO | "Código CBO é obrigatório." / "CBO deve conter 6 dígitos." |
| Número Processo | 333–355 | 23 | Obrigatório; máximo 23 caracteres; espaços à direita se menor | ERRO | "Número do Processo é obrigatório." / "Número do Processo deve ter no máximo 23 caracteres." |
| Carga Horária | 356–365 | 10 | Obrigatório; valor exato: 120, 180, 240 ou 300 | ERRO | "Carga Horária é obrigatória." / "Carga Horária deve ser 120, 180, 240 ou 300 horas." |
| Percentual | 366–368 | 3 | Obrigatório; 3 dígitos numéricos; zeros à esquerda | ERRO | "Percentual é obrigatório." |

---

## 3. Registro de Trabalhador — Campos Opcionais sem Dependência

Estes campos são individualmente opcionais. Quando informados, são validados no nível de formato; violações de formato são tratadas como **ERRO**.

| Campo | Pos. | Tam. | Validação quando preenchido | Severidade | Mensagem de Erro |
|-------|------|------|----------------------------|------------|-----------------|
| Complemento | 188–199 | 12 | Máximo 12 caracteres | ERRO | "Complemento deve ter no máximo 12 caracteres." |
| DDD Telefone | 200–201 | 2 | Exatamente 2 dígitos numéricos | ERRO | "DDD deve conter 2 dígitos numéricos." |
| Número Telefone | 202–210 | 9 | Até 9 dígitos numéricos; zeros à esquerda | ERRO | "Número de telefone deve conter apenas dígitos." |

---

## 4. Regras de Dependência — Campos com Aviso

Esta seção descreve todas as situações em que um grupo de campos possui interdependência. O preenchimento parcial gera **AVISO** (não bloqueante), pois a omissão pode ser intencional em alguns cenários.

---

### 4.1 Dependência CTPS (RN-01)

**Regra:** Se qualquer um dos três campos CTPS for preenchido, os outros dois tornam-se obrigatórios.

| Situação | Campos Envolvidos | Severidade | Mensagem de Aviso |
|----------|------------------|------------|-------------------|
| Apenas Número CTPS preenchido | Número CTPS (230–237), Série CTPS (238–242), UF CTPS (243–244) | AVISO | "Trabalhador [nome]: Número CTPS foi informado sem Série CTPS e UF CTPS. O registro será gerado com esses campos em branco." |
| Apenas Série CTPS preenchida | Idem | AVISO | "Trabalhador [nome]: Série CTPS foi informada sem Número CTPS e UF CTPS. O registro será gerado com esses campos em branco." |
| Apenas UF CTPS preenchida | Idem | AVISO | "Trabalhador [nome]: UF CTPS foi informada sem Número CTPS e Série CTPS. O registro será gerado com esses campos em branco." |
| Número CTPS + Série CTPS, sem UF CTPS | Idem | AVISO | "Trabalhador [nome]: UF CTPS não foi informada. O registro será gerado com UF CTPS em branco." |
| Número CTPS + UF CTPS, sem Série CTPS | Idem | AVISO | "Trabalhador [nome]: Série CTPS não foi informada. O registro será gerado com Série CTPS em branco." |
| Série CTPS + UF CTPS, sem Número CTPS | Idem | AVISO | "Trabalhador [nome]: Número CTPS não foi informado. O registro será gerado com Número CTPS em branco." |

**Validações de formato dentro do grupo CTPS (quando preenchidos):**

| Campo | Validação | Severidade | Mensagem de Erro |
|-------|-----------|------------|-----------------|
| Número CTPS | 8 dígitos numéricos; zeros à esquerda | ERRO | "Número CTPS deve conter 8 dígitos numéricos." |
| Série CTPS | 5 dígitos numéricos; zeros à esquerda | ERRO | "Série CTPS deve conter 5 dígitos numéricos." |
| UF CTPS | 2 letras; UF brasileira válida | ERRO | "UF CTPS inválida — informe uma UF brasileira (ex: SP, RJ)." |

---

### 4.2 Dependência Dados Bancários (RN-02)

**Regra:** Se qualquer campo do grupo bancário for preenchido, todos os demais tornam-se obrigatórios.

| Situação | Campos Envolvidos | Severidade | Mensagem de Aviso |
|----------|------------------|------------|-------------------|
| Código Banco informado sem Agência, Conta, DV Conta ou Tipo Conta | Código Banco (369–371), Tipo Conta (372), Agência (373–376), DV Agência (377), Conta Bancária (378–389), DV Conta (390) | AVISO | "Trabalhador [nome]: Código Banco foi informado sem todos os campos bancários obrigatórios. O registro será gerado com os dados bancários incompletos." |
| Agência informada sem Código Banco, Conta ou Tipo Conta | Idem | AVISO | "Trabalhador [nome]: Agência bancária informada sem Código Banco, Conta ou Tipo Conta. O registro será gerado com os dados bancários incompletos." |
| Conta Bancária informada sem Código Banco ou Tipo Conta | Idem | AVISO | "Trabalhador [nome]: Conta bancária informada sem Código Banco ou Tipo Conta. O registro será gerado com os dados bancários incompletos." |

**Validações de formato dentro do grupo bancário (quando preenchidos):**

| Campo | Validação | Severidade | Mensagem de Erro |
|-------|-----------|------------|-----------------|
| Código Banco | 3 dígitos numéricos; código FEBRABAN válido | ERRO | "Código Banco inválido — consulte a tabela FEBRABAN." |
| Tipo Conta | Valor 0 (corrente) ou 1 (poupança) | ERRO | "Tipo Conta inválido — use 0 para corrente ou 1 para poupança." |
| Agência Bancária | 4 dígitos numéricos; zeros à esquerda | ERRO | "Agência deve conter 4 dígitos numéricos." |
| DV Agência | 1 caractere alfanumérico (pode ser branco) | ERRO | "DV da Agência deve ser 1 caractere." |
| Conta Bancária | Até 12 dígitos numéricos; zeros à esquerda | ERRO | "Conta bancária deve conter no máximo 12 dígitos numéricos." |
| DV Conta Bancária | 1 caractere alfanumérico | ERRO | "DV da Conta deve ser 1 caractere." |

---

### 4.3 Dependência Salários — Penúltimo e Antepenúltimo (sem RN formal)

**Regra:** Quando um valor salarial histórico é informado, o mês correspondente deve ser informado também, e vice-versa.

| Situação | Severidade | Mensagem de Aviso |
|----------|------------|-------------------|
| Mês Penúltimo Salário informado sem Valor Penúltimo | AVISO | "Trabalhador [nome]: Mês do Penúltimo Salário informado sem o valor correspondente. O campo será gerado em branco." |
| Valor Penúltimo Salário informado sem Mês Penúltimo | AVISO | "Trabalhador [nome]: Valor do Penúltimo Salário informado sem o mês correspondente. O campo de mês será gerado em branco." |
| Mês Antepenúltimo informado sem Valor Antepenúltimo | AVISO | "Trabalhador [nome]: Mês do Antepenúltimo Salário informado sem o valor correspondente. O campo será gerado em branco." |
| Valor Antepenúltimo informado sem Mês Antepenúltimo | AVISO | "Trabalhador [nome]: Valor do Antepenúltimo Salário informado sem o mês correspondente. O campo de mês será gerado em branco." |

---

### 4.4 CAEPF — Obrigatoriedade Condicional (RN-03)

**Regra:** CAEPF é obrigatório quando Tipo Identificador do empregador = CPF (valor 3).

| Situação | Severidade | Mensagem |
|----------|------------|----------|
| Tipo Identificador = CPF e CAEPF não informado | ERRO | "CAEPF é obrigatório para empregadores identificados por CPF." |
| Tipo Identificador = CNPJ ou CEI e CAEPF informado | Informativo (sem bloqueio) | — |
| CAEPF informado com formato inválido (não numérico ou tamanho diferente de 14) | ERRO | "CAEPF deve conter 14 dígitos numéricos." |

---

## 5. Validações Estruturais (Integridade do Arquivo)

Estas validações são executadas sobre o arquivo gerado antes da gravação. Falhas são sempre **ERRO** bloqueante.

| Situação | Severidade | Mensagem de Erro |
|----------|------------|-----------------|
| Qualquer linha com tamanho diferente de 450 caracteres | ERRO | "Erro interno: linha do trabalhador [nome] gerada com [N] caracteres (esperado: 450). Contate o suporte." |
| Lista de trabalhadores vazia | ERRO | "Adicione ao menos um trabalhador antes de gerar o arquivo." |
| Dados do empregador não preenchidos | ERRO | "Preencha os dados do empregador antes de gerar o arquivo." |
| Tipo de registro com valor diferente de 00, 01 ou 99 | ERRO | "Erro interno: tipo de registro inválido detectado. Contate o suporte." |

---

## 6. Resumo — Erros vs Avisos por Grupo de Campo

| Grupo | Tipo de Problema | Severidade |
|-------|-----------------|------------|
| Campos obrigatórios ausentes | Qualquer campo obrigatório vazio | ERRO |
| CPF inválido | Dígitos verificadores incorretos ou todos iguais | ERRO |
| Datas inválidas | Data inexistente ou ordem incorreta | ERRO |
| Carga Horária fora dos valores permitidos | Valor diferente de 120, 180, 240 ou 300 | ERRO |
| Código Banco inválido (quando informado) | Código fora da tabela FEBRABAN | ERRO |
| Tipo Conta inválido (quando informado) | Valor diferente de 0 ou 1 | ERRO |
| UF CTPS inválida (quando informada) | UF não reconhecida | ERRO |
| CAEPF ausente com Tipo Identificador = CPF | Campo condicional obrigatório ausente | ERRO |
| Integridade posicional | Linha com tamanho diferente de 450 | ERRO |
| CTPS parcialmente preenchido | Apenas parte dos 3 campos informada | AVISO |
| Dados bancários parcialmente preenchidos | Apenas parte do grupo bancário informada | AVISO |
| Mês/valor salarial histórico desemparelhado | Um informado sem o outro | AVISO |

---

## 7. Comportamento do Diálogo de Confirmação (Avisos)

Quando existem apenas avisos (e nenhum erro bloqueante), o sistema exibe um diálogo antes de prosseguir com a geração. O diálogo deve:

1. Apresentar o título "Arquivo gerado com inconsistências"
2. Exibir a mensagem introdutória: "Foram encontrados os seguintes avisos. O arquivo pode ser gerado, mas verifique se as informações estão corretas antes de transmiti-lo."
3. Listar todos os avisos em ordem, agrupados por trabalhador
4. Oferecer dois botões:
   - **"Gerar mesmo assim"** — prossegue com a geração e salva o arquivo
   - **"Voltar e corrigir"** — fecha o diálogo e retorna ao formulário sem gerar

Se o usuário clicar em "Gerar mesmo assim", o arquivo é gerado normalmente e o sistema exibe a mensagem de sucesso habitual com a contagem de registros.

---

## 8. Mensagens de Sucesso

| Situação | Mensagem |
|----------|----------|
| Arquivo gerado sem nenhum problema | "Arquivo gerado com sucesso. [N] trabalhador(es) incluído(s)." |
| Arquivo gerado após confirmação de avisos | "Arquivo gerado com sucesso. [N] trabalhador(es) incluído(s). Verifique os avisos registrados antes de transmitir o arquivo." |
