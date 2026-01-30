# Mapa Interativo - Retratos da Leitura no Brasil 2024

## 📋 Visão Geral

Aplicação web interativa desenvolvida para visualizar dados da pesquisa "Retratos da Leitura no Brasil 2024" (6ª edição), permitindo análise exploratória de métricas sociais de leitura através de um mapa interativo do Brasil com visualizações coordenadas (brushing & linking).

**Fonte dos Dados:** Instituto Pró-Livro (IPL) - 6ª edição Retratos da Leitura no Brasil (2024)  
**Metodologia:** CERLALC-UNESCO  
**Amostra:** 5.504 entrevistados em 208 municípios

## 🛠️ Tecnologias Utilizadas

### Frontend
- **HTML5**: Estrutura semântica da aplicação
- **CSS3**: Estilização moderna com Grid Layout, Flexbox e animações
- **JavaScript (ES6+)**: Lógica da aplicação e manipulação do DOM
- **D3.js v7**: Biblioteca principal para visualizações de dados
  - `d3.geoMercator()`: Projeção geográfica para o mapa
  - `d3.geoPath()`: Renderização de formas geográficas
  - `d3.scaleSequential()`: Escalas de cores sequenciais
  - `d3.scaleLinear()`: Escalas lineares para scatterplots
  - `d3.axisBottom()` / `d3.axisLeft()`: Eixos dos gráficos
  - `d3.select()` / `d3.selectAll()`: Seleção e manipulação de elementos SVG

### Dados
- **GeoJSON**: Formato para dados geográficos dos estados brasileiros
- **CSV**: Formato para dados estatísticos da pesquisa
- **JSON**: Estrutura de dados do estado da aplicação

### Metodologia
- **CERLALC-UNESCO**: Padrão internacional de medição de leitura
- **Brushing & Linking**: Técnica de visualização coordenada onde seleção em uma visualização atualiza todas as outras

## 📁 Estrutura do Projeto

```
test-repo/
├── codigo/                          # Código HTML/JavaScript
│   └── mapa-interativo-leitura.html # Aplicação principal
│
├── estilos/                         # Arquivos CSS
│   └── mapa-interativo.css          # Estilos da aplicação
│
└── dados/                           # Dados da pesquisa
    ├── geojson/                     # Dados geográficos
    │   └── brasil-estados-uf.json   # GeoJSON dos 27 estados
    │
    └── csv/                         # Dados estatísticos
        ├── dados_sociais_por_estado.csv      # CSV principal
        ├── leitura_digital_vs_impressa.csv   # Preferência digital vs físico
        └── idh_por_estado.csv                # IDH por estado
```

## 🔄 Fluxo de Trabalho

### 1. Inicialização da Aplicação

```
Carregamento da Página HTML
    ↓
Carregamento do CSS (estilos/mapa-interativo.css)
    ↓
Carregamento do D3.js (CDN)
    ↓
Promise.all([
    d3.json('brasil-estados-uf.json'),           // Dados geográficos
    d3.csv('dados_sociais_por_estado.csv'),      // Dados estatísticos
    d3.csv('leitura_digital_vs_impressa.csv'),   // Preferências
    d3.csv('idh_por_estado.csv')                // IDH
])
    ↓
Validação dos Dados
    ↓
Join dos Dados (UF ↔ code)
    ↓
Inicialização do Estado Global (appState)
    ↓
Criação da Escala de Cores
    ↓
Inicialização das Visualizações
```

### 2. Estado Global (appState)

```javascript
{
    selectedStates: Set,           // Estados selecionados pelo usuário
    data: Array,                   // Dados do CSV processados e enriquecidos
    geoData: Object,               // Dados do GeoJSON
    colorScale: Function,          // Escala de cores para o mapa
    digitalVsFisicoData: Map       // Dados de preferência por região
}
```

### 3. Visualizações Implementadas

#### Mapa Interativo
- **Tecnologia**: D3.js com projeção geoMercator
- **Funcionalidade**: Choropleth map mostrando percentual de leitores por estado
- **Interatividade**: Clique para selecionar/desselecionar estados
- **Cores**: Escala sequencial azul baseada no percentual de leitores

#### Gráfico de Dispersão: IDH vs Percentual de Leitores
- **Eixo X**: IDH (Índice de Desenvolvimento Humano)
- **Eixo Y**: Percentual de Leitores (%)
- **Funcionalidade**: Mostra relação entre desenvolvimento humano e hábitos de leitura
- **Interatividade**: Clique nos pontos para selecionar estados

#### Gráfico de Dispersão: Média de Livros vs Percentual de Leitores
- **Eixo X**: Percentual de Leitores (%)
- **Eixo Y**: Média de Livros Lidos
- **Funcionalidade**: Mostra relação entre percentual de leitores e quantidade de livros lidos
- **Interatividade**: Clique nos pontos para selecionar estados

#### Gráfico de Barras: Leitura Digital vs Física
- **Eixo X**: Estados (aparecem conforme seleção)
- **Eixo Y**: Percentual (%)
- **Funcionalidade**: Comparação entre preferência por livros digitais e físicos
- **Interatividade**: Estados aparecem dinamicamente conforme seleção no mapa

#### Tabela de Dados
- **Funcionalidade**: Exibe todos os dados por estado
- **Interatividade**: Clique nas linhas para selecionar estados
- **Filtragem**: Mostra apenas estados selecionados quando há seleção

### 4. Fluxo de Interação (Brushing & Linking)

```
Usuário clica em estado (mapa/gráfico/tabela)
    ↓
toggleState(uf) - Adiciona/remove do Set
    ↓
updateAllVisualizations() - Atualiza todas as visualizações
    ↓
    ├─ updateMap() - Destaca estados selecionados
    ├─ updateBarChart() - Filtra pontos (IDH vs Leitores)
    ├─ updateScatterPlot() - Filtra pontos (Livros vs Leitores)
    ├─ updateSocialChart() - Atualiza barras (Digital vs Físico)
    ├─ updateTable() - Filtra linhas
    └─ updateSelectedStatesList() - Atualiza lista de selecionados
```

### 5. Join de Dados

**GeoJSON ↔ CSV:**
- Chave de join: `UF` (CSV) ↔ `code` (GeoJSON properties)
- Códigos IBGE: 11-53 (27 estados + DF)

**Enriquecimento de Dados:**
- Dados de preferência digital/físico são agregados por região
- IDH é agregado por estado
- Todos os dados são unidos antes da inicialização das visualizações

## 🚀 Como Executar

### Requisitos
- Servidor HTTP local (não funciona com `file://` devido a CORS)

### Passos

1. **Navegar para o diretório do projeto**
```bash
cd /Users/lucasmariano/repos/test-repo
```

2. **Iniciar servidor HTTP**
```bash
# Python 3
python3 -m http.server 8000

# Ou Node.js
npx http-server -p 8000

# Ou PHP
php -S localhost:8000
```

3. **Acessar a aplicação**
```
http://localhost:8000/codigo/mapa-interativo-leitura.html
```

## 📊 Dados Utilizados

### Principais Métricas
- **Percentual_Leitores**: % da população que é leitora
- **Media_Livros_Lidos**: Média de livros lidos nos últimos 3 meses
- **Percentual_Leitura_Digital**: % que prefere leitura digital
- **Percentual_Compra_Livros**: % que compra livros
- **Percentual_Biblioteca_Casa**: % que tem biblioteca em casa
- **Percentual_Frequenta_Biblioteca**: % que frequenta bibliotecas públicas
- **IDH**: Índice de Desenvolvimento Humano por estado

### Fontes de Dados
- **dados_sociais_por_estado.csv**: Métricas principais por estado
- **leitura_digital_vs_impressa.csv**: Preferências por região
- **idh_por_estado.csv**: IDH por estado (dados do PNUD)

## 🎯 Funcionalidades Principais

### Seleção Múltipla
- Clique em qualquer visualização para selecionar estados
- Seleção acumulativa (múltiplos estados)
- Botão "Limpar Seleção" para remover todos os filtros

### Filtragem Coordenada (Brushing & Linking)
- Todas as visualizações respondem à seleção
- Estados não selecionados ficam com opacidade reduzida ou ocultos
- Feedback visual consistente em todas as visualizações

### Tooltips Informativos
- Informações detalhadas ao passar o mouse
- Posicionamento dinâmico
- Formatação clara dos dados

## 🔧 Detalhes Técnicos

### Projeção Geográfica
```javascript
const projection = d3.geoMercator()
    .fitSize([width, height], geoData);
```
- Usa `fitSize()` para ajustar automaticamente ao container
- Projeção Mercator padrão para mapas do Brasil

### Escalas de Cores
```javascript
appState.colorScale = d3.scaleSequential(d3.interpolateBlues)
    .domain([min, max]);
```
- Escala sequencial azul para percentual de leitores
- Domínio calculado dinamicamente dos dados

### Data Binding (D3.js)
- Padrão Enter/Update/Exit para atualizações eficientes
- Transições suaves (300ms) para mudanças de estado
- Uso de `Set` para seleções (O(1) lookup)

## 📝 Notas Importantes

### CORS e Servidor HTTP
A aplicação **NÃO** funciona abrindo o arquivo diretamente (`file://`). É necessário um servidor HTTP devido a:
- Política CORS dos navegadores
- Requisições HTTP necessárias para carregar JSON/CSV

### Compatibilidade
- Navegadores modernos (Chrome, Firefox, Safari, Edge)
- Requer JavaScript habilitado
- SVG suportado nativamente

### Performance
- Uso de `Set` para seleções (O(1) lookup)
- Transições suaves com D3 (300ms)
- Renderização eficiente com data binding
- Filtragem otimizada de dados

## 🎓 Conceitos Aplicados

1. **Data Binding**: D3.js vincula dados a elementos DOM
2. **Enter/Update/Exit Pattern**: Padrão D3 para atualizações
3. **Geographic Projections**: Transformação de coordenadas geográficas
4. **Scales**: Normalização de dados para visualização
5. **Brushing & Linking**: Visualizações coordenadas
6. **State Management**: Estado global da aplicação
7. **Event Handling**: Interações do usuário

## 📚 Referências

- **D3.js Documentation**: https://d3js.org/
- **GeoJSON Specification**: https://geojson.org/
- **Pesquisa Original**: https://www.prolivro.org.br/
- **Metodologia CERLALC-UNESCO**: Padrão internacional de medição

---

**Desenvolvido para**: Visualização interativa de dados da pesquisa "Retratos da Leitura no Brasil 2024"  
**Tecnologias**: HTML5, CSS3, JavaScript ES6+, D3.js v7  
**Formato**: Aplicação web standalone (single-page application)
