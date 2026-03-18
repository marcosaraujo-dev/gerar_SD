# Critérios de Aceite — Sistema Gerador de Arquivo .SD
### Bolsa de Qualificação Profissional

---

## Convenções

- **CA** = Critério de Aceite
- **RF** = Requisito Funcional relacionado
- ✅ = Comportamento esperado (passa)
- ❌ = Comportamento que deve ser rejeitado (falha)

---

## CA-01 — Cadastro do Empregador

**RF-01 | Funcionalidade: Informar dados do empregador**

| # | Cenário | Resultado Esperado |
|---|---------|-------------------|
| 01.1 | Usuário seleciona tipo CNPJ e informa 14 dígitos válidos | ✅ Aceito, campo salvo corretamente |
| 01.2 | Usuário seleciona tipo CEI e informa número com menos de 14 dígitos | ✅ Sistema preenche zeros à esquerda automaticamente |
| 01.3 | Usuário seleciona tipo CPF e informa 11 dígitos | ✅ Sistema preenche zeros à esquerda para completar 14 |
| 01.4 | Usuário informa identificador com letras | ❌ Erro: "Campo aceita apenas números" |
| 01.5 | Usuário tenta gerar arquivo sem informar o empregador | ❌ Bloqueio com mensagem de campo obrigatório |

---

## CA-02 — Cadastro de Trabalhadores

**RF-02 | Funcionalidade: Adicionar trabalhadores**

| # | Cenário | Resultado Esperado |
|---|---------|-------------------|
| 02.1 | Usuário adiciona 1 trabalhador com todos os campos obrigatórios | ✅ Trabalhador salvo na lista |
| 02.2 | Usuário adiciona 50 trabalhadores | ✅ Todos listados, arquivo gerado com 50 registros |
| 02.3 | Usuário tenta salvar trabalhador sem nome | ❌ Erro: "Nome do Trabalhador é obrigatório" |
| 02.4 | Usuário informa nome com mais de 40 caracteres | ❌ Erro: "Nome máximo 40 caracteres" ou truncamento com aviso |
| 02.5 | Usuário remove um trabalhador da lista | ✅ Removido, contador atualizado |
| 02.6 | Usuário edita dados de um trabalhador já adicionado | ✅ Dados atualizados corretamente |

---

## CA-03 — Validação de CPF

**RF-03 | Funcionalidade: Validação de documentos**

| # | Cenário | Resultado Esperado |
|---|---------|-------------------|
| 03.1 | CPF válido informado (ex: 529.982.247-25) | ✅ Aceito |
| 03.2 | CPF com dígitos verificadores incorretos | ❌ Erro: "CPF inválido" |
| 03.3 | CPF com todos os dígitos iguais (ex: 111.111.111-11) | ❌ Erro: "CPF inválido" |
| 03.4 | CPF com menos de 11 dígitos | ❌ Erro: "CPF deve ter 11 dígitos" |
| 03.5 | CPF informado com formatação (pontos e traço) | ✅ Sistema remove formatação e valida |

---

## CA-04 — Validação de Datas

**RF-03 | Funcionalidade: Validação de campos de data**

| # | Cenário | Resultado Esperado |
|---|---------|-------------------|
| 04.1 | Data válida: 15/03/1990 | ✅ Aceito, convertido para 15031990 |
| 04.2 | Data inválida: 31/02/2023 | ❌ Erro: "Data inválida" |
| 04.3 | Data de fim de suspensão anterior à data de início | ❌ Erro: "Data fim deve ser posterior à data início" |
| 04.4 | Data de admissão posterior à data de início de suspensão | ❌ Erro: "Data admissão deve ser anterior ao início da suspensão" |
| 04.5 | Data com formato incorreto (ex: 1990-03-15) | ❌ Erro com orientação de formato esperado |

---

## CA-05 — Validação de Dependência CTPS

**RF-03 | Regra de negócio: Interdependência de campos CTPS**

| # | Cenário | Resultado Esperado |
|---|---------|-------------------|
| 05.1 | Nenhum campo CTPS preenchido | ✅ Aceito (todos opcionais) |
| 05.2 | Apenas Número CTPS preenchido | ❌ Erro: "Série CTPS e UF CTPS são obrigatórios quando Número CTPS é informado" |
| 05.3 | Apenas Série CTPS preenchida | ❌ Erro: "Número CTPS e UF CTPS são obrigatórios quando Série CTPS é informada" |
| 05.4 | Número CTPS + Série CTPS + UF CTPS preenchidos | ✅ Aceito |
| 05.5 | UF CTPS com valor inválido (ex: "XX") | ❌ Erro: "UF inválida" |

---

## CA-06 — Validação de Dados Bancários

**RF-03 | Regra de negócio: Interdependência de dados bancários**

| # | Cenário | Resultado Esperado |
|---|---------|-------------------|
| 06.1 | Nenhum dado bancário preenchido | ✅ Aceito (dados opcionais) |
| 06.2 | Apenas Código Banco preenchido | ❌ Erro: "Agência, Conta, DV Conta e Tipo Conta são obrigatórios" |
| 06.3 | Todos os campos bancários obrigatórios preenchidos | ✅ Aceito |
| 06.4 | Tipo Conta com valor diferente de 0 ou 1 | ❌ Erro: "Tipo Conta inválido (0=corrente, 1=poupança)" |
| 06.5 | Conta bancária com mais de 12 dígitos | ❌ Erro: "Conta bancária máximo 12 dígitos" |

---

## CA-07 — Validação de Salários

**RF-03 | Funcionalidade: Campos de valor monetário**

| # | Cenário | Resultado Esperado |
|---|---------|-------------------|
| 07.1 | Valor 2500.80 informado | ✅ Convertido para `0000250080` no arquivo |
| 07.2 | Último salário não informado | ❌ Erro: "Valor do último salário é obrigatório" |
| 07.3 | Mês do último salário com valor 00 ou > 12 | ❌ Erro: "Mês inválido (01-12)" |
| 07.4 | Penúltimo salário informado sem mês correspondente | ❌ Erro: "Informe o mês do penúltimo salário" |
| 07.5 | Valor salarial negativo | ❌ Erro: "Valor deve ser positivo" |

---

## CA-08 — Validação de Carga Horária

**RF-03 | Funcionalidade: Campo carga horária**

| # | Cenário | Resultado Esperado |
|---|---------|-------------------|
| 08.1 | Carga horária = 120 (2 meses) | ✅ Gravado como `0000000120` |
| 08.2 | Carga horária = 180 (3 meses) | ✅ Aceito |
| 08.3 | Carga horária = 240 (4 meses) | ✅ Aceito |
| 08.4 | Carga horária = 300 (5 meses) | ✅ Aceito |
| 08.5 | Carga horária = 100 (valor não previsto) | ❌ Erro: "Carga horária deve ser 120, 180, 240 ou 300" |

---

## CA-09 — Validação do CAEPF

**RF-03 | Regra: CAEPF obrigatório para CPF**

| # | Cenário | Resultado Esperado |
|---|---------|-------------------|
| 09.1 | Tipo Identificador = CNPJ, CAEPF não informado | ✅ Aceito |
| 09.2 | Tipo Identificador = CPF, CAEPF não informado | ❌ Erro: "CAEPF obrigatório para empregadores com CPF" |
| 09.3 | Tipo Identificador = CPF, CAEPF informado | ✅ Aceito |

---

## CA-10 — Geração do Arquivo

**RF-04 | Funcionalidade: Exportar arquivo .SD**

| # | Cenário | Resultado Esperado |
|---|---------|-------------------|
| 10.1 | Geração com 1 trabalhador sem erros | ✅ Arquivo com 3 linhas (header + 1 worker + trailer) |
| 10.2 | Cada linha gerada deve ter exatamente 450 caracteres | ✅ `len(linha) == 450` para todas as linhas |
| 10.3 | Linha de cabeçalho começa com "00" | ✅ Posições 1-2 = "00" |
| 10.4 | Linha de trabalhador começa com "01" | ✅ Posições 1-2 = "01" |
| 10.5 | Linha de trailler começa com "99" | ✅ Posições 1-2 = "99" |
| 10.6 | Trailler com Total = número de trabalhadores cadastrados | ✅ `00002` para 2 trabalhadores |
| 10.7 | Arquivo gerado com extensão `.SD` | ✅ Nome do arquivo termina em `.SD` |
| 10.8 | Fillers preenchidos com espaços | ✅ Posições de filler contêm apenas espaço (0x20) |
| 10.9 | Usuário tenta gerar com lista de trabalhadores vazia | ❌ Erro: "Adicione ao menos um trabalhador" |
| 10.10 | Usuário tenta gerar com erros de validação pendentes | ❌ Bloqueio com lista de erros |

---

## CA-11 — Importação em Lote (CSV/Excel)

**RF-02 | Funcionalidade: Importar dados de trabalhadores**

| # | Cenário | Resultado Esperado |
|---|---------|-------------------|
| 11.1 | Upload de planilha com colunas corretas | ✅ Trabalhadores importados, listados para revisão |
| 11.2 | Planilha com linhas inválidas (CPF errado) | ✅ Importa válidos, exibe lista de erros por linha |
| 11.3 | Planilha com coluna obrigatória ausente | ❌ Erro: "Coluna '[nome]' não encontrada na planilha" |
| 11.4 | Planilha vazia | ❌ Erro: "Nenhum trabalhador encontrado na planilha" |

---

## CA-12 — Formatação Posicional

**RF-04 | Funcionalidade: Integridade do formato posicional**

| # | Cenário | Resultado Esperado |
|---|---------|-------------------|
| 12.1 | Campo alfanumérico com menos caracteres que o definido | ✅ Completado com espaços à direita |
| 12.2 | Campo numérico com menos dígitos que o definido | ✅ Completado com zeros à esquerda |
| 12.3 | Campo alfanumérico maior que o tamanho máximo | ❌ Erro de validação antes da geração |
| 12.4 | Nome do processo com 20 caracteres (< 23) | ✅ Completado com 3 espaços à direita |
| 12.5 | Verificação manual do arquivo gerado em editor hexadecimal | ✅ Sem bytes extras, offsets corretos |

---

## CA-13 — Geração com Inconsistências

**RF-06 | Funcionalidade: Tratamento diferenciado de erros bloqueantes e avisos**

### Erros Bloqueantes

| # | Cenário | Resultado Esperado |
|---|---------|-------------------|
| 13.1 | Trabalhador com CPF cujos dígitos verificadores são inválidos | ❌ Erro bloqueante: "CPF inválido — verifique os dígitos." Geração impedida. Botão de gerar permanece desabilitado até correção. |
| 13.1b | Trabalhador com CPF composto por dígitos todos iguais (ex: 111.111.111-11) | ❌ Erro bloqueante: "CPF com todos os dígitos iguais não é válido." Geração impedida. |
| 13.1c | Qualquer linha que, após montagem, resultaria em tamanho diferente de 450 caracteres | ❌ Erro bloqueante: "Erro interno: linha do trabalhador [nome] gerada com [N] caracteres (esperado: 450)." Geração impedida. |

### Avisos — CTPS Parcialmente Preenchido

| # | Cenário | Resultado Esperado |
|---|---------|-------------------|
| 13.2 | Trabalhador com apenas Número CTPS preenchido (Série CTPS e UF CTPS em branco) | ✅ Aviso exibido: "Trabalhador [nome]: Número CTPS foi informado sem Série CTPS e UF CTPS." Usuário pode confirmar ou voltar para corrigir. |
| 13.2b | Trabalhador com Número CTPS e Série CTPS preenchidos, mas sem UF CTPS | ✅ Aviso exibido: "Trabalhador [nome]: UF CTPS não foi informada." Usuário pode confirmar ou voltar para corrigir. |

### Avisos — Dados Bancários Parcialmente Preenchidos

| # | Cenário | Resultado Esperado |
|---|---------|-------------------|
| 13.3 | Código Banco informado sem Agência, Conta, DV Conta e Tipo Conta | ✅ Aviso exibido: "Trabalhador [nome]: Código Banco informado sem todos os campos bancários obrigatórios." Usuário pode confirmar ou voltar para corrigir. |
| 13.3b | Conta Bancária informada sem Código Banco | ✅ Aviso exibido: "Trabalhador [nome]: Conta bancária informada sem Código Banco ou Tipo Conta." Usuário pode confirmar ou voltar para corrigir. |

### Diálogo de Confirmação

| # | Cenário | Resultado Esperado |
|---|---------|-------------------|
| 13.4 | Usuário clica em "Gerar" com um ou mais avisos e nenhum erro bloqueante | ✅ Diálogo de confirmação exibido com título "Arquivo gerado com inconsistências", mensagem introdutória e lista completa de todos os avisos agrupados por trabalhador. Dois botões visíveis: "Gerar mesmo assim" e "Voltar e corrigir". |
| 13.4b | Dois trabalhadores com avisos distintos | ✅ Diálogo lista os avisos de cada trabalhador separadamente, identificando cada um pelo nome. |
| 13.4c | Usuário clica em "Voltar e corrigir" no diálogo | ✅ Diálogo fechado, formulário permanece exatamente como estava. Nenhum arquivo é gerado. |

### Geração Após Confirmação de Avisos

| # | Cenário | Resultado Esperado |
|---|---------|-------------------|
| 13.5 | Usuário clica em "Gerar mesmo assim" no diálogo de confirmação | ✅ Arquivo `.SD` gerado normalmente. Diálogo de sucesso exibido: "Arquivo gerado com sucesso. [N] trabalhador(es) incluído(s). Verifique os avisos registrados antes de transmitir o arquivo." |
| 13.5b | Arquivo gerado após confirmação de avisos | ✅ Conteúdo do arquivo é idêntico ao que seria gerado sem avisos — os campos com dados incompletos são gerados em branco (espaços ou zeros conforme o tipo), sem corrupção do leiaute posicional. |
| 13.5c | Mistura de erros e avisos no mesmo conjunto de trabalhadores | ❌ Geração impedida pelos erros bloqueantes. O diálogo de confirmação de avisos não é exibido enquanto houver erros. A tela exibe a lista de erros bloqueantes com indicação clara de que devem ser corrigidos antes de prosseguir. |
