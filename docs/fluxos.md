# Fluxos do Sistema — Gerador de Arquivo .SD
### Bolsa de Qualificação Profissional

---

## 1. Fluxo Principal — Geração do Arquivo .SD

```
┌─────────────────────────────────────────────────────────────────────────┐
│                   FLUXO PRINCIPAL: GERAR ARQUIVO .SD                    │
└─────────────────────────────────────────────────────────────────────────┘

    [INÍCIO]
        │
        ▼
┌─────────────────┐
│  1. Informar    │
│  Dados do       │
│  Empregador     │
│  (CNPJ/CEI/CPF) │
└────────┬────────┘
         │
         ▼
    ┌────────────┐      NÃO
    │ Dados do   ├──────────────► [Exibir erros de validação]
    │ Empregador │                        │
    │ válidos?   │◄───────────────────────┘
    └────┬───────┘
         │ SIM
         ▼
┌──────────────────┐
│  2. Adicionar    │
│  Trabalhadores   │◄──────────────────────────────┐
│  (manual ou      │                               │
│  importar lote)  │                               │
└────────┬─────────┘                               │
         │                                         │
         ▼                                         │
    ┌────────────┐      NÃO                        │
    │ Dados do   ├──────────────► [Exibir erros]   │
    │ trabalhador│                      │           │
    │ válidos?   │◄─────────────────────┘           │
    └────┬───────┘                                  │
         │ SIM                                      │
         ▼                                          │
┌─────────────────┐   SIM                          │
│ Adicionar mais  ├──────────────────────────────── ┘
│ trabalhadores?  │
└────────┬────────┘
         │ NÃO
         ▼
┌─────────────────┐
│  3. Revisar     │
│  Lista de       │
│  Trabalhadores  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  4. Gerar       │
│  Arquivo .SD    │
└────────┬────────┘
         │
         ▼
    ┌────────────┐      NÃO
    │ Validação  ├──────────────► [Exibir lista de erros]
    │ final OK?  │                [Impedir download]
    └────┬───────┘
         │ SIM
         ▼
┌─────────────────┐
│  5. Download    │
│  arquivo.SD     │
└────────┬────────┘
         │
         ▼
    [FIM]
```

---

## 2. Fluxo de Geração de Linha — Cabeçalho

```
ENTRADA: { tipoIdentificador, identificador }

┌─────────────────────────────────────────────────────┐
│                GERAR LINHA CABEÇALHO                │
├──────┬──────────┬────────────────────────────────── ┤
│ Pos  │ Tam      │ Lógica                            │
├──────┼──────────┼────────────────────────────────── ┤
│ 1-2  │ 2        │ "00" (fixo)                       │
│ 3    │ 1        │ tipoIdentificador (1, 2 ou 3)     │
│ 4-17 │ 14       │ identificador.zfill(14)           │
│18-20 │ 3        │ "001" (fixo)                      │
│21-450│ 430      │ " " * 430                         │
└──────┴──────────┴────────────────────────────────── ┘
         │
         ▼
    assert len(linha) == 450
         │
         ▼
    RETORNA linha (string 450 chars)
```

---

## 3. Fluxo de Geração de Linha — Trabalhador

```
ENTRADA: { trabalhador: Trabalhador }

┌────────────────────────────────────────────────────┐
│              GERAR LINHA TRABALHADOR               │
└───────────────────────┬────────────────────────────┘
                        │
          ┌─────────────┼──────────────────┐
          ▼             ▼                  ▼
   [GRUPO 1-2]    [GRUPO 3-5]       [GRUPO 6-10]
   Identificação  Endereço/Tel      Profissional/
   + Dados        + Documentos      Salários/
   Pessoais                         Banco

┌─────────────────────────────────────────────────────────────┐
│                  MONTAGEM SEQUENCIAL                        │
├──────┬─────┬────────────────────────────────────────────── ┤
│ Pos  │ Tam │ Campo → Transformação                         │
├──────┼─────┼────────────────────────────────────────────── ┤
│ 1-2  │  2  │ "01"                                          │
│ 3-42 │ 40  │ nome.upper().ljust(40)                        │
│43-82 │ 40  │ nomeMae.upper().ljust(40)                     │
│83-122│ 40  │ logradouro.upper().ljust(40)                  │
│  123 │  5  │ numeroLogradouro.zfill(5)  ← zeros            │
│  128 │ 60  │ bairro.upper().ljust(60)                      │
│  188 │ 12  │ (complemento or "").ljust(12)                 │
│  200 │  2  │ (ddd or "").zfill(2) ou "  "                  │
│  202 │  9  │ (telefone or "").zfill(9) ou "         "      │
│  211 │  8  │ cep.zfill(8)                                  │
│  219 │ 11  │ " " * 11  (filler)                            │
│  230 │  8  │ (numeroCTPS or "").zfill(8) ou "        "     │
│  238 │  5  │ (serieCTPS or "").zfill(5) ou "     "         │
│  243 │  2  │ (ufCTPS or "  ").ljust(2)                     │
│  245 │ 11  │ cpf.zfill(11)                                 │
│  256 │  8  │ formatar_data(dataNascimento)                 │
│  264 │  1  │ str(sexo)                                     │
│  265 │  2  │ str(grauInstrucao).zfill(2)                   │
│  267 │  8  │ formatar_data(dataAdmissao)                   │
│  275 │  8  │ formatar_data(dataInicioSuspensao)            │
│  283 │  8  │ formatar_data(dataFimSuspensao)               │
│  291 │  2  │ mesUltimoSalario.zfill(2)                     │
│  293 │ 10  │ converter_valor(valorUltimoSalario)           │
│  303 │  2  │ (mesPenultimo or "  ")                        │
│  305 │ 10  │ converter_valor(valorPenultimo) ou "0" * 10   │
│  315 │  2  │ (mesAntepenultimo or "  ")                    │
│  317 │ 10  │ converter_valor(valorAntepenultimo) ou zeros  │
│  327 │  6  │ cbo.zfill(6)                                  │
│  333 │ 23  │ numeroProcesso.ljust(23) ← espaços à dir.     │
│  356 │ 10  │ str(cargaHoraria).zfill(10)                   │
│  366 │  3  │ str(percentual).zfill(3)                      │
│  369 │  3  │ (codigoBanco or "   ")                        │
│  372 │  1  │ str(tipoConta) ou " "                         │
│  373 │  4  │ (agencia or "    ")                           │
│  377 │  1  │ (dvAgencia or " ")                            │
│  378 │ 12  │ (conta or "").zfill(12) ou "            "     │
│  390 │  1  │ (dvConta or " ")                              │
│  391 │ 14  │ (caepf or "").zfill(14) ou "              "   │
│  405 │ 46  │ " " * 46  (filler final)                      │
└──────┴─────┴────────────────────────────────────────────── ┘
                        │
                        ▼
              assert len(linha) == 450
                        │
                        ▼
                 RETORNA linha
```

---

## 4. Fluxo de Geração de Linha — Trailler

```
ENTRADA: { totalTrabalhadores: int }

┌─────────────────────────────────────────────────────┐
│                GERAR LINHA TRAILLER                 │
├──────┬──────────┬────────────────────────────────── ┤
│ Pos  │ Tam      │ Lógica                            │
├──────┼──────────┼────────────────────────────────── ┤
│ 1-2  │ 2        │ "99" (fixo)                       │
│ 3-7  │ 5        │ str(total).zfill(5)               │
│ 8-450│ 443      │ " " * 443                         │
└──────┴──────────┴────────────────────────────────── ┘
         │
         ▼
    assert len(linha) == 450
         │
         ▼
    RETORNA linha
```

---

## 5. Fluxo de Validação Completa

```
ENTRADA: { empregador, trabalhadores[] }

┌────────────────────────────────────┐
│        PIPELINE DE VALIDAÇÃO       │
└──────────────────┬─────────────────┘
                   │
        ┌──────────┼──────────┐
        ▼          ▼          ▼
  [VAL-EMP]   [VAL-TRAB]  [VAL-GLOBAL]

VAL-EMP: Validar Empregador
  ├── tipoIdentificador ∈ {1,2,3}?
  ├── identificador length == 14?
  ├── identificador numérico?
  └── SE tipo == 3 (CPF): todos os trabalhadores têm CAEPF?

VAL-TRAB: Para cada trabalhador:
  ├── Campos obrigatórios preenchidos?
  ├── Tamanhos máximos respeitados?
  ├── CPF válido (dígitos verificadores)?
  ├── Datas válidas (formato + data real)?
  ├── Sexo ∈ {1,2}?
  ├── Grau instrução ∈ {01..12}?
  ├── Meses ∈ {01..12}?
  ├── CEP = 8 dígitos numéricos?
  ├── CBO = 6 dígitos?
  ├── Carga Horária ∈ {120,180,240,300}?
  ├── UF CTPS válida?
  ├── Dependência CTPS satisfeita?
  ├── Dependência bancária satisfeita?
  └── Data fim suspensão >= data início?

VAL-GLOBAL:
  └── Lista de trabalhadores não vazia?

         │
         ▼
    ┌────────────┐
    │  erros     │ > 0 ──► RETORNAR lista de erros (impedindo geração)
    │  encontr.? │
    └────┬───────┘
         │ 0
         ▼
    VALIDAÇÃO OK → prosseguir para geração
```

---

## 6. Fluxo de Importação em Lote (CSV/Excel)

```
[Usuário faz upload de planilha]
        │
        ▼
┌────────────────────┐
│ Detectar formato   │
│ (CSV ou XLSX)      │
└─────────┬──────────┘
          │
          ▼
┌────────────────────┐
│ Ler cabeçalhos     │
│ da planilha        │
└─────────┬──────────┘
          │
          ▼
    ┌─────────────┐   NÃO
    │ Colunas     ├──────► Erro: "Colunas obrigatórias não encontradas: X, Y, Z"
    │ obrigatórias│               [PARAR]
    │ presentes?  │
    └─────┬───────┘
          │ SIM
          ▼
┌──────────────────────────────────────────────┐
│   Para cada linha da planilha:               │
│                                              │
│   1. Mapear colunas → campos Trabalhador     │
│   2. Validar campos                          │
│   3. SE válido:  adicionar a lista_validos   │
│      SE inválido: adicionar a lista_erros    │
│         com nº da linha + campo + motivo     │
└────────────────────────────┬─────────────────┘
                             │
                             ▼
                   ┌─────────────────┐
                   │ Exibir resumo:  │
                   │ - N importados  │
                   │ - M com erros   │
                   │ (lista detalh.) │
                   └────────┬────────┘
                            │
                            ▼
                   ┌─────────────────┐
                   │ Usuário revisa  │
                   │ e confirma      │
                   └────────┬────────┘
                            │
                            ▼
                   Trabalhadores válidos
                   adicionados ao formulário
```

---

## 7. Fluxo de Conversão de Valor Monetário

```
ENTRADA: valor (float ou string)   Ex: 2500.80 ou "2500,80" ou "R$ 2.500,80"

1. Normalizar separadores:
   "R$ 2.500,80" → remover "R$", espaços, pontos de milhar → "2500,80"
   "2500,80"     → trocar vírgula por ponto                → "2500.80"

2. Converter para float:
   "2500.80" → 2500.80

3. Multiplicar por 100 e arredondar:
   2500.80 × 100 = 250080

4. Converter para int e formatar com zfill(10):
   250080 → "0000250080"

SAÍDA: "0000250080"

Casos especiais:
   0,00       → "0000000000"
   10000,00   → "0001000000"
   999999,99  → "0099999999"  (max razoável)
```

---

## 8. Fluxo de Montagem Final do Arquivo

```
ENTRADA: { empregador, trabalhadores[] }

linhas = []

1. linhas.append( gerar_cabecalho(empregador) )

2. Para cada trabalhador em trabalhadores:
      linhas.append( gerar_registro_trabalhador(trabalhador) )

3. linhas.append( gerar_trailler(len(trabalhadores)) )

4. conteudo = CRLF.join(linhas) + CRLF  ← adicionar CRLF final

5. Verificar integridade:
   ├── Todas as linhas têm 450 chars?
   ├── Linha 1 começa com "00"?
   ├── Última linha antes do trailler começa com "01"?
   └── Trailler começa com "99" e count bate?

6. Encodificar como UTF-8

7. Oferecer download como "bolsa_qualificacao.SD"

FIM
```

---

## 9. Diagrama de Estados da UI

```
[INICIAL]
    │  Usuário informa empregador
    ▼
[EMPREGADOR CONFIGURADO]
    │  Usuário adiciona 1+ trabalhadores
    ▼
[TRABALHADORES ADICIONADOS]
    │  Usuário clica "Gerar Arquivo"
    ├──(com erros)──► [ESTADO DE ERRO] ──► usuário corrige ──► loop
    │
    └──(sem erros)──► [ARQUIVO GERADO]
                           │  Usuário baixa o arquivo
                           ▼
                      [DOWNLOAD FEITO]
                           │  Usuário pode reiniciar ou adicionar mais
                           ▼
                      [EMPREGADOR CONFIGURADO]  (loop)
```
