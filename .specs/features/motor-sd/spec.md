# Motor SD — Specification

**Feature:** Motor de Geração e Validação do Arquivo .SD
**Milestone:** M1 — Fundação e Motor SD

---

## Problem Statement

O arquivo `.SD` é um formato posicional legado de 450 caracteres por linha, sem delimitadores, com mais de 35 campos e regras específicas de alinhamento (zeros à esquerda para numéricos, espaços à direita para alfanuméricos). A montagem manual é inviável para múltiplos trabalhadores e qualquer erro invalida o arquivo inteiro no portal Empregador Web. O motor deve gerar arquivos 100% corretos e validar todos os dados antes da geração.

## Goals

- [ ] Geração de arquivo .SD com 0% de erro de formatação posicional
- [ ] Validação completa cobrindo 100% dos campos com regras definidas
- [ ] Distinção clara entre Erro (bloqueia geração) e Aviso (confirmar para continuar)
- [ ] Cobertura de testes >= 95% nas classes de domínio e validação

## Out of Scope

- Interface gráfica (coberta pela feature `interface-wpf`)
- Importação de CSV/Excel (coberta pela feature `importacao-geracao`)
- Persistência de dados (coberta pela feature `interface-wpf`)

---

## User Stories

### P1: Gerar linha de cabeçalho correta ⭐ MVP

**User Story:** Como sistema, quero gerar a linha de cabeçalho (tipo "00") com exatamente 450 caracteres, preenchendo todos os campos na posição correta.

**Why P1:** Sem o cabeçalho correto, o portal Empregador Web rejeita imediatamente o arquivo.

**Acceptance Criteria:**

1. WHEN `SdFileEngine.GerarCabecalho(empregador)` é chamado THEN SHALL retornar string de 450 chars exatos
2. WHEN tipo identificador = 1 (CNPJ) THEN posição 3 SHALL conter "1" e posições 4-17 SHALL conter o CNPJ com zeros à esquerda
3. WHEN identificador tem menos de 14 dígitos THEN SHALL preencher zeros à esquerda automaticamente (`zfill(14)`)
4. WHEN resultado é gerado THEN posições 18-20 SHALL sempre conter "001" (versão do leiaute)
5. WHEN resultado é gerado THEN posições 21-450 SHALL conter apenas espaços (filler)

**Independent Test:** Instanciar `SdFileEngine`, chamar `GerarCabecalho`, verificar `result.Length == 450` e substrings nas posições corretas.

---

### P1: Gerar linha de trabalhador correta ⭐ MVP

**User Story:** Como sistema, quero gerar a linha de trabalhador (tipo "01") com exatamente 450 caracteres, com todos os campos nas posições corretas e formatados conforme as regras.

**Why P1:** É o registro central do arquivo. Erro em qualquer campo invalida o requerimento daquele trabalhador.

**Acceptance Criteria:**

1. WHEN `SdFileEngine.GerarRegistroTrabalhador(trabalhador)` é chamado THEN SHALL retornar string de 450 chars exatos
2. WHEN nome do trabalhador tem 30 chars THEN posições 3-42 SHALL conter nome em maiúsculas + 10 espaços à direita
3. WHEN CPF é "12345678901" THEN posições 245-255 SHALL conter "12345678901" (exatos 11 chars numéricos)
4. WHEN valor do último salário é R$ 2.500,80 THEN posições 293-302 SHALL conter "0000250080"
5. WHEN data de nascimento é 15/03/1990 THEN posições 256-263 SHALL conter "15031990"
6. WHEN número logradouro é "123" THEN posições 123-127 SHALL conter "00123" (numérico com zeros)
7. WHEN complemento não é informado THEN posições 188-199 SHALL conter 12 espaços
8. WHEN campos bancários não são informados THEN posições 369-390 SHALL conter espaços/zeros conforme tipo

**Independent Test:** Criar `Trabalhador` com dados conhecidos, chamar `GerarRegistroTrabalhador`, verificar posições específicas com substring.

---

### P1: Gerar linha de trailler correta ⭐ MVP

**User Story:** Como sistema, quero gerar a linha de trailler (tipo "99") com o contador correto de requerimentos.

**Acceptance Criteria:**

1. WHEN `SdFileEngine.GerarTrailler(totalTrabalhadores: 3)` é chamado THEN posições 3-7 SHALL conter "00003"
2. WHEN resultado é gerado THEN SHALL ter exatamente 450 chars
3. WHEN resultado é gerado THEN posições 8-450 SHALL conter apenas espaços

**Independent Test:** Chamar `GerarTrailler(5)`, verificar `result[2..7] == "00005"` e comprimento.

---

### P1: Montar arquivo completo ⭐ MVP

**User Story:** Como sistema, quero montar o arquivo .SD completo (cabeçalho + N trabalhadores + trailler) com encoding UTF-8 e line endings CRLF.

**Acceptance Criteria:**

1. WHEN `SdFileEngine.MontarArquivo(empregador, trabalhadores)` é chamado com 2 trabalhadores THEN SHALL retornar arquivo com 4 linhas (1 cabeçalho + 2 trabalhadores + 1 trailler)
2. WHEN arquivo é montado THEN cada linha SHALL ter 450 chars (sem contar CRLF)
3. WHEN arquivo é montado THEN separador de linha SHALL ser CRLF (`\r\n`)
4. WHEN arquivo é exportado THEN encoding SHALL ser UTF-8
5. WHEN lista de trabalhadores está vazia THEN SHALL lançar `ArgumentException`

**Independent Test:** Chamar `MontarArquivo`, dividir por `\r\n`, verificar que cada linha tem 450 chars.

---

### P1: Validar dados do trabalhador — Erros bloqueantes ⭐ MVP

**User Story:** Como sistema, quero validar todos os campos obrigatórios e regras de formato, retornando todos os erros de uma vez (não fail-fast).

**Acceptance Criteria:**

1. WHEN CPF tem dígitos verificadores inválidos THEN `ValidationEngine.Validar` SHALL retornar `ErroValidacao` com campo "CPF" e mensagem clara
2. WHEN CPF tem todos os dígitos iguais THEN SHALL retornar `ErroValidacao` (CPF inválido)
3. WHEN data de nascimento é "31/02/2000" THEN SHALL retornar `ErroValidacao` (data inválida)
4. WHEN data fim de suspensão < data início THEN SHALL retornar `ErroValidacao`
5. WHEN carga horária não é {120, 180, 240, 300} THEN SHALL retornar `ErroValidacao`
6. WHEN grau instrução não está em 01-12 THEN SHALL retornar `ErroValidacao`
7. WHEN múltiplos campos inválidos THEN SHALL retornar TODOS os erros de uma vez (não parar no primeiro)
8. WHEN CAEPF está ausente e tipo identificador = CPF THEN SHALL retornar `ErroValidacao`

**Independent Test:** Criar `Trabalhador` com CPF inválido + data inválida, chamar `Validar`, verificar que `resultado.Erros.Count == 2`.

---

### P1: Validar dependências — Avisos ⭐ MVP

**User Story:** Como sistema, quero detectar dependências incompletas entre campos e reportá-las como avisos (não erros), permitindo que o usuário opte por gerar mesmo assim.

**Acceptance Criteria:**

1. WHEN apenas `NumeroCTPS` é preenchido (sem `SerieCTPS` e `UfCTPS`) THEN SHALL retornar `AvisoValidacao` — não `ErroValidacao`
2. WHEN `CodigoBanco` é preenchido mas `ContaBancaria` não é THEN SHALL retornar `AvisoValidacao`
3. WHEN resultado tem apenas avisos (sem erros) THEN `resultado.PodeGerarComConfirmacao` SHALL ser `true`
4. WHEN resultado tem qualquer erro THEN `resultado.PodeGerar` SHALL ser `false`
5. WHEN resultado não tem erros nem avisos THEN `resultado.PodeGerarDiretamente` SHALL ser `true`

**Independent Test:** Criar trabalhador com CTPS parcial, validar, verificar `resultado.Avisos.Count == 1` e `resultado.Erros.Count == 0`.

---

### P2: Validar CPF com algoritmo completo

**User Story:** Como sistema, quero validar o CPF do trabalhador usando o algoritmo oficial dos dígitos verificadores.

**Acceptance Criteria:**

1. WHEN CPF "529.982.247-25" é validado THEN SHALL ser considerado válido (após remover formatação)
2. WHEN CPF "111.111.111-11" é validado THEN SHALL ser inválido (todos dígitos iguais)
3. WHEN CPF com dígitos verificadores errados é validado THEN SHALL ser inválido
4. WHEN CPF tem menos de 11 dígitos THEN SHALL ser inválido

**Independent Test:** Chamar `CpfValidator.IsValid("52998224725")` → true; `CpfValidator.IsValid("11111111111")` → false.

---

### P2: Calcular CTPS Digital automaticamente

**User Story:** Como sistema, quero calcular automaticamente os campos de CTPS Digital quando o usuário indicar que o trabalhador só tem CTPS Digital.

**Acceptance Criteria:**

1. WHEN trabalhador tem `UsarCtpsDigital = true` e CPF "12345678901" THEN `NumeroCTPS` SHALL ser "12345678" (primeiros 8 dígitos do CPF)
2. WHEN trabalhador tem `UsarCtpsDigital = true` e CPF "12345678901" THEN `SerieCTPS` SHALL ser "09010" (últimos 4 dígitos + zero à esquerda = "9010" + "0" = "09010")

**Independent Test:** Chamar `CtpsDigitalCalculator.Calcular(cpf, uf)` e verificar os valores resultantes.

---

### P3: Converter valores monetários

**User Story:** Como sistema, quero converter valores monetários do formato do usuário para o formato posicional do arquivo.

**Acceptance Criteria:**

1. WHEN valor é `2500.80` THEN `ValorMonetario.Converter(2500.80m)` SHALL retornar `"0000250080"`
2. WHEN valor é `0` THEN SHALL retornar `"0000000000"`
3. WHEN valor é `999999.99` THEN SHALL retornar `"0099999999"`
4. WHEN valor é negativo THEN SHALL lançar `ArgumentException`

**Independent Test:** Chamar `ValorMonetario.Converter(2500.80m)`, verificar resultado.

---

## Edge Cases

- WHEN nome do trabalhador tem exatamente 40 chars THEN deve ser aceito sem espaços extras
- WHEN nome do trabalhador tem 41 chars THEN deve ser sinalizado como erro (não truncar silenciosamente)
- WHEN número logradouro é "S/N" THEN deve ser tratado como alfanumérico e sinalizado como aviso
- WHEN lista tem 500 trabalhadores THEN geração deve completar em < 3 segundos
- WHEN todos os campos opcionais estão vazios THEN fillers devem preencher todas as posições corretamente

---

## Mapeamento Critérios de Aceite → Testes

| ID | Critério de Aceite | Tipo de Teste | Classe de Teste Esperada |
|----|-------------------|---------------|--------------------------|
| CA-01 | Cabeçalho com 450 chars e campos corretos | Unitário | `SdFileEngineTests.CabecalhoTests` |
| CA-02 | Trabalhador com 450 chars e campos posicionais | Unitário | `SdFileEngineTests.TrabalhadorTests` |
| CA-03 | Trailler com contador correto | Unitário | `SdFileEngineTests.TraillerTests` |
| CA-04 | Arquivo completo UTF-8 CRLF | Unitário | `SdFileEngineTests.ArquivoCompletoTests` |
| CA-05 | CPF inválido → ErroValidacao | Unitário | `ValidationEngineTests.CpfTests` |
| CA-06 | Data inválida → ErroValidacao | Unitário | `ValidationEngineTests.DataTests` |
| CA-07 | Carga horária inválida → ErroValidacao | Unitário | `ValidationEngineTests.CargaHorariaTests` |
| CA-08 | Múltiplos erros acumulados | Unitário | `ValidationEngineTests.MultiploErrosTests` |
| CA-09 | CTPS parcial → AvisoValidacao | Unitário | `ValidationEngineTests.CtpsTests` |
| CA-10 | Bancário parcial → AvisoValidacao | Unitário | `ValidationEngineTests.BancarioTests` |
| CA-11 | PodeGerarComConfirmacao só quando sem erros | Unitário | `ResultadoValidacaoTests` |
| CA-12 | CPF dígitos verificadores (algoritmo) | Unitário | `CpfValidatorTests` |
| CA-13 | CTPS Digital calculado do CPF | Unitário | `CtpsDigitalCalculatorTests` |
| CA-14 | Conversão de valor monetário | Unitário | `ValorMonetarioTests` |
| CA-15 | Alinhamento numérico (zfill) | Unitário | `FormataçãoCampoTests` |
| CA-16 | Alinhamento alfanumérico (ljust) | Unitário | `FormataçãoCampoTests` |
| CA-17 | Geração de 500 trabalhadores < 3s | Performance | `SdFileEngineTests.PerformanceTests` |

---

## Success Criteria

- [ ] `dotnet test` verde com >= 95% de cobertura nas classes de domínio e validação
- [ ] Arquivo gerado com exatamente 450 chars por linha (verificado por teste)
- [ ] Todos os critérios de aceite do `docs/criterios-aceite.md` cobertos por testes
- [ ] Geração de 500 trabalhadores em < 3 segundos
