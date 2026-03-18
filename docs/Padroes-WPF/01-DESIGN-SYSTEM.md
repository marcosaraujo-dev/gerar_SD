# 01 - Design System - Sistema Folha

Documentação completa do Design System do Sistema Folha.

---

## Índice

1. [Visão Geral](#visão-geral)
2. [Paleta de Cores](#paleta-de-cores)
3. [Tipografia](#tipografia)
4. [Espaçamento](#espaçamento)
5. [Border Radius](#border-radius)
6. [Convenções de Nomenclatura](#convenções-de-nomenclatura)
7. [Como Usar](#como-usar)

---

## Visão Geral

O Design System do Sistema Folha fornece um conjunto consistente de cores, tipografia e estilos reutilizáveis para garantir uma interface uniforme e profissional em todos os módulos.

### Princípios do Design System

1. **Consistência**: Todos os componentes seguem os mesmos padrões visuais
2. **Reutilização**: Estilos definidos uma vez, usados em todo o projeto
3. **Manutenibilidade**: Centralizado em arquivos Theme, fácil de atualizar
4. **Acessibilidade**: Contraste adequado, tamanhos de fonte legíveis
5. **Escalabilidade**: Fácil adicionar novos estilos seguindo o padrão

### Estrutura de Arquivos

```
Theme/
├── Colors.xaml       # Paleta completa de cores
├── Typography.xaml   # Estilos de texto
└── Brushes.xaml      # Brushes (compatibilidade legado)

Controls/
├── Buttons.xaml      # Estilos de botões
├── Badges.xaml       # Badges de status
├── Alerts.xaml       # Caixas de alerta
├── Cards.xaml        # Cards e containers
├── Inputs.xaml       # TextBox, ComboBox, CheckBox
├── Accordions.xaml   # Accordions/Expanders
└── DataGrid.xaml     # Estilos de DataGrid
```

---

## Paleta de Cores

### Cores Principais

| Nome | Cor | Hexadecimal | Uso |
|------|-----|-------------|-----|
| **Primary** | 🔵 | `#184194` | Botões principais, headers, links |
| **Primary Hover** | 🔵 | `#0f2d6b` | Hover de botões primários |
| **Secondary** | ⚫ | `#6c757d` | Botões secundários, textos auxiliares |
| **Secondary Hover** | ⚫ | `#545b62` | Hover de botões secundários |
| **Success** | 🟢 | `#28a745` | Status OK, ações bem-sucedidas |
| **Success Hover** | 🟢 | `#218838` | Hover de botões success |
| **Danger** | 🔴 | `#dc3545` | Erros, divergências, ações destrutivas |
| **Danger Hover** | 🔴 | `#c82333` | Hover de botões danger |
| **Warning** | 🟡 | `#ffc107` | Avisos, sem retorno |
| **Warning Hover** | 🟡 | `#e0a800` | Hover de botões warning |
| **Info** | 🔷 | `#17a2b8` | Informações, dicas |
| **Info Hover** | 🔷 | `#138496` | Hover de botões info |

**Arquivo**: `Theme/Colors.xaml` (linhas 9-36)

### Cores Neutras

| Nome | Cor | Hexadecimal | Uso |
|------|-----|-------------|-----|
| **White** | ⚪ | `#FFFFFF` | Backgrounds de cards, inputs |
| **Background** | ⬜ | `#f5f5f5` | Background geral da aplicação |
| **Sidebar Background** | ⬜ | `#f8f9fa` | Background do menu lateral, cards |
| **Disabled** | 🔘 | `#94a3b8` | Elementos desabilitados |
| **Disabled Text** | 🔘 | `#cbd5e1` | Texto de elementos desabilitados |

**Arquivo**: `Theme/Colors.xaml` (linhas 38-46)

### Cores de Borda

| Nome | Cor | Hexadecimal | Uso |
|------|-----|-------------|-----|
| **Border** | 🔲 | `#dee2e6` | Bordas padrão (cards, inputs) |
| **Border Light** | 🔲 | `#e9ecef` | Bordas mais claras |
| **Info Border Light** | 🔲 | `#b3d9ff` | Borda de cards info |

**Arquivo**: `Theme/Colors.xaml` (linhas 48-62)

### Cores de Texto

| Nome | Cor | Hexadecimal | Uso |
|------|-----|-------------|-----|
| **Text Primary** | ⬛ | `#495057` | Texto principal |
| **Text Secondary** | ⬛ | `#6c757d` | Texto secundário, labels |
| **Text Light** | ⬛ | `#adb5bd` | Texto de caption, ajuda |
| **Text Field** | ⬛ | `#333333` | Texto em inputs |
| **Link** | 🔵 | `#0066cc` | Links clicáveis |
| **Link Hover** | 🔵 | `#0052a3` | Hover de links |

**Arquivo**: `Theme/Colors.xaml` (linhas 52-59)

### Cores de Badge

| Tipo | Background | Texto | Uso |
|------|------------|-------|-----|
| **Badge Success** | `#d4edda` | `#155724` | Status "Sem Divergência" |
| **Badge Error** | `#f8d7da` | `#721c24` | Status "Divergente" |
| **Badge Warning** | `#fff3cd` | `#856404` | Status "Sem Retorno" |
| **Badge Info** | `#d1ecf1` | `#0c5460` | Informações gerais |

**Arquivo**: `Theme/Colors.xaml` (linhas 64-75)

### Cores de Alert

| Tipo | Background | Border | Texto | Uso |
|------|------------|--------|-------|-----|
| **Alert Success** | `#d4edda` | `#28a745` | `#155724` | Mensagens de sucesso |
| **Alert Warning** | `#fff3cd` | `#ffc107` | `#856404` | Mensagens de aviso |
| **Alert Info** | `#d1ecf1` | `#17a2b8` | `#0c5460` | Mensagens informativas |
| **Alert Danger** | `#f8d7da` | `#dc3545` | `#721c24` | Mensagens de erro |
| **Alert Primary** | `#f8f9fa` | `#184194` | `#495057` | Mensagens neutras |

**Arquivo**: `Theme/Colors.xaml` (linhas 77-96)

### Como Usar as Cores

```xml
<!-- Referência simples -->
<Border Background="{StaticResource PrimaryColor}"/>
<TextBlock Foreground="{StaticResource TextPrimaryColor}"/>

<!-- Binding dinâmico -->
<Border Background="{StaticResource SuccessColor}"
        BorderBrush="{StaticResource BorderColor}"/>
```

---

## Brushes (Aliases)

**Arquivo**: `Theme/Brushes.xaml`

Para facilitar o uso e manter compatibilidade, o projeto fornece **Brushes** (aliases) que referenciam as cores do sistema.

### Brushes Principais

| Brush | Cor | Hexadecimal | Uso |
|-------|-----|-------------|-----|
| **PrimaryBrush** | 🔵 | `#184194` | Alias para Primary - botões, headers |
| **PrimaryDarkBrush** | 🔵 | `#0f2d6b` | Alias para Primary Hover - estados hover |
| **AccentBrush** | 🔵 | `#184194` | Alias para Primary - destaque |

### Brushes de Texto

| Brush | Cor | Hexadecimal | Uso |
|-------|-----|-------------|-----|
| **TextPrimaryBrush** | ⬛ | `#495057` | Texto principal |
| **TextSecondaryBrush** | ⬛ | `#6c757d` | Texto secundário, labels |
| **MutedTextBrush** | ⬛ | `#6c757d` | Texto esmaecido, auxiliar |

### Brushes de Superfície

| Brush | Cor | Hexadecimal | Uso |
|-------|-----|-------------|-----|
| **WhiteBrush** | ⚪ | `#FFFFFF` | Backgrounds brancos |
| **SurfaceBrush** | ⚪ | `#FFFFFF` | Superfícies de cards, popups |
| **StrokeBrush** | 🔲 | `#dee2e6` | Bordas padrão (inputs, cards) |

### Brushes de Dialog

| Brush | Cor | Hexadecimal | Uso |
|-------|-----|-------------|-----|
| **DialogHeaderBackground** | ⬜ | `#f8f9fa` | Background de header de diálogos |
| **DialogFooterBackground** | ⬜ | `#f8f9fa` | Background de footer de diálogos |

### Como Usar Brushes

```xml
<!-- Usando Brushes (recomendado para componentes reutilizáveis) -->
<Border Background="{StaticResource WhiteBrush}"
        BorderBrush="{StaticResource StrokeBrush}"/>

<TextBlock Foreground="{StaticResource TextPrimaryBrush}"/>

<!-- Usando Colors (quando precisar da cor base) -->
<Border Background="{StaticResource PrimaryColor}"/>
```

**Quando usar Brushes vs Colors:**

| Cenário | Use |
|---------|-----|
| Componentes reutilizáveis | Brushes (mais semântico) |
| Estilos globais | Brushes |
| Valores específicos pontuais | Colors |
| DataTriggers com cores | Colors |

---

## Tipografia

### Estilos de Texto

| Estilo | FontSize | FontWeight | Uso | Arquivo |
|--------|----------|------------|-----|---------|
| **PageTitle** | 24px | SemiBold | Título principal da página | Typography.xaml:15 |
| **SectionTitle** | 20px | SemiBold | Título de seção | Typography.xaml:30 |
| **Subtitle** | 14px | Bold | Subtítulos | Typography.xaml:37 |
| **BodyText** | 14px | Normal | Texto de corpo | Typography.xaml:44 |
| **SecondaryText** | 13px | Normal | Texto secundário | Typography.xaml:50 |
| **CaptionText** | 12px | Normal | Texto de legenda/ajuda | Typography.xaml:56 |
| **ProgressText** | 14px | Normal | Texto de progresso | Typography.xaml:62 |

**Arquivo**: `Theme/Typography.xaml`

### Hierarquia Visual

```
PageTitle (24px, SemiBold)          # Conferência de IR › Maria Santos
    ↓
SectionTitle (20px, SemiBold)       # Dependentes
    ↓
Subtitle (14px, Bold)               # Informações do Trabalhador
    ↓
BodyText (14px, Normal)             # Nome: Maria Santos
    ↓
SecondaryText (13px, Normal)        # Labels de campos
    ↓
CaptionText (12px, Normal)          # Texto de ajuda
```

### Como Usar Tipografia

```xml
<!-- Título da página -->
<TextBlock Text="Conferência de IR"
           Style="{StaticResource PageTitle}"/>

<!-- Título de seção -->
<TextBlock Text="Dependentes"
           Style="{StaticResource SectionTitle}"/>

<!-- Texto de corpo -->
<TextBlock Text="Nome: Maria Santos"
           Style="{StaticResource BodyText}"/>

<!-- Texto de ajuda -->
<TextBlock Text="Preencha todos os campos obrigatórios"
           Style="{StaticResource CaptionText}"/>
```

### Container de Título de Página

```xml
<!-- Container com borda inferior para título -->
<Border Style="{StaticResource PageTitleContainer}">
    <TextBlock Text="Processar Conferência"
               Style="{StaticResource PageTitle}"/>
</Border>
```

**Propriedades do PageTitleContainer**:
- Margin: `0,0,0,30` (espaço abaixo)
- Padding: `0,0,0,15` (espaço interno abaixo)
- BorderBrush: `BorderLightColor`
- BorderThickness: `0,0,0,2` (borda inferior)

---

## Espaçamento

### Grid de Espaçamento (múltiplos de 4)

| Tamanho | Pixels | Uso |
|---------|--------|-----|
| **XS** | 4px | Espaçamento mínimo entre elementos relacionados |
| **S** | 8px | Espaçamento padrão entre elementos |
| **M** | 12px | Espaçamento entre seções pequenas |
| **L** | 16px | Espaçamento entre cards e seções |
| **XL** | 20px | Espaçamento interno de cards |
| **XXL** | 24px | Espaçamento entre seções principais |
| **XXXL** | 30px | Espaçamento abaixo de títulos de página |

### Padrões de Margin

```xml
<!-- Entre cards -->
<Border Margin="0,0,0,16"/>

<!-- Entre seções -->
<Border Margin="0,0,0,24"/>

<!-- Abaixo de título -->
<Border Margin="0,0,0,30"/>
```

### Padrões de Padding

```xml
<!-- Dentro de cards -->
<Border Padding="16"/>

<!-- Dentro de cards maiores -->
<Border Padding="20"/>

<!-- Dentro de inputs -->
<TextBox Padding="8,6"/>

<!-- Dentro de botões -->
<Button Padding="16,10"/>
```

---

## Border Radius

### Valores Padrão

| Tamanho | Pixels | Uso | Exemplos |
|---------|--------|-----|----------|
| **Small** | 3-4px | CheckBox, pequenos controles | CheckBox border |
| **Medium** | 6px | Botões, cards menores | Buttons, small cards |
| **Large** | 8px | Cards, containers principais | WhiteCard, BaseCard |
| **XLarge** | 10px | Badges, pills | Badges |
| **XXLarge** | 12px | Loading overlay, modais | LoadingOverlay card |

### Casos Especiais

- **Accordions**: `6px` (consistente com botões)
- **Inputs**: `4px` (TextBox, ComboBox)
- **DataGrid cells**: `0px` (sem arredondamento)
- **Alerts**: `4px` (sutilmente arredondado)

### Como Aplicar

```xml
<!-- Botão -->
<Border CornerRadius="6"/>

<!-- Card -->
<Border CornerRadius="8"/>

<!-- Badge -->
<Border CornerRadius="10"/>

<!-- Input -->
<Border CornerRadius="4"/>
```

---

## Convenções de Nomenclatura

### Cores

- **Padrão**: `[Nome]Color` (ex: `PrimaryColor`, `SuccessColor`)
- **Hover**: `[Nome]HoverColor` (ex: `PrimaryHoverColor`)
- **Text**: `[Nome]TextColor` ou `Text[Nome]Color` (ex: `PrimaryTextColor`, `TextPrimaryColor`)
- **Background**: `[Nome]Background` (ex: `AlertSuccessBackground`)
- **Border**: `[Nome]Border` ou `Border[Nome]` (ex: `AlertSuccessBorder`, `BorderColor`)

### Estilos

- **Base**: `Base[Componente]` (ex: `BaseButton`, `BaseBadge`)
- **Variantes**: `[Variante][Componente]` (ex: `PrimaryButton`, `BadgeSuccess`)
- **Tamanhos**: `[Tamanho][Componente]` (ex: `SmallButton`, `LargeButton`)
- **Estados**: `[Componente][Estado]` (ex: `OutlinePrimaryButton`)

### Organização em Arquivos

Cada arquivo XAML segue esta estrutura:

```xml
<ResourceDictionary>
    <!-- Merge de dependências (Colors, etc) -->
    <ResourceDictionary.MergedDictionaries>
        <ResourceDictionary Source="...Colors.xaml"/>
    </ResourceDictionary.MergedDictionaries>

    <!-- Comentário de seção -->
    <!-- ============================================ -->
    <!-- DESCRIÇÃO DA SEÇÃO                           -->
    <!-- ============================================ -->

    <!-- Base Style -->
    <Style x:Key="Base[Componente]" TargetType="...">
        <!-- Propriedades comuns -->
    </Style>

    <!-- Variantes -->
    <Style x:Key="[Variante][Componente]" BasedOn="{StaticResource Base[Componente]}">
        <!-- Apenas diferenças -->
    </Style>
</ResourceDictionary>
```

---

## Como Usar

### 1. Importar Resources no App.xaml

```xml
<Application.Resources>
    <ResourceDictionary>
        <ResourceDictionary.MergedDictionaries>
            <!-- Theme -->
            <ResourceDictionary Source="Theme/Colors.xaml"/>
            <ResourceDictionary Source="Theme/Typography.xaml"/>
            <ResourceDictionary Source="Theme/Brushes.xaml"/>

            <!-- Controls -->
            <ResourceDictionary Source="Controls/Buttons.xaml"/>
            <ResourceDictionary Source="Controls/Badges.xaml"/>
            <ResourceDictionary Source="Controls/Alerts.xaml"/>
            <ResourceDictionary Source="Controls/Cards.xaml"/>
            <ResourceDictionary Source="Controls/Inputs.xaml"/>
            <ResourceDictionary Source="Controls/Accordions.xaml"/>
            <ResourceDictionary Source="Controls/DataGrid.xaml"/>
        </ResourceDictionary.MergedDictionaries>
    </ResourceDictionary>
</Application.Resources>
```

### 2. Usar Cores

```xml
<!-- Background -->
<Border Background="{StaticResource PrimaryColor}"/>

<!-- Foreground -->
<TextBlock Foreground="{StaticResource TextPrimaryColor}"/>

<!-- BorderBrush -->
<Border BorderBrush="{StaticResource BorderColor}"/>
```

### 3. Usar Estilos

```xml
<!-- Botão -->
<Button Style="{StaticResource PrimaryButton}" Content="Processar"/>

<!-- Badge -->
<Border Style="{StaticResource BadgeSuccess}">
    <TextBlock Text="OK"/>
</Border>

<!-- Alert -->
<Border Style="{StaticResource AlertWarning}">
    <TextBlock Text="Atenção" Style="{StaticResource AlertWarningText}"/>
</Border>

<!-- Tipografia -->
<TextBlock Text="Título" Style="{StaticResource PageTitle}"/>
```

### 4. Criar Novo Componente

```xml
<!-- 1. Defina o base style -->
<Style x:Key="BaseMeuComponente" TargetType="Border">
    <Setter Property="Padding" Value="12"/>
    <Setter Property="CornerRadius" Value="6"/>
    <Setter Property="BorderThickness" Value="1"/>
</Style>

<!-- 2. Crie variantes -->
<Style x:Key="MeuComponentePrimary" BasedOn="{StaticResource BaseMeuComponente}">
    <Setter Property="Background" Value="{StaticResource PrimaryColor}"/>
    <Setter Property="BorderBrush" Value="{StaticResource PrimaryColor}"/>
</Style>

<Style x:Key="MeuComponenteSecondary" BasedOn="{StaticResource BaseMeuComponente}">
    <Setter Property="Background" Value="{StaticResource SecondaryColor}"/>
    <Setter Property="BorderBrush" Value="{StaticResource SecondaryColor}"/>
</Style>
```

---

## Matriz de Componentes x Variantes

| Componente | Primary | Secondary | Success | Danger | Warning | Info | Outline | Small | Medium | Large |
|------------|---------|-----------|---------|--------|---------|------|---------|-------|--------|-------|
| **Button** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Badge** | - | - | ✅ | ✅ | ✅ | ✅ | - | - | - | - |
| **Alert** | ✅ | - | ✅ | ✅ | ✅ | ✅ | - | - | - | - |
| **Card** | ✅ | - | - | - | - | - | - | - | - | - |
| **Accordion** | ✅ | ✅ | ✅ | - | - | - | - | - | - | - |

✅ = Implementado | - = Não aplicável

---

## Checklist de Uso

Ao criar uma nova tela ou componente:

- [ ] Usar cores do `Theme/Colors.xaml` (não hardcode hex colors)
- [ ] Usar estilos de tipografia do `Theme/Typography.xaml`
- [ ] Seguir grid de espaçamento (múltiplos de 4)
- [ ] Aplicar border-radius consistente com o padrão
- [ ] Usar estilos de componentes existentes
- [ ] Nomear estilos seguindo convenção
- [ ] Testar estados (hover, disabled, focus)
- [ ] Validar contraste de cores (acessibilidade)

---

**Versão**: 2.0.0
**Data**: 03/12/2025
**Autor**: Equipe Prosoft - Frontend
**Status**: Atualizado
