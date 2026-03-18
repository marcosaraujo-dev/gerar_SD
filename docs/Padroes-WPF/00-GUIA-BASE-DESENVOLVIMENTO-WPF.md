# GUIA BASE DE DESENVOLVIMENTO WPF 

## 📋 OBJETIVO E ESCOPO

Este documento é a **documentação mestre** que define TODOS os padrões visuais, técnicos e estruturais para desenvolvimento de interfaces WPF no **Sistema Folha - Desenvolvimento WPF**.

Um desenvolvedor lendo esta documentação deve conseguir criar uma tela WPF completa e consistente com o padrão estabelecido, sabendo **EXATAMENTE** cada valor, cor, tamanho, espaçamento e estrutura a usar.

### Escopo
- ✅ Sistema de cores completo
- ✅ Tipografia e hierarquia visual
- ✅ Espaçamentos (margins, paddings, corner radius)
- ✅ Componentes reutilizáveis (buttons, badges, cards, inputs, etc)
- ✅ DataGrids com estilos padronizados
- ✅ Scrollbars customizadas
- ✅ Accordions/Expanders
- ✅ Alerts e mensagens
- ✅ Tooltips
- ✅ Loading states e overlays
- ✅ Empty states
- ✅ Exemplos práticos completos
- ✅ Checklist de validação

---

## 📚 ÍNDICE COMPLETO

1. [Cores e Paleta](#1-cores-e-paleta)
2. [Tipografia e Fontes](#2-tipografia-e-fontes)
3. [Espaçamentos (Margins e Paddings)](#3-espaçamentos-margins-e-paddings)
4. [Border Radius (Arredondamento)](#4-border-radius-arredondamento)
5. [Cards e Containers](#5-cards-e-containers)
6. [Botões](#6-botões)
7. [Badges](#7-badges)
8. [Inputs e Controles](#8-inputs-e-controles)
9. [DataGrids](#9-datagrids)
10. [Scrollbars](#10-scrollbars)
11. [Accordions/Expanders](#11-accordionsexpanders)
12. [Alerts e Mensagens](#12-alerts-e-mensagens)
13. [Tooltips](#13-tooltips)
14. [Breadcrumbs e Navegação](#14-breadcrumbs-e-navegação)
15. [Loading e Overlays](#15-loading-e-overlays)
16. [Placeholders e Empty States](#16-placeholders-e-empty-states)
17. [Grid Layouts](#17-grid-layouts)
18. [Padrões de Estrutura](#18-padrões-de-estrutura)
19. [Converters Utilizados](#19-converters-utilizados)
20. [Cards de Estatísticas Clicáveis](#20-cards-de-estatísticas-clicáveis)
21. [Formulários com Lookup e Mês](#21-formulários-com-lookup-e-mês)
22. [Header Fixo com Shadow](#22-header-fixo-com-shadow)
23. [Info Boxes](#23-info-boxes)
24. [Busca/Filtro com Placeholder](#24-buscafiltro-com-placeholder)
25. [Exemplos Práticos Completos](#25-exemplos-práticos-completos)
26. [Checklist de Desenvolvimento](#26-checklist-de-desenvolvimento)

---

## 1. CORES E PALETA

### 1.1 Background Colors

| Nome | Hex | Uso |
|------|-----|-----|
| **BackgroundColor** | `#F5F5F5` | Background principal da aplicação |
| **SidebarBackgroundColor** | `#F8F9FA` | Background de sidebars e áreas secundárias |
| **SurfaceColor** | `#FFFFFF` | Background de cards e superfícies elevadas |
| **WhiteColor** | `#FFFFFF` | Branco puro |

### 1.2 Primary Colors (Azul - Cor Principal)

| Nome | Hex | Uso |
|------|-----|-----|
| **PrimaryColor** | `#184194` | Botões primários, links, destaques |
| **PrimaryHoverColor** | `#0F2D6B` | Hover de botões primários |
| **PrimaryTextColor** | `#FFFFFF` | Texto em botões primários |
| **PrimaryDarkColor** | `#0F2D6B` | Variação escura |

### 1.3 Secondary Colors (Cinza)

| Nome | Hex | Uso |
|------|-----|-----|
| **SecondaryColor** | `#6C757D` | Botões secundários |
| **SecondaryHoverColor** | `#545B62` | Hover de botões secundários |
| **SecondaryTextColor** | `#FFFFFF` | Texto em botões secundários |

### 1.4 Success Colors (Verde)

| Nome | Hex | Uso |
|------|-----|-----|
| **SuccessColor** | `#28A745` | Botões de sucesso, status positivo |
| **SuccessHoverColor** | `#218838` | Hover de botões de sucesso |
| **SuccessTextColor** | `#FFFFFF` | Texto em botões de sucesso |

### 1.5 Danger Colors (Vermelho)

| Nome | Hex | Uso |
|------|-----|-----|
| **DangerColor** | `#DC3545` | Botões de perigo, erros |
| **DangerHoverColor** | `#C82333` | Hover de botões de perigo |
| **DangerTextColor** | `#FFFFFF` | Texto em botões de perigo |

### 1.6 Warning Colors (Amarelo)

| Nome | Hex | Uso |
|------|-----|-----|
| **WarningColor** | `#FFC107` | Botões de aviso, alertas |
| **WarningHoverColor** | `#E0A800` | Hover de botões de aviso |
| **WarningTextColor** | `#212529` | Texto em botões de aviso |

### 1.7 Info Colors (Azul Claro)

| Nome | Hex | Uso |
|------|-----|-----|
| **InfoColor** | `#17A2B8` | Botões informativos |
| **InfoHoverColor** | `#138496` | Hover de botões informativos |
| **InfoTextColor** | `#FFFFFF` | Texto em botões informativos |

### 1.8 Border Colors

| Nome | Hex | Uso |
|------|-----|-----|
| **BorderColor** | `#DEE2E6` | Bordas padrão de cards, inputs |
| **BorderLightColor** | `#E9ECEF` | Bordas mais claras, divisores |
| **StrokeColor** | `#DEE2E6` | Strokes gerais |

### 1.9 Text Colors

| Nome | Hex | Uso |
|------|-----|-----|
| **TextPrimaryColor** | `#495057` | Texto principal |
| **TextSecondaryColor** | `#6C757D` | Texto secundário, labels |
| **TextLightColor** | `#ADB5BD` | Texto desabilitado, hints |
| **TextFieldColor** | `#333333` | Texto de campos de entrada |

### 1.10 Badge Colors

| Nome | Background | Text | Uso |
|------|------------|------|-----|
| **BadgeSuccess** | `#D4EDDA` | `#155724` | Status de sucesso |
| **BadgeError** | `#F8D7DA` | `#721C24` | Status de erro |
| **BadgeWarning** | `#FFF3CD` | `#856404` | Status de aviso |
| **BadgeInfo** | `#D1ECF1` | `#0C5460` | Status informativo |

### 1.11 Alert Colors

| Tipo | Background | Border | Text |
|------|------------|--------|------|
| **AlertSuccess** | `#D4EDDA` | `#28A745` | `#155724` |
| **AlertWarning** | `#FFF3CD` | `#FFC107` | `#856404` |
| **AlertInfo** | `#D1ECF1` | `#17A2B8` | `#0C5460` |
| **AlertDanger** | `#F8D7DA` | `#DC3545` | `#721C24` |
| **AlertPrimary** | `#F8F9FA` | `#184194` | `#495057` |

### 1.12 DataGrid Colors

| Nome | Hex | Uso |
|------|-----|-----|
| **DataGridHeaderBackground** | `#F8F9FA` | Background do cabeçalho |
| **DataGridRowBorder** | `#E9ECEF` | Borda entre linhas |
| **DataGridHoverBackground** | `#F8F9FA` | Background ao passar mouse |

### 1.13 Disabled Colors

| Nome | Hex | Uso |
|------|-----|-----|
| **DisabledColor** | `#94A3B8` | Background de elementos desabilitados |
| **DisabledTextColor** | `#CBD5E1` | Texto de elementos desabilitados |

### 1.14 Hover Colors

| Nome | Hex | Uso |
|------|-----|-----|
| **HoverBackgroundColor** | `#E9ECEF` | Background genérico de hover |

### 1.15 Como Usar Cores

✅ **SEMPRE usar StaticResource:**
```xml
<Border Background="{StaticResource PrimaryColor}"/>
<TextBlock Foreground="{StaticResource TextPrimaryColor}"/>
```

❌ **NUNCA hardcoded:**
```xml
<!-- NÃO FAZER -->
<Border Background="#184194"/>
```

---

## 2. TIPOGRAFIA E FONTES

### 2.1 Hierarquia Tipográfica

| Estilo | FontSize | FontWeight | Foreground | Uso |
|--------|----------|------------|------------|-----|
| **PageTitle** | 24px | SemiBold | TextPrimaryColor | Título principal da página |
| **SectionTitle** | 20px | SemiBold | TextPrimaryColor | Título de seção/área |
| **Subtitle** | 14px | Bold | TextPrimaryColor | Subtítulos, labels importantes |
| **BodyText** | 14px | Normal | TextPrimaryColor | Texto de corpo padrão |
| **SecondaryText** | 13px | Normal | TextSecondaryColor | Texto secundário, metadados |
| **CaptionText** | 12px | Normal | TextLightColor | Legendas, textos de ajuda |
| **ProgressText** | 14px | Normal | TextPrimaryColor | Texto de progresso |

### 2.2 Tamanhos de Fonte Observados

| Tamanho | Uso Comum |
|---------|-----------|
| **10px** | Labels muito pequenos em cards de estatísticas |
| **11px** | Badges, botões small |
| **12px** | Textos de ajuda, legendas, placeholders |
| **13px** | Texto secundário, breadcrumbs, DataGrid |
| **14px** | Texto padrão, inputs, alerts |
| **15px** | Texto de destaque em placeholders |
| **16px** | Botões large, subtítulos |
| **18px** | Títulos médios |
| **20px** | Títulos de seção |
| **24px** | Título principal da página, valores grandes em cards |

### 2.3 Font Weights

| Weight | Valor | Uso |
|--------|-------|-----|
| **Normal** | 400 | Texto padrão |
| **Medium** | 500 | Botões |
| **SemiBold** | 600 | Títulos, labels importantes, badges |
| **Bold** | 700 | Destaque forte, valores numéricos |

### 2.4 Line Height

- **Padrão**: Usar propriedade `LineHeight` com valores como `18`, `20`, `24`
- **LineStackingStrategy**: `BlockLineHeight` para controle preciso

### 2.5 Exemplo de Uso

```xml
<!-- Título da página -->
<TextBlock Text="Sistema Folha"
           Style="{StaticResource PageTitle}"/>

<!-- Título de seção -->
<TextBlock Text="Dados do Trabalhador"
           Style="{StaticResource SectionTitle}"/>

<!-- Texto de corpo -->
<TextBlock Text="Informações detalhadas..."
           Style="{StaticResource BodyText}"/>

<!-- Texto secundário -->
<TextBlock Text="Última atualização: 10/02/2025"
           Style="{StaticResource SecondaryText}"/>

<!-- Legenda -->
<TextBlock Text="* Campos obrigatórios"
           Style="{StaticResource CaptionText}"/>
```

### 2.6 Texto com Ênfase

```xml
<TextBlock FontSize="14" Foreground="{StaticResource TextPrimaryColor}">
    <Run Text="Empresa:"/>
    <Run Text="1234 - Razão Social" FontWeight="Bold"/>
</TextBlock>
```

---

## 3. ESPAÇAMENTOS (MARGINS E PADDINGS)

### 3.1 Sistema de Espaçamento Base (múltiplos de 4px)

| Token | Valor | Nome Resource |
|-------|-------|---------------|
| **Space0** | 0px | `Space0` |
| **Space1** | 4px | `Space1` |
| **Space2** | 8px | `Space2` |
| **Space3** | 12px | `Space3` |
| **Space4** | 16px | `Space4` |
| **Space5** | 20px | `Space5` |
| **Space6** | 24px | `Space6` |
| **Space7** | 28px | `Space7` |
| **Space8** | 32px | `Space8` |
| **Space10** | 40px | `Space10` |
| **Space12** | 48px | `Space12` |

### 3.2 Paddings de Componentes

#### Buttons

| Tamanho | Padding | MinHeight | FontSize |
|---------|---------|-----------|----------|
| **Small** | `10,3` | 26px | 11px |
| **Medium** | `16,8` | 34px | 13px |
| **Large** | `24,12` | 44px | 16px |
| **Default** | `20,10` | Auto | 14px |

#### Badges

| Propriedade | Valor |
|-------------|-------|
| **Padding** | `8,3` ou `8,4` |
| **MinWidth** | 90px ou 120px |

#### Cards

| Variação | Padding |
|----------|---------|
| **Padrão** | `16` (uniforme) |
| **Compact** | `8,16` (vertical 8, horizontal 16) |
| **Header** | `12` (uniforme) |
| **ProcessarView (observado)** | `8,16`, `16,12`, `16,8`, `20,16` |

#### Inputs

| Tipo | Padding |
|------|---------|
| **Padrão** | `8,6` |
| **Compact** | `6,4` |

#### Alerts

| Propriedade | Valor |
|-------------|-------|
| **Padding** | `12` ou `10,6` ou `10,8` |

### 3.3 Margins Entre Elementos

| Contexto | Margin | Uso |
|----------|--------|-----|
| **Entre Items** | `0,0,0,15` | Entre elementos de formulário |
| **Entre Seções** | `0,0,0,20` | Entre seções distintas |
| **Entre Cards** | `0,0,0,24` ou `0,0,0,8` ou `0,0,0,10` | Entre cards empilhados |
| **Label to Input** | `0,0,0,5` | Entre label e input |
| **Container** | `30` | Padding externo do container principal |
| **PageTitle** | `0,0,0,30` | Após título da página |

### 3.4 Regras de Forms

```xml
<!-- Label -->
<TextBlock Text="Nome:"
           FontWeight="SemiBold"
           FontSize="13"
           Margin="0,0,0,4"/>

<!-- Input -->
<TextBox Margin="0,0,0,15"/>

<!-- Próximo Label -->
<TextBlock Text="Email:"
           FontWeight="SemiBold"
           FontSize="13"
           Margin="0,0,0,4"/>
```

**Regra:** Label-to-Input = `4-5px`, Input-to-NextLabel = `15px`

### 3.5 Grid Spacing

```xml
<!-- Grid com Formulário -->
<Grid>
    <Grid.RowDefinitions>
        <RowDefinition Height="Auto"/>
        <RowDefinition Height="15"/>  <!-- Gap -->
        <RowDefinition Height="Auto"/>
        <RowDefinition Height="15"/>  <!-- Gap -->
        <RowDefinition Height="Auto"/>
    </Grid.RowDefinitions>
</Grid>

<!-- Grid com Colunas -->
<Grid>
    <Grid.ColumnDefinitions>
        <ColumnDefinition Width="Auto"/>
        <ColumnDefinition Width="10"/>  <!-- Gap -->
        <ColumnDefinition Width="*"/>
    </Grid.ColumnDefinitions>
</Grid>
```

### 3.6 Cards de Estatísticas (4 cards lado a lado)

```xml
<Grid.ColumnDefinitions>
    <ColumnDefinition Width="*"/>
    <ColumnDefinition Width="6"/>  <!-- Gap pequeno -->
    <ColumnDefinition Width="*"/>
    <ColumnDefinition Width="6"/>
    <ColumnDefinition Width="*"/>
    <ColumnDefinition Width="6"/>
    <ColumnDefinition Width="*"/>
</Grid.ColumnDefinitions>
```

### 3.7 Margins Observadas em Cards

| View | Card Margin | Observação |
|------|-------------|------------|
| **ProcessarView** | `0,0,0,8` | Cards empilhados |
| **ConferirView** | `0,0,0,10` ou `0,0,10,10` | Cards empilhados e lado a lado |
| **DetalheRegistroView** | `0,0,0,8` | Accordions |

---

## 4. BORDER RADIUS (ARREDONDAMENTO)

### 4.1 Valores Padrão

| Token | Valor | Nome Resource | Uso |
|-------|-------|---------------|-----|
| **None** | 0px | `CornerRadius.None` | Sem arredondamento |
| **Small** | 2px | `CornerRadius.Small` | Arredondamento mínimo |
| **Medium** | 4px | `CornerRadius.Medium` | Inputs, TextBox, Alerts |
| **Large** | 8px | `CornerRadius.Large` | Cards, ComboBox padrão |
| **Pill** | 10px | `CornerRadius.Pill` | Badges |

### 4.2 CornerRadius por Componente

| Componente | CornerRadius | Observação |
|------------|--------------|------------|
| **Cards** | `8` | Padrão |
| **Buttons** | `6` | Todos os botões |
| **Badges** | `10` | Formato pill |
| **Inputs (TextBox)** | `4` | Arredondamento suave |
| **ComboBox padrão** | `6` | Dropdown padrão |
| **ComboBox Ano (ProcessarView)** | `20` | Bem arredondado |
| **ComboBox Ano (ConferirView)** | `8` | Moderadamente arredondado |
| **Botões de Mês (ProcessarView)** | `20` | Formato pill |
| **Botões de Mês (ConferirView)** | `8` | Arredondamento moderado |
| **Alerts** | `4` ou `6` | Dependendo do contexto |
| **Scrollbar Track** | `7` | Arredondamento completo |
| **Scrollbar Thumb** | `7` | Arredondamento completo |
| **Accordions** | `6` | Header e container |

### 4.3 CornerRadius Direcionado

```xml
<!-- Arredondar apenas topo (para headers de accordions) -->
<Border CornerRadius="6,6,0,0"/>

<!-- Arredondar apenas inferior -->
<Border CornerRadius="0,0,6,6"/>

<!-- Arredondar apenas esquerda -->
<Border CornerRadius="6,0,0,6"/>

<!-- Arredondar apenas direita -->
<Border CornerRadius="0,6,6,0"/>
```

---

## 5. CARDS E CONTAINERS

### 5.1 Estrutura de Card Base

```xml
<Border Style="{StaticResource BaseCard}">
    <!-- Conteúdo -->
</Border>
```

**Propriedades do BaseCard:**
- Background: `CardBackground` (#F8F9FA)
- BorderBrush: `CardBorder` (#DEE2E6)
- BorderThickness: `1`
- CornerRadius: `8`
- Padding: `8,16` (vertical 8, horizontal 16)
- UseLayoutRounding: `True`
- SnapsToDevicePixels: `True`
- TextOptions.TextFormattingMode: `Display`
- TextOptions.TextRenderingMode: `ClearType`

### 5.2 Variações de Card

#### WhiteCard (fundo branco)

```xml
<Border Style="{StaticResource WhiteCard}">
    <!-- Conteúdo -->
</Border>
```

Propriedades:
- Background: `WhiteColor` (#FFFFFF)
- Herda todas as outras propriedades do BaseCard

#### CardHeader

```xml
<Border Style="{StaticResource CardHeader}">
    <TextBlock Text="Título da Seção" Style="{StaticResource SectionTitle}"/>
</Border>
```

Propriedades:
- Padding: `12`
- CornerRadius: `2`
- Herda outras propriedades do BaseCard

#### CardContent

```xml
<Border Style="{StaticResource CardContent}">
    <!-- Conteúdo da área principal -->
</Border>
```

Propriedades:
- Background: `CardContentBackground` (#FFFFFF)
- BorderBrush: `BorderLightColor` (#E9ECEF)
- BorderThickness: `1`
- CornerRadius: `2`

### 5.3 Paddings Observados em Cards

| Contexto | Padding | Uso |
|----------|---------|-----|
| `8,16` | Vertical 8, Horizontal 16 | Cards de formulário |
| `16,12` | Vertical 16, Horizontal 12 | Cards de conteúdo |
| `16,8` | Vertical 16, Horizontal 8 | Cards compactos |
| `20,16` | Vertical 20, Horizontal 16 | Cards com mais respiro |
| `10,8` | Vertical 10, Horizontal 8 | Cards de filtro clicáveis |

### 5.4 Cards com Shadow (Header Fixo)

```xml
<Border Background="White"
        BorderBrush="{StaticResource BorderColor}"
        BorderThickness="0,0,0,2"
        Padding="20,16">
    <Border.Effect>
        <DropShadowEffect Color="#000000"
                          Opacity="0.05"
                          BlurRadius="4"
                          ShadowDepth="2"
                          Direction="270"/>
    </Border.Effect>
    <!-- Conteúdo -->
</Border>
```

### 5.5 Exemplo Completo de Card

```xml
<!-- Card com título e conteúdo -->
<Border Style="{StaticResource WhiteCard}" Margin="0,0,0,10">
    <StackPanel>
        <!-- Título -->
        <TextBlock Text="Dados do Trabalhador"
                   Style="{StaticResource SectionTitle}"
                   Margin="0,0,0,12"/>

        <!-- Separador -->
        <Border Height="1"
                Background="{StaticResource BorderLightColor}"
                Margin="0,0,0,12"/>

        <!-- Conteúdo -->
        <Grid>
            <Grid.ColumnDefinitions>
                <ColumnDefinition Width="Auto"/>
                <ColumnDefinition Width="10"/>
                <ColumnDefinition Width="*"/>
            </Grid.ColumnDefinitions>

            <TextBlock Grid.Column="0" Text="Nome:" FontWeight="SemiBold"/>
            <TextBlock Grid.Column="2" Text="João da Silva"/>
        </Grid>
    </StackPanel>
</Border>
```

---

## 6. BOTÕES

### 6.1 Estrutura Base

Todos os botões herdam de `BaseButton` que possui:
- Padding: `20,10` (padrão)
- FontSize: `14`
- FontWeight: `Medium`
- Cursor: `Hand`
- BorderThickness: `0` (filled) ou `1` (outline)
- CornerRadius: `6`
- UseLayoutRounding: `True`
- SnapsToDevicePixels: `True`
- TextOptions aplicados

### 6.2 Botões Filled (Preenchidos)

| Estilo | Background | Foreground | Hover |
|--------|------------|------------|-------|
| **PrimaryButton** | #184194 | White | #0F2D6B |
| **SecondaryButton** | #6C757D | White | #545B62 |
| **SuccessButton** | #28A745 | White | #218838 |
| **DangerButton** | #DC3545 | White | #C82333 |
| **WarningButton** | #FFC107 | #212529 | #E0A800 |
| **InfoButton** | #17A2B8 | White | #138496 |

#### Exemplo de Uso

```xml
<!-- Botão primário -->
<Button Content="Processar"
        Style="{StaticResource PrimaryButton}"
        Command="{Binding ProcessarCommand}"/>

<!-- Botão de sucesso -->
<Button Content="Salvar"
        Style="{StaticResource SuccessButton}"/>

<!-- Botão de perigo -->
<Button Content="Excluir"
        Style="{StaticResource DangerButton}"/>
```

### 6.3 Botões Outline (Contornados)

| Estilo | BorderBrush | Foreground | Hover Background |
|--------|-------------|------------|------------------|
| **OutlinePrimaryButton** | #184194 | #184194 | #184194 (texto fica branco) |
| **OutlineSecondaryButton** | #6C757D | #6C757D | #6C757D |
| **OutlineSuccessButton** | #28A745 | #28A745 | #28A745 |
| **OutlineDangerButton** | #DC3545 | #DC3545 | #DC3545 |

#### Exemplo de Uso

```xml
<Button Content="Cancelar"
        Style="{StaticResource OutlinePrimaryButton}"/>
```

### 6.4 Tamanhos de Botões

#### Small (para DataGrids/Tabelas)

```xml
<Button Content="Ver"
        Style="{StaticResource SmallPrimaryButton}"/>
```

Propriedades:
- Padding: `10,3`
- FontSize: `11`
- MinHeight: `26`

#### Medium (tamanho otimizado)

```xml
<Button Content="Processar"
        Style="{StaticResource MediumPrimaryButton}"/>
```

Propriedades:
- Padding: `16,8`
- FontSize: `13`
- MinHeight: `34`

#### Large (ações principais)

```xml
<Button Content="Confirmar"
        Style="{StaticResource LargePrimaryButton}"/>
```

Propriedades:
- Padding: `24,12`
- FontSize: `16`
- MinHeight: `44`

### 6.5 Icon Button

```xml
<Button Style="{StaticResource IconButton}"
        Content="&#xE8BB;"
        ToolTip="Editar"/>
```

Propriedades:
- Width: `34`
- Height: `28`
- FontFamily: `Segoe MDL2 Assets`
- FontSize: `14`
- CornerRadius: `6`

### 6.6 Link Button

```xml
<Button Content="Ver detalhes"
        Style="{StaticResource LinkButton}"/>
```

Propriedades:
- Background: `Transparent`
- Foreground: `LinkColor` (#0066CC)
- Hover: Underline
- Padding: `4,2`

### 6.7 Botões Desabilitados

Estado automático quando `IsEnabled="False"`:
- Background: `DisabledColor` (#94A3B8)
- Foreground: `DisabledTextColor` (#CBD5E1)
- Opacity: `0.6`

---

## 7. BADGES

### 7.1 Estrutura Base

```xml
<Border Style="{StaticResource BadgeSuccess}">
    <TextBlock Text="Conferido"/>
</Border>
```

Propriedades do BaseBadge:
- MinWidth: `90` ou `120`
- CornerRadius: `10`
- Padding: `8,3` ou `8,4`
- VerticalAlignment: `Center`
- HorizontalAlignment: `Center`

TextBlock interno:
- FontSize: `11`
- FontWeight: `SemiBold`
- TextAlignment: `Center`

### 7.2 Variações de Badge

| Estilo | Background | Foreground | Uso |
|--------|------------|------------|-----|
| **BadgeSuccess** | #D4EDDA | #155724 | Status positivo |
| **BadgeError** | #F8D7DA | #721C24 | Status de erro |
| **BadgeWarning** | #FFF3CD | #856404 | Status de aviso |
| **BadgeInfo** | #D1ECF1 | #0C5460 | Status informativo |
| **Badge** (neutro) | #EEEEEE | TextPrimaryColor | Status genérico |

### 7.3 Exemplos de Uso

```xml
<!-- Badge de sucesso -->
<Border Style="{StaticResource BadgeSuccess}">
    <TextBlock Text="Conferido"/>
</Border>

<!-- Badge de erro -->
<Border Style="{StaticResource BadgeError}">
    <TextBlock Text="Divergente"/>
</Border>

<!-- Badge de aviso -->
<Border Style="{StaticResource BadgeWarning}">
    <TextBlock Text="Pendente"/>
</Border>

<!-- Badge com MinWidth específico -->
<Border Style="{StaticResource BadgeInfo}" MinWidth="120">
    <TextBlock Text="Em processamento"/>
</Border>
```

### 7.4 Badge em DataGrid

```xml
<DataGridTemplateColumn Header="Status" Width="120">
    <DataGridTemplateColumn.CellTemplate>
        <DataTemplate>
            <Border Style="{StaticResource BadgeSuccess}">
                <TextBlock Text="{Binding Status}"/>
            </Border>
        </DataTemplate>
    </DataGridTemplateColumn.CellTemplate>
</DataGridTemplateColumn>
```

---

## 8. INPUTS E CONTROLES

### 8.1 TextBox

#### Padrão

```xml
<TextBox Text="{Binding Nome, UpdateSourceTrigger=PropertyChanged}"/>
```

Propriedades aplicadas automaticamente:
- Foreground: `TextFieldColor` (#333333)
- VerticalContentAlignment: `Center`
- Padding: `8,6`
- FontSize: `14`
- BorderBrush: `BorderColor` (#DEE2E6)
- BorderThickness: `1`
- Background: `WhiteColor`
- CornerRadius: `4`
- Height: `28-32` (típico)

#### Com Placeholder (via Converter)

```xml
<Grid>
    <TextBox x:Name="SearchBox"
             Text="{Binding SearchText, UpdateSourceTrigger=PropertyChanged}"
             BorderThickness="0"
             Background="Transparent"/>

    <TextBlock Text="Digite para buscar..."
               Foreground="{StaticResource TextLightColor}"
               IsHitTestVisible="False">
        <TextBlock.Style>
            <Style TargetType="TextBlock">
                <Setter Property="Visibility" Value="Collapsed"/>
                <Style.Triggers>
                    <DataTrigger Binding="{Binding ElementName=SearchBox, Path=Text}" Value="">
                        <Setter Property="Visibility" Value="Visible"/>
                    </DataTrigger>
                </Style.Triggers>
            </Style>
        </TextBlock.Style>
    </TextBlock>
</Grid>
```

### 8.2 ComboBox

#### Padrão

```xml
<ComboBox ItemsSource="{Binding Anos}"
          SelectedItem="{Binding AnoSelecionado}"
          DisplayMemberPath="Descricao"/>
```

Propriedades aplicadas automaticamente:
- Foreground: `TextFieldColor`
- VerticalContentAlignment: `Center`
- Padding: `8,6`
- FontSize: `14`
- BorderBrush: `BorderColor`
- BorderThickness: `1`
- Background: `WhiteColor`
- CornerRadius: `4` (template)
- Height: `32` (típico)

#### ComboBox Ano (Arredondado)

ProcessarView usa CornerRadius `20`, ConferirView usa `8`:

```xml
<!-- ProcessarView -->
<ComboBox Style="{StaticResource RoundedYearComboBox}"
          ItemsSource="{Binding Anos}"
          SelectedItem="{Binding AnoSelecionado}"
          Height="32"/>

<!-- ConferirView -->
<ComboBox Style="{StaticResource RoundedYearComboBox}"
          ItemsSource="{Binding Anos}"
          SelectedItem="{Binding AnoSelecionado}"
          Height="32"/>
```

### 8.3 CheckBox

```xml
<CheckBox Content="Aceito os termos"
          IsChecked="{Binding Aceito}"/>
```

Propriedades:
- Foreground: `TextFieldColor`
- FontSize: `14`
- Box Size: `18x18`
- CornerRadius: `3`
- Check Color: `PrimaryColor`

### 8.4 ListBox (Seletor de Mês)

```xml
<ListBox ItemsSource="{Binding Meses}"
         SelectedItem="{Binding MesSelecionado}">
    <ListBox.ItemsPanel>
        <ItemsPanelTemplate>
            <WrapPanel/>
        </ItemsPanelTemplate>
    </ListBox.ItemsPanel>

    <ListBox.ItemContainerStyle>
        <Style TargetType="ListBoxItem">
            <!-- Estilo de botão -->
        </Style>
    </ListBox.ItemContainerStyle>
</ListBox>
```

### 8.5 ToggleButton (Botões de Mês)

ProcessarView (CornerRadius 20):
```xml
<Style TargetType="ToggleButton">
    <Setter Property="Width" Value="56"/>
    <Setter Property="Height" Value="28"/>
    <Setter Property="Margin" Value="0,0,4,4"/>
    <Setter Property="Background" Value="White"/>
    <Setter Property="BorderBrush" Value="#DEE2E6"/>
    <Setter Property="BorderThickness" Value="1"/>
    <Setter Property="Foreground" Value="#666"/>
    <Setter Property="FontSize" Value="12"/>
    <Setter Property="FontWeight" Value="SemiBold"/>
    <Setter Property="Template">
        <Setter.Value>
            <ControlTemplate TargetType="ToggleButton">
                <Border Background="{TemplateBinding Background}"
                        BorderBrush="{TemplateBinding BorderBrush}"
                        BorderThickness="{TemplateBinding BorderThickness}"
                        CornerRadius="20">
                    <ContentPresenter HorizontalAlignment="Center"
                                      VerticalAlignment="Center"/>
                </Border>
                <ControlTemplate.Triggers>
                    <Trigger Property="IsMouseOver" Value="True">
                        <Setter Property="BorderBrush" Value="#184194"/>
                        <Setter Property="Foreground" Value="#184194"/>
                    </Trigger>
                    <Trigger Property="IsChecked" Value="True">
                        <Setter Property="Background" Value="#184194"/>
                        <Setter Property="BorderBrush" Value="#184194"/>
                        <Setter Property="Foreground" Value="White"/>
                    </Trigger>
                </ControlTemplate.Triggers>
            </ControlTemplate>
        </Setter.Value>
    </Setter>
</Style>
```

ConferirView (CornerRadius 8):
```xml
<!-- Mesmas propriedades, mas CornerRadius="8" -->
```

---

## 9. DATAGRIDS

### 9.1 Configuração Padrão

```xml
<DataGrid ItemsSource="{Binding Trabalhadores}"
          AutoGenerateColumns="False"
          IsReadOnly="True">
    <!-- Colunas aqui -->
</DataGrid>
```

Propriedades aplicadas automaticamente pelo estilo padrão:
- AutoGenerateColumns: `False`
- HeadersVisibility: `Column`
- GridLinesVisibility: `None`
- CanUserAddRows: `False`
- CanUserDeleteRows: `False`
- IsReadOnly: `True`
- RowHeight: `45`
- ColumnHeaderHeight: `45`
- SelectionMode: `Single`
- BorderThickness: `1`
- BorderBrush: `BorderColor`
- Background: `WhiteColor`
- FontSize: `13`
- FontWeight: `Normal`
- FocusVisualStyle: `Null` (sem borda de foco)

### 9.2 Cores de DataGrid

| Estado | Background | Observação |
|--------|------------|------------|
| **Normal** | White | Fundo padrão |
| **Hover** | #F8F9FA | Ao passar mouse |
| **Selected** | #F8F9FA | Linha selecionada (SEM borda azul) |
| **Header** | #F8F9FA | Cabeçalho |
| **Border (Row)** | #E9ECEF | Borda entre linhas |

### 9.3 Header de DataGrid

Propriedades:
- Background: `DataGridHeaderBackground` (#F8F9FA)
- Foreground: `TextPrimaryColor` (#495057)
- BorderBrush: `BorderColor`
- BorderThickness: `0,0,1,2` (direita e inferior)
- FontWeight: `SemiBold`
- FontSize: `13`
- Padding: `6`
- MinWidth: `50`

### 9.4 Células de DataGrid

Propriedades:
- BorderThickness: `0`
- Padding: `3,6` (horizontal 3, vertical 6)
- VerticalAlignment: `Center`
- Foreground: `TextFieldColor` (#333333)
- FontSize: `13`
- FontWeight: `Normal`
- FocusVisualStyle: `Null`

### 9.5 Exemplo Completo de DataGrid

```xml
<DataGrid ItemsSource="{Binding Trabalhadores}"
          SelectedItem="{Binding TrabalhadorSelecionado}"
          AutoGenerateColumns="False"
          IsReadOnly="True">

    <!-- Coluna de texto simples -->
    <DataGrid.Columns>
        <DataGridTextColumn Header="CPF"
                            Binding="{Binding Cpf}"
                            Width="120"/>

        <DataGridTextColumn Header="Nome"
                            Binding="{Binding Nome}"
                            Width="*"/>

        <!-- Coluna com Badge -->
        <DataGridTemplateColumn Header="Status" Width="120">
            <DataGridTemplateColumn.CellTemplate>
                <DataTemplate>
                    <Border Style="{StaticResource BadgeSuccess}">
                        <TextBlock Text="{Binding Status}"/>
                    </Border>
                </DataTemplate>
            </DataGridTemplateColumn.CellTemplate>
        </DataGridTemplateColumn>

        <!-- Coluna com Botão -->
        <DataGridTemplateColumn Header="Ações" Width="100">
            <DataGridTemplateColumn.CellTemplate>
                <DataTemplate>
                    <Button Content="Ver"
                            Style="{StaticResource SmallPrimaryButton}"
                            Command="{Binding DataContext.VerDetalhesCommand,
                                              RelativeSource={RelativeSource AncestorType=DataGrid}}"
                            CommandParameter="{Binding}"/>
                </DataTemplate>
            </DataGridTemplateColumn.CellTemplate>
        </DataGridTemplateColumn>
    </DataGrid.Columns>
</DataGrid>
```

### 9.6 DataGrid com Linha Dupla

```xml
<DataGridTemplateColumn Header="Trabalhador" Width="*">
    <DataGridTemplateColumn.CellTemplate>
        <DataTemplate>
            <StackPanel>
                <!-- Linha principal -->
                <TextBlock Text="{Binding Nome}"
                           FontSize="13"
                           FontWeight="Normal"/>

                <!-- Linha secundária -->
                <TextBlock Text="{Binding Cpf}"
                           Style="{StaticResource SecondLineText}"/>
            </StackPanel>
        </DataTemplate>
    </DataGridTemplateColumn.CellTemplate>
</DataGridTemplateColumn>
```

SecondLineText:
- FontSize: `12`
- Foreground: `TextSecondaryColor` (#6C757D)

### 9.7 DataGrid com Background Condicional (Linha Divergente)

```xml
<DataGrid.RowStyle>
    <Style TargetType="DataGridRow">
        <Style.Triggers>
            <DataTrigger Binding="{Binding IsDivergente}" Value="True">
                <Setter Property="Background" Value="#F8D7DA"/>
            </DataTrigger>
        </Style.Triggers>
    </Style>
</DataGrid.RowStyle>
```

---

## 10. SCROLLBARS

### 10.1 Scrollbar Vertical

```xml
<Style TargetType="ScrollBar">
    <Setter Property="Background" Value="#F5F5F5"/>
    <Setter Property="Width" Value="14"/>
    <Setter Property="Template">
        <Setter.Value>
            <ControlTemplate TargetType="ScrollBar">
                <Grid>
                    <!-- Track (trilha do scrollbar) -->
                    <Border Background="#E8E8E8"
                            CornerRadius="7"
                            Margin="2,0"/>

                    <Track x:Name="PART_Track" IsDirectionReversed="True">
                        <Track.Thumb>
                            <Thumb MinHeight="50">
                                <Thumb.Template>
                                    <ControlTemplate TargetType="Thumb">
                                        <Border x:Name="ThumbBorder"
                                                Background="#888888"
                                                CornerRadius="7"
                                                Margin="2,0"
                                                MinHeight="50">
                                            <Border.Style>
                                                <Style TargetType="Border">
                                                    <Setter Property="Background" Value="#888888"/>
                                                    <Style.Triggers>
                                                        <Trigger Property="IsMouseOver" Value="True">
                                                            <Setter Property="Background" Value="#555555"/>
                                                        </Trigger>
                                                        <DataTrigger Binding="{Binding IsPressed, RelativeSource={RelativeSource AncestorType=Thumb}}" Value="True">
                                                            <Setter Property="Background" Value="#333333"/>
                                                        </DataTrigger>
                                                    </Style.Triggers>
                                                </Style>
                                            </Border.Style>
                                        </Border>
                                    </ControlTemplate>
                                </Thumb.Template>
                            </Thumb>
                        </Track.Thumb>
                    </Track>
                </Grid>
            </ControlTemplate>
        </Setter.Value>
    </Setter>
</Style>
```

### 10.2 Cores de Scrollbar

| Elemento | Cor | Hex |
|----------|-----|-----|
| **Track Background** | Cinza claro | #E8E8E8 |
| **Thumb Background** | Cinza médio | #888888 |
| **Thumb Hover** | Cinza escuro | #555555 |
| **Thumb Pressed** | Cinza muito escuro | #333333 |

### 10.3 Dimensões

| Propriedade | Valor |
|-------------|-------|
| **Width (Vertical)** | 14px |
| **Height (Horizontal)** | 14px |
| **CornerRadius** | 7px |
| **Thumb MinHeight** | 50px ou 100px |
| **Thumb Margin** | 2,0 ou 4,0 |
| **Track Margin** | 2,0 |

### 10.4 Como Usar

#### ⚡ Aplicação Automática Global

> A scrollbar elegante é aplicada **automaticamente a TODA a aplicação** via estilo implícito em `Controls/ScrollBars.xaml`.
> **Não é necessário** adicionar `ScrollBar.Resources` em ScrollViewers ou DataGrids individuais.

#### Aplicar ElegantScrollViewer (quando precisar de Padding)

Use `ElegantScrollViewer` apenas quando o ScrollViewer precisar propagar `Padding` ao seu conteúdo:

```xml
<!-- ✅ Use quando Padding for necessário no ScrollViewer -->
<ScrollViewer Style="{StaticResource ElegantScrollViewer}"
              HorizontalScrollBarVisibility="Disabled"
              VerticalScrollBarVisibility="Auto"
              Padding="16">
    <StackPanel>
        <!-- Padding=16 aplicado corretamente ao conteúdo -->
    </StackPanel>
</ScrollViewer>
```

#### DataGrid — colunas Width="*"

O estilo global de DataGrid em `Controls/DataGrid.xaml` já inclui:
```xml
<Setter Property="ScrollViewer.HorizontalScrollBarVisibility" Value="Disabled"/>
```

Isso garante que colunas `Width="*"` calculem corretamente sem overflow. **Não é necessário repetir isso em cada DataGrid.**

```xml
<!-- ✅ Colunas estrela funcionam corretamente sem configuração adicional -->
<DataGrid ItemsSource="{Binding Items}">
    <DataGrid.Columns>
        <DataGridTextColumn Header="Nome" Width="*"/>
        <DataGridTextColumn Header="Valor" Width="120"/>
    </DataGrid.Columns>
</DataGrid>
```

---

## 11. ACCORDIONS/EXPANDERS

### 11.1 Estrutura Base

```xml
<Expander Header="Título do Accordion"
          Style="{StaticResource PrimaryAccordion}"
          IsExpanded="True">
    <!-- Conteúdo aqui -->
</Expander>
```

### 11.2 Propriedades do BaseAccordion

- Background: `White`
- BorderBrush: `BorderColor` (#DEE2E6)
- BorderThickness: `1`
- Margin: `0,0,0,8`
- CornerRadius: `6`
- Header Background: `PrimaryColor` (#184194)
- Header Foreground: `White`
- Header Padding: `12,10`
- Seta animada: Rotação 180° ao expandir

### 11.3 Variações de Accordion

| Estilo | Header Background | Uso |
|--------|-------------------|-----|
| **PrimaryAccordion** | #184194 (Azul) | Padrão |
| **SecondaryAccordion** | #6C757D (Cinza) | Secundário |
| **SuccessAccordion** | #28A745 (Verde) | Sucesso |

### 11.4 Exemplo Completo

```xml
<Expander Header="Dados do Trabalhador"
          Style="{StaticResource PrimaryAccordion}"
          IsExpanded="True">
    <StackPanel Padding="16">
        <!-- Conteúdo -->
        <TextBlock Text="CPF: 123.456.789-00" Margin="0,0,0,8"/>
        <TextBlock Text="Nome: João da Silva" Margin="0,0,0,8"/>
    </StackPanel>
</Expander>
```

### 11.5 Header Customizado

```xml
<Expander Style="{StaticResource PrimaryAccordion}" IsExpanded="True">
    <Expander.Header>
        <StackPanel Orientation="Horizontal">
            <TextBlock Text="📊" FontSize="16" Margin="0,0,8,0"/>
            <TextBlock Text="Estatísticas"
                       FontSize="14"
                       FontWeight="SemiBold"
                       Foreground="White"/>
        </StackPanel>
    </Expander.Header>

    <!-- Conteúdo -->
    <Border Padding="16" Background="White">
        <TextBlock Text="Conteúdo das estatísticas..."/>
    </Border>
</Expander>
```

### 11.6 Accordion com TabControl (DetalheRegistroView)

```xml
<Expander Header="Receitas"
          Style="{StaticResource PrimaryAccordion}"
          IsExpanded="True">
    <TabControl>
        <TabItem Header="Plano de Saúde">
            <!-- Conteúdo -->
        </TabItem>
        <TabItem Header="Dependentes">
            <!-- Conteúdo -->
        </TabItem>
        <TabItem Header="Pensão Alimentícia">
            <!-- Conteúdo -->
        </TabItem>
    </TabControl>
</Expander>
```

---

## 12. ALERTS E MENSAGENS

### 12.1 Estrutura Base

```xml
<Border Style="{StaticResource AlertSuccess}">
    <TextBlock Text="Operação realizada com sucesso!"
               Style="{StaticResource AlertSuccessText}"/>
</Border>
```

### 12.2 Propriedades do BaseAlert

- CornerRadius: `4`
- Padding: `12` ou `10,6` ou `10,8`
- BorderThickness: `4,0,0,0` (borda esquerda de 4px)
- UseLayoutRounding: `True`
- SnapsToDevicePixels: `True`

### 12.3 Variações de Alert

| Estilo | Background | Border | Text | Uso |
|--------|------------|--------|------|-----|
| **AlertSuccess** | #D4EDDA | #28A745 | #155724 | Sucesso |
| **AlertWarning** | #FFF3CD | #FFC107 | #856404 | Aviso |
| **AlertInfo** | #D1ECF1 | #17A2B8 | #0C5460 | Informação |
| **AlertDanger** | #F8D7DA | #DC3545 | #721C24 | Erro |
| **AlertPrimary** | #F8F9FA | #184194 | #495057 | Informação primária |

### 12.4 Exemplos de Uso

#### Alert de Sucesso

```xml
<Border Style="{StaticResource AlertSuccess}" Margin="0,0,0,10">
    <TextBlock Style="{StaticResource AlertSuccessText}">
        <Run Text="✓ Processamento concluído!"/>
    </TextBlock>
</Border>
```

#### Alert de Erro

```xml
<Border Style="{StaticResource AlertDanger}" Margin="0,0,0,10">
    <TextBlock Style="{StaticResource AlertDangerText}">
        <Run Text="✕ Erro ao processar dados."/>
    </TextBlock>
</Border>
```

#### Alert de Aviso

```xml
<Border Style="{StaticResource AlertWarning}" Margin="0,0,0,10">
    <TextBlock Style="{StaticResource AlertWarningText}">
        <Run Text="⚠ Atenção: Verifique os dados antes de prosseguir."/>
    </TextBlock>
</Border>
```

#### Alert com Texto Formatado

```xml
<Border Style="{StaticResource AlertInfo}" Margin="0,0,0,10">
    <TextBlock Style="{StaticResource AlertInfoText}" TextWrapping="Wrap">
        <Run Text="ℹ Informação:"/>
        <Run Text="Esta tela exibe dados da competência " FontWeight="Bold"/>
        <Run Text="{Binding Competencia}" FontWeight="Bold"/>
        <Run Text=". Os valores são atualizados automaticamente."/>
    </TextBlock>
</Border>
```

### 12.5 Alert com BorderThickness Completa

```xml
<Border Background="#D1ECF1"
        BorderBrush="#17A2B8"
        BorderThickness="1"
        CornerRadius="6"
        Padding="10,8"
        Margin="0,0,0,10">
    <TextBlock Text="Informação com borda completa"
               Foreground="#0C5460"
               FontSize="12"/>
</Border>
```

---

## 13. TOOLTIPS

### 13.1 Tooltips Padrão

```xml
<Button Content="Processar"
        ToolTip="Inicia o processamento dos dados"/>
```

### 13.2 Tooltips Customizados

Importar recurso:
```xml
<ResourceDictionary.MergedDictionaries>
    <ResourceDictionary Source="/Prosoft.Folha.Modulo.Plugin;component/Theme/Tooltips.xaml"/>
</ResourceDictionary.MergedDictionaries>
```

Uso:
```xml
<Button Content="Processar">
    <Button.ToolTip>
        <ToolTip Style="{StaticResource PrimaryToolTip}">
            <TextBlock Text="Inicia o processamento dos dados"/>
        </ToolTip>
    </Button.ToolTip>
</Button>
```

### 13.3 Variações de Tooltip

| Estilo | Background | Foreground | Uso |
|--------|------------|------------|-----|
| **PrimaryToolTip** | #184194 | White | Padrão |
| **SuccessToolTip** | #28A745 | White | Sucesso |
| **WarningToolTip** | #FFC107 | #212529 | Aviso |
| **ErrorToolTip** | #DC3545 | White | Erro |
| **YellowLightToolTip** | #FFF3CD | #856404 | Aviso claro |

### 13.4 Propriedades de Tooltip

- InitialShowDelay: `100` ms
- ShowDuration: `4000` ms
- BetweenShowDelay: `200` ms
- Placement: `Bottom` (comum)

### 13.5 Tooltip com Ícone

```xml
<TextBlock Text="ℹ"
           FontSize="14"
           Foreground="{StaticResource InfoColor}"
           ToolTip="Informação adicional sobre este campo"/>
```

---

## 14. BREADCRUMBS E NAVEGAÇÃO

### 14.1 Estrutura de Breadcrumb

```xml
<StackPanel Orientation="Horizontal" Margin="0,0,0,8">
    <!-- Link principal -->
    <TextBlock Text="Sistema Folha"
               Foreground="{StaticResource PrimaryColor}"
               FontSize="13"
               Cursor="Hand">
        <TextBlock.InputBindings>
            <MouseBinding MouseAction="LeftClick" Command="{Binding VoltarCommand}"/>
        </TextBlock.InputBindings>
        <TextBlock.Style>
            <Style TargetType="TextBlock">
                <Style.Triggers>
                    <Trigger Property="IsMouseOver" Value="True">
                        <Setter Property="TextDecorations" Value="Underline"/>
                    </Trigger>
                </Style.Triggers>
            </Style>
        </TextBlock.Style>
    </TextBlock>

    <!-- Separador -->
    <TextBlock Text=" › "
               Foreground="{StaticResource TextSecondaryColor}"
               FontSize="13"
               Margin="4,0"/>

    <!-- Texto atual (não clicável) -->
    <TextBlock Text="{Binding NomeTrabalhador}"
               Foreground="{StaticResource TextPrimaryColor}"
               FontSize="13"
               FontWeight="SemiBold"/>
</StackPanel>
```

### 14.2 Propriedades de Breadcrumb

| Elemento | Propriedade | Valor |
|----------|-------------|-------|
| **Link** | Foreground | PrimaryColor (#184194) |
| **Link** | FontSize | 13px |
| **Link** | Cursor | Hand |
| **Link Hover** | TextDecorations | Underline |
| **Separador** | Text | " › " |
| **Separador** | Foreground | TextSecondaryColor |
| **Separador** | Margin | 4,0 |
| **Atual** | Foreground | TextPrimaryColor |
| **Atual** | FontWeight | SemiBold |

### 14.3 Breadcrumb com 3 Níveis

```xml
<StackPanel Orientation="Horizontal">
    <TextBlock Text="Home" Foreground="{StaticResource PrimaryColor}" Cursor="Hand"/>
    <TextBlock Text=" › " Foreground="{StaticResource TextSecondaryColor}" Margin="4,0"/>
    <TextBlock Text="Módulo" Foreground="{StaticResource PrimaryColor}" Cursor="Hand"/>
    <TextBlock Text=" › " Foreground="{StaticResource TextSecondaryColor}" Margin="4,0"/>
    <TextBlock Text="Detalhe" Foreground="{StaticResource TextPrimaryColor}" FontWeight="SemiBold"/>
</StackPanel>
```

---

## 15. LOADING E OVERLAYS

### 15.1 Loading Overlay Básico

```xml
<!-- Overlay escuro -->
<Border Background="#CC000000"
        Visibility="{Binding IsLoading, Converter={StaticResource BoolToVisibility}}"
        Panel.ZIndex="999">

    <Border Background="White"
            CornerRadius="8"
            Padding="30"
            HorizontalAlignment="Center"
            VerticalAlignment="Center"
            MaxWidth="400">
        <StackPanel>
            <ProgressBar IsIndeterminate="True" Height="4" Margin="0,0,0,12"/>
            <TextBlock Text="Carregando dados..."
                       Style="{StaticResource BodyText}"
                       TextAlignment="Center"/>
        </StackPanel>
    </Border>
</Border>
```

### 15.2 Overlay com Erro Crítico

```xml
<Border Background="#CC000000"
        Visibility="{Binding TemErro, Converter={StaticResource BoolToVisibility}}"
        Panel.ZIndex="999">

    <Border Background="White"
            CornerRadius="8"
            MaxWidth="700"
            MaxHeight="400"
            HorizontalAlignment="Center"
            VerticalAlignment="Center">
        <Border.Effect>
            <DropShadowEffect Color="Black"
                              Direction="270"
                              ShadowDepth="4"
                              BlurRadius="20"
                              Opacity="0.3"/>
        </Border.Effect>

        <Grid>
            <Grid.RowDefinitions>
                <RowDefinition Height="Auto"/>
                <RowDefinition Height="*"/>
                <RowDefinition Height="Auto"/>
            </Grid.RowDefinitions>

            <!-- Header vermelho -->
            <Border Grid.Row="0"
                    Background="{StaticResource DangerColor}"
                    Padding="24,20"
                    CornerRadius="8,8,0,0">
                <StackPanel Orientation="Horizontal">
                    <TextBlock Text="⚠"
                               FontSize="24"
                               Foreground="White"
                               Margin="0,0,12,0"/>
                    <TextBlock Text="Erro ao conectar ao banco de dados"
                               FontSize="18"
                               FontWeight="SemiBold"
                               Foreground="White"
                               VerticalAlignment="Center"/>
                </StackPanel>
            </Border>

            <!-- Conteúdo -->
            <ScrollViewer Grid.Row="1" Padding="24" VerticalScrollBarVisibility="Auto">
                <TextBlock Text="{Binding MensagemErro}"
                           FontSize="14"
                           Foreground="{StaticResource TextPrimaryColor}"
                           TextWrapping="Wrap"/>
            </ScrollViewer>

            <!-- Footer com botões -->
            <Border Grid.Row="2"
                    BorderBrush="{StaticResource BorderColor}"
                    BorderThickness="0,1,0,0"
                    Padding="24,16"
                    Background="#F8F9FA">
                <Button Content="Fechar"
                        Style="{StaticResource PrimaryButton}"
                        HorizontalAlignment="Right"/>
            </Border>
        </Grid>
    </Border>
</Border>
```

### 15.3 Propriedades de Overlay

| Propriedade | Valor | Observação |
|-------------|-------|------------|
| **Background Overlay** | #CC000000 | 80% opaco |
| **ZIndex** | 999 | Acima de todo conteúdo |
| **Card Background** | White | |
| **Card CornerRadius** | 8 | |
| **Card MaxWidth** | 400-700 | Dependendo do conteúdo |
| **Card MaxHeight** | 400 | Opcional |
| **Shadow Color** | Black | |
| **Shadow Opacity** | 0.3 | |
| **Shadow BlurRadius** | 20 | |
| **Shadow Depth** | 4 | |
| **Shadow Direction** | 270 | Para baixo |

---

## 16. PLACEHOLDERS E EMPTY STATES

### 16.1 Empty State Básico

```xml
<Border Background="#F8F9FA"
        BorderBrush="{StaticResource BorderColor}"
        BorderThickness="1"
        CornerRadius="6"
        Padding="24"
        Visibility="{Binding TemDados, Converter={StaticResource InverseBoolToVisibility}}">
    <StackPanel HorizontalAlignment="Center" VerticalAlignment="Center">
        <!-- Ícone -->
        <TextBlock Text="&#xE7C3;"
                   FontFamily="Segoe MDL2 Assets"
                   FontSize="40"
                   Foreground="#CCC"
                   HorizontalAlignment="Center"
                   Margin="0,0,0,12"/>

        <!-- Texto principal -->
        <TextBlock Text="Nenhum dado encontrado"
                   FontSize="16"
                   Foreground="{StaticResource TextSecondaryColor}"
                   HorizontalAlignment="Center"
                   Margin="0,0,0,6"/>

        <!-- Texto secundário -->
        <TextBlock Text="Selecione os filtros acima para visualizar os dados"
                   FontSize="13"
                   Foreground="{StaticResource TextLightColor}"
                   HorizontalAlignment="Center"/>
    </StackPanel>
</Border>
```

### 16.2 Empty State com Ação

```xml
<Border Background="#F8F9FA"
        BorderBrush="{StaticResource BorderColor}"
        BorderThickness="1"
        CornerRadius="6"
        Padding="40">
    <StackPanel HorizontalAlignment="Center">
        <TextBlock Text="&#xE946;"
                   FontFamily="Segoe MDL2 Assets"
                   FontSize="48"
                   Foreground="#CCC"
                   HorizontalAlignment="Center"
                   Margin="0,0,0,16"/>

        <TextBlock Text="Nenhum trabalhador processado"
                   FontSize="16"
                   Foreground="{StaticResource TextSecondaryColor}"
                   HorizontalAlignment="Center"
                   Margin="0,0,0,6"/>

        <TextBlock Text="Clique no botão abaixo para iniciar o processamento"
                   FontSize="13"
                   Foreground="{StaticResource TextLightColor}"
                   HorizontalAlignment="Center"
                   Margin="0,0,0,20"/>

        <Button Content="Processar Dados"
                Style="{StaticResource PrimaryButton}"
                Command="{Binding ProcessarCommand}"/>
    </StackPanel>
</Border>
```

### 16.3 Propriedades de Empty State

| Propriedade | Valor | Observação |
|-------------|-------|------------|
| **Background** | #F8F9FA | Fundo claro |
| **BorderBrush** | BorderColor (#DEE2E6) | |
| **BorderThickness** | 1 | |
| **CornerRadius** | 6 | |
| **Padding** | 24 ou 40 | Dependendo do tamanho |
| **Ícone FontSize** | 40-48 | |
| **Ícone Foreground** | #CCC | Cinza claro |
| **Texto Principal FontSize** | 15-16 | |
| **Texto Principal Foreground** | TextSecondaryColor | |
| **Texto Secundário FontSize** | 12-13 | |
| **Texto Secundário Foreground** | TextLightColor | |

### 16.4 Ícones MDL2 Comuns

| Ícone | Código | Uso |
|-------|--------|-----|
| **Documento** | `&#xE7C3;` | Lista vazia |
| **Caixa** | `&#xE7B8;` | Sem dados |
| **Busca** | `&#xE721;` | Busca sem resultados |
| **Aviso** | `&#xE7BA;` | Aviso de dados |
| **Informação** | `&#xE946;` | Informação geral |

---

## 17. GRID LAYOUTS

### 17.1 Grid de 2 Colunas (50/50)

```xml
<Grid>
    <Grid.ColumnDefinitions>
        <ColumnDefinition Width="*"/>
        <ColumnDefinition Width="10"/>  <!-- Gap -->
        <ColumnDefinition Width="*"/>
    </Grid.ColumnDefinitions>

    <Border Grid.Column="0" Style="{StaticResource WhiteCard}">
        <!-- Conteúdo coluna 1 -->
    </Border>

    <Border Grid.Column="2" Style="{StaticResource WhiteCard}">
        <!-- Conteúdo coluna 2 -->
    </Border>
</Grid>
```

### 17.2 Grid de 3 Colunas

```xml
<Grid>
    <Grid.ColumnDefinitions>
        <ColumnDefinition Width="*"/>
        <ColumnDefinition Width="10"/>
        <ColumnDefinition Width="*"/>
        <ColumnDefinition Width="10"/>
        <ColumnDefinition Width="*"/>
    </Grid.ColumnDefinitions>

    <Border Grid.Column="0" Style="{StaticResource WhiteCard}"/>
    <Border Grid.Column="2" Style="{StaticResource WhiteCard}"/>
    <Border Grid.Column="4" Style="{StaticResource WhiteCard}"/>
</Grid>
```

### 17.3 Grid de 4 Colunas (Cards de Estatísticas)

```xml
<Grid>
    <Grid.ColumnDefinitions>
        <ColumnDefinition Width="*"/>
        <ColumnDefinition Width="6"/>  <!-- Gap menor para cards clicáveis -->
        <ColumnDefinition Width="*"/>
        <ColumnDefinition Width="6"/>
        <ColumnDefinition Width="*"/>
        <ColumnDefinition Width="6"/>
        <ColumnDefinition Width="*"/>
    </Grid.ColumnDefinitions>

    <!-- Card 1 -->
    <Button Grid.Column="0" Style="{StaticResource CardButtonStyle}">
        <Border Style="{StaticResource StatCardStyle}">
            <!-- Conteúdo -->
        </Border>
    </Button>

    <!-- Repetir para os outros 3 cards -->
</Grid>
```

### 17.4 Grid com Coluna Fixa e Flexível

```xml
<Grid>
    <Grid.ColumnDefinitions>
        <ColumnDefinition Width="140"/>  <!-- Coluna fixa -->
        <ColumnDefinition Width="10"/>
        <ColumnDefinition Width="*"/>   <!-- Coluna flexível -->
    </Grid.ColumnDefinitions>

    <ComboBox Grid.Column="0" />  <!-- Ano -->
    <ListBox Grid.Column="2" />   <!-- Meses -->
</Grid>
```

### 17.5 Grid de Formulário

```xml
<Grid>
    <Grid.ColumnDefinitions>
        <ColumnDefinition Width="Auto"/>
        <ColumnDefinition Width="10"/>
        <ColumnDefinition Width="*"/>
    </Grid.ColumnDefinitions>

    <Grid.RowDefinitions>
        <RowDefinition Height="Auto"/>
        <RowDefinition Height="10"/>
        <RowDefinition Height="Auto"/>
        <RowDefinition Height="10"/>
        <RowDefinition Height="Auto"/>
    </Grid.RowDefinitions>

    <!-- Row 0 -->
    <TextBlock Grid.Row="0" Grid.Column="0" Text="Nome:" FontWeight="SemiBold"/>
    <TextBox Grid.Row="0" Grid.Column="2" />

    <!-- Row 2 -->
    <TextBlock Grid.Row="2" Grid.Column="0" Text="Email:" FontWeight="SemiBold"/>
    <TextBox Grid.Row="2" Grid.Column="2" />

    <!-- Row 4 -->
    <TextBlock Grid.Row="4" Grid.Column="0" Text="Telefone:" FontWeight="SemiBold"/>
    <TextBox Grid.Row="4" Grid.Column="2" />
</Grid>
```

---

## 18. PADRÕES DE ESTRUTURA

### 18.1 UserControl Base

```xml
<UserControl x:Class="Namespace.MinhaView"
             xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             Background="#F5F5F5"
             UseLayoutRounding="True"
             SnapsToDevicePixels="True"
             TextOptions.TextFormattingMode="Display"
             TextOptions.TextRenderingMode="ClearType">

    <UserControl.Resources>
        <ResourceDictionary>
            <!-- Importar Design System -->
            <ResourceDictionary.MergedDictionaries>
                <ResourceDictionary Source="/Prosoft.Folha.Modulo.Plugin;component/Theme/Colors.xaml"/>
                <ResourceDictionary Source="/Prosoft.Folha.Modulo.Plugin;component/Theme/Typography.xaml"/>
                <ResourceDictionary Source="/Prosoft.Folha.Modulo.Plugin;component/Controls/Buttons.xaml"/>
                <ResourceDictionary Source="/Prosoft.Folha.Modulo.Plugin;component/Controls/Badges.xaml"/>
                <ResourceDictionary Source="/Prosoft.Folha.Modulo.Plugin;component/Controls/Cards.xaml"/>
                <ResourceDictionary Source="/Prosoft.Folha.Modulo.Plugin;component/Controls/Inputs.xaml"/>
                <ResourceDictionary Source="/Prosoft.Folha.Modulo.Plugin;component/Controls/DataGrid.xaml"/>
            </ResourceDictionary.MergedDictionaries>

            <!-- Converters -->
            <BooleanToVisibilityConverter x:Key="BoolToVisibility"/>
        </ResourceDictionary>
    </UserControl.Resources>

    <!-- Conteúdo -->
</UserControl>
```

### 18.2 Estrutura com Header Fixo e Conteúdo com Scroll

```xml
<Grid>
    <Grid.RowDefinitions>
        <RowDefinition Height="Auto"/>  <!-- Header fixo -->
        <RowDefinition Height="*"/>     <!-- Conteúdo com scroll -->
    </Grid.RowDefinitions>

    <!-- Header Fixo -->
    <Border Grid.Row="0" Background="White" BorderThickness="0,0,0,2">
        <StackPanel Padding="20,16">
            <TextBlock Text="Título da Página" Style="{StaticResource PageTitle}"/>
        </StackPanel>
    </Border>

    <!-- Conteúdo com Scroll -->
    <ScrollViewer Grid.Row="1" VerticalScrollBarVisibility="Auto">
        <StackPanel Margin="10">
            <!-- Cards e conteúdo aqui -->
        </StackPanel>
    </ScrollViewer>
</Grid>
```

### 18.3 Estrutura Simples (Sem Header Fixo)

```xml
<ScrollViewer VerticalScrollBarVisibility="Auto" HorizontalScrollBarVisibility="Disabled">
    <StackPanel Margin="10">
        <!-- Título -->
        <TextBlock Text="Título da Página"
                   Style="{StaticResource PageTitle}"
                   Margin="0,0,0,20"/>

        <!-- Card 1 -->
        <Border Style="{StaticResource WhiteCard}" Margin="0,0,0,10">
            <!-- Conteúdo -->
        </Border>

        <!-- Card 2 -->
        <Border Style="{StaticResource WhiteCard}" Margin="0,0,0,10">
            <!-- Conteúdo -->
        </Border>
    </StackPanel>
</ScrollViewer>
```

### 18.4 Propriedades Obrigatórias em UserControl

| Propriedade | Valor | Importância |
|-------------|-------|-------------|
| **Background** | #F5F5F5 ou #F4F7FB | Alta |
| **UseLayoutRounding** | True | Crítica (evita blur) |
| **SnapsToDevicePixels** | True | Crítica (evita blur) |
| **TextOptions.TextFormattingMode** | Display | Alta |
| **TextOptions.TextRenderingMode** | ClearType | Alta |

---

## 19. CONVERTERS UTILIZADOS

### 19.1 Converters Padrão

| Converter | Uso |
|-----------|-----|
| **BooleanToVisibilityConverter** | Converte bool → Visibility |
| **InverseBoolToVisibilityConverter** | Converte !bool → Visibility |

### 19.2 Converters Customizados

| Converter | Input | Output | Uso |
|-----------|-------|--------|-----|
| **StatusToColorConverter** | bool | Brush | Cor baseada em status (conferido/divergente) |
| **BoolToIconConverter** | bool | string | Ícone baseado em status (✓ ou ✕) |
| **BoolToIconColorConverter** | bool | Brush | Cor do ícone baseado em status |
| **StatusPlanoSaudeToColorConverter** | StatusPlanoSaudeDto | Brush | Cor baseada em status de plano de saúde |
| **StatusTextToIconConverter** | string | string | Ícone baseado em texto de status |
| **StatusTextToColorConverter** | string | Brush | Cor baseada em texto de status |
| **EmpresaFormatConverter** | objeto | string | Formata "Cód. Empresa: X" |
| **BoolToStatusTextConverter** | bool | string | Converte bool → "Conferido"/"Divergente" |
| **StatusToVisibilityConverter** | Status | Visibility | Mostra/oculta baseado em status |

### 19.3 Como Importar Converters

```xml
<UserControl.Resources>
    <ResourceDictionary>
        <!-- Converters padrão -->
        <BooleanToVisibilityConverter x:Key="BoolToVisibility"/>

        <!-- Converters customizados (namespace) -->
        <converters:StatusToColorConverter x:Key="StatusToColor"/>
        <converters:BoolToIconConverter x:Key="BoolToIcon"/>
    </ResourceDictionary>
</UserControl.Resources>
```

Namespace:
```xml
xmlns:converters="clr-namespace:Prosoft.Folha.Modulo.Plugin.Converters"
```

### 19.4 Exemplos de Uso

```xml
<!-- Visibilidade baseada em bool -->
<Border Visibility="{Binding IsLoading, Converter={StaticResource BoolToVisibility}}"/>

<!-- Cor baseada em status -->
<TextBlock Foreground="{Binding IsConferido, Converter={StaticResource StatusToColor}}"/>

<!-- Ícone baseado em status -->
<TextBlock Text="{Binding IsConferido, Converter={StaticResource BoolToIcon}}"/>
```

---

## 20. CARDS DE ESTATÍSTICAS CLICÁVEIS

### 20.1 Estrutura Completa

```xml
<Grid>
    <Grid.ColumnDefinitions>
        <ColumnDefinition Width="*"/>
        <ColumnDefinition Width="6"/>
        <ColumnDefinition Width="*"/>
        <ColumnDefinition Width="6"/>
        <ColumnDefinition Width="*"/>
        <ColumnDefinition Width="6"/>
        <ColumnDefinition Width="*"/>
    </Grid.ColumnDefinitions>

    <!-- Card "Todos" -->
    <Button Grid.Column="0"
            Style="{StaticResource CardButtonStyle}"
            Command="{Binding FiltrarPorStatusCommand}"
            CommandParameter="Todos">
        <Border BorderBrush="#184194"
                BorderThickness="3,0,0,0"
                Background="White"
                Padding="10,8"
                CornerRadius="8">
            <StackPanel>
                <TextBlock Text="TODOS"
                           FontSize="10"
                           Foreground="#999"
                           Margin="0,0,0,4"/>
                <TextBlock Text="{Binding TotalTodos}"
                           FontSize="24"
                           FontWeight="Bold"
                           Foreground="#184194"/>
            </StackPanel>
        </Border>
    </Button>

    <!-- Card "Conferidos" -->
    <Button Grid.Column="2"
            Style="{StaticResource CardButtonStyle}"
            Command="{Binding FiltrarPorStatusCommand}"
            CommandParameter="Conferidos">
        <Border BorderBrush="#28A745"
                BorderThickness="3,0,0,0"
                Background="White"
                Padding="10,8"
                CornerRadius="8">
            <StackPanel>
                <TextBlock Text="CONFERIDOS"
                           FontSize="10"
                           Foreground="#999"
                           Margin="0,0,0,4"/>
                <TextBlock Text="{Binding TotalConferidos}"
                           FontSize="24"
                           FontWeight="Bold"
                           Foreground="#28A745"/>
            </StackPanel>
        </Border>
    </Button>

    <!-- Card "Divergentes" -->
    <Button Grid.Column="4"
            Style="{StaticResource CardButtonStyle}"
            Command="{Binding FiltrarPorStatusCommand}"
            CommandParameter="Divergentes">
        <Border BorderBrush="#DC3545"
                BorderThickness="3,0,0,0"
                Background="White"
                Padding="10,8"
                CornerRadius="8">
            <StackPanel>
                <TextBlock Text="DIVERGENTES"
                           FontSize="10"
                           Foreground="#999"
                           Margin="0,0,0,4"/>
                <TextBlock Text="{Binding TotalDivergentes}"
                           FontSize="24"
                           FontWeight="Bold"
                           Foreground="#DC3545"/>
            </StackPanel>
        </Border>
    </Button>

    <!-- Card "Pendentes" -->
    <Button Grid.Column="6"
            Style="{StaticResource CardButtonStyle}"
            Command="{Binding FiltrarPorStatusCommand}"
            CommandParameter="Pendentes">
        <Border BorderBrush="#FFC107"
                BorderThickness="3,0,0,0"
                Background="White"
                Padding="10,8"
                CornerRadius="8">
            <StackPanel>
                <TextBlock Text="PENDENTES"
                           FontSize="10"
                           Foreground="#999"
                           Margin="0,0,0,4"/>
                <TextBlock Text="{Binding TotalPendentes}"
                           FontSize="24"
                           FontWeight="Bold"
                           Foreground="#FFC107"/>
            </StackPanel>
        </Border>
    </Button>
</Grid>
```

### 20.2 CardButtonStyle

```xml
<Style x:Key="CardButtonStyle" TargetType="Button">
    <Setter Property="Background" Value="Transparent"/>
    <Setter Property="BorderThickness" Value="0"/>
    <Setter Property="Padding" Value="0"/>
    <Setter Property="Cursor" Value="Hand"/>
    <Setter Property="HorizontalAlignment" Value="Stretch"/>
    <Setter Property="HorizontalContentAlignment" Value="Stretch"/>
    <Setter Property="Template">
        <Setter.Value>
            <ControlTemplate TargetType="Button">
                <Border Background="{TemplateBinding Background}">
                    <ContentPresenter/>
                </Border>
            </ControlTemplate>
        </Setter.Value>
    </Setter>
</Style>
```

### 20.3 Cores dos Cards por Tipo

| Tipo | BorderBrush | Cor do Valor | Selected Background |
|------|-------------|--------------|---------------------|
| **Todos** | #184194 | #184194 | #D6E8FF |
| **Conferidos** | #28A745 | #28A745 | #D4F8DC |
| **Divergentes** | #DC3545 | #DC3545 | #FFD6DA |
| **Pendentes** | #FFC107 | #FFC107 | #FFF3CD |

### 20.4 Estados do Card

```xml
<Style TargetType="Border">
    <Style.Triggers>
        <!-- Hover -->
        <Trigger Property="IsMouseOver" Value="True">
            <Setter Property="Background" Value="#F8F9FA"/>
        </Trigger>

        <!-- Selected (via DataTrigger no ViewModel) -->
        <DataTrigger Binding="{Binding IsSelected}" Value="True">
            <Setter Property="Background" Value="#D6E8FF"/>
        </DataTrigger>
    </Style.Triggers>
</Style>
```

---

## 21. FORMULÁRIOS COM LOOKUP E MÊS

### 21.1 Estrutura Completa (ProcessarView)

```xml
<Border Style="{StaticResource WhiteCard}" Margin="0,0,0,8">
    <StackPanel>
        <!-- Empresa -->
        <TextBlock Text="Empresa:"
                   FontWeight="SemiBold"
                   FontSize="13"
                   Margin="0,0,0,4"/>
        <ComboBox ItemsSource="{Binding Empresas}"
                  SelectedItem="{Binding EmpresaSelecionada}"
                  DisplayMemberPath="RazaoSocial"
                  Height="32"
                  Margin="0,0,0,15"/>

        <!-- Ano e Mês -->
        <TextBlock Text="Competência:"
                   FontWeight="SemiBold"
                   FontSize="13"
                   Margin="0,0,0,4"/>

        <Grid>
            <Grid.ColumnDefinitions>
                <ColumnDefinition Width="140"/>
                <ColumnDefinition Width="10"/>
                <ColumnDefinition Width="*"/>
            </Grid.ColumnDefinitions>

            <!-- Ano -->
            <ComboBox Grid.Column="0"
                      Style="{StaticResource RoundedYearComboBox}"
                      ItemsSource="{Binding Anos}"
                      SelectedItem="{Binding AnoSelecionado}"
                      Height="32"/>

            <!-- Meses -->
            <ListBox Grid.Column="2"
                     ItemsSource="{Binding Meses}"
                     SelectedItem="{Binding MesSelecionado}"
                     BorderThickness="0"
                     Background="Transparent">
                <ListBox.ItemsPanel>
                    <ItemsPanelTemplate>
                        <WrapPanel/>
                    </ItemsPanelTemplate>
                </ListBox.ItemsPanel>

                <ListBox.ItemContainerStyle>
                    <Style TargetType="ListBoxItem">
                        <Setter Property="Template">
                            <Setter.Value>
                                <ControlTemplate TargetType="ListBoxItem">
                                    <Border x:Name="Border"
                                            Width="56"
                                            Height="28"
                                            Margin="0,0,4,4"
                                            Background="White"
                                            BorderBrush="#DEE2E6"
                                            BorderThickness="1"
                                            CornerRadius="20">
                                        <TextBlock Text="{Binding}"
                                                   HorizontalAlignment="Center"
                                                   VerticalAlignment="Center"
                                                   FontSize="12"
                                                   FontWeight="SemiBold"
                                                   Foreground="#666"/>
                                    </Border>
                                    <ControlTemplate.Triggers>
                                        <Trigger Property="IsMouseOver" Value="True">
                                            <Setter TargetName="Border" Property="BorderBrush" Value="#184194"/>
                                            <Setter TargetName="Border" Property="Foreground" Value="#184194"/>
                                        </Trigger>
                                        <Trigger Property="IsSelected" Value="True">
                                            <Setter TargetName="Border" Property="Background" Value="#184194"/>
                                            <Setter TargetName="Border" Property="BorderBrush" Value="#184194"/>
                                            <Setter TargetName="Border" Property="Foreground" Value="White"/>
                                        </Trigger>
                                    </ControlTemplate.Triggers>
                                </ControlTemplate>
                            </Setter.Value>
                        </Setter>
                    </Style>
                </ListBox.ItemContainerStyle>
            </ListBox>
        </Grid>
    </StackPanel>
</Border>
```

### 21.2 Dimensões dos Botões de Mês

| Propriedade | Valor (ProcessarView) | Valor (ConferirView) |
|-------------|------------------------|----------------------|
| **Width** | 56 | 56 |
| **Height** | 28 | 30 |
| **CornerRadius** | 20 | 8 |
| **FontSize** | 12 | 12 |
| **FontWeight** | SemiBold | SemiBold |
| **Margin** | 0,0,4,4 | 0,0,4,4 |

---

## 22. HEADER FIXO COM SHADOW

### 22.1 Estrutura Completa (DetalheRegistroView)

```xml
<Grid>
    <Grid.RowDefinitions>
        <RowDefinition Height="Auto"/>  <!-- Header fixo -->
        <RowDefinition Height="*"/>     <!-- Conteúdo com scroll -->
    </Grid.RowDefinitions>

    <!-- Header Fixo -->
    <Border Grid.Row="0"
            Background="White"
            BorderBrush="{StaticResource BorderColor}"
            BorderThickness="0,0,0,2"
            Padding="20,16">
        <Border.Effect>
            <DropShadowEffect Color="#000000"
                              Opacity="0.05"
                              BlurRadius="4"
                              ShadowDepth="2"
                              Direction="270"/>
        </Border.Effect>

        <Grid>
            <Grid.ColumnDefinitions>
                <ColumnDefinition Width="*"/>
                <ColumnDefinition Width="Auto"/>
            </Grid.ColumnDefinitions>

            <!-- Lado Esquerdo -->
            <StackPanel Grid.Column="0" VerticalAlignment="Center">
                <!-- Breadcrumb -->
                <StackPanel Orientation="Horizontal" Margin="0,0,0,8">
                    <TextBlock Text="Sistema Folha"
                               Foreground="{StaticResource PrimaryColor}"
                               FontSize="13"
                               Cursor="Hand">
                        <TextBlock.InputBindings>
                            <MouseBinding MouseAction="LeftClick" Command="{Binding VoltarCommand}"/>
                        </TextBlock.InputBindings>
                    </TextBlock>
                    <TextBlock Text=" › " Foreground="{StaticResource TextSecondaryColor}" FontSize="13" Margin="4,0"/>
                    <TextBlock Text="{Binding NomeTrabalhador}"
                               Foreground="{StaticResource TextPrimaryColor}"
                               FontSize="13"
                               FontWeight="SemiBold"/>
                </StackPanel>

                <!-- Informações -->
                <Grid>
                    <Grid.ColumnDefinitions>
                        <ColumnDefinition Width="Auto"/>
                        <ColumnDefinition Width="20"/>
                        <ColumnDefinition Width="Auto"/>
                    </Grid.ColumnDefinitions>

                    <TextBlock Grid.Column="0"
                               Text="{Binding GrupoEmpresa}"
                               FontSize="13"
                               FontWeight="SemiBold"
                               Foreground="#666"/>

                    <TextBlock Grid.Column="2"
                               Text="{Binding GrupoTrabalhador}"
                               FontSize="13"
                               FontWeight="SemiBold"
                               Foreground="#666"/>
                </Grid>

                <!-- Competência e Status -->
                <StackPanel Orientation="Horizontal" Margin="0,8,0,0">
                    <!-- Competência -->
                    <Border Background="{StaticResource SidebarBackgroundColor}"
                            CornerRadius="4"
                            Padding="8,4"
                            Margin="0,0,12,0">
                        <StackPanel Orientation="Horizontal">
                            <TextBlock Text="📅" FontSize="13" Margin="0,0,4,0"/>
                            <TextBlock Text="{Binding Competencia, StringFormat='Competência: {0}'}"
                                       Foreground="{StaticResource TextPrimaryColor}"
                                       FontSize="13"
                                       FontWeight="SemiBold"/>
                        </StackPanel>
                    </Border>

                    <!-- Status Badge -->
                    <Border Style="{StaticResource BadgeSuccess}">
                        <TextBlock Text="Conferido"/>
                    </Border>
                </StackPanel>
            </StackPanel>

            <!-- Lado Direito: Botão Voltar -->
            <Button Grid.Column="1"
                    Content="Voltar"
                    Style="{StaticResource OutlinePrimaryButton}"
                    Command="{Binding VoltarCommand}"
                    VerticalAlignment="Center"/>
        </Grid>
    </Border>

    <!-- Conteúdo com Scroll -->
    <ScrollViewer Grid.Row="1" VerticalScrollBarVisibility="Auto">
        <!-- Conteúdo aqui -->
    </ScrollViewer>
</Grid>
```

### 22.2 Propriedades do Shadow

| Propriedade | Valor |
|-------------|-------|
| **Color** | #000000 (Black) |
| **Opacity** | 0.05 |
| **BlurRadius** | 4 |
| **ShadowDepth** | 2 |
| **Direction** | 270 (para baixo) |

---

## 23. INFO BOXES

### 23.1 Info Box Azul (Informação)

```xml
<Border Background="#E7F3FF"
        BorderBrush="#184194"
        BorderThickness="3,0,0,0"
        Padding="10,6"
        CornerRadius="4"
        Margin="0,0,0,10">
    <TextBlock TextWrapping="Wrap" FontSize="12">
        <Run Text="ℹ Informação:"/>
        <Run Text="Esta tela exibe os detalhes do registro. " FontWeight="Bold"/>
        <Run Text="Os valores são comparados automaticamente entre diferentes fontes de dados."/>
    </TextBlock>
</Border>
```

### 23.2 Info Box Amarelo (Aviso)

```xml
<Border Background="#FFF3CD"
        BorderBrush="#FFE69C"
        BorderThickness="3,0,0,0"
        Padding="10,8"
        CornerRadius="4"
        Margin="0,0,0,10">
    <TextBlock TextWrapping="Wrap" FontSize="12" Foreground="#856404">
        <Run Text="⚠ Atenção:"/>
        <Run Text="Verifique os dados antes de prosseguir."/>
    </TextBlock>
</Border>
```

### 23.3 Propriedades de Info Box

| Tipo | Background | BorderBrush | Text Foreground |
|------|------------|-------------|-----------------|
| **Info (Azul)** | #E7F3FF | #184194 | TextPrimaryColor |
| **Warning (Amarelo)** | #FFF3CD | #FFE69C | #856404 |

Comuns:
- BorderThickness: `3,0,0,0` (borda esquerda)
- Padding: `10,6` ou `10,8`
- CornerRadius: `4`
- FontSize: `12`
- TextWrapping: `Wrap`

---

## 24. BUSCA/FILTRO COM PLACEHOLDER

### 24.1 Estrutura Completa

```xml
<Border Background="White"
        BorderBrush="{StaticResource BorderColor}"
        BorderThickness="1"
        CornerRadius="6"
        Padding="12,8"
        Margin="0,0,0,10">
    <Grid>
        <Grid.ColumnDefinitions>
            <ColumnDefinition Width="Auto"/>
            <ColumnDefinition Width="8"/>
            <ColumnDefinition Width="*"/>
            <ColumnDefinition Width="10"/>
            <ColumnDefinition Width="Auto"/>
        </Grid.ColumnDefinitions>

        <!-- Ícone de pesquisa -->
        <TextBlock Grid.Column="0"
                   Text="&#xE721;"
                   FontFamily="Segoe MDL2 Assets"
                   FontSize="14"
                   Foreground="{StaticResource TextSecondaryColor}"
                   VerticalAlignment="Center"/>

        <!-- TextBox de busca -->
        <TextBox x:Name="SearchBox"
                 Grid.Column="2"
                 Text="{Binding SearchText, UpdateSourceTrigger=PropertyChanged}"
                 BorderThickness="0"
                 Background="Transparent"
                 VerticalAlignment="Center"
                 Height="28"
                 FontSize="12"/>

        <!-- Placeholder -->
        <TextBlock Grid.Column="2"
                   Text="Digite o nome do trabalhador para buscar..."
                   Foreground="{StaticResource TextLightColor}"
                   FontSize="12"
                   VerticalAlignment="Center"
                   IsHitTestVisible="False">
            <TextBlock.Style>
                <Style TargetType="TextBlock">
                    <Setter Property="Visibility" Value="Collapsed"/>
                    <Style.Triggers>
                        <DataTrigger Binding="{Binding ElementName=SearchBox, Path=Text}" Value="">
                            <Setter Property="Visibility" Value="Visible"/>
                        </DataTrigger>
                    </Style.Triggers>
                </Style>
            </TextBlock.Style>
        </TextBlock>

        <!-- Contador de resultados -->
        <Border Grid.Column="4"
                Background="{StaticResource SidebarBackgroundColor}"
                CornerRadius="10"
                Padding="8,4">
            <TextBlock Text="{Binding TrabalhadorsFiltrados.Count, StringFormat='{0} registros'}"
                       FontSize="12"
                       FontWeight="SemiBold"
                       Foreground="{StaticResource PrimaryColor}"/>
        </Border>
    </Grid>
</Border>
```

### 24.2 Propriedades de Busca

| Elemento | Propriedade | Valor |
|----------|-------------|-------|
| **Container** | Background | White |
| **Container** | BorderBrush | BorderColor |
| **Container** | BorderThickness | 1 |
| **Container** | CornerRadius | 6 |
| **Container** | Padding | 12,8 |
| **Ícone** | FontFamily | Segoe MDL2 Assets |
| **Ícone** | Text | &#xE721; (pesquisa) |
| **Ícone** | FontSize | 14 |
| **Ícone** | Foreground | TextSecondaryColor |
| **TextBox** | BorderThickness | 0 |
| **TextBox** | Background | Transparent |
| **TextBox** | Height | 28 |
| **TextBox** | FontSize | 12 |
| **Placeholder** | Foreground | TextLightColor |
| **Placeholder** | FontSize | 12 |
| **Contador** | Background | SidebarBackgroundColor |
| **Contador** | CornerRadius | 10 |
| **Contador** | Padding | 8,4 |
| **Contador** | FontSize | 12 |
| **Contador** | FontWeight | SemiBold |
| **Contador** | Foreground | PrimaryColor |

---

## 25. EXEMPLOS PRÁTICOS COMPLETOS

### 25.1 Exemplo 1: Tela de Filtros com Empresa + Ano + Mês + Botões

```xml
<UserControl x:Class="Namespace.ProcessarView"
             Background="#F4F7FB"
             UseLayoutRounding="True"
             SnapsToDevicePixels="True">

    <ScrollViewer VerticalScrollBarVisibility="Auto">
        <StackPanel Margin="10">
            <!-- Título -->
            <TextBlock Text="Processar Dados"
                       Style="{StaticResource PageTitle}"
                       Margin="0,0,0,20"/>

            <!-- Card de Filtros -->
            <Border Style="{StaticResource WhiteCard}" Margin="0,0,0,10">
                <StackPanel>
                    <!-- Empresa -->
                    <TextBlock Text="Empresa:" FontWeight="SemiBold" FontSize="13" Margin="0,0,0,4"/>
                    <ComboBox ItemsSource="{Binding Empresas}"
                              SelectedItem="{Binding EmpresaSelecionada}"
                              DisplayMemberPath="RazaoSocial"
                              Height="32"
                              Margin="0,0,0,15"/>

                    <!-- Competência -->
                    <TextBlock Text="Competência:" FontWeight="SemiBold" FontSize="13" Margin="0,0,0,4"/>
                    <Grid>
                        <Grid.ColumnDefinitions>
                            <ColumnDefinition Width="140"/>
                            <ColumnDefinition Width="10"/>
                            <ColumnDefinition Width="*"/>
                        </Grid.ColumnDefinitions>

                        <ComboBox Grid.Column="0"
                                  Style="{StaticResource RoundedYearComboBox}"
                                  ItemsSource="{Binding Anos}"
                                  SelectedItem="{Binding AnoSelecionado}"
                                  Height="32"/>

                        <ListBox Grid.Column="2"
                                 ItemsSource="{Binding Meses}"
                                 SelectedItem="{Binding MesSelecionado}"
                                 BorderThickness="0"
                                 Background="Transparent">
                            <ListBox.ItemsPanel>
                                <ItemsPanelTemplate>
                                    <WrapPanel/>
                                </ItemsPanelTemplate>
                            </ListBox.ItemsPanel>
                        </ListBox>
                    </Grid>
                </StackPanel>
            </Border>

            <!-- Botões de Ação -->
            <Grid Margin="0,0,0,10">
                <Grid.ColumnDefinitions>
                    <ColumnDefinition Width="*"/>
                    <ColumnDefinition Width="10"/>
                    <ColumnDefinition Width="Auto"/>
                </Grid.ColumnDefinitions>

                <Button Grid.Column="0"
                        Content="Limpar Filtros"
                        Style="{StaticResource OutlineSecondaryButton}"/>

                <Button Grid.Column="2"
                        Content="Processar"
                        Style="{StaticResource PrimaryButton}"
                        Command="{Binding ProcessarCommand}"/>
            </Grid>

            <!-- Alert de Sucesso -->
            <Border Style="{StaticResource AlertSuccess}"
                    Margin="0,0,0,10"
                    Visibility="{Binding MostrarSucesso, Converter={StaticResource BoolToVisibility}}">
                <TextBlock Text="✓ Processamento concluído com sucesso!"
                           Style="{StaticResource AlertSuccessText}"/>
            </Border>
        </StackPanel>
    </ScrollViewer>
</UserControl>
```

### 25.2 Exemplo 2: Grid de 4 Cards de Estatísticas Clicáveis

```xml
<Grid Margin="0,0,0,10">
    <Grid.ColumnDefinitions>
        <ColumnDefinition Width="*"/>
        <ColumnDefinition Width="6"/>
        <ColumnDefinition Width="*"/>
        <ColumnDefinition Width="6"/>
        <ColumnDefinition Width="*"/>
        <ColumnDefinition Width="6"/>
        <ColumnDefinition Width="*"/>
    </Grid.ColumnDefinitions>

    <!-- Card Todos -->
    <Button Grid.Column="0"
            Command="{Binding FiltrarCommand}"
            CommandParameter="Todos"
            Style="{StaticResource CardButtonStyle}">
        <Border BorderBrush="#184194" BorderThickness="3,0,0,0" Background="White" Padding="10,8" CornerRadius="8">
            <StackPanel>
                <TextBlock Text="TODOS" FontSize="10" Foreground="#999" Margin="0,0,0,4"/>
                <TextBlock Text="{Binding TotalTodos}" FontSize="24" FontWeight="Bold" Foreground="#184194"/>
            </StackPanel>
        </Border>
    </Button>

    <!-- Card Conferidos -->
    <Button Grid.Column="2"
            Command="{Binding FiltrarCommand}"
            CommandParameter="Conferidos"
            Style="{StaticResource CardButtonStyle}">
        <Border BorderBrush="#28A745" BorderThickness="3,0,0,0" Background="White" Padding="10,8" CornerRadius="8">
            <StackPanel>
                <TextBlock Text="CONFERIDOS" FontSize="10" Foreground="#999" Margin="0,0,0,4"/>
                <TextBlock Text="{Binding TotalConferidos}" FontSize="24" FontWeight="Bold" Foreground="#28A745"/>
            </StackPanel>
        </Border>
    </Button>

    <!-- Card Divergentes -->
    <Button Grid.Column="4"
            Command="{Binding FiltrarCommand}"
            CommandParameter="Divergentes"
            Style="{StaticResource CardButtonStyle}">
        <Border BorderBrush="#DC3545" BorderThickness="3,0,0,0" Background="White" Padding="10,8" CornerRadius="8">
            <StackPanel>
                <TextBlock Text="DIVERGENTES" FontSize="10" Foreground="#999" Margin="0,0,0,4"/>
                <TextBlock Text="{Binding TotalDivergentes}" FontSize="24" FontWeight="Bold" Foreground="#DC3545"/>
            </StackPanel>
        </Border>
    </Button>

    <!-- Card Pendentes -->
    <Button Grid.Column="6"
            Command="{Binding FiltrarCommand}"
            CommandParameter="Pendentes"
            Style="{StaticResource CardButtonStyle}">
        <Border BorderBrush="#FFC107" BorderThickness="3,0,0,0" Background="White" Padding="10,8" CornerRadius="8">
            <StackPanel>
                <TextBlock Text="PENDENTES" FontSize="10" Foreground="#999" Margin="0,0,0,4"/>
                <TextBlock Text="{Binding TotalPendentes}" FontSize="24" FontWeight="Bold" Foreground="#FFC107"/>
            </StackPanel>
        </Border>
    </Button>
</Grid>
```

### 25.3 Exemplo 3: DataGrid com Badges de Status e Botão de Ação

```xml
<Border Style="{StaticResource WhiteCard}">
    <StackPanel>
        <!-- Título -->
        <TextBlock Text="Trabalhadores"
                   Style="{StaticResource SectionTitle}"
                   Margin="0,0,0,12"/>

        <!-- DataGrid -->
        <DataGrid ItemsSource="{Binding Trabalhadores}"
                  SelectedItem="{Binding TrabalhadorSelecionado}"
                  AutoGenerateColumns="False"
                  IsReadOnly="True">
            <DataGrid.Columns>
                <DataGridTextColumn Header="CPF" Binding="{Binding Cpf}" Width="120"/>
                <DataGridTextColumn Header="Nome" Binding="{Binding Nome}" Width="*"/>

                <DataGridTemplateColumn Header="Status" Width="120">
                    <DataGridTemplateColumn.CellTemplate>
                        <DataTemplate>
                            <Border Style="{StaticResource BadgeSuccess}">
                                <TextBlock Text="{Binding Status}"/>
                            </Border>
                        </DataTemplate>
                    </DataGridTemplateColumn.CellTemplate>
                </DataGridTemplateColumn>

                <DataGridTemplateColumn Header="Ações" Width="100">
                    <DataGridTemplateColumn.CellTemplate>
                        <DataTemplate>
                            <Button Content="Ver"
                                    Style="{StaticResource SmallPrimaryButton}"
                                    Command="{Binding DataContext.VerDetalhesCommand,
                                                      RelativeSource={RelativeSource AncestorType=DataGrid}}"
                                    CommandParameter="{Binding}"/>
                        </DataTemplate>
                    </DataGridTemplateColumn.CellTemplate>
                </DataGridTemplateColumn>
            </DataGrid.Columns>
        </DataGrid>
    </StackPanel>
</Border>
```

### 25.4 Exemplo 4: Card com Busca e Placeholder Empty State

```xml
<Border Style="{StaticResource WhiteCard}">
    <StackPanel>
        <!-- Busca -->
        <Border Background="White" BorderBrush="{StaticResource BorderColor}" BorderThickness="1" CornerRadius="6" Padding="12,8" Margin="0,0,0,10">
            <Grid>
                <Grid.ColumnDefinitions>
                    <ColumnDefinition Width="Auto"/>
                    <ColumnDefinition Width="8"/>
                    <ColumnDefinition Width="*"/>
                </Grid.ColumnDefinitions>

                <TextBlock Grid.Column="0" Text="&#xE721;" FontFamily="Segoe MDL2 Assets" FontSize="14" Foreground="{StaticResource TextSecondaryColor}"/>
                <TextBox x:Name="SearchBox" Grid.Column="2" Text="{Binding SearchText, UpdateSourceTrigger=PropertyChanged}" BorderThickness="0" Background="Transparent"/>

                <TextBlock Grid.Column="2" Text="Digite para buscar..." Foreground="{StaticResource TextLightColor}" IsHitTestVisible="False">
                    <TextBlock.Style>
                        <Style TargetType="TextBlock">
                            <Setter Property="Visibility" Value="Collapsed"/>
                            <Style.Triggers>
                                <DataTrigger Binding="{Binding ElementName=SearchBox, Path=Text}" Value="">
                                    <Setter Property="Visibility" Value="Visible"/>
                                </DataTrigger>
                            </Style.Triggers>
                        </Style>
                    </TextBlock.Style>
                </TextBlock>
            </Grid>
        </Border>

        <!-- Empty State -->
        <Border Background="#F8F9FA" BorderBrush="{StaticResource BorderColor}" BorderThickness="1" CornerRadius="6" Padding="24"
                Visibility="{Binding TemResultados, Converter={StaticResource InverseBoolToVisibility}}">
            <StackPanel HorizontalAlignment="Center">
                <TextBlock Text="&#xE721;" FontFamily="Segoe MDL2 Assets" FontSize="40" Foreground="#CCC" HorizontalAlignment="Center" Margin="0,0,0,12"/>
                <TextBlock Text="Nenhum resultado encontrado" FontSize="15" Foreground="{StaticResource TextSecondaryColor}" HorizontalAlignment="Center" Margin="0,0,0,6"/>
                <TextBlock Text="Tente ajustar os filtros de busca" FontSize="12" Foreground="{StaticResource TextLightColor}" HorizontalAlignment="Center"/>
            </StackPanel>
        </Border>
    </StackPanel>
</Border>
```

### 25.5 Exemplo 5: Header Fixo com Breadcrumb e Botão Voltar

```xml
<Grid>
    <Grid.RowDefinitions>
        <RowDefinition Height="Auto"/>
        <RowDefinition Height="*"/>
    </Grid.RowDefinitions>

    <!-- Header Fixo -->
    <Border Grid.Row="0" Background="White" BorderBrush="{StaticResource BorderColor}" BorderThickness="0,0,0,2" Padding="20,16">
        <Border.Effect>
            <DropShadowEffect Color="#000000" Opacity="0.05" BlurRadius="4" ShadowDepth="2" Direction="270"/>
        </Border.Effect>

        <Grid>
            <Grid.ColumnDefinitions>
                <ColumnDefinition Width="*"/>
                <ColumnDefinition Width="Auto"/>
            </Grid.ColumnDefinitions>

            <!-- Breadcrumb e Infos -->
            <StackPanel Grid.Column="0">
                <StackPanel Orientation="Horizontal" Margin="0,0,0,8">
                    <TextBlock Text="Sistema Folha" Foreground="{StaticResource PrimaryColor}" FontSize="13" Cursor="Hand">
                        <TextBlock.InputBindings>
                            <MouseBinding MouseAction="LeftClick" Command="{Binding VoltarCommand}"/>
                        </TextBlock.InputBindings>
                    </TextBlock>
                    <TextBlock Text=" › " Foreground="{StaticResource TextSecondaryColor}" FontSize="13" Margin="4,0"/>
                    <TextBlock Text="{Binding NomeTrabalhador}" Foreground="{StaticResource TextPrimaryColor}" FontSize="13" FontWeight="SemiBold"/>
                </StackPanel>

                <StackPanel Orientation="Horizontal">
                    <Border Style="{StaticResource BadgeSuccess}">
                        <TextBlock Text="Conferido"/>
                    </Border>
                </StackPanel>
            </StackPanel>

            <!-- Botão Voltar -->
            <Button Grid.Column="1" Content="Voltar" Style="{StaticResource OutlinePrimaryButton}" Command="{Binding VoltarCommand}"/>
        </Grid>
    </Border>

    <!-- Conteúdo -->
    <ScrollViewer Grid.Row="1" VerticalScrollBarVisibility="Auto">
        <StackPanel Margin="10">
            <!-- Conteúdo aqui -->
        </StackPanel>
    </ScrollViewer>
</Grid>
```

---

## 26. CHECKLIST DE DESENVOLVIMENTO

### 26.1 Estrutura Base

- [ ] UserControl com Background `#F5F5F5` ou `#F4F7FB`
- [ ] UseLayoutRounding="True"
- [ ] SnapsToDevicePixels="True"
- [ ] TextOptions.TextFormattingMode="Display"
- [ ] TextOptions.TextRenderingMode="ClearType"
- [ ] ResourceDictionaries importados (Colors, Typography, Buttons, Badges, Cards, Inputs, DataGrid)
- [ ] Converters importados (BooleanToVisibilityConverter, InverseBoolToVisibilityConverter, etc)

### 26.2 Cores

- [ ] TODAS as cores via StaticResource (nunca hardcoded)
- [ ] Cores de fundo: BackgroundColor, SurfaceColor, WhiteColor
- [ ] Cores de bordas: BorderColor, BorderLightColor
- [ ] Cores de texto: TextPrimaryColor, TextSecondaryColor, TextLightColor
- [ ] Cores de botões: PrimaryColor, SuccessColor, DangerColor
- [ ] Cores de badges: BadgeSuccessBackground/Text, BadgeErrorBackground/Text

### 26.3 Tipografia

- [ ] Títulos via StaticResource (PageTitle, SectionTitle, Subtitle)
- [ ] Textos via StaticResource (BodyText, SecondaryText, CaptionText)
- [ ] FontSize correto (24, 20, 14, 13, 12)
- [ ] FontWeight correto (SemiBold, Bold, Medium, Normal)
- [ ] Hierarquia visual respeitada

### 26.4 Espaçamentos

- [ ] Múltiplos de 4px (4, 8, 12, 16, 20, 24, 32)
- [ ] Margins entre cards: 8px ou 10px
- [ ] Paddings internos de cards: 8,16 ou 16,12 ou 20,16
- [ ] Paddings de botões: 20,10 (default) ou 10,3 (small) ou 16,8 (medium)
- [ ] Paddings de badges: 8,3 ou 8,4
- [ ] Label to Input: 4-5px
- [ ] Input to NextLabel: 15px
- [ ] Container Margin: 30px ou 10px

### 26.5 Border Radius

- [ ] Cards: 8
- [ ] Botões: 6
- [ ] Badges: 10
- [ ] Inputs/TextBox: 4
- [ ] ComboBox: 6 (padrão) ou 20 (ano ProcessarView) ou 8 (ano ConferirView)
- [ ] Botões de mês: 20 (ProcessarView) ou 8 (ConferirView)
- [ ] Alerts: 4 ou 6
- [ ] Scrollbar: 7

### 26.6 Componentes

- [ ] Botões com Style correto (PrimaryButton, SecondaryButton, etc)
- [ ] Badges com Style correto (BadgeSuccess, BadgeError, etc)
- [ ] Cards com Style correto (BaseCard, WhiteCard)
- [ ] Inputs com estilos padrão aplicados
- [ ] DataGrid com configurações padrão (IsReadOnly=True, GridLinesVisibility=None, FocusVisualStyle=Null)
- [ ] Scrollbar customizada aplicada
- [ ] Accordions com Style correto (PrimaryAccordion, SecondaryAccordion)
- [ ] Alerts com Style correto (AlertSuccess, AlertWarning, AlertInfo, AlertDanger)

### 26.7 DataGrid

- [ ] AutoGenerateColumns="False"
- [ ] IsReadOnly="True"
- [ ] FocusVisualStyle="{x:Null}"
- [ ] GridLinesVisibility="None"
- [ ] RowHeight="45"
- [ ] ColumnHeaderHeight="45"
- [ ] FontSize="13"
- [ ] FontWeight="Normal"
- [ ] Badges em colunas de status
- [ ] Botões small em colunas de ação

### 26.8 Loading e Empty States

- [ ] Loading overlay implementado com Background="#CC000000" e ZIndex="999"
- [ ] Empty states implementados com ícones MDL2, textos e background #F8F9FA
- [ ] Visibility controlado por converters (BoolToVisibility, InverseBoolToVisibility)

### 26.9 Acessibilidade e Performance

- [ ] Todos os botões com Cursor="Hand"
- [ ] Todos os campos obrigatórios identificados
- [ ] Tooltips informativos onde necessário
- [ ] Loading states visíveis durante operações longas
- [ ] Feedback visual de hover em elementos clicáveis
- [ ] UseLayoutRounding e SnapsToDevicePixels aplicados para evitar blur

### 26.10 Navegação

- [ ] Breadcrumbs implementados corretamente
- [ ] Links com Cursor="Hand" e hover underline
- [ ] Separadores " › " com cor secundária
- [ ] Texto atual com FontWeight SemiBold

### 26.11 Formulários

- [ ] Labels com FontWeight SemiBold e Margin 0,0,0,4
- [ ] Inputs com Height 32 (típico)
- [ ] ComboBox com Style RoundedComboBox ou RoundedYearComboBox
- [ ] Botões de mês com CornerRadius correto (20 ou 8)
- [ ] Grid com espaçamento entre colunas (10px) e linhas (15px)

### 26.12 Consistência Visual

- [ ] Background principal #F5F5F5 ou #F4F7FB
- [ ] Cards com fundo White
- [ ] Bordas com cor BorderColor (#DEE2E6)
- [ ] Shadows em headers fixos (Opacity 0.05, BlurRadius 4, Depth 2)
- [ ] Badges com MinWidth 90 ou 120
- [ ] Scrollbar com Width 14 e cores cinzas (#E8E8E8, #888888, #555555, #333333)

### 26.13 MVVM

- [ ] Zero lógica em Code-Behind (apenas InitializeComponent)
- [ ] Bindings corretos (Mode=TwoWay, UpdateSourceTrigger=PropertyChanged)
- [ ] Commands ao invés de eventos
- [ ] Converters aplicados corretamente

### 26.14 Warnings e Erros

- [ ] Build sem warnings
- [ ] ResourceDictionaries sem erros de caminho
- [ ] Bindings sem erros em runtime
- [ ] StaticResource resolvidos corretamente

---

## 🎓 CONCLUSÃO

Este guia é a **documentação mestre** para desenvolvimento WPF no projeto. Seguindo estes padrões, você garante:

✅ **Consistência visual** em todo o projeto
✅ **Reutilização de componentes** através de estilos centralizados
✅ **Performance otimizada** com UseLayoutRounding e SnapsToDevicePixels
✅ **Manutenibilidade** com código limpo e organizado
✅ **Acessibilidade** com feedback visual adequado
✅ **Escalabilidade** com estrutura padronizada

**IMPORTANTE:** Sempre consulte este guia antes de criar novas telas ou modificar componentes existentes.

---

**Documentação criada em:** 2026-02-10
**Versão:** 1.0
**Autor:** Marcos Araujo
**Projeto:** Desenvolvimento WPF - Prosoft
