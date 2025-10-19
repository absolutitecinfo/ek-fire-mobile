# 🔍 Sistema de Inspeções - Especificação Completa para Mobile

## 🎯 Objetivo
Replicar **TODAS** as funcionalidades do sistema de inspeções da versão web no mobile, incluindo execução offline, captura de evidências, QR Code, timer de testes e geração de não conformidades.

---

## 📊 Visão Geral do Sistema de Inspeções

### O que é uma Inspeção?
Uma inspeção é o **processo de verificação periódica** de equipamentos de segurança contra incêndio, seguindo um roteiro pré-definido e respondendo perguntas específicas para cada tipo de equipamento.

### Fluxo Completo:
```
1. Iniciar Inspeção
   ↓
2. Executar Ações e Equipamentos (sequencialmente)
   ↓
3. Responder Perguntas (conforme/não conforme)
   ↓
4. Capturar Evidências Fotográficas
   ↓
5. Registrar Não Conformidades (se houver)
   ↓
6. Finalizar Inspeção
   ↓
7. Gerar Relatório PDF
```

---

## 📋 Estrutura do Sistema

### Telas Principais:
1. **Lista de Inspeções** - Histórico e inspeções em andamento
2. **Iniciar Inspeção** - Configuração inicial (roteiro, periodicidade)
3. **Executar Inspeção** - Tela principal de execução (ações + equipamentos)
4. **Relatório de Inspeção** - Visualização de resultados

---

## 🔐 Regras de Negócio e Validações

### ✅ Ao Iniciar Inspeção:

```typescript
// DADOS OBRIGATÓRIOS:
interface IniciarInspecaoData {
  roteiro_inspecao_id: number;        // Roteiro a ser executado
  periodicidade: Periodicidade;        // Mensal, Bimestral, etc.
  observacoes_iniciais?: string;       // Opcional
  empresa_id: number;
  usuario_id: string;                  // Inspetor
}

type Periodicidade = 
  | 'mensal' 
  | 'bimestral' 
  | 'trimestral' 
  | 'semestral' 
  | 'anual';

// VALIDAÇÕES:
- Roteiro deve existir e estar ativo
- Roteiro deve ter pelo menos 1 equipamento
- Periodicidade obrigatória
- Não pode haver outra inspeção EM ANDAMENTO no mesmo roteiro
```

### ✅ Durante a Execução:

```typescript
// ORDEM DE EXECUÇÃO:
// Os itens são apresentados em ordem baseada em:
// 1. Ordem do equipamento (roteiro_itens.ordem_sequencia)
// 2. Posição das ações (antes/depois/independente)

// ESTRUTURA INTERCALADA:
[
  Ação (preparação - independente),
  Equipamento #1,
  Ação (timer - depois do equipamento #1),
  Equipamento #2,
  Equipamento #3,
  Ação (finalização - independente)
]

// VALIDAÇÕES POR ITEM:
- ✅ Equipamento: Todas as perguntas devem ser respondidas
- ✅ Ação: Deve confirmar execução (se requer_execucao = true)
- ✅ Não Conforme: Observações obrigatórias
- ✅ Não Conforme + requer_evidencia_foto: Pelo menos 1 foto obrigatória
```

---

## 🎬 Fluxo Detalhado: Iniciar Inspeção

### Tela: Iniciar Inspeção

```
┌─────────────────────────────────┐
│ ← Iniciar Nova Inspeção         │
├─────────────────────────────────┤
│ Selecionar Roteiro *             │
│ [Roteiro Mensal - Prédio A ▼]   │
│                                  │
│ Prédio: Prédio A                 │
│ Equipamentos: 12                 │
│ Ações: 3                         │
├─────────────────────────────────┤
│ Periodicidade *                  │
│ ○ Mensal                         │
│ ○ Bimestral                      │
│ ○ Trimestral                     │
│ ● Semestral (selecionado)        │
│ ○ Anual                          │
├─────────────────────────────────┤
│ Observações Iniciais             │
│ [________________________]       │
│ [________________________]       │
│                                  │
│         [🚀 Iniciar]             │
└─────────────────────────────────┘
```

**O que acontece ao clicar em "Iniciar":**
```typescript
// 1. Criar registro de inspeção
const inspecao = await criarInspecao({
  roteiro_inspecao_id,
  periodicidade,
  observacoes_iniciais,
  empresa_id,
  usuario_id,
  status: 'em_andamento',
  data_inicio: new Date()
});

// 2. Buscar equipamentos e perguntas do roteiro
const equipamentos = await buscarEquipamentosRoteiro(roteiro_id);
const acoes = await buscarAcoesRoteiro(roteiro_id);

// 3. Montar ordem de execução (ações + equipamentos)
const itensExecucao = montarOrdemExecucao(equipamentos, acoes);

// 4. Navegar para tela de execução
navigate(`/inspecoes/${inspecao.id}/executar`);
```

---

## ⚡ Fluxo Detalhado: Executar Inspeção

### Conceitos Importantes:

1. **Índice Atual**: Posição do inspetor na sequência (0, 1, 2...)
2. **Item Atual**: Ação ou Equipamento sendo inspecionado
3. **Progresso**: % de conclusão visual (barra de progresso)
4. **Estado Local**: Respostas salvas localmente antes de enviar ao servidor

---

### Layout Principal - Header Fixo:

```
┌─────────────────────────────────┐
│ ← Voltar       [5 / 15] 📊      │
│                                  │
│ Prédio A • Semestral             │
│ [████████░░░░░░░░] 33%          │
└─────────────────────────────────┘
```

**Componentes:**
- Botão voltar (com confirmação se houver respostas não salvas)
- Badge de progresso (item atual / total)
- Nome do prédio + periodicidade
- Barra de progresso visual

---

### Mensagem de Boas-Vindas (Apenas no início):

```
┌─────────────────────────────────┐
│ 👋 Olá, João!                    │
│                                  │
│ A inspeção no prédio Prédio A   │
│ dura, em média, 15:30 min.       │
│ Bom trabalho! 🔥                 │
└─────────────────────────────────┘
```

**Lógica:**
```typescript
// Calcular tempo médio de inspeções anteriores neste prédio
const inspecoesAnteriores = await buscarInspecoesAnteriores(predio_id);
const tempoMedio = calcularTempoMedio(inspecoesAnteriores);

// Se primeira inspeção:
"Olá, João! Esta é a primeira inspeção a ser realizada 
nesta edificação (Prédio A). Boa sorte! 🔥"
```

---

### Renderização: AÇÃO

```
┌─────────────────────────────────┐
│ 📋 Execute a ação abaixo         │
├─────────────────────────────────┤
│ 🔧 PREPARAÇÃO                    │
│                                  │
│ Desligue a chave geral de        │
│ iluminação do prédio             │
│                                  │
│ 📷 Fotos de Referência:          │
│ [img] [img] [img]                │
├─────────────────────────────────┤
│ Confirmação de Execução          │
│ [✅ Executei] [❌ Não Executei]  │
│                                  │
│ A ação foi bem sucedida?         │
│ [✅ Sim] [❌ Não]                │
│                                  │
│ Observações/Relato *             │
│ [________________________]       │
│                                  │
│ 📷 Fotos de Evidência            │
│ [+ Adicionar fotos]              │
│ [img] [img]                      │
│                                  │
│         [Próximo →]              │
└─────────────────────────────────┘
```

**Tipos de Ação e Comportamentos:**

| Tipo | Ícone | Descrição | Comportamento |
|------|-------|-----------|---------------|
| `instrucao` | 📋 | Instrução simples | Confirmar leitura |
| `deslocamento` | 📍 | Ir até local | Confirmar chegada |
| `preparacao` | 🔧 | Preparar teste | Confirmar + sucesso |
| `finalizacao` | ✅ | Finalizar teste | Confirmar + sucesso |
| `timer` | ⏱️ | Teste com cronômetro | Timer visual |

**Ação com Timer:**
```
┌─────────────────────────────────┐
│ ⏱️ TIMER (30 minutos)            │
│                                  │
│ Aguarde 30 minutos e observe se │
│ as luminárias permanecem acesas  │
│                                  │
│      ┌─────────────┐             │
│      │   00:00     │             │
│      └─────────────┘             │
│                                  │
│      [▶️ Iniciar]                │
│                                  │
│ Duração esperada: 30 minuto(s)   │
└─────────────────────────────────┘
```

**Lógica do Timer:**
```typescript
const [timerAtivo, setTimerAtivo] = useState(false);
const [tempoDecorrido, setTempoDecorrido] = useState(0);
const intervalRef = useRef<NodeJS.Timeout | null>(null);

const iniciarTimer = () => {
  setTimerAtivo(true);
  setTempoDecorrido(0);
  intervalRef.current = setInterval(() => {
    setTempoDecorrido(prev => prev + 1);
  }, 1000);
};

const pausarTimer = () => {
  setTimerAtivo(false);
  if (intervalRef.current) {
    clearInterval(intervalRef.current);
    intervalRef.current = null;
  }
};

const formatarTempo = (segundos: number): string => {
  const mins = Math.floor(segundos / 60);
  const secs = segundos % 60;
  return `${mins.toString().padStart(2, '0')}:${secs.toString().padStart(2, '0')}`;
};
```

**Validação antes de avançar (Ação):**
```typescript
// OBRIGATÓRIO se requer_execucao = true:
- Confirmou execução? (Executei / Não Executei)

// OBRIGATÓRIO se requer_confirmacao_sucesso = true E executada = true:
- Foi bem sucedida? (Sim / Não)

// OBRIGATÓRIO se requer_relato_sempre = true E executada = true:
- Observações preenchidas?

// OBRIGATÓRIO se requer_fotos_sempre = true OU (requer_fotos_falha = true E bem_sucedida = false):
- Pelo menos 1 foto anexada?

// SE TUDO OK:
await registrarExecucaoAcao({
  inspecao_id,
  acao_roteiro_id,
  executada: true/false,
  bem_sucedida: true/false/undefined,
  observacoes,
  fotos_execucao: [File, File, ...]
});
```

---

### Renderização: EQUIPAMENTO

```
┌─────────────────────────────────┐
│ 🔥 Extintor #1                   │
│ 📍 Hall de entrada               │
│ 3 pergunta(s)                    │
├─────────────────────────────────┤
│ 🔍 Verificação de Equipamento    │
│                                  │
│ Escaneie o QR Code do equipamento│
│ para confirmar que está          │
│ inspecionando o equipamento      │
│ correto                          │
│                                  │
│      [📷 Escanear QR Code]       │
│                                  │
│      ─────── Ou ───────          │
│                                  │
│ Não consegue escanear?           │
│ Justifique o motivo:             │
│ [________________________]       │
│ (Mínimo 10 caracteres)           │
│                                  │
│ [Prosseguir sem QR Code]         │
│                                  │
│ ⚠️ Importante: A verificação por │
│ QR Code garante que você está    │
│ inspecionando o equipamento      │
│ correto.                         │
└─────────────────────────────────┘
```

**Após QR Code Verificado:**
```
┌─────────────────────────────────┐
│ ✅ QR Code verificado!           │
│ Equipamento confirmado.          │
└─────────────────────────────────┘
```

**Perguntas do Equipamento:**
```
┌─────────────────────────────────┐
│ 1. O extintor está sinalizado?   │
│ 📋 NBR 12693:2013                │
├─────────────────────────────────┤
│ [✅ Conforme] [❌ Não Conforme]  │
│                                  │
│ Observações                      │
│ [________________________]       │
│                                  │
│ 📷 Fotos de Evidência            │
│ [+ Adicionar fotos]              │
└─────────────────────────────────┘

┌─────────────────────────────────┐
│ 2. O lacre está intacto?         │
│ 📋 NBR 12693:2013                │
├─────────────────────────────────┤
│ [✅ Conforme] [❌ Não Conforme]  │
│                                  │
│ Observações (obrigatório)        │
│ [Lacre rompido, precisa troca]   │
│                                  │
│ 📷 Fotos de Evidência (obrigatória)│
│ [+ Adicionar fotos]              │
│ [img] [img]                      │
│                                  │
│ ⚠️ NÃO CONFORMIDADE DETECTADA    │
│                                  │
│ Nível de Manutenção: Corretiva   │
│ Responsável: Terceirizado        │
└─────────────────────────────────┘
```

**Lógica de Perguntas:**
```typescript
interface PerguntaParaInspecao {
  id: number;
  pergunta: string;
  norma_referencia?: string;
  requer_evidencia_foto: boolean;  // Se true, foto obrigatória quando não conforme
  nivel_manutencao: string;        // 'preventiva', 'corretiva', 'preditiva'
  responsavel_manutencao: string;  // 'interno', 'terceirizado', 'fabricante'
}

// Resposta do inspetor:
interface RespostaPergunta {
  pergunta_id: number;
  conforme: boolean;              // true = OK, false = NÃO CONFORME
  observacoes?: string;           // Obrigatório se não conforme
  fotos_evidencia?: File[];       // Múltiplas fotos (obrigatória se não conforme + requer_evidencia_foto)
}

// Estado local:
const [respostas, setRespostas] = useState<Record<number, RespostaPergunta>>({});
```

**Validação antes de avançar (Equipamento):**
```typescript
// TODAS AS PERGUNTAS devem ter resposta
for (const pergunta of equipamento.perguntas) {
  const resposta = respostas[pergunta.id];
  
  if (!resposta) {
    throw new Error(`Responda a pergunta: ${pergunta.pergunta}`);
  }
  
  // Se não conforme:
  if (!resposta.conforme) {
    // Observações obrigatórias
    if (!resposta.observacoes || resposta.observacoes.trim() === '') {
      throw new Error('Observações obrigatórias para não conformidade');
    }
    
    // Foto obrigatória se requer_evidencia_foto
    if (pergunta.requer_evidencia_foto && 
        (!resposta.fotos_evidencia || resposta.fotos_evidencia.length === 0)) {
      throw new Error('Foto de evidência obrigatória para esta não conformidade');
    }
  }
}

// SE TUDO OK:
// 1. Salvar respostas
for (const pergunta of equipamento.perguntas) {
  await registrarRespostaPergunta({
    inspecao_id,
    equipamento_id,
    pergunta_id: pergunta.id,
    conforme: resposta.conforme,
    observacoes: resposta.observacoes,
    fotos_evidencia_urls: uploadedUrls
  });
}

// 2. Criar não conformidades automaticamente
const naoConformidades = perguntas.filter(p => !respostas[p.id].conforme);
if (naoConformidades.length > 0) {
  await criarNaoConformidade({
    empresa_id,
    inspecao_id,
    equipamento_id,
    titulo: `${equipamento.tipo} #${equipamento.numero} - ${naoConformidades.length} não conformidade(s)`,
    descricao: naoConformidades.map(p => `${p.pergunta}\n${respostas[p.id].observacoes}`).join('\n\n'),
    tipo_problema: 'Inspeção',
    prioridade: 'media',
    status: 'pendente'
  });
}

// 3. Finalizar inspeção do equipamento
await finalizarInspecaoEquipamento(inspecao_id, equipamento_id, periodicidade);
```

---

## 📸 Upload de Múltiplas Fotos

**Interface de Upload:**
```
┌─────────────────────────────────┐
│ 📷 Fotos de Evidência            │
│ [+ Adicionar fotos]              │
├─────────────────────────────────┤
│ ┌───────┐ ┌───────┐             │
│ │ Foto1 │ │ Foto2 │             │
│ │  [X]  │ │  [X]  │             │
│ └───────┘ └───────┘             │
└─────────────────────────────────┘
```

**Lógica de Upload:**
```typescript
const handleFotoEvidencia = (perguntaId: number, file: File) => {
  setRespostas(prev => ({
    ...prev,
    [perguntaId]: {
      ...prev[perguntaId],
      fotos_evidencia: [...(prev[perguntaId]?.fotos_evidencia || []), file]
    }
  }));
};

const handleRemoverFoto = (perguntaId: number, index: number) => {
  setRespostas(prev => ({
    ...prev,
    [perguntaId]: {
      ...prev[perguntaId],
      fotos_evidencia: prev[perguntaId]?.fotos_evidencia?.filter((_, i) => i !== index)
    }
  }));
};

// Upload ao servidor (Supabase Storage):
const uploadFotos = async (files: File[], inspecaoId: number, perguntaId: number): Promise<string[]> => {
  const urls: string[] = [];
  
  for (let i = 0; i < files.length; i++) {
    const file = files[i];
    const fileName = `inspecao_${inspecaoId}_pergunta_${perguntaId}_foto${i + 1}_${Date.now()}.jpg`;
    
    const { error: uploadError } = await supabase.storage
      .from('inspecoes')
      .upload(fileName, file);
    
    if (!uploadError) {
      const { data: { publicUrl } } = supabase.storage
        .from('inspecoes')
        .getPublicUrl(fileName);
      
      urls.push(publicUrl);
    }
  }
  
  return urls;
};
```

---

## 🏁 Finalização da Inspeção

**Quando finalizar:**
```typescript
// Ao avançar do ÚLTIMO item (ação ou equipamento):
if (indiceAtual === totalItens - 1) {
  await handleFinalizarInspecao();
}

async function handleFinalizarInspecao() {
  // 1. Atualizar status da inspeção
  await supabase
    .from('inspecoes')
    .update({
      status: 'concluida',
      data_conclusao: new Date()
    })
    .eq('id', inspecao_id);
  
  // 2. Navegar para relatório
  navigate(`/inspecoes/${inspecao_id}/relatorio`);
}
```

**Tela de Finalização (Opcional - pode pular direto pro relatório):**
```
┌─────────────────────────────────┐
│ ✅ Inspeção Concluída!           │
├─────────────────────────────────┤
│ Resumo:                          │
│ • 12 equipamentos inspecionados  │
│ • 10 conformes                   │
│ • 2 não conformes                │
│ • 3 ações executadas             │
│                                  │
│ Tempo total: 15:32 min           │
│                                  │
│ 📄 [Ver Relatório]               │
│ 🏠 [Voltar para Início]          │
└─────────────────────────────────┘
```

---

## 📊 Relatório de Inspeção

```
┌─────────────────────────────────┐
│ ← Relatório de Inspeção         │
│                         [PDF] [✉]│
├─────────────────────────────────┤
│ 📋 Informações Gerais            │
│                                  │
│ Inspetor: João Silva             │
│ Data: 18/10/2024 14:30           │
│ Prédio: Prédio A                 │
│ Roteiro: Roteiro Mensal          │
│ Periodicidade: Mensal            │
│ Duração: 15:32 min               │
├─────────────────────────────────┤
│ 📊 Resumo                        │
│                                  │
│ ✅ Conformes: 10 (83%)           │
│ ❌ Não Conformes: 2 (17%)        │
│ ⚡ Ações Executadas: 3           │
├─────────────────────────────────┤
│ 📝 Detalhes por Equipamento      │
│                                  │
│ 🔥 Extintor #1 - Hall            │
│ ✅ Sinalizado                    │
│ ✅ Lacre intacto                 │
│ ✅ Validade OK                   │
│                                  │
│ 🔥 Extintor #2 - Corredor        │
│ ✅ Sinalizado                    │
│ ❌ Lacre rompido                 │
│    Obs: Precisa substituição     │
│    📷 [foto1] [foto2]            │
│ ✅ Validade OK                   │
│                                  │
│ [Ver Não Conformidades]          │
└─────────────────────────────────┘
```

---

## 🗄️ Estrutura de Dados Completa

### Tabelas Supabase:

```sql
-- INSPEÇÕES
CREATE TABLE inspecoes (
  id SERIAL PRIMARY KEY,
  roteiro_inspecao_id INTEGER REFERENCES roteiros_inspecao(id),
  empresa_id INTEGER REFERENCES empresas(id),
  usuario_id UUID REFERENCES auth.users(id),
  periodicidade VARCHAR(20) NOT NULL, -- 'mensal', 'bimestral', etc
  status VARCHAR(20) DEFAULT 'em_andamento', -- 'em_andamento', 'concluida', 'cancelada'
  data_inicio TIMESTAMP NOT NULL DEFAULT NOW(),
  data_conclusao TIMESTAMP,
  observacoes_iniciais TEXT,
  observacoes_finais TEXT,
  created_at TIMESTAMP DEFAULT NOW()
);

-- ITENS INSPECIONADOS
CREATE TABLE inspecao_itens (
  id SERIAL PRIMARY KEY,
  inspecao_id INTEGER REFERENCES inspecoes(id) ON DELETE CASCADE,
  equipamento_id INTEGER REFERENCES equipamentos(id),
  ordem_execucao INTEGER,
  conforme_geral BOOLEAN, -- Se TODAS as perguntas foram conformes
  data_inspecao TIMESTAMP DEFAULT NOW(),
  created_at TIMESTAMP DEFAULT NOW()
);

-- RESPOSTAS DAS PERGUNTAS
CREATE TABLE inspecoes_respostas (
  id SERIAL PRIMARY KEY,
  inspecao_id INTEGER REFERENCES inspecoes(id) ON DELETE CASCADE,
  equipamento_id INTEGER REFERENCES equipamentos(id),
  pergunta_id INTEGER REFERENCES perguntas_inspecao(id),
  conforme BOOLEAN NOT NULL,
  observacoes TEXT,
  foto_evidencia_url TEXT,      -- Primeira foto (compatibilidade)
  fotos_evidencia_urls TEXT[],  -- Demais fotos
  created_at TIMESTAMP DEFAULT NOW()
);

-- EXECUÇÃO DE AÇÕES
CREATE TABLE acoes_roteiro_execucao (
  id SERIAL PRIMARY KEY,
  inspecao_id INTEGER REFERENCES inspecoes(id) ON DELETE CASCADE,
  acao_roteiro_id INTEGER REFERENCES acoes_roteiro(id),
  executada BOOLEAN NOT NULL,
  bem_sucedida BOOLEAN,
  observacoes TEXT,
  fotos_execucao TEXT[], -- Array de URLs
  tempo_decorrido_segundos INTEGER, -- Para ações com timer
  created_at TIMESTAMP DEFAULT NOW()
);

-- PERGUNTAS DE INSPEÇÃO (banco de perguntas)
CREATE TABLE perguntas_inspecao (
  id SERIAL PRIMARY KEY,
  tipo_equipamento VARCHAR(100) NOT NULL, -- 'Extintor', 'Hidrante', etc
  periodicidade VARCHAR(20), -- Se null, vale para todas
  pergunta TEXT NOT NULL,
  norma_referencia TEXT,
  requer_evidencia_foto BOOLEAN DEFAULT false,
  nivel_manutencao VARCHAR(50), -- 'preventiva', 'corretiva', 'preditiva'
  responsavel_manutencao VARCHAR(50), -- 'interno', 'terceirizado', 'fabricante'
  ativo BOOLEAN DEFAULT true,
  created_at TIMESTAMP DEFAULT NOW()
);

-- NÃO CONFORMIDADES (geradas automaticamente)
CREATE TABLE nao_conformidades (
  id SERIAL PRIMARY KEY,
  empresa_id INTEGER REFERENCES empresas(id),
  inspecao_id INTEGER REFERENCES inspecoes(id),
  equipamento_id INTEGER REFERENCES equipamentos(id),
  tipo_equipamento VARCHAR(100),
  titulo TEXT NOT NULL,
  descricao TEXT NOT NULL,
  tipo_problema VARCHAR(50), -- 'Inspeção', 'Manutenção', 'Operacional'
  prioridade VARCHAR(20), -- 'baixa', 'media', 'alta', 'critica'
  status VARCHAR(20) DEFAULT 'pendente', -- 'pendente', 'em_andamento', 'resolvida'
  created_by UUID REFERENCES auth.users(id),
  created_at TIMESTAMP DEFAULT NOW()
);
```

### TypeScript Types:

```typescript
// Inspeção completa com equipamentos e ações
interface InspecaoComEquipamentos {
  id: number;
  roteiro_inspecao_id: number;
  predio_id: number;
  predio_nome: string;
  periodicidade: Periodicidade;
  status: 'em_andamento' | 'concluida' | 'cancelada';
  data_inicio: string;
  data_conclusao?: string;
  equipamentos: EquipamentoParaInspecao[];
  acoes: AcaoRoteiro[];
}

// Equipamento com perguntas
interface EquipamentoParaInspecao {
  equipamento_id: number;
  tipo_equipamento: string;
  numero_serie: string;
  localizacao: string;
  ordem: number;
  perguntas: PerguntaParaInspecao[];
}

// Pergunta de inspeção
interface PerguntaParaInspecao {
  id: number;
  pergunta: string;
  norma_referencia?: string;
  requer_evidencia_foto: boolean;
  nivel_manutencao: string;
  responsavel_manutencao: string;
}

// Resposta local (antes de salvar)
interface RespostaLocal {
  conforme: boolean;
  observacoes?: string;
  fotos_evidencia?: File[];
}

// Dados para salvar resposta
interface RegistrarRespostaData {
  inspecao_id: number;
  equipamento_id: number;
  pergunta_id: number;
  conforme: boolean;
  observacoes?: string;
  foto_evidencia_url?: string;      // Primeira foto
  fotos_evidencia_urls?: string[];  // Demais fotos
}

// Execução de ação
interface RegistrarExecucaoAcaoData {
  inspecao_id: number;
  acao_roteiro_id: string;
  executada: boolean;
  bem_sucedida?: boolean;
  observacoes?: string;
  fotos_execucao?: File[];
  tempo_decorrido_segundos?: number;
}

// Item de execução (união de ação + equipamento)
interface ItemExecucao {
  tipo: 'acao' | 'equipamento';
  ordem: number;
  acao?: AcaoRoteiro;
  equipamento?: EquipamentoParaInspecao;
}
```

---

## 🔌 Serviços (API Calls)

```typescript
// ✅ Criar inspeção
async function criarInspecao(dados: IniciarInspecaoData): Promise<number>

// ✅ Buscar inspeção completa com equipamentos e ações
async function buscarInspecaoComEquipamentos(inspecaoId: number): Promise<InspecaoComEquipamentos>

// ✅ Registrar resposta de pergunta (com upload de fotos)
async function registrarRespostaPergunta(dados: RegistrarRespostaData): Promise<void>

// ✅ Registrar execução de ação (com upload de fotos)
async function registrarExecucaoAcao(dados: RegistrarExecucaoAcaoData): Promise<void>

// ✅ Finalizar inspeção de equipamento
async function finalizarInspecaoEquipamento(
  inspecaoId: number, 
  equipamentoId: number, 
  periodicidade: string
): Promise<void>

// ✅ Finalizar inspeção completa
async function finalizarInspecaoCompleta(inspecaoId: number): Promise<void>

// ✅ Criar não conformidade
async function criarNaoConformidade(dados: CriarNaoConformidadeData): Promise<number>

// ✅ Listar inspeções
async function listarInspecoes(
  empresaId: number, 
  filtros?: { status?: string, predio_id?: number }
): Promise<InspecaoResumo[]>

// ✅ Buscar relatório de inspeção
async function buscarRelatorioInspecao(inspecaoId: number): Promise<RelatorioInspecao>

// ✅ Gerar PDF do relatório
async function gerarPDFRelatorio(inspecaoId: number): Promise<Blob>

// ✅ Buscar inspeções anteriores de um prédio (para calcular tempo médio)
async function buscarInspecoesAnteriores(predioId: number): Promise<InspecaoAnterior[]>
```

---

## 🎯 Montagem da Ordem de Execução

**Algoritmo Crítico - Como intercalar Ações + Equipamentos:**

```typescript
function montarOrdemExecucao(
  equipamentos: EquipamentoParaInspecao[], 
  acoes: AcaoRoteiro[]
): ItemExecucao[] {
  const itens: ItemExecucao[] = [];
  
  // 1. Ordenar equipamentos
  const equipamentosOrdenados = [...equipamentos].sort((a, b) => a.ordem - b.ordem);
  
  // 2. Criar array com todos os itens
  const todosItens: Array<{ tipo: 'equipamento' | 'acao', ordem: number, item: any }> = [];
  
  // Adicionar equipamentos
  equipamentosOrdenados.forEach(equipamento => {
    todosItens.push({
      tipo: 'equipamento',
      ordem: equipamento.ordem,
      item: equipamento
    });
  });
  
  // Adicionar ações com ordem ajustada
  acoes.forEach(acao => {
    let ordemFinal = acao.ordem;
    
    if (acao.posicao === 'antes' && acao.equipamento_id) {
      // Colocar ANTES do equipamento específico
      const equipamento = equipamentosOrdenados.find(e => e.equipamento_id === acao.equipamento_id);
      if (equipamento) {
        ordemFinal = equipamento.ordem - 0.5; // Ex: 2.5 (antes do 3)
      }
    } else if (acao.posicao === 'depois' && acao.equipamento_id) {
      // Colocar DEPOIS do equipamento específico
      const equipamento = equipamentosOrdenados.find(e => e.equipamento_id === acao.equipamento_id);
      if (equipamento) {
        ordemFinal = equipamento.ordem + 0.5; // Ex: 3.5 (depois do 3)
      }
    }
    // Se 'independente', usa ordem original
    
    todosItens.push({
      tipo: 'acao',
      ordem: ordemFinal,
      item: acao
    });
  });
  
  // 3. Ordenar tudo pela ordem final
  todosItens.sort((a, b) => a.ordem - b.ordem);
  
  // 4. Converter para formato final
  todosItens.forEach((item, index) => {
    if (item.tipo === 'equipamento') {
      itens.push({
        tipo: 'equipamento',
        ordem: index,
        equipamento: item.item
      });
    } else {
      itens.push({
        tipo: 'acao',
        ordem: index,
        acao: item.item
      });
    }
  });
  
  return itens;
}
```

**Exemplo de Resultado:**
```typescript
[
  { tipo: 'acao', ordem: 0, acao: { descricao: 'Desligue chave geral', posicao: 'independente' } },
  { tipo: 'equipamento', ordem: 1, equipamento: { id: 1, tipo: 'Luminária #1', ordem: 1 } },
  { tipo: 'acao', ordem: 2, acao: { descricao: 'Inicie cronômetro', posicao: 'depois', equipamento_id: 1 } },
  { tipo: 'equipamento', ordem: 3, equipamento: { id: 2, tipo: 'Luminária #2', ordem: 2 } },
  { tipo: 'equipamento', ordem: 4, equipamento: { id: 3, tipo: 'Luminária #3', ordem: 3 } },
  { tipo: 'acao', ordem: 5, acao: { descricao: 'Religue chave geral', posicao: 'independente' } }
]
```

---

## 📲 Funcionalidades Mobile Específicas

### 1. **QR Code Scanner**
- Scanner nativo integrado
- Validação em tempo real
- Justificativa obrigatória se pular QR Code (mínimo 10 caracteres)

### 2. **Múltiplas Fotos**
- Captura pela câmera
- Seleção da galeria
- Preview antes de enviar
- Compressão automática
- Upload incremental (não travar)

### 3. **Timer Visual**
- Cronômetro em tela cheia
- Pausar/Retomar
- Notificação sonora ao atingir tempo esperado
- Continua em background

### 4. **Offline Completo**
- Salvar respostas localmente
- Queue de fotos para upload
- Sincronizar automaticamente ao ficar online
- Indicador visual de status de sync

### 5. **Progresso Visual**
- Barra de progresso no header
- Contador (5/15)
- Estimativa de tempo restante (baseado em média)

---

## ⚠️ Validações e Tratamento de Erros

```typescript
// ERRO: QR Code não encontrado
if (!equipamento) {
  toast({
    title: "QR Code não encontrado",
    description: "Este QR Code não corresponde a nenhum equipamento cadastrado.",
    variant: "destructive"
  });
}

// ERRO: QR Code de equipamento errado
if (equipamento.id !== equipamentoEsperado.id) {
  toast({
    title: "Equipamento incorreto",
    description: `Este QR Code pertence a ${equipamento.tipo} #${equipamento.numero}, mas você deveria inspecionar ${equipamentoEsperado.tipo} #${equipamentoEsperado.numero}.`,
    variant: "destructive"
  });
}

// ERRO: Pergunta não respondida
if (!resposta) {
  toast({
    title: "Resposta obrigatória",
    description: `Por favor, responda a pergunta: ${pergunta.pergunta}`,
    variant: "destructive"
  });
}

// ERRO: Foto obrigatória não anexada
if (!resposta.conforme && pergunta.requer_evidencia_foto && !resposta.fotos_evidencia) {
  toast({
    title: "Evidência obrigatória",
    description: "Por favor, anexe pelo menos uma foto de evidência para a não conformidade.",
    variant: "destructive"
  });
}

// ERRO: Upload de foto falhou
if (uploadError) {
  console.error('Erro ao fazer upload da foto:', uploadError);
  // Continuar com outras fotos, mas avisar o usuário
  toast({
    title: "Erro ao enviar foto",
    description: "Algumas fotos não foram enviadas. Tentaremos novamente ao sincronizar.",
    variant: "warning"
  });
}
```

---

## 🎨 Componentes Reutilizáveis Necessários

```typescript
// 1. ProgressHeader - Header com progresso
<ProgressHeader
  currentIndex={indiceAtual}
  totalItems={totalItens}
  predioNome="Prédio A"
  periodicidade="Mensal"
  onBack={() => navigate(-1)}
/>

// 2. AcaoCard - Card de ação a executar
<AcaoCard
  acao={acao}
  execucao={execucao}
  onConfirmarExecucao={(executada) => setExecucao({ executada })}
  onConfirmarSucesso={(bemSucedida) => setExecucao(prev => ({ ...prev, bemSucedida }))}
  onObservacoesChange={(obs) => setExecucao(prev => ({ ...prev, observacoes: obs }))}
  onFotosChange={(fotos) => setExecucao(prev => ({ ...prev, fotos_execucao: fotos }))}
/>

// 3. EquipamentoCard - Card do equipamento
<EquipamentoCard
  equipamento={equipamento}
  qrVerificado={qrCodeVerificado[equipamento.id]}
  onVerificarQR={() => setQrScannerOpen(true)}
/>

// 4. PerguntaCard - Card de pergunta
<PerguntaCard
  pergunta={pergunta}
  resposta={respostas[pergunta.id]}
  onResponder={(conforme, obs) => handleRespostaPergunta(pergunta.id, conforme, obs)}
  onAdicionarFoto={(foto) => handleFotoEvidencia(pergunta.id, foto)}
  onRemoverFoto={(index) => handleRemoverFoto(pergunta.id, index)}
/>

// 5. TimerWidget - Widget de cronômetro
<TimerWidget
  tempoDecorrido={tempoDecorrido}
  timerAtivo={timerAtivo}
  duracaoEsperada={acao.duracao_timer_minutos}
  onIniciar={iniciarTimer}
  onPausar={pausarTimer}
/>

// 6. FotoUploader - Componente de upload de múltiplas fotos
<FotoUploader
  fotos={fotos}
  onAdicionarFoto={(foto) => handleAdicionarFoto(foto)}
  onRemoverFoto={(index) => handleRemoverFoto(index)}
  maxFotos={10}
/>

// 7. NaoConformidadeBadge - Badge de alerta
<NaoConformidadeBadge
  nivelManutencao="Corretiva"
  responsavel="Terceirizado"
/>
```

---

## 🔥 Fluxo Completo de Uso

```
1. Usuário abre app e vai em "Inspeções"
   ↓
2. Clica em "Iniciar Nova Inspeção"
   ↓
3. Seleciona roteiro e periodicidade
   ↓
4. Clica em "Iniciar"
   ↓
5. (Opcional) Lê mensagem de boas-vindas
   ↓
6. Executa AÇÃO ou EQUIPAMENTO sequencialmente:
   
   SE AÇÃO:
   - Lê descrição
   - (Opcional) Vê fotos de referência
   - (Opcional) Inicia timer
   - Confirma execução
   - Confirma sucesso/falha
   - Adiciona observações
   - Tira fotos
   - Avança
   
   SE EQUIPAMENTO:
   - (Recomendado) Escaneia QR Code
   - Responde TODAS as perguntas:
     * Marca conforme/não conforme
     * Se não conforme: Observações obrigatórias
     * Se não conforme + requer foto: Fotos obrigatórias
   - Sistema cria não conformidade automaticamente
   - Avança
   ↓
7. Repete passo 6 até último item
   ↓
8. Sistema finaliza inspeção automaticamente
   ↓
9. Exibe relatório completo
   ↓
10. Pode exportar PDF ou compartilhar
```

---

## 📊 Resumo de Funcionalidades

| Funcionalidade | Obrigatório | Offline | QR Code | Timer |
|----------------|-------------|---------|---------|-------|
| Iniciar inspeção | ✅ | ✅ | - | - |
| Executar ações | ✅ | ✅ | - | ✅ |
| Executar equipamentos | ✅ | ✅ | 🔶 | - |
| Responder perguntas | ✅ | ✅ | - | - |
| Múltiplas fotos | ✅ | ✅ | - | - |
| Gerar não conformidades | ✅ | ✅ | - | - |
| Finalizar inspeção | ✅ | ✅ | - | - |
| Gerar relatório | ✅ | ✅ | - | - |
| Exportar PDF | 🔶 Fase 2 | - | - | - |
| Assinatura digital | 🔶 Fase 2 | ✅ | - | - |

**Legenda:**
- ✅ Implementar na Fase 1
- 🔶 Recomendado mas não bloqueante
- ❌ Não implementar agora

---

## ✅ Checklist de Implementação

- [ ] Tela de lista de inspeções
- [ ] Tela de iniciar inspeção
- [ ] Tela de execução (header fixo + progresso)
- [ ] Renderização de ações
- [ ] Renderização de equipamentos
- [ ] Timer para ações (cronômetro)
- [ ] QR Code scanner
- [ ] Sistema de perguntas conforme/não conforme
- [ ] Upload de múltiplas fotos
- [ ] Preview e remoção de fotos
- [ ] Validações obrigatórias
- [ ] Criação automática de não conformidades
- [ ] Finalização automática
- [ ] Tela de relatório
- [ ] Cálculo de tempo médio (mensagem boas-vindas)
- [ ] Salvar offline (AsyncStorage)
- [ ] Sincronização automática
- [ ] Tratamento de erros
- [ ] Loading states
- [ ] Feedback visual (toasts/alerts)

---

**📝 Nota Final:** O sistema de inspeções é o **coração do app mobile**. O inspetor passa 90% do tempo nesta tela. A experiência deve ser **fluida, intuitiva e rápida**. Priorize performance, feedback visual e validações claras.

