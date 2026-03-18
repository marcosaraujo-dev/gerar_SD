# Interface WPF — Specification

**Feature:** Interface de Usuário WPF (Design System + MVVM + Telas)
**Milestone:** M2 — Interface WPF

---

## Problem Statement

Analistas de RH e contadores precisam de uma interface intuitiva para preencher dados de múltiplos trabalhadores, visualizar inconsistências de forma clara e gerar o arquivo .SD com confiança. A interface deve seguir rigorosamente o Design System da empresa (tokens StaticResource, MVVM estrito, sem lógica de negócio no code-behind) e ser usável por pessoas não-técnicas.

## Goals

- [ ] Interface WPF 100% MVVM — zero lógica de negócio no code-behind
- [ ] Design System da empresa aplicado: tokens StaticResource, sem valores hardcoded
- [ ] Usuário consegue cadastrar 1 trabalhador e gerar arquivo em < 5 minutos
- [ ] Inconsistências exibidas de forma clara, agrupadas por trabalhador, com distinção Erro/Aviso

## Out of Scope

- Importação CSV/Excel (coberta pela feature `importacao-geracao`)
- Engine de geração (coberta pela feature `motor-sd`)
- Testes E2E automatizados de UI (Coded UI não disponível no .NET Framework 4.8 facilmente)

---

## User Stories

### P1: Aplicar Design System via Theme/ ⭐ MVP

**User Story:** Como desenvolvedor, quero que todos os tokens de cores, tipografia e espaçamento estejam centralizados em arquivos XAML, para que nenhum valor seja hardcoded nas Views.

**Why P1:** Sem o Theme configurado, todas as outras views violariam os padrões da empresa.

**Acceptance Criteria:**

1. WHEN qualquer View é aberta THEN cores SHALL usar `{StaticResource NomeToken}` — nunca hex direto
2. WHEN qualquer View é aberta THEN fontes SHALL usar `Style="{StaticResource PageTitle}"` etc.
3. WHEN qualquer View é aberta THEN espaçamentos SHALL usar `{StaticResource Padding.Card}` etc.
4. WHEN `Theme/All.xaml` é carregado THEN todos os tokens de Colors, Typography e Spacing estão disponíveis
5. WHEN Controls/ são aplicados THEN botões usam `Style="{StaticResource MediumPrimaryButton}"`

**Independent Test:** Abrir qualquer View no designer Visual Studio e confirmar que todos os StaticResource resolvem sem erro.

---

### P1: Cadastro e persistência do empregador ⭐ MVP

**User Story:** Como analista de RH, quero preencher os dados do empregador uma vez e tê-los salvos automaticamente, para não precisar reinserir a cada nova geração.

**Acceptance Criteria:**

1. WHEN usuário seleciona tipo CNPJ e informa 14 dígitos THEN sistema SHALL aceitar e formatar automaticamente
2. WHEN usuário seleciona tipo CPF THEN campo CAEPF SHALL aparecer como obrigatório
3. WHEN usuário fecha e reabre a aplicação THEN dados do empregador SHALL estar pré-preenchidos
4. WHEN identificador tem letras THEN campo SHALL exibir erro inline "Apenas números"
5. WHEN tipo muda de CNPJ para CPF THEN campo CAEPF SHALL aparecer/desaparecer dinamicamente

**Independent Test:** Preencher empregador, fechar app, reabrir — dados aparecem preenchidos.

---

### P1: Formulário completo de trabalhador ⭐ MVP

**User Story:** Como analista de RH, quero um formulário com todos os campos do trabalhador, organizado em seções, para preencher os dados de forma estruturada.

**Acceptance Criteria:**

1. WHEN formulário é aberto THEN campos SHALL estar organizados em seções: Dados Pessoais, Endereço, Contato, CTPS, Dados Profissionais, Salários, Dados Bancários
2. WHEN campo obrigatório está vazio THEN borda do campo SHALL ficar vermelha com mensagem abaixo
3. WHEN usuário marca "CTPS Digital" THEN campos Número e Série CTPS SHALL ser calculados automaticamente e ficar somente-leitura
4. WHEN usuário preenche qualquer campo bancário THEN os demais campos bancários SHALL ser sinalizados como obrigatórios
5. WHEN formulário é salvo com sucesso THEN trabalhador SHALL aparecer na lista principal

**Independent Test:** Preencher todos os campos obrigatórios, clicar Salvar — trabalhador aparece na lista.

---

### P1: Lista de trabalhadores com ações ⭐ MVP

**User Story:** Como analista de RH, quero ver a lista de todos os trabalhadores cadastrados e poder editar ou remover cada um.

**Acceptance Criteria:**

1. WHEN lista é exibida THEN cada trabalhador SHALL mostrar nome, CPF e indicador de status (✅ ok / ⚠️ aviso / ❌ erro)
2. WHEN usuário clica em "Editar" THEN formulário SHALL abrir pré-preenchido com dados do trabalhador
3. WHEN usuário clica em "Remover" THEN diálogo de confirmação SHALL ser exibido antes de remover
4. WHEN trabalhador é removido THEN contador na toolbar SHALL ser atualizado
5. WHEN lista está vazia THEN mensagem SHALL ser exibida: "Nenhum trabalhador cadastrado. Clique em Adicionar."

**Independent Test:** Adicionar 3 trabalhadores, editar 1, remover 1 — lista atualiza corretamente.

---

### P1: Painel de inconsistências com Erro/Aviso ⭐ MVP

**User Story:** Como analista de RH, quero ver todos os problemas dos meus dados antes de gerar o arquivo, para poder corrigir os erros e decidir o que fazer com os avisos.

**Acceptance Criteria:**

1. WHEN usuário clica "Validar" THEN TODOS os problemas são exibidos de uma vez
2. WHEN há erros THEN ícone vermelho (❌) aparece ao lado do trabalhador com a lista de campos inválidos
3. WHEN há apenas avisos THEN ícone amarelo (⚠️) aparece com a lista de situações atípicas
4. WHEN há apenas avisos (sem erros) THEN botão "Gerar mesmo assim" SHALL estar habilitado
5. WHEN "Gerar mesmo assim" é clicado THEN diálogo SHALL listar TODOS os avisos e pedir confirmação
6. WHEN há erros THEN botão "Gerar Arquivo" SHALL estar desabilitado com tooltip explicativo

**Independent Test:** Criar trabalhador com CPF inválido + CTPS parcial → ver 1 erro vermelho + 1 aviso amarelo separados.

---

### P2: Theme e Design System aplicado completamente

**User Story:** Como desenvolvedor, quero que os Controls padronizados (botões, inputs, DataGrid, alertas) estejam disponíveis em toda a aplicação via XAML.

**Acceptance Criteria:**

1. WHEN botão primário é usado THEN Style SHALL ser `MediumPrimaryButton` do Controls/Buttons.xaml
2. WHEN DataGrid é exibido THEN hover SHALL usar `DataGridRowHoverBrush` (#F5F8FF)
3. WHEN ComboBox é usado THEN Style SHALL ser `RoundedComboBox`
4. WHEN operação async > 300ms ocorre THEN LoadingService SHALL exibir overlay com spinner
5. WHEN erro de operação ocorre THEN AlertService SHALL exibir alerta padronizado (não MessageBox nativo)

---

### P2: StatusBar e toolbar principal

**User Story:** Como usuário, quero ver o estado atual do sistema (quantos trabalhadores, se há erros) na barra de status, para ter uma visão geral rápida.

**Acceptance Criteria:**

1. WHEN trabalhadores são adicionados THEN toolbar SHALL mostrar "N trabalhador(es)"
2. WHEN há erros de validação THEN StatusBar SHALL mostrar "X erro(s) encontrado(s)" em vermelho
3. WHEN todos os dados estão válidos THEN StatusBar SHALL mostrar "✓ Pronto para gerar" em verde

---

### P3: Tooltips em campos complexos

**User Story:** Como empregador sem experiência, quero tooltips explicativos nos campos mais complexos, para entender o que devo preencher.

**Acceptance Criteria:**

1. WHEN usuário passa o mouse sobre campo "CAEPF" THEN tooltip SHALL explicar quando é obrigatório
2. WHEN usuário passa o mouse sobre "Número Processo" THEN tooltip SHALL mostrar exemplo de formato
3. WHEN usuário passa o mouse sobre "Carga Horária" THEN tooltip SHALL listar os valores válidos (120/180/240/300)

---

## Edge Cases

- WHEN 50+ trabalhadores são adicionados THEN lista SHALL usar virtualização (ScrollViewer + VirtualizingStackPanel) sem lag
- WHEN usuário usa Tab para navegar pelo formulário THEN ordem SHALL ser lógica (dados pessoais → endereço → documentos)
- WHEN janela é redimensionada THEN formulário SHALL se adaptar sem quebrar layout
- WHEN campo numérico recebe letra THEN filtrar na entrada (não mostrar erro após digitar)

---

## Mapeamento Critérios de Aceite → Testes

| ID | Critério de Aceite | Tipo de Teste | Classe de Teste Esperada |
|----|-------------------|---------------|--------------------------|
| UI-01 | EmpregadorViewModel salva e carrega dados | Unitário | `EmpregadorViewModelTests` |
| UI-02 | CAEPF aparece quando tipo = CPF | Unitário | `EmpregadorViewModelTests` |
| UI-03 | TrabalhadorViewModel valida campos obrigatórios | Unitário | `TrabalhadorViewModelTests` |
| UI-04 | CTPS Digital calcula automaticamente | Unitário | `TrabalhadorViewModelTests` |
| UI-05 | SalvarCommand habilitado apenas quando válido | Unitário | `TrabalhadorViewModelTests` |
| UI-06 | Lista atualiza após add/edit/remove | Unitário | `TrabalhadorListViewModelTests` |
| UI-07 | RemoverCommand exige confirmação | Unitário | `TrabalhadorListViewModelTests` |
| UI-08 | PainelInconsistenciasViewModel agrupa erros/avisos | Unitário | `PainelInconsistenciasViewModelTests` |
| UI-09 | GerarComAvisosCommand habilitado só sem erros | Unitário | `PainelInconsistenciasViewModelTests` |

---

## Success Criteria

- [ ] Zero lógica de negócio no code-behind — verificado por code review
- [ ] Zero valores hardcoded de cor/fonte/tamanho no XAML — verificado por `wpf-validate-patterns`
- [ ] Todos os ViewModelTests passando (100% via xUnit)
- [ ] Usuário de teste consegue gerar arquivo em < 5 minutos sem documentação
