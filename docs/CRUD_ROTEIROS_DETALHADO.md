# 📋 CRUD de Roteiros de Inspeção - Especificação Completa para Mobile

## 🎯 Objetivo
Replicar **TODAS** as funcionalidades do CRUD de roteiros de inspeção da versão web no mobile, mantendo a mesma lógica de negócio, validações e fluxo de trabalho.

---

## 📊 Visão Geral

O roteiro de inspeção é uma **sequência ordenada de equipamentos** que o inspetor deve percorrer durante uma inspeção. Ele otimiza o trabalho do inspetor, garantindo que nenhum equipamento seja esquecido e que a inspeção siga uma ordem lógica (por andar, por proximidade, etc).

### Conceitos Importantes:
- **Roteiro**: Coleção de equipamentos em ordem específica
- **Item do Roteiro**: Equipamento + ordem de sequência + localização detalhada
- **Ações do Roteiro**: Instruções/tarefas a serem executadas durante inspeção (ex: "Ligar iluminação de emergência", "Contar tempo de autonomia")
- **Ordem de Sequência**: Posição do equipamento/ação no roteiro (1, 2, 3...)

---

## 📋 Estrutura do CRUD

### Telas Principais:
1. **Lista de Roteiros** - Visualização de todos os roteiros
2. **Criar Roteiro** - Formulário de criação em 3 passos
3. **Editar Roteiro** - Atualização de roteiro existente
4. **Detalhes do Roteiro** - Visualização completa + gerenciar ações

---

## 🔐 Validações e Regras de Negócio

### ✅ Validações Obrigatórias ao Criar/Editar Roteiro:

```typescript
// CAMPOS OBRIGATÓRIOS:
1. Nome do roteiro (string, mínimo 3 caracteres)
2. Divisão (select, obrigatório)
3. Prédio (select, obrigatório - depende da divisão)
4. Pelo menos 1 equipamento adicionado

// VALIDAÇÕES DE NEGÓCIO:
- Não pode adicionar o mesmo equipamento duas vezes
- Equipamentos devem pertencer ao prédio selecionado
- Ordem de sequência deve ser única e sequencial (1, 2, 3...)
- Ao reordenar, recalcular todas as sequências automaticamente
```

### 🔄 Fluxo de Criação (3 Passos):

#### **Passo 1: Dados Básicos**
```typescript
interface DadosBasicos {
  nome: string;              // Ex: "Inspeção Mensal - Prédio Principal"
  descricao?: string;        // Opcional, texto livre
  divisao_id: number;        // Select de divisões da empresa
  predio_id: number;         // Select de prédios da divisão
}
```

**Dependências:**
- Ao selecionar divisão → Carregar prédios daquela divisão
- Ao selecionar prédio → Carregar equipamentos daquele prédio

---

#### **Passo 2: Adicionar Equipamentos**

**Formas de adicionar equipamentos:**

1. **Manual (via lista):**
   - Exibir modal com lista de equipamentos disponíveis
   - Filtros: Tipo, Andar, Busca por texto
   - Remover equipamentos já adicionados da lista
   - Ao clicar, adicionar à lista de itens do roteiro

2. **Por QR Code (Scanner):**
   - Escanear QR Code do equipamento
   - Validar se equipamento pertence ao prédio selecionado
   - Se válido, adicionar automaticamente à lista
   - Se inválido, exibir erro: "Este equipamento não pertence ao prédio selecionado"

**Estrutura de Item do Roteiro:**
```typescript
interface ItemRoteiro {
  equipamento_id: number;              // ID do equipamento
  equipamento: EquipamentoDisponivel;  // Dados completos do equipamento
  ordem_sequencia: number;             // Posição na lista (1, 2, 3...)
  
  // CAMPOS OPCIONAIS (preenchidos automaticamente ou pelo usuário):
  andar?: string;                      // Ex: "Térreo", "1º andar"
  localizacao_detalhada?: string;      // Ex: "Próximo à porta principal"
  observacoes?: string;                // Observações específicas deste item
  
  // CAMPOS PARA MAPA (FUTURO):
  coordenada_x?: number;
  coordenada_y?: number;
}
```

**Funcionalidades da Lista de Itens:**
- ✅ Ver equipamentos adicionados em ordem
- ✅ Reordenar (mover para cima/baixo)
- ✅ Remover equipamento
- ✅ Editar campos opcionais (andar, localização, observações)
- ✅ Badge visual com número da sequência

---

#### **Passo 3: Revisar e Salvar**

**Validação final antes de salvar:**
```typescript
// VERIFICAÇÕES:
1. Nome preenchido?
2. Divisão e prédio selecionados?
3. Pelo menos 1 equipamento adicionado?
4. Todas as sequências são únicas e consecutivas?

// SE TUDO OK:
await criarRoteiroInspecao(dadosRoteiro);
// Navegar para tela de edição para adicionar ações
```

---

## ⚡ Ações do Roteiro (Avançado)

**O que são Ações?**
- Instruções/tarefas a serem executadas **durante** a inspeção
- Podem ser executadas **antes**, **depois** ou **independente** de equipamentos
- Exemplos:
  - "Desligar chave geral de iluminação"
  - "Aguardar 30 segundos e cronometrar autonomia das luminárias"
  - "Religar chave geral ao final"

### Tipos de Ação:

```typescript
type TipoAcao = 
  | 'instrucao'    // Instrução simples (ex: "Leia as instruções na parede")
  | 'deslocamento' // Ir até local (ex: "Desloque-se até o 2º andar")
  | 'preparacao'   // Preparar teste (ex: "Desligue a chave geral")
  | 'finalizacao'  // Finalizar teste (ex: "Religue a chave geral")
  | 'timer';       // Teste com cronômetro (ex: "Aguarde 30 min")
```

### Estrutura de Ação:

```typescript
interface AcaoRoteiro {
  id?: number;
  roteiro_inspecao_id: number;
  
  // BÁSICOS:
  tipo_acao: TipoAcao;
  descricao: string;              // Ex: "Desligar chave geral de iluminação"
  ordem: number;                  // Ordem original da ação
  
  // POSICIONAMENTO:
  posicao: 'antes' | 'depois' | 'independente';
  equipamento_id?: number;        // Se antes/depois de equipamento específico
  
  // COMPORTAMENTOS:
  requer_execucao?: boolean;              // Inspetor deve confirmar execução?
  requer_confirmacao_sucesso?: boolean;   // Perguntar se foi bem sucedida?
  requer_relato_sempre?: boolean;         // Observações obrigatórias?
  requer_fotos_sempre?: boolean;          // Fotos obrigatórias sempre?
  requer_fotos_falha?: boolean;           // Fotos obrigatórias se falhar?
  
  // TIMER:
  duracao_timer_minutos?: number;  // Se tipo_acao = 'timer'
  
  // FOTOS DE REFERÊNCIA:
  fotos_referencia?: string[];     // URLs de fotos que ajudam o inspetor
}
```

### Exemplo Prático - Teste de Iluminação de Emergência:

```typescript
// Ação 1: Preparação (antes de todos os equipamentos)
{
  tipo_acao: 'preparacao',
  descricao: 'Desligue a chave geral de iluminação do prédio',
  ordem: 1,
  posicao: 'independente',
  requer_execucao: true,
  requer_confirmacao_sucesso: true
}

// Equipamentos de iluminação serão inspecionados aqui...

// Ação 2: Timer (depois do primeiro equipamento)
{
  tipo_acao: 'timer',
  descricao: 'Aguarde 30 minutos e observe se as luminárias permanecem acesas',
  ordem: 2,
  posicao: 'depois',
  equipamento_id: 123, // ID da primeira luminária
  duracao_timer_minutos: 30,
  requer_execucao: true
}

// Ação 3: Finalização (após último equipamento)
{
  tipo_acao: 'finalizacao',
  descricao: 'Religue a chave geral de iluminação',
  ordem: 3,
  posicao: 'independente',
  requer_execucao: true,
  requer_confirmacao_sucesso: true
}
```

---

## 📱 Interface Mobile - Detalhamento de Telas

### **1. Lista de Roteiros**

**Layout:**
```
┌─────────────────────────────────┐
│ 🔍 Buscar roteiros...           │
├─────────────────────────────────┤
│ Filtros:                         │
│ [Todos] [Ativos] [Inativos]     │
│ [Prédio: Todos ▼]                │
├─────────────────────────────────┤
│ 📋 Roteiro Mensal - Prédio A    │
│ 🏢 Prédio A                      │
│ 📍 12 equipamentos               │
│ [Ver] [Editar] [Executar]        │
├─────────────────────────────────┤
│ 📋 Roteiro Semanal - Prédio B   │
│ 🏢 Prédio B                      │
│ 📍 5 equipamentos                │
│ [Ver] [Editar] [Executar]        │
└─────────────────────────────────┘
```

**Funcionalidades:**
- Busca por nome/descrição
- Filtro por prédio
- Filtro por status (Ativo/Inativo)
- Botões de ação rápida:
  - **Ver**: Ver detalhes completos
  - **Editar**: Editar roteiro
  - **Executar**: Iniciar inspeção com este roteiro

---

### **2. Criar/Editar Roteiro - Passo a Passo**

**Tela 1: Dados Básicos**
```
┌─────────────────────────────────┐
│ ← Criar Roteiro (1/3)           │
├─────────────────────────────────┤
│ Nome do Roteiro *               │
│ [________________________]       │
│                                  │
│ Descrição                        │
│ [________________________]       │
│ [________________________]       │
│                                  │
│ Divisão *                        │
│ [Selecione ▼]                    │
│                                  │
│ Prédio *                         │
│ [Selecione ▼]                    │
│                                  │
│         [Próximo →]              │
└─────────────────────────────────┘
```

**Tela 2: Adicionar Equipamentos**
```
┌─────────────────────────────────┐
│ ← Criar Roteiro (2/3)           │
├─────────────────────────────────┤
│ Equipamentos (0)                 │
│ [📷 QR Code] [➕ Adicionar]      │
├─────────────────────────────────┤
│ Lista vazia                      │
│ Adicione equipamentos para       │
│ começar o roteiro                │
│                                  │
│         [Próximo →]              │
└─────────────────────────────────┘

// APÓS ADICIONAR EQUIPAMENTOS:
┌─────────────────────────────────┐
│ ← Criar Roteiro (2/3)           │
├─────────────────────────────────┤
│ Equipamentos (3)                 │
│ [📷 QR Code] [➕ Adicionar]      │
├─────────────────────────────────┤
│ #1 🔥 Extintor #1                │
│    📍 Hall de entrada            │
│    🔼 🔽 🗑️                      │
├─────────────────────────────────┤
│ #2 🔥 Extintor #2                │
│    📍 Corredor 1º andar          │
│    🔼 🔽 🗑️                      │
├─────────────────────────────────┤
│ #3 💧 Hidrante #1                │
│    📍 Escada principal           │
│    🔼 🔽 🗑️                      │
└─────────────────────────────────┘
```

**Modal de Seleção de Equipamentos:**
```
┌─────────────────────────────────┐
│ Selecionar Equipamento      ✕   │
├─────────────────────────────────┤
│ Filtros:                         │
│ [Buscar...]                      │
│ [Tipo: Todos ▼] [Andar: Todos ▼]│
├─────────────────────────────────┤
│ ➕ Extintor #1                   │
│    📍 Hall de entrada • Térreo   │
├─────────────────────────────────┤
│ ➕ Extintor #2                   │
│    📍 Corredor • 1º andar        │
├─────────────────────────────────┤
│ ➕ Hidrante #1                   │
│    📍 Escada principal • Térreo  │
└─────────────────────────────────┘
```

**Tela 3: Revisar e Salvar**
```
┌─────────────────────────────────┐
│ ← Criar Roteiro (3/3)           │
├─────────────────────────────────┤
│ ✅ Revisão Final                 │
│                                  │
│ Nome: Roteiro Mensal - Prédio A │
│ Prédio: Prédio A                 │
│ Equipamentos: 12                 │
│                                  │
│ Sequência:                       │
│ 1. Extintor #1                   │
│ 2. Extintor #2                   │
│ 3. Hidrante #1                   │
│ ...                              │
│                                  │
│         [💾 Salvar]              │
└─────────────────────────────────┘
```

---

### **3. Detalhes do Roteiro (com Ações)**

```
┌─────────────────────────────────┐
│ ← Roteiro Mensal - Prédio A     │
├─────────────────────────────────┤
│ [Informações] [Ações] [Sequência]│
├─────────────────────────────────┤
│ 📋 Informações Gerais            │
│ Prédio: Prédio A                 │
│ Equipamentos: 12                 │
│ Ações: 3                         │
│ Criado: 10/10/2024               │
│                                  │
│ [🚀 Iniciar Inspeção]            │
│ [✏️ Editar Roteiro]              │
└─────────────────────────────────┘

// ABA AÇÕES:
┌─────────────────────────────────┐
│ ← Roteiro Mensal - Prédio A     │
├─────────────────────────────────┤
│ [Informações] [Ações] [Sequência]│
├─────────────────────────────────┤
│ ⚡ Ações do Roteiro (3)          │
│ [➕ Nova Ação]                   │
├─────────────────────────────────┤
│ 🔧 PREPARAÇÃO                    │
│ Desligue a chave geral           │
│ ✅ Executada • Antes: Todos      │
│ [Editar] [Excluir]               │
├─────────────────────────────────┤
│ ⏱️ TIMER (30 min)                │
│ Aguarde e observe luminárias     │
│ ⏳ Após: Luminária #1            │
│ [Editar] [Excluir]               │
└─────────────────────────────────┘
```

---

## 🔄 Lógica de Reordenação

**Quando usuário clica em 🔼 (mover para cima):**

```typescript
function moverItem(index: number, direcao: 'up' | 'down') {
  // Validar limites
  if (direcao === 'up' && index === 0) return;
  if (direcao === 'down' && index === itens.length - 1) return;
  
  // Calcular novo índice
  const novoIndex = direcao === 'up' ? index - 1 : index + 1;
  
  // Trocar posições
  const novosItens = [...itens];
  [novosItens[index], novosItens[novoIndex]] = 
    [novosItens[novoIndex], novosItens[index]];
  
  // Recalcular ordem_sequencia
  novosItens.forEach((item, idx) => {
    item.ordem_sequencia = idx + 1;
  });
  
  setItens(novosItens);
}
```

---

## 🗄️ Estrutura de Dados Completa

### Tabelas Supabase:

```sql
-- ROTEIROS
CREATE TABLE roteiros_inspecao (
  id SERIAL PRIMARY KEY,
  nome VARCHAR(255) NOT NULL,
  descricao TEXT,
  predio_id INTEGER REFERENCES predios(id),
  empresa_id INTEGER REFERENCES empresas(id),
  divisao_id INTEGER REFERENCES empresa_divisoes(id),
  ativo BOOLEAN DEFAULT true,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);

-- ITENS DO ROTEIRO
CREATE TABLE roteiro_itens (
  id SERIAL PRIMARY KEY,
  roteiro_inspecao_id INTEGER REFERENCES roteiros_inspecao(id) ON DELETE CASCADE,
  equipamento_id INTEGER REFERENCES equipamentos(id),
  ordem_sequencia INTEGER NOT NULL,
  coordenada_x NUMERIC,
  coordenada_y NUMERIC,
  andar VARCHAR(50),
  localizacao_detalhada TEXT,
  observacoes TEXT,
  created_at TIMESTAMP DEFAULT NOW()
);

-- AÇÕES DO ROTEIRO
CREATE TABLE acoes_roteiro (
  id SERIAL PRIMARY KEY,
  roteiro_inspecao_id INTEGER REFERENCES roteiros_inspecao(id) ON DELETE CASCADE,
  tipo_acao VARCHAR(50) NOT NULL, -- 'instrucao', 'deslocamento', 'preparacao', 'finalizacao', 'timer'
  descricao TEXT NOT NULL,
  ordem INTEGER NOT NULL,
  posicao VARCHAR(20), -- 'antes', 'depois', 'independente'
  equipamento_id INTEGER REFERENCES equipamentos(id),
  requer_execucao BOOLEAN DEFAULT true,
  requer_confirmacao_sucesso BOOLEAN DEFAULT false,
  requer_relato_sempre BOOLEAN DEFAULT false,
  requer_fotos_sempre BOOLEAN DEFAULT false,
  requer_fotos_falha BOOLEAN DEFAULT false,
  duracao_timer_minutos INTEGER,
  fotos_referencia TEXT[], -- Array de URLs
  created_at TIMESTAMP DEFAULT NOW()
);
```

### TypeScript Types:

```typescript
// Equipamento disponível para adicionar ao roteiro
interface EquipamentoDisponivel {
  id: number;
  tipo_equipamento: string;
  numero_sequencial: number;
  localizacao: string;
  andar?: string;
  qrcode?: string;
}

// Dados para criar roteiro
interface CriarRoteiroData {
  nome: string;
  descricao?: string;
  predio_id: number;
  empresa_id: number;
  divisao_id: number;
  equipamentos_selecionados: Array<{
    equipamento_id: number;
    ordem_sequencia: number;
    coordenada_x?: number;
    coordenada_y?: number;
    andar?: string;
    localizacao_detalhada?: string;
    observacoes?: string;
  }>;
}

// Roteiro completo
interface RoteiroInspecao {
  id: number;
  nome: string;
  descricao?: string;
  predio_id: number;
  predio_nome: string;
  empresa_id: number;
  divisao_id: number;
  ativo: boolean;
  total_equipamentos: number;
  total_acoes: number;
  created_at: string;
  updated_at: string;
}

// Item do roteiro
interface RoteiroItem {
  id: number;
  roteiro_inspecao_id: number;
  equipamento_id: number;
  equipamento: EquipamentoDisponivel;
  ordem_sequencia: number;
  andar?: string;
  localizacao_detalhada?: string;
  observacoes?: string;
}

// Ação do roteiro
interface AcaoRoteiro {
  id?: number;
  roteiro_inspecao_id: number;
  tipo_acao: 'instrucao' | 'deslocamento' | 'preparacao' | 'finalizacao' | 'timer';
  descricao: string;
  ordem: number;
  posicao: 'antes' | 'depois' | 'independente';
  equipamento_id?: number;
  requer_execucao?: boolean;
  requer_confirmacao_sucesso?: boolean;
  requer_relato_sempre?: boolean;
  requer_fotos_sempre?: boolean;
  requer_fotos_falha?: boolean;
  duracao_timer_minutos?: number;
  fotos_referencia?: string[];
}
```

---

## 🔌 Serviços (API Calls)

```typescript
// ✅ Buscar roteiros da empresa
async function buscarRoteiros(empresaId: number, predioId?: number): Promise<RoteiroInspecao[]>

// ✅ Buscar equipamentos disponíveis de um prédio
async function buscarEquipamentosDisponiveis(predioId: number): Promise<EquipamentoDisponivel[]>

// ✅ Buscar equipamento por QR Code
async function buscarEquipamentoPorQRCode(qrcode: string): Promise<EquipamentoDisponivel | null>

// ✅ Criar roteiro completo
async function criarRoteiroInspecao(dados: CriarRoteiroData): Promise<number> // Retorna ID

// ✅ Atualizar roteiro
async function atualizarRoteiro(roteiroId: number, dados: Partial<CriarRoteiroData>): Promise<void>

// ✅ Buscar detalhes completos do roteiro (com itens e ações)
async function buscarRoteiroCompleto(roteiroId: number): Promise<RoteiroDetalhado>

// ✅ Excluir roteiro
async function excluirRoteiro(roteiroId: number): Promise<void>

// ✅ Criar ação do roteiro
async function criarAcaoRoteiro(acao: AcaoRoteiro): Promise<number>

// ✅ Atualizar ação do roteiro
async function atualizarAcaoRoteiro(acaoId: number, dados: Partial<AcaoRoteiro>): Promise<void>

// ✅ Excluir ação do roteiro
async function excluirAcaoRoteiro(acaoId: number): Promise<void>
```

---

## ⚠️ Validações de Erro

```typescript
// ERROS COMUNS A TRATAR:

// 1. Equipamento já adicionado
if (itensRoteiro.find(item => item.equipamento_id === equipamento.id)) {
  throw new Error('Este equipamento já foi adicionado ao roteiro.');
}

// 2. QR Code não encontrado
const equipamento = await buscarEquipamentoPorQRCode(qrcode);
if (!equipamento) {
  throw new Error('Equipamento não encontrado para este QR Code.');
}

// 3. Equipamento não pertence ao prédio
const pertenceAoPredio = equipamentosDisponiveis.find(eq => eq.id === equipamento.id);
if (!pertenceAoPredio) {
  throw new Error('Este equipamento não pertence ao prédio selecionado.');
}

// 4. Nenhum equipamento adicionado
if (itensRoteiro.length === 0) {
  throw new Error('Adicione pelo menos um equipamento ao roteiro.');
}

// 5. Roteiro sem inspeções vinculadas antes de excluir
const { data: inspecoes } = await supabase
  .from('inspecoes')
  .select('id')
  .eq('roteiro_inspecao_id', roteiroId)
  .limit(1);

if (inspecoes && inspecoes.length > 0) {
  throw new Error('Não é possível excluir roteiros com inspeções vinculadas.');
}
```

---

## 📲 Funcionalidades Mobile Específicas

### 1. **Scanner QR Code**
- Abrir câmera nativa
- Ler QR Code do equipamento
- Validar e adicionar automaticamente

### 2. **Drag & Drop (Reordenar)**
- Segurar e arrastar itens
- Reordenar visualmente
- Recalcular sequências automaticamente

### 3. **Busca e Filtros**
- Busca em tempo real (nome, descrição)
- Filtro por prédio
- Filtro por status (Ativo/Inativo)

### 4. **Offline Support**
- Cache local de roteiros atribuídos
- Criar/editar roteiro offline
- Sincronizar ao ficar online

---

## 🎨 Componentes Reutilizáveis Necessários

```typescript
// 1. ItemRoteiroCard - Card de equipamento no roteiro
<ItemRoteiroCard
  item={item}
  index={index}
  canMoveUp={index > 0}
  canMoveDown={index < total - 1}
  onMoveUp={() => moverItem(index, 'up')}
  onMoveDown={() => moverItem(index, 'down')}
  onRemove={() => removerItem(item.id)}
  onEditField={(field, value) => atualizarItem(item.id, field, value)}
/>

// 2. EquipamentoSelectorModal - Modal de seleção
<EquipamentoSelectorModal
  isOpen={showModal}
  equipamentos={equipamentosDisponiveis}
  equipamentosJaAdicionados={itensRoteiro.map(i => i.equipamento_id)}
  onSelect={(equipamento) => adicionarEquipamento(equipamento)}
  onClose={() => setShowModal(false)}
/>

// 3. QRCodeScanner - Scanner de QR Code
<QRCodeScanner
  isOpen={showScanner}
  onScan={(qrcode) => handleQRScan(qrcode)}
  onClose={() => setShowScanner(false)}
  title="Adicionar por QR Code"
/>

// 4. AcaoRoteiroCard - Card de ação
<AcaoRoteiroCard
  acao={acao}
  onEdit={() => editarAcao(acao.id)}
  onDelete={() => excluirAcao(acao.id)}
/>

// 5. RoteiroListItem - Item da lista de roteiros
<RoteiroListItem
  roteiro={roteiro}
  onView={() => navigate(`/roteiros/${roteiro.id}`)}
  onEdit={() => navigate(`/roteiros/${roteiro.id}/editar`)}
  onExecute={() => navigate(`/inspecoes/criar?roteiro_id=${roteiro.id}`)}
/>
```

---

## 🔥 Fluxo Completo de Uso

```
1. Usuário clica em "Criar Roteiro"
   ↓
2. Preenche dados básicos (nome, divisão, prédio)
   ↓
3. Adiciona equipamentos:
   - Via lista (com filtros)
   - Via QR Code
   ↓
4. Reordena equipamentos (drag & drop)
   ↓
5. Adiciona observações opcionais
   ↓
6. Revisa e salva
   ↓
7. (Opcional) Adiciona ações ao roteiro
   ↓
8. Roteiro pronto para usar em inspeções!
```

---

## 🎯 Casos de Uso Importantes

### Caso 1: Criar Roteiro Simples (sem ações)
- 3 passos básicos
- Apenas equipamentos em ordem
- Pronto para inspeção

### Caso 2: Criar Roteiro Avançado (com ações e timer)
- 3 passos básicos
- Adicionar ações de preparação
- Adicionar timer para testes
- Adicionar ações de finalização

### Caso 3: Editar Roteiro Existente
- Adicionar/remover equipamentos
- Reordenar sequência
- Atualizar observações

### Caso 4: Duplicar Roteiro
- Copiar roteiro existente
- Modificar nome e equipamentos
- Salvar como novo roteiro

---

## 📊 Resumo de Funcionalidades

| Funcionalidade | Obrigatório | Offline | Scanner QR |
|----------------|-------------|---------|------------|
| Listar roteiros | ✅ | ✅ | - |
| Criar roteiro | ✅ | ✅ | ✅ |
| Editar roteiro | ✅ | ✅ | ✅ |
| Excluir roteiro | ✅ | ✅ | - |
| Adicionar equipamentos | ✅ | ✅ | ✅ |
| Reordenar equipamentos | ✅ | ✅ | - |
| Adicionar ações | 🔶 Fase 2 | ✅ | - |
| Fotos de referência | 🔶 Fase 2 | ✅ | - |
| Mapa de equipamentos | ❌ Futuro | - | - |

**Legenda:**
- ✅ Implementar na Fase 1
- 🔶 Implementar na Fase 2
- ❌ Não implementar agora (futuro)

---

## 🚨 IMPORTANTE - Diferenças Web vs Mobile

1. **Web tem Drag & Drop visual** → Mobile terá botões 🔼 🔽
2. **Web tem tabs (Informações/Ações/Sequência)** → Mobile terá telas separadas ou accordion
3. **Web tem modal grande** → Mobile terá full-screen modal ou nova tela
4. **Web tem filtros inline** → Mobile terá filtros em drawer ou modal

---

## ✅ Checklist de Implementação

- [ ] Tela de lista de roteiros
- [ ] Tela de criação (3 passos)
- [ ] Modal/tela de seleção de equipamentos
- [ ] Filtros (tipo, andar, busca)
- [ ] Scanner QR Code integrado
- [ ] Reordenação de equipamentos (🔼🔽)
- [ ] Validação de campos obrigatórios
- [ ] Salvar roteiro (API call)
- [ ] Tela de detalhes do roteiro
- [ ] Edição de roteiro existente
- [ ] Exclusão de roteiro
- [ ] Cache offline
- [ ] Sincronização automática
- [ ] Tratamento de erros
- [ ] Loading states
- [ ] Feedback visual (toasts/alerts)

---

**📝 Nota:** As ações do roteiro (preparação, timer, finalização) são avançadas e podem ser implementadas em uma segunda fase. O essencial para a Fase 1 é a **criação, edição e listagem de roteiros com equipamentos em sequência**.

