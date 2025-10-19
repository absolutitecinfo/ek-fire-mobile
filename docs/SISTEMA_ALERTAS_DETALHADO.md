# 🚨 Sistema de Alertas - Especificação Completa para Mobile

## 🎯 Objetivo
Replicar **TODAS** as funcionalidades do sistema de alertas da versão web no mobile, incluindo listagem, filtros, resolução rápida, criação de planos de ação e notificações push.

---

## 📊 Visão Geral do Sistema de Alertas

### O que são Alertas?
Alertas são **notificações automáticas** geradas pelo sistema quando detecta situações que requerem atenção, como:
- 🔥 **Validades vencidas** (extintores, alvarás, certificados)
- 🔍 **Inspeções atrasadas** (equipamento sem inspeção no período correto)
- 🔧 **Manutenções pendentes** (equipamento precisa manutenção)
- 👷 **Brigadistas com validade vencida** (treinamento, certificado)

### Tipos de Alerta:
1. **Validade** - Equipamento/documento vencido ou próximo do vencimento
2. **Inspeção** - Equipamento sem inspeção no período correto
3. **Manutenção** - Equipamento precisa manutenção preventiva/corretiva

### Status de Alerta:
- **Ativo** - Requer ação
- **Resolvido** - Já foi tratado
- **Ignorado** - Marcado como não relevante

---

## 📋 Estrutura do Sistema

### Telas Principais:
1. **Lista de Alertas** - Visualização de todos os alertas com filtros
2. **Detalhes do Alerta** - Informações completas + ações disponíveis
3. **Resolver Rápido** - Modal de resolução simples
4. **Criar Plano de Ação** - Modal para criar plano de ação detalhado

---

## 🔐 Regras de Negócio e Validações

### ✅ Geração Automática de Alertas:

**Quando são gerados:**
- Ao clicar em "Atualizar Alertas"
- Via cron job (agendamento automático - backend)
- Após criar/editar equipamentos/inspeções

**Lógica de Geração:**

```typescript
// 1. ALERTAS DE VALIDADE (Extintores, Hidrantes, etc)
async function gerarAlertasValidade(empresaId: number) {
  // Buscar equipamentos com validade vencida ou próxima
  const equipamentos = await supabase
    .from('equipamentos')
    .select('*, sistemas_seguranca(predios(id, nome, empresa_id))')
    .eq('sistemas_seguranca.predios.empresa_id', empresaId)
    .not('data_validade', 'is', null);
  
  for (const equip of equipamentos) {
    const diasRestantes = calcularDiasRestantes(equip.data_validade);
    
    // Criar alerta se:
    // - Vencido (diasRestantes < 0)
    // - Vence em até 30 dias (diasRestantes <= 30)
    if (diasRestantes <= 30) {
      await criarAlerta({
        tipo: 'Validade',
        titulo: `${equip.tipo_equipamento} #${equip.numero_sequencial} - Validade ${diasRestantes < 0 ? 'vencida' : 'próxima'}`,
        data_vencimento: equip.data_validade,
        equipamento_id: equip.id,
        predio_id: equip.sistemas_seguranca.predios.id,
        empresa_id: empresaId,
        status: 'Ativo'
      });
    }
  }
}

// 2. ALERTAS DE INSPEÇÃO (Equipamentos sem inspeção no período)
async function gerarAlertasInspecao(empresaId: number) {
  const equipamentos = await buscarEquipamentosEmpresa(empresaId);
  
  for (const equip of equipamentos) {
    // Buscar última inspeção do equipamento
    const ultimaInspecao = await buscarUltimaInspecaoEquipamento(equip.id);
    
    if (ultimaInspecao) {
      const periodicidade = ultimaInspecao.periodicidade; // 'mensal', 'bimestral', etc
      const diasDesdeInspecao = calcularDiasDesde(ultimaInspecao.data_conclusao);
      const diasLimite = obterDiasLimite(periodicidade); // Ex: mensal = 30 dias
      
      // Se passou do prazo, criar alerta
      if (diasDesdeInspecao > diasLimite) {
        await criarAlerta({
          tipo: 'Inspeção',
          titulo: `${equip.tipo_equipamento} #${equip.numero_sequencial} - Inspeção ${periodicidade} atrasada`,
          data_vencimento: calcularDataVencimento(ultimaInspecao.data_conclusao, periodicidade),
          equipamento_id: equip.id,
          predio_id: equip.sistema.predio_id,
          empresa_id: empresaId,
          status: 'Ativo'
        });
      }
    } else {
      // Nunca foi inspecionado
      await criarAlerta({
        tipo: 'Inspeção',
        titulo: `${equip.tipo_equipamento} #${equip.numero_sequencial} - Nunca foi inspecionado`,
        data_vencimento: new Date(), // Vencimento imediato
        equipamento_id: equip.id,
        predio_id: equip.sistema.predio_id,
        empresa_id: empresaId,
        status: 'Ativo'
      });
    }
  }
}

// 3. ALERTAS DE MANUTENÇÃO (Baseado em não conformidades)
async function gerarAlertasManutencao(empresaId: number) {
  const naoConformidades = await supabase
    .from('nao_conformidades')
    .select('*, equipamentos(*)')
    .eq('empresa_id', empresaId)
    .eq('status', 'pendente');
  
  for (const nc of naoConformidades) {
    await criarAlerta({
      tipo: 'Manutenção',
      titulo: nc.titulo,
      data_vencimento: nc.prazo_resolucao || addDays(new Date(), 7), // Default: 7 dias
      equipamento_id: nc.equipamento_id,
      predio_id: nc.equipamentos.sistema.predio_id,
      empresa_id: empresaId,
      status: 'Ativo'
    });
  }
}
```

**Dias Limite por Periodicidade:**
```typescript
function obterDiasLimite(periodicidade: string): number {
  const limites = {
    'mensal': 30,
    'bimestral': 60,
    'trimestral': 90,
    'semestral': 180,
    'anual': 365
  };
  return limites[periodicidade] || 30;
}
```

---

## 📱 Interface Mobile - Detalhamento de Telas

### **1. Lista de Alertas - Dashboard Inicial**

```
┌─────────────────────────────────┐
│ 🚨 Alertas                       │
│             [Ver Planos] [🔄]   │
├─────────────────────────────────┤
│ 📊 Resumo Rápido                 │
│                                  │
│ ┌──────────┐ ┌──────────┐       │
│ │ ❌ CRÍTICOS│ │ ⚠️ PRÓXIMOS│     │
│ │    5      │ │    12     │      │
│ └──────────┘ └──────────┘       │
│                                  │
│ ┌──────────────────────┐         │
│ │ 🔵 ATIVOS: 25        │         │
│ └──────────────────────┘         │
├─────────────────────────────────┤
│ 🔍 Filtros                       │
│ [Buscar...]                      │
│ [Status ▼] [Tipo ▼] [Prédio ▼] │
├─────────────────────────────────┤
│ 📋 Lista de Alertas (25)         │
│                                  │
│ ┌──────────────────────────────┐│
│ │🗓️ VALIDADE                   ││
│ │Extintor #1 - Validade vencida││
│ │🏢 Prédio A                   ││
│ │📍 Vencido há 5 dias          ││
│ │🔴 Ativo                      ││
│ │[Resolver] [Detalhes]         ││
│ └──────────────────────────────┘│
│                                  │
│ ┌──────────────────────────────┐│
│ │🔍 INSPEÇÃO                   ││
│ │Hidrante #3 - Inspeção mensal ││
│ │atrasada                      ││
│ │🏢 Prédio B                   ││
│ │📍 Vence em 3 dias            ││
│ │🟡 Ativo                      ││
│ │[Executar] [Detalhes]         ││
│ └──────────────────────────────┘│
└─────────────────────────────────┘
```

**Cards de Resumo:**

```typescript
interface ResumoAlertas {
  criticos: number;      // Vencidos ou vencendo hoje
  proximos: number;      // Vencem em até 30 dias
  totalAtivos: number;   // Todos com status 'Ativo'
}

// Cálculo de criticidade:
function calcularCriticidade(dataVencimento: string): 'critico' | 'proximo' | 'ok' {
  const diasRestantes = calcularDiasRestantes(dataVencimento);
  
  if (diasRestantes < 0) return 'critico';  // Vencido
  if (diasRestantes === 0) return 'critico'; // Vence hoje
  if (diasRestantes <= 7) return 'critico';  // Vence em até 7 dias
  if (diasRestantes <= 30) return 'proximo'; // Vence em até 30 dias
  return 'ok';
}
```

---

### **2. Filtros de Alertas**

**Layout de Filtros:**
```
┌─────────────────────────────────┐
│ 🔍 Filtros (2 ativos)      [X]  │
├─────────────────────────────────┤
│ Buscar:                          │
│ [Extintor #1____________]        │
│                                  │
│ Status:                          │
│ [Ativo ▼]                        │
│   • Todos                        │
│   • Ativo (selecionado)          │
│   • Resolvido                    │
│   • Ignorado                     │
│                                  │
│ Tipo:                            │
│ [Validade ▼]                     │
│   • Todos                        │
│   • Validade (selecionado)       │
│   • Inspeção                     │
│   • Manutenção                   │
│                                  │
│ Prédio:                          │
│ [Todos ▼]                        │
│   • Todos (selecionado)          │
│   • Prédio A                     │
│   • Prédio B                     │
│                                  │
│ [Limpar Filtros] [Aplicar]      │
└─────────────────────────────────┘
```

**Lógica de Filtros:**
```typescript
const alertasFiltrados = alertas.filter(alerta => {
  // Busca por texto
  const matchesSearch = !searchTerm || 
    alerta.titulo.toLowerCase().includes(searchTerm.toLowerCase()) ||
    alerta.predio.nome.toLowerCase().includes(searchTerm.toLowerCase());
  
  // Filtro de status
  const matchesStatus = !statusFiltro || alerta.status === statusFiltro;
  
  // Filtro de tipo
  const matchesTipo = !tipoFiltro || alerta.tipo === tipoFiltro;
  
  // Filtro de prédio
  const matchesPredio = !predioFiltro || alerta.predio_id === parseInt(predioFiltro);
  
  return matchesSearch && matchesStatus && matchesTipo && matchesPredio;
});
```

---

### **3. Detalhes do Alerta**

```
┌─────────────────────────────────┐
│ ← Detalhes do Alerta            │
├─────────────────────────────────┤
│ 🗓️ VALIDADE                      │
│ Extintor #1 - Validade vencida   │
├─────────────────────────────────┤
│ 📋 Informações                   │
│                                  │
│ 🏢 Prédio: Prédio A              │
│ 🔥 Equipamento: Extintor #1      │
│ 📍 Localização: Hall de entrada  │
│                                  │
│ 📅 Vencimento: 13/10/2024        │
│ ⏰ Vencido há 5 dias             │
│                                  │
│ 📊 Status: Ativo                 │
│ 🕐 Criado: 14/10/2024 08:30      │
├─────────────────────────────────┤
│ ⚙️ Ações Disponíveis             │
│                                  │
│ [✅ Resolver Rápido]             │
│ [📋 Criar Plano de Ação]         │
│ [🔕 Ignorar]                     │
│ [🗑️ Excluir]                     │
└─────────────────────────────────┘
```

---

### **4. Ações Específicas por Tipo de Alerta**

**A. Alerta de VALIDADE:**
```
┌─────────────────────────────────┐
│ ⚙️ Ações Disponíveis             │
│                                  │
│ [✅ Resolver Rápido]             │
│ [📋 Criar Plano de Ação]         │
│ [🔕 Ignorar]                     │
│ [🗑️ Excluir]                     │
└─────────────────────────────────┘
```

**B. Alerta de INSPEÇÃO:**
```
┌─────────────────────────────────┐
│ ⚙️ Ações Disponíveis             │
│                                  │
│ [▶️ Executar Inspeção]           │
│ [🔔 Notificar Inspetor]          │
│ [⏰ Adiar (7 dias)]              │
│ [🔕 Ignorar]                     │
│ [🗑️ Excluir]                     │
└─────────────────────────────────┘
```

**C. Alerta de MANUTENÇÃO:**
```
┌─────────────────────────────────┐
│ ⚙️ Ações Disponíveis             │
│                                  │
│ [🔧 Registrar Manutenção]        │
│ [📋 Criar Plano de Ação]         │
│ [🔕 Ignorar]                     │
│ [🗑️ Excluir]                     │
└─────────────────────────────────┘
```

---

## 🔧 Fluxos de Ação Detalhados

### **1. Resolver Rápido (Alertas de Validade)**

```
┌─────────────────────────────────┐
│ ✅ Resolver Rápido          [X] │
├─────────────────────────────────┤
│ Alerta: Extintor #1              │
│ Validade vencida                 │
├─────────────────────────────────┤
│ Como você resolveu?              │
│                                  │
│ ○ Realizei manutenção            │
│ ○ Substituí o equipamento        │
│ ○ Atualizei a validade           │
│ ● Outro (selecionado)            │
├─────────────────────────────────┤
│ Nova data de validade *          │
│ [__/__/____]  📅                 │
│                                  │
│ Empresa responsável              │
│ [Empresa XYZ Extintores]         │
│                                  │
│ Observações *                    │
│ [________________________]       │
│ [________________________]       │
│                                  │
│ 📎 Anexar Nota Fiscal (opcional) │
│ [📄 Selecionar arquivo]          │
│                                  │
│         [💾 Salvar]              │
└─────────────────────────────────┘
```

**Lógica ao Salvar:**
```typescript
interface ResolverAlertaData {
  alerta_id: number;
  tipo_resolucao: string;
  nova_data_validade?: string;
  empresa_responsavel?: string;
  observacoes: string;
  nota_fiscal_url?: string;
  resolvido_por: string; // user.id
}

async function resolverAlerta(dados: ResolverAlertaData) {
  // 1. Criar registro de resolução
  const { data: resolucao } = await supabase
    .from('alertas_resolucoes')
    .insert({
      alerta_id: dados.alerta_id,
      tipo_resolucao: dados.tipo_resolucao,
      observacoes: dados.observacoes,
      nova_data_validade: dados.nova_data_validade,
      empresa_responsavel: dados.empresa_responsavel,
      nota_fiscal_url: dados.nota_fiscal_url,
      usuario_id: dados.resolvido_por,
      data_resolucao: new Date()
    })
    .select()
    .single();
  
  // 2. Atualizar status do alerta
  await supabase
    .from('alertas')
    .update({ status: 'Resolvido' })
    .eq('id', dados.alerta_id);
  
  // 3. Se tipo_resolucao = 'Atualizei a validade', atualizar equipamento
  if (dados.tipo_resolucao === 'Atualizei a validade' && dados.nova_data_validade) {
    const alerta = await buscarAlerta(dados.alerta_id);
    
    await supabase
      .from('equipamentos')
      .update({ data_validade: dados.nova_data_validade })
      .eq('id', alerta.equipamento_id);
  }
  
  // 4. Se tipo_resolucao = 'Substituí o equipamento', criar novo equipamento
  if (dados.tipo_resolucao === 'Substituí o equipamento') {
    // Navegar para tela de criar equipamento
    navigate('/equipamentos/criar', { 
      substituindo_equipamento_id: alerta.equipamento_id 
    });
  }
}
```

---

### **2. Criar Plano de Ação**

```
┌─────────────────────────────────┐
│ 📋 Criar Plano de Ação      [X] │
├─────────────────────────────────┤
│ Alerta: Extintor #1              │
│ Validade vencida                 │
├─────────────────────────────────┤
│ Título do Plano *                │
│ [Substituir extintor #1_____]    │
│                                  │
│ Descrição *                      │
│ [________________________]       │
│ [________________________]       │
│                                  │
│ Prioridade *                     │
│ ○ Baixa                          │
│ ○ Média                          │
│ ● Alta (selecionado)             │
│ ○ Crítica                        │
│                                  │
│ Prazo de Resolução *             │
│ [__/__/____]  📅                 │
│                                  │
│ Responsável                      │
│ [João Silva ▼]                   │
│                                  │
│ Custo Estimado                   │
│ R$ [150,00]                      │
│                                  │
│         [💾 Criar Plano]         │
└─────────────────────────────────┘
```

**Lógica ao Criar Plano:**
```typescript
interface CriarPlanoAcaoData {
  alerta_id: number;
  titulo: string;
  descricao: string;
  prioridade: 'baixa' | 'media' | 'alta' | 'critica';
  prazo_resolucao: string;
  responsavel_id?: string;
  custo_estimado?: number;
  criado_por: string;
}

async function criarPlanoAcao(dados: CriarPlanoAcaoData) {
  // 1. Criar plano de ação
  const { data: plano } = await supabase
    .from('planos_acao')
    .insert({
      alerta_id: dados.alerta_id,
      titulo: dados.titulo,
      descricao: dados.descricao,
      prioridade: dados.prioridade,
      prazo_resolucao: dados.prazo_resolucao,
      responsavel_id: dados.responsavel_id,
      custo_estimado: dados.custo_estimado,
      status: 'pendente',
      criado_por: dados.criado_por,
      data_criacao: new Date()
    })
    .select()
    .single();
  
  // 2. Atualizar status do alerta
  await supabase
    .from('alertas')
    .update({ status: 'Resolvido' })
    .eq('id', dados.alerta_id);
  
  // 3. (Opcional) Notificar responsável
  if (dados.responsavel_id) {
    await enviarNotificacao({
      usuario_id: dados.responsavel_id,
      titulo: 'Novo Plano de Ação atribuído',
      mensagem: `Você foi atribuído ao plano: ${dados.titulo}`,
      tipo: 'plano_acao',
      referencia_id: plano.id
    });
  }
  
  // 4. Navegar para lista de planos de ação
  navigate('/planos-acao');
}
```

---

### **3. Executar Inspeção (Alertas de Inspeção)**

```typescript
function handleExecutarInspecao(alerta: AlertaComDetalhes) {
  // Extrair periodicidade do título do alerta
  const periodicidade = extrairPeriodicidade(alerta.titulo);
  
  // Navegar para criar inspeção rápida com equipamento pré-selecionado
  navigate(`/inspecoes/criar-rapida`, {
    equipamento_id: alerta.equipamento_id,
    alerta_id: alerta.id,
    periodicidade: periodicidade
  });
}

function extrairPeriodicidade(titulo: string): string {
  if (titulo.includes('mensal')) return 'mensal';
  if (titulo.includes('bimestral')) return 'bimestral';
  if (titulo.includes('trimestral')) return 'trimestral';
  if (titulo.includes('semestral')) return 'semestral';
  if (titulo.includes('anual')) return 'anual';
  return 'mensal'; // default
}
```

---

### **4. Notificar Inspetor (Alertas de Inspeção)**

```typescript
async function handleNotificarInspetor(alerta: AlertaComDetalhes) {
  try {
    // 1. Buscar inspetores atribuídos ao prédio
    const inspetores = await buscarInspetoresPredio(alerta.predio_id);
    
    // 2. Buscar brigadistas responsáveis pelo prédio (se houver)
    const brigadistas = await buscarBrigadistasPredio(alerta.predio_id);
    
    const destinatarios = [...inspetores, ...brigadistas];
    
    if (destinatarios.length === 0) {
      throw new Error('Nenhum inspetor encontrado para este prédio');
    }
    
    // 3. Enviar notificação push para cada destinatário
    for (const destinatario of destinatarios) {
      await enviarNotificacaoPush({
        usuario_id: destinatario.usuario_id,
        titulo: '🔍 Inspeção Pendente',
        mensagem: alerta.titulo,
        dados: {
          tipo: 'alerta_inspecao',
          alerta_id: alerta.id,
          equipamento_id: alerta.equipamento_id,
          predio_id: alerta.predio_id
        }
      });
      
      // 4. (Opcional) Enviar email também
      await enviarEmail({
        para: destinatario.email,
        assunto: `Inspeção Pendente - ${alerta.predio.nome}`,
        corpo: `
          Olá ${destinatario.nome},
          
          Você tem uma inspeção pendente:
          
          ${alerta.titulo}
          Prédio: ${alerta.predio.nome}
          Equipamento: ${alerta.equipamento?.tipo_equipamento} #${alerta.equipamento?.numero_sequencial}
          Vencimento: ${formatarData(alerta.data_vencimento)}
          
          Acesse o app para executar a inspeção.
        `
      });
    }
    
    toast({
      title: "Notificações enviadas",
      description: `${destinatarios.length} inspetor(es) notificado(s)`,
    });
  } catch (error) {
    toast({
      title: "Erro ao notificar",
      description: error.message,
      variant: "destructive"
    });
  }
}
```

---

### **5. Adiar Inspeção (Alertas de Inspeção)**

```typescript
async function handleAdiarInspecao(alerta: AlertaComDetalhes, dias: number = 7) {
  try {
    // Calcular nova data
    const novaData = new Date();
    novaData.setDate(novaData.getDate() + dias);
    
    // Atualizar data de vencimento do alerta
    await supabase
      .from('alertas')
      .update({
        data_vencimento: novaData.toISOString().split('T')[0],
        status: 'Ativo'
      })
      .eq('id', alerta.id);
    
    toast({
      title: "Inspeção adiada",
      description: `Nova data de vencimento: ${formatarData(novaData)}`,
    });
    
    // Recarregar lista de alertas
    await carregarAlertas();
  } catch (error) {
    toast({
      title: "Erro ao adiar inspeção",
      description: error.message,
      variant: "destructive"
    });
  }
}
```

---

## 🔔 Sistema de Notificações Push

### Setup de Notificações (Expo):

```typescript
import * as Notifications from 'expo-notifications';
import * as Device from 'expo-device';

// Configurar handler de notificações
Notifications.setNotificationHandler({
  handleNotification: async () => ({
    shouldShowAlert: true,
    shouldPlaySound: true,
    shouldSetBadge: true,
  }),
});

// Registrar para push notifications
async function registrarParaPushNotifications() {
  if (!Device.isDevice) {
    alert('Push notifications só funcionam em dispositivos físicos');
    return;
  }
  
  // Pedir permissão
  const { status: existingStatus } = await Notifications.getPermissionsAsync();
  let finalStatus = existingStatus;
  
  if (existingStatus !== 'granted') {
    const { status } = await Notifications.requestPermissionsAsync();
    finalStatus = status;
  }
  
  if (finalStatus !== 'granted') {
    alert('Permissão de notificações não concedida');
    return;
  }
  
  // Obter token
  const token = (await Notifications.getExpoPushTokenAsync()).data;
  
  // Salvar token no backend (Supabase)
  await supabase
    .from('usuarios_push_tokens')
    .upsert({
      usuario_id: user.id,
      push_token: token,
      dispositivo: Device.modelName,
      updated_at: new Date()
    });
  
  return token;
}

// Enviar notificação
async function enviarNotificacaoPush(dados: {
  usuario_id: string;
  titulo: string;
  mensagem: string;
  dados?: any;
}) {
  // Buscar token do usuário
  const { data: tokenData } = await supabase
    .from('usuarios_push_tokens')
    .select('push_token')
    .eq('usuario_id', dados.usuario_id)
    .single();
  
  if (!tokenData?.push_token) {
    throw new Error('Usuário sem token de push');
  }
  
  // Enviar via Expo Push API
  const message = {
    to: tokenData.push_token,
    sound: 'default',
    title: dados.titulo,
    body: dados.mensagem,
    data: dados.dados,
  };
  
  await fetch('https://exp.host/--/api/v2/push/send', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
    },
    body: JSON.stringify(message),
  });
}
```

### Tipos de Notificação:

```typescript
interface NotificacaoData {
  tipo: 'alerta_critico' | 'alerta_proximo' | 'alerta_inspecao' | 'plano_acao';
  alerta_id?: number;
  plano_acao_id?: number;
  equipamento_id?: number;
  predio_id?: number;
}

// Handler ao clicar na notificação
Notifications.addNotificationResponseReceivedListener(response => {
  const data = response.notification.request.content.data as NotificacaoData;
  
  switch (data.tipo) {
    case 'alerta_critico':
    case 'alerta_proximo':
    case 'alerta_inspecao':
      navigation.navigate('AlertaDetalhes', { id: data.alerta_id });
      break;
    case 'plano_acao':
      navigation.navigate('PlanoAcaoDetalhes', { id: data.plano_acao_id });
      break;
  }
});
```

---

## 🗄️ Estrutura de Dados Completa

### Tabelas Supabase:

```sql
-- ALERTAS
CREATE TABLE alertas (
  id SERIAL PRIMARY KEY,
  empresa_id INTEGER REFERENCES empresas(id),
  predio_id INTEGER REFERENCES predios(id),
  equipamento_id INTEGER REFERENCES equipamentos(id),
  brigadista_id INTEGER REFERENCES brigadistas(id), -- Para alertas de brigadista
  tipo VARCHAR(50) NOT NULL, -- 'Validade', 'Inspeção', 'Manutenção'
  titulo TEXT NOT NULL,
  data_vencimento DATE NOT NULL,
  status VARCHAR(20) DEFAULT 'Ativo', -- 'Ativo', 'Resolvido', 'Ignorado'
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);

-- RESOLUÇÕES DE ALERTAS
CREATE TABLE alertas_resolucoes (
  id SERIAL PRIMARY KEY,
  alerta_id INTEGER REFERENCES alertas(id) ON DELETE CASCADE,
  tipo_resolucao VARCHAR(100), -- 'Realizei manutenção', 'Substituí equipamento', etc
  observacoes TEXT,
  nova_data_validade DATE,
  empresa_responsavel TEXT,
  nota_fiscal_url TEXT,
  usuario_id UUID REFERENCES auth.users(id),
  data_resolucao TIMESTAMP DEFAULT NOW()
);

-- PLANOS DE AÇÃO
CREATE TABLE planos_acao (
  id SERIAL PRIMARY KEY,
  alerta_id INTEGER REFERENCES alertas(id),
  titulo VARCHAR(255) NOT NULL,
  descricao TEXT NOT NULL,
  prioridade VARCHAR(20), -- 'baixa', 'media', 'alta', 'critica'
  prazo_resolucao DATE,
  responsavel_id UUID REFERENCES auth.users(id),
  custo_estimado DECIMAL(10,2),
  status VARCHAR(20) DEFAULT 'pendente', -- 'pendente', 'em_andamento', 'concluido', 'cancelado'
  criado_por UUID REFERENCES auth.users(id),
  data_criacao TIMESTAMP DEFAULT NOW(),
  data_conclusao TIMESTAMP
);

-- TOKENS DE PUSH NOTIFICATIONS
CREATE TABLE usuarios_push_tokens (
  id SERIAL PRIMARY KEY,
  usuario_id UUID REFERENCES auth.users(id),
  push_token TEXT NOT NULL,
  dispositivo TEXT,
  ativo BOOLEAN DEFAULT true,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW(),
  UNIQUE(usuario_id, push_token)
);

-- ÍNDICES PARA PERFORMANCE
CREATE INDEX idx_alertas_empresa_status ON alertas(empresa_id, status);
CREATE INDEX idx_alertas_predio ON alertas(predio_id);
CREATE INDEX idx_alertas_equipamento ON alertas(equipamento_id);
CREATE INDEX idx_alertas_data_vencimento ON alertas(data_vencimento);
CREATE INDEX idx_planos_acao_responsavel ON planos_acao(responsavel_id);
```

### TypeScript Types:

```typescript
// Alerta com detalhes completos
interface AlertaComDetalhes {
  id: number;
  empresa_id: number;
  predio_id: number;
  predio: {
    id: number;
    nome: string;
  };
  equipamento_id?: number;
  equipamento?: {
    id: number;
    tipo_equipamento: string;
    numero_sequencial: number;
    localizacao: string;
  };
  brigadista_id?: number;
  brigadista?: {
    id: number;
    nome_completo: string;
  };
  tipo: 'Validade' | 'Inspeção' | 'Manutenção';
  titulo: string;
  data_vencimento: string;
  status: 'Ativo' | 'Resolvido' | 'Ignorado';
  resolucao?: {
    id: number;
    tipo_resolucao: string;
    observacoes: string;
    data_resolucao: string;
    usuarios: {
      id: string;
      nome: string;
    };
  };
  created_at: string;
  updated_at: string;
}

// Resumo de alertas
interface ResumoAlertas {
  criticos: AlertaComDetalhes[];
  proximos: AlertaComDetalhes[];
  totalAtivos: number;
  totalResolvidos: number;
  totalIgnorados: number;
}

// Filtros de alertas
interface FiltrosAlertas {
  searchTerm?: string;
  status?: 'Ativo' | 'Resolvido' | 'Ignorado';
  tipo?: 'Validade' | 'Inspeção' | 'Manutenção';
  predio_id?: number;
}

// Dados para criar alerta
interface CriarAlertaData {
  empresa_id: number;
  predio_id: number;
  equipamento_id?: number;
  brigadista_id?: number;
  tipo: 'Validade' | 'Inspeção' | 'Manutenção';
  titulo: string;
  data_vencimento: string;
  status?: 'Ativo' | 'Resolvido' | 'Ignorado';
}
```

---

## 🔌 Serviços (API Calls)

```typescript
// ✅ Buscar todos os alertas com filtros
async function buscarAlertas(
  empresaId: number,
  status?: string,
  tipo?: string,
  predioId?: number
): Promise<AlertaComDetalhes[]>

// ✅ Buscar alertas críticos (vencidos ou vencendo em 7 dias)
async function buscarAlertasCriticos(empresaId: number): Promise<AlertaComDetalhes[]>

// ✅ Buscar alertas próximos (vencem em até 30 dias)
async function buscarAlertasProximoVencimento(empresaId: number): Promise<AlertaComDetalhes[]>

// ✅ Buscar detalhes de um alerta específico
async function buscarAlerta(alertaId: number): Promise<AlertaComDetalhes>

// ✅ Criar alerta
async function criarAlerta(dados: CriarAlertaData): Promise<number>

// ✅ Atualizar status do alerta
async function atualizarStatusAlerta(
  alertaId: number, 
  novoStatus: 'Ativo' | 'Resolvido' | 'Ignorado'
): Promise<void>

// ✅ Resolver alerta (com dados de resolução)
async function resolverAlerta(dados: ResolverAlertaData): Promise<void>

// ✅ Criar plano de ação a partir de alerta
async function criarPlanoAcao(dados: CriarPlanoAcaoData): Promise<number>

// ✅ Excluir alerta
async function excluirAlerta(alertaId: number): Promise<void>

// ✅ Gerar alertas automáticos
async function gerarAlertasAutomaticos(empresaId: number): Promise<void>

// ✅ Buscar resumo de alertas
async function buscarResumoAlertas(empresaId: number): Promise<ResumoAlertas>

// ✅ Enviar notificação push
async function enviarNotificacaoPush(dados: {
  usuario_id: string;
  titulo: string;
  mensagem: string;
  dados?: any;
}): Promise<void>

// ✅ Registrar token de push
async function registrarPushToken(usuarioId: string, token: string): Promise<void>
```

---

## 📲 Funcionalidades Mobile Específicas

### 1. **Pull to Refresh**
- Puxar para baixo na lista → Recarregar alertas
- Executar geração automática de alertas

### 2. **Badge de Notificação**
- Mostrar número de alertas críticos no ícone do app
- Atualizar badge ao receber notificação

### 3. **Notificações Push**
- Notificação local quando offline
- Notificação remota quando online
- Deep link para alerta específico

### 4. **Filtros Rápidos**
- Chips clicáveis: [Críticos] [Próximos] [Ativos]
- Aplicar filtro com um toque

### 5. **Ações Rápidas (Swipe)**
- Swipe → [Resolver] [Ignorar] [Excluir]
- Confirmação antes de excluir

---

## ⚠️ Validações e Tratamento de Erros

```typescript
// ERRO: Nenhum inspetor encontrado
if (inspetores.length === 0) {
  throw new Error('Nenhum inspetor atribuído a este prédio. Configure inspetores antes de notificar.');
}

// ERRO: Falha ao enviar notificação
if (!tokenData?.push_token) {
  throw new Error('Usuário sem token de push. Peça ao inspetor para abrir o app e permitir notificações.');
}

// ERRO: Data de validade inválida
if (novaDataValidade < new Date()) {
  throw new Error('Data de validade não pode ser anterior à data atual.');
}

// ERRO: Alerta já resolvido
if (alerta.status === 'Resolvido') {
  throw new Error('Este alerta já foi resolvido anteriormente.');
}

// ERRO: Permissão de notificações negada
if (permissionStatus !== 'granted') {
  toast({
    title: "Permissão necessária",
    description: "Ative as notificações nas configurações do app para receber alertas.",
    variant: "warning"
  });
}
```

---

## 🎨 Componentes Reutilizáveis Necessários

```typescript
// 1. AlertaCard - Card de alerta na lista
<AlertaCard
  alerta={alerta}
  onResolver={() => handleResolver(alerta)}
  onDetalhes={() => navigate(`/alertas/${alerta.id}`)}
  onExecutar={() => handleExecutar(alerta)}
/>

// 2. ResumoCard - Card de resumo (Críticos, Próximos, etc)
<ResumoCard
  tipo="criticos"
  titulo="Críticos"
  valor={5}
  icone="❌"
  cor="red"
  onPress={() => aplicarFiltro('criticos')}
/>

// 3. FiltrosModal - Modal de filtros
<FiltrosModal
  isOpen={showFiltros}
  filtros={filtros}
  onAplicar={(novosFiltros) => aplicarFiltros(novosFiltros)}
  onLimpar={() => limparFiltros()}
  onClose={() => setShowFiltros(false)}
/>

// 4. ResolverRapidoModal - Modal de resolução rápida
<ResolverRapidoModal
  isOpen={showResolverModal}
  alerta={alertaSelecionado}
  onResolver={(dados) => resolverAlerta(dados)}
  onClose={() => setShowResolverModal(false)}
/>

// 5. CriarPlanoModal - Modal de criar plano de ação
<CriarPlanoModal
  isOpen={showPlanoModal}
  alerta={alertaSelecionado}
  onCriar={(dados) => criarPlanoAcao(dados)}
  onClose={() => setShowPlanoModal(false)}
/>

// 6. BadgePrioridade - Badge de prioridade visual
<BadgePrioridade
  dataVencimento={alerta.data_vencimento}
  // Renderiza: "Vencido há 5 dias" com cor vermelha
/>

// 7. NotificacaoBadge - Badge do ícone do app
<NotificacaoBadge
  count={alertasCriticos.length}
/>
```

---

## 🔥 Fluxo Completo de Uso

```
1. Usuário abre app
   ↓
2. Sistema carrega alertas ativos (cache + API)
   ↓
3. Exibe resumo: Críticos (5) | Próximos (12) | Ativos (25)
   ↓
4. Usuário vê lista de alertas
   ↓
5. Pode aplicar filtros (status, tipo, prédio)
   ↓
6. Clica em um alerta para ver detalhes
   ↓
7. Escolhe ação baseada no tipo:
   
   SE VALIDADE:
   - [Resolver Rápido] → Preenche dados → Salva
   - [Criar Plano] → Preenche plano → Cria
   - [Ignorar] → Marca como ignorado
   
   SE INSPEÇÃO:
   - [Executar] → Vai para criar inspeção
   - [Notificar] → Envia push para inspetores
   - [Adiar] → Adia por 7 dias
   
   SE MANUTENÇÃO:
   - [Registrar Manutenção] → Registra manutenção
   - [Criar Plano] → Cria plano detalhado
   ↓
8. Alerta resolvido ou ação executada
   ↓
9. Lista atualizada automaticamente
   ↓
10. Badge do app atualizado
```

---

## 📊 Resumo de Funcionalidades

| Funcionalidade | Obrigatório | Offline | Push |
|----------------|-------------|---------|------|
| Listar alertas | ✅ | ✅ | - |
| Filtros avançados | ✅ | ✅ | - |
| Buscar alertas | ✅ | ✅ | - |
| Resolver rápido | ✅ | ✅ | - |
| Criar plano de ação | ✅ | ✅ | - |
| Executar inspeção | ✅ | ✅ | - |
| Notificar inspetor | ✅ | ❌ | ✅ |
| Adiar inspeção | ✅ | ✅ | - |
| Ignorar alerta | ✅ | ✅ | - |
| Excluir alerta | ✅ | ✅ | - |
| Gerar alertas automáticos | ✅ | ❌ | - |
| Notificações push | ✅ | 🔶 | ✅ |
| Badge do app | 🔶 Fase 2 | - | ✅ |
| Relatórios de alertas | 🔶 Fase 2 | - | - |

**Legenda:**
- ✅ Implementar na Fase 1
- 🔶 Recomendado (Fase 2)
- ❌ Não disponível offline

---

## ✅ Checklist de Implementação

- [ ] Tela de lista de alertas
- [ ] Cards de resumo (Críticos, Próximos, Ativos)
- [ ] Filtros avançados (status, tipo, prédio)
- [ ] Busca em tempo real
- [ ] Detalhes do alerta
- [ ] Modal de resolver rápido
- [ ] Modal de criar plano de ação
- [ ] Ações específicas por tipo (Validade, Inspeção, Manutenção)
- [ ] Executar inspeção a partir de alerta
- [ ] Notificar inspetor (push notifications)
- [ ] Adiar inspeção (7 dias)
- [ ] Ignorar alerta
- [ ] Excluir alerta
- [ ] Gerar alertas automáticos (botão "Atualizar")
- [ ] Setup de push notifications
- [ ] Handler de notificações (deep link)
- [ ] Badge do app (contador)
- [ ] Pull to refresh
- [ ] Cache offline
- [ ] Sincronização automática
- [ ] Tratamento de erros
- [ ] Loading states
- [ ] Feedback visual (toasts/alerts)

---

**📝 Nota Final:** O sistema de alertas é **crítico para a gestão preventiva** de segurança contra incêndio. Alertas não resolvidos podem resultar em **riscos reais**. Priorize clareza visual, facilidade de resolução e notificações confiáveis.

