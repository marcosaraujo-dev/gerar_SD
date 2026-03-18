# Formato JSON de Importação/Exportação

Documento de referência para o schema JSON usado na importação e exportação de dados do Gerador .SD.

> O schema é compatível com o `dados.json` da skill `bolsa-sd-generator`.

---

## Estrutura

```json
{
  "empresa": { ... },        ← Opcional: se presente, substitui o empregador atual
  "trabalhadores": [ ... ]   ← Obrigatório: 1 ou N objetos de trabalhador
}
```

---

## Objeto `empresa`

| Campo | Tipo | Valores | Observação |
|-------|------|---------|------------|
| `tipo_id` | string | `"1"` (CNPJ), `"2"` (CEI), `"3"` (CPF) | |
| `identificador` | string | 14 dígitos | zeros à esquerda incluídos |

```json
{
  "empresa": {
    "tipo_id": "1",
    "identificador": "34042386000116"
  }
}
```

---

## Objeto `trabalhador`

### Dados Pessoais

| Campo JSON | Tipo | Obrig. | Observação |
|-----------|------|--------|------------|
| `nome` | string | SIM | Maiúsculas, max 40 chars |
| `nome_mae` | string | SIM | Maiúsculas, max 40 chars |
| `cpf` | string | SIM | 11 dígitos sem formatação |
| `data_nascimento` | string | SIM | Formato `DD/MM/YYYY` |
| `sexo` | string | SIM | `"1"` = M, `"2"` = F |
| `grau_instrucao` | string | SIM | `"01"` a `"12"` |

### Endereço

| Campo JSON | Tipo | Obrig. | Observação |
|-----------|------|--------|------------|
| `logradouro` | string | SIM | Max 40 chars |
| `numero` | string | SIM | Max 5 chars, zeros à esq. |
| `bairro` | string | SIM | Max 60 chars |
| `complemento` | string | NÃO | Max 12 chars; `""` = ausente |
| `cep` | string | SIM | 8 dígitos numéricos |
| `ddd` | string | NÃO | 2 dígitos; `"00"` = ausente |
| `telefone` | string | NÃO | 9 dígitos; `"0"` = ausente |
| `uf_domicilio` | string | NÃO | UF de 2 letras; usado como UF CTPS no CTPS Digital |

### Dados Profissionais

| Campo JSON | Tipo | Obrig. | Observação |
|-----------|------|--------|------------|
| `data_admissao` | string | SIM | Formato `DD/MM/YYYY` |
| `data_inicio_suspensao` | string | SIM | Formato `DD/MM/YYYY` |
| `meses_suspensao` | number | SIM | 2, 3, 4 ou 5 → converte para `CargaHoraria` (120/180/240/300) |
| `cbo` | string | SIM | 6 dígitos |
| `numero_processo` | string | SIM | Max 23 chars |
| `percentual` | string | SIM | 3 dígitos, ex: `"100"` |

### Salários

| Campo JSON | Tipo | Obrig. | Observação |
|-----------|------|--------|------------|
| `mes_ultimo_salario` | string | SIM | `"01"` a `"12"` |
| `valor_ultimo_salario` | string/number | SIM | Aceita posicional (`"0000302930"`) ou decimal (`"3029.30"`) |
| `mes_penultimo_salario` | string | NÃO | `""` = ausente |
| `valor_penultimo_salario` | string/number | NÃO | `""` ou `"0000000000"` = ausente |
| `mes_antepenultimo_salario` | string | NÃO | `""` = ausente |
| `valor_antepenultimo_salario` | string/number | NÃO | `""` ou `"0000000000"` = ausente |

**Conversão de valor posicional → decimal:**
```
"0000302930" → 3029.30  (dividir por 100)
"0000250080" → 2500.80
```

### Dados Bancários (todos opcionais, mas interdependentes)

| Campo JSON | Tipo | Observação |
|-----------|------|------------|
| `codigo_banco` | string | 3 dígitos FEBRABAN; `""` = ausente |
| `tipo_conta` | string | `"0"` = corrente, `"1"` = poupança |
| `agencia` | string | 4 dígitos |
| `dv_agencia` | string | 1 char; `""` = ausente |
| `conta` | string | Max 12 dígitos |
| `dv_conta` | string | 1 char |

### CAEPF

| Campo JSON | Tipo | Observação |
|-----------|------|------------|
| `caepf` | string | 14 dígitos; `"0"` ou `""` = ausente (obrigatório quando empresa tipo CPF) |

---

## Regras de Conversão (Importação)

| Campo JSON | Valor de entrada | Resultado no modelo |
|-----------|-----------------|---------------------|
| `meses_suspensao` | 2 | `CargaHoraria.H120` |
| `meses_suspensao` | 3 | `CargaHoraria.H180` |
| `meses_suspensao` | 4 | `CargaHoraria.H240` |
| `meses_suspensao` | 5 | `CargaHoraria.H300` |
| `valor_*_salario` | `"0000302930"` (10 dígitos) | `3029.30m` |
| `valor_*_salario` | `"2500.80"` ou `2500.80` | `2500.80m` |
| `caepf` | `"0"` ou `""` | `null` |
| `ddd` | `"00"` ou `""` | `null` |
| `telefone` | `"0"` ou `""` | `null` |
| `complemento` | `""` | `null` |

---

## Exemplo Completo

```json
{
  "empresa": {
    "tipo_id": "1",
    "identificador": "34042386000116"
  },
  "trabalhadores": [
    {
      "nome": "MIRELLA FERREIRA BUENO DE LIMA ALMEIDA",
      "nome_mae": "ALESSANDRA FERREIRA CABRAL",
      "logradouro": "RUA CARLOS FERNANDES",
      "numero": "207",
      "bairro": "PARQUE JACARANDA",
      "complemento": "",
      "ddd": "11",
      "telefone": "999999999",
      "cep": "06774080",
      "cpf": "38191551802",
      "uf_domicilio": "SP",
      "data_nascimento": "09/12/1996",
      "sexo": "2",
      "grau_instrucao": "07",
      "data_admissao": "09/06/2025",
      "data_inicio_suspensao": "03/03/2026",
      "meses_suspensao": 3,
      "mes_ultimo_salario": "02",
      "valor_ultimo_salario": "0000302930",
      "mes_penultimo_salario": "12",
      "valor_penultimo_salario": "0000302930",
      "mes_antepenultimo_salario": "01",
      "valor_antepenultimo_salario": "0000302930",
      "cbo": "333105",
      "numero_processo": "006729/2026",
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

---

## Notas para Integração

- O arquivo pode ser gerado manualmente, por script externo ou exportado pela própria aplicação
- A ordem dos campos no JSON não importa (deserialização por nome)
- Campos desconhecidos são ignorados silenciosamente
- Encoding esperado: UTF-8
- O arquivo de referência está em: `.claude/skills/bolsa-sd-generator/scripts/dados.json`
