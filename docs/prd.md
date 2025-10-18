# PRD - EK Fire Guard Mobile App

## 1. Visão Geral do Produto

### 1.1 Contexto

O EK Fire Guard Mobile é uma versão otimizada do sistema web, focada nas necessidades dos inspetores que trabalham em campo realizando inspeções de segurança contra incêndio em prédios.

### 1.2 Objetivos do Produto

- Permitir que inspetores realizem inspeções completas offline
- Sincronização automática quando conectado
- Acesso rápido a roteiros e equipamentos via QR Code
- Interface mobile-first otimizada para uso em campo
- Reduzir tempo de inspeção em 40%

### 1.3 Usuários-Alvo

- **Inspetores**: Profissionais que executam inspeções em campo
- **Técnicos de Segurança**: Supervisores que acompanham inspeções
- **Gestores**: Visualização de alertas e status de inspeções

### 1.4 Stack Tecnológica

- **Framework**: Expo SDK 51+ com React Native
- **Backend**: Supabase (PostgreSQL + Auth + Storage + Realtime)
- **Linguagem**: TypeScript
- **Navegação**: React Navigation 6.x
- **Formulários**: React Hook Form + Zod
- **Estado Global**: React Context API
- **Offline**: AsyncStorage + sincronização automática
- **Câmera**: Expo Camera/Image Picker
- **QR Code**: Expo Barcode Scanner

---

## 2. Funcionalidades Principais

### 2.1 Autenticação e Perfil

**RF-001: Login de Usuário**

- Login via email/senha
- Integração com Supabase Auth
- Armazenar sessão offline
- Renovação automática de token

**RF-002: Recuperação de Senha**

- Solicitar email de recuperação
- Integração com Supabase resetPasswordForEmail

**RF-003: Perfil do Usuário**

- Visualizar dados do usuário logado
- Exibir empresa vinculada
- Logout com limpeza de cache

**RF-004: Controle de Acesso por Role**

- Inspetores veem apenas dados atribuídos a eles
- Técnicos e gestores têm visualização ampla

---

### 2.2 CRUD de Prédios

**RF-005: Listar Prédios**

- Listar prédios atribuídos ao inspetor
- Busca por nome/endereço
- Filtros por status (Aprovado, Tramitação)
- Cache offline da lista

**RF-006: Visualizar Detalhes do Prédio**

- Informações completas (nome, endereço, características)
- Medidas de segurança implementadas
- Equipamentos instalados (resumo)
- Documentos anexados
- Fotos do prédio

**RF-007: Criar Prédio**

- Formulário multi-step (7 etapas):

        1. Informações básicas
        2. Processo e alvará
        3. Endereço
        4. Características gerais
        5. Medidas de segurança
        6. Sistema de alarme
        7. Fotos e documentos

- Captura de fotos via câmera
- Upload de documentos
- Validação por etapa
- Salvar rascunho offline

**RF-008: Editar Prédio**

- Mesma interface de criação
- Pre-preencher dados existentes
- Atualização offline com sync posterior

**RF-009: Excluir Prédio**

- Soft delete (arquivamento)
- Confirmação obrigatória
- Apenas se não houver inspeções vinculadas

---

### 2.3 CRUD de Roteiros de Inspeção

**RF-010: Listar Roteiros**

- Roteiros atribuídos ao inspetor
- Filtro por prédio
- Exibir total de equipamentos
- Status (ativo/inativo)
- Cache offline

**RF-011: Visualizar Detalhes do Roteiro**

- Nome, descrição, prédio
- Lista de equipamentos ordenada
- Mapa/sequência visual (se coordenadas disponíveis)
- Histórico de inspeções realizadas

**RF-012: Criar Roteiro**

- Selecionar prédio
- Nome e descrição
- Adicionar equipamentos via:
        - Seleção manual da lista
        - Escaneamento de QR Code
- Definir ordem de sequência (drag-and-drop)
- Adicionar observações por equipamento
- Salvar rascunho offline

**RF-013: Editar Roteiro**

- Alterar nome/descrição
- Adicionar/remover equipamentos
- Reordenar sequência
- Sync automático quando online

**RF-014: Excluir Roteiro**

- Apenas se não houver inspeções em andamento
- Confirmação obrigatória
- Arquivamento ao invés de exclusão física

---

### 2.4 Sistema de Inspeções

**RF-015: Iniciar Inspeção**

- Selecionar roteiro ou equipamento individual
- Escolher periodicidade (mensal, bimestral, etc.)
- Adicionar observações iniciais
- Gerar lista de perguntas automaticamente
- Funciona 100% offline

**RF-016: Executar Inspeção**

- Interface passo-a-passo:

        1. Localizar equipamento (QR Code ou busca)
        2. Responder perguntas (conforme/não conforme)
        3. Capturar fotos de evidência
        4. Adicionar observações
        5. Registrar ações corretivas

- Indicador de progresso
- Salvar estado a cada resposta
- Pausar e retomar inspeção
- Timer para ações com tempo definido

**RF-017: Ações do Roteiro**

- Executar ações antes/depois de equipamentos
- Timer para testes (ex: iluminação emergência)
- Marcar como bem-sucedida ou falha
- Anexar fotos de execução
- Relatos opcionais

**RF-018: Registrar Não Conformidades**

- Detectar automaticamente ao marcar "não conforme"
- Capturar foto obrigatória (se configurado)
- Sugerir ação corretiva
- Definir prioridade (baixa, média, alta, crítica)
- Estimar prazo e custo
- Atribuir responsável

**RF-019: Finalizar Inspeção**

- Resumo de conformidades/não conformidades
- Observações finais
- Assinatura digital (opcional)
- Gerar relatório PDF
- Sincronizar dados com servidor

**RF-020: Listar Inspeções**

- Histórico de inspeções realizadas
- Filtros por data, roteiro, prédio, status
- Visualizar relatórios gerados
- Reabrir inspeções em andamento

**RF-021: Relatório de Inspeção**

- Visualizar detalhes completos
- Equipamentos inspecionados
- Respostas por pergunta
- Fotos de evidência
- Não conformidades geradas
- Exportar/compartilhar PDF

---

### 2.5 Sistema de Alertas

**RF-022: Listar Alertas**

- Alertas ativos da empresa
- Categorias:
        - Validades vencidas (extintores, alvarás)
        - Inspeções atrasadas
        - Manutenções pendentes
- Filtros por tipo, prédio, criticidade
- Ordenação por vencimento

**RF-023: Visualizar Detalhes do Alerta**

- Informações completas
- Equipamento/prédio relacionado
- Data de vencimento
- Ações sugeridas
- Histórico de resolução

**RF-024: Resolver Alerta**

- Marcar como resolvido
- Ações executadas:
        - Realizar inspeção rápida
        - Registrar manutenção
        - Atualizar validade
- Anexar comprovantes
- Registro automático no histórico

**RF-025: Notificações Push**

- Alertas críticos (vencimento iminente)
- Novas atribuições de inspeção
- Lembretes de inspeções agendadas
- Funciona mesmo offline (local notifications)

---

### 2.6 Funcionalidades Offline

**RF-026: Cache Inteligente**

- Armazenar dados essenciais localmente:
        - Prédios atribuídos
        - Roteiros ativos
        - Inspeções em andamento
        - Perguntas de inspeção
- Sincronização incremental

**RF-027: Sincronização Automática**

- Background sync quando online
- Fila de operações pendentes
- Resolução automática de conflitos
- Indicador visual de status de sync

**RF-028: Modo Offline Completo**

- Todas funcionalidades principais funcionam offline
- Banner informativo quando offline
- Feedback de operações pendentes

**RF-029: Upload de Arquivos Offline**

- Captura de fotos funciona offline
- Armazenamento local temporário
- Upload automático quando online
- Retry automático em caso de falha

---

### 2.7 Recursos Adicionais

**RF-030: Escaneamento de QR Code**

- Escanear QR Code de equipamentos
- Identificação instantânea
- Adicionar ao roteiro
- Iniciar inspeção direta

**RF-031: Captura de Fotos**

- Acesso à câmera do dispositivo
- Galeria de fotos
- Compressão automática
- Múltiplas fotos por inspeção

**RF-032: Geolocalização**

- Registrar localização ao iniciar inspeção
- Validar proximidade com prédio
- Mapa de equipamentos (futuro)

**RF-033: Busca Global**

- Buscar por prédios, roteiros, equipamentos
- Sugestões em tempo real
- Histórico de buscas

---

## 3. Arquitetura e Estrutura

### 3.1 Estrutura de Pastas

```
ek-fire-guard-mobile/
├── app.json                 # Configuração Expo
├── App.tsx                  # Entry point
├── src/
│   ├── components/          # Componentes reutilizáveis
│   │   ├── common/          # Button, Input, Card, etc
│   │   ├── forms/           # FormInput, FormSelect, etc
│   │   ├── predios/         # Componentes de prédios
│   │   ├── roteiros/        # Componentes de roteiros
│   │   ├── inspecoes/       # Componentes de inspeções
│   │   └── alertas/         # Componentes de alertas
│   ├── config/              # Configurações
│   │   ├── supabase.ts      # Cliente Supabase
│   │   └── constants.ts     # Constantes globais
│   ├── contexts/            # React Context
│   │   ├── AuthContext.tsx
│   │   ├── OfflineContext.tsx
│   │   └── SyncContext.tsx
│   ├── hooks/               # Custom hooks
│   │   ├── useAuth.ts
│   │   ├── useOffline.ts
│   │   ├── useSync.ts
│   │   └── useCamera.ts
│   ├── navigation/          # React Navigation
│   │   ├── RootNavigator.tsx
│   │   ├── AuthStack.tsx
│   │   ├── MainTabs.tsx
│   │   └── types.ts
│   ├── screens/             # Telas do app
│   │   ├── auth/
│   │   ├── home/
│   │   ├── predios/
│   │   ├── roteiros/
│   │   ├── inspecoes/
│   │   ├── alertas/
│   │   └── perfil/
│   ├── services/            # Serviços de API
│   │   ├── auth.service.ts
│   │   ├── predio.service.ts
│   │   ├── roteiro.service.ts
│   │   ├── inspecao.service.ts
│   │   ├── alerta.service.ts
│   │   ├── storage.service.ts
│   │   └── offline.service.ts
│   ├── types/               # TypeScript types
│   │   ├── user.types.ts
│   │   ├── predio.types.ts
│   │   ├── roteiro.types.ts
│   │   ├── inspecao.types.ts
│   │   └── alerta.types.ts
│   └── utils/               # Utilitários
│       ├── validation.ts
│       ├── formatters.ts
│       └── date.ts
└── assets/                  # Imagens, fontes, etc
```

### 3.2 Navegação

```
RootNavigator
├── AuthStack (não autenticado)
│   ├── Login
│   └── ForgotPassword
└── MainTabs (autenticado)
    ├── Home (Stack)
    │   └── HomeScreen
    ├── Prédios (Stack)
    │   ├── ListaPredios
    │   ├── DetalhesPredio
    │   ├── CriarPredio
    │   └── EditarPredio
    ├── Roteiros (Stack)
    │   ├── ListaRoteiros
    │   ├── DetalhesRoteiro
    │   ├── CriarRoteiro
    │   └── EditarRoteiro
    ├── Inspeções (Stack)
    │   ├── ListaInspecoes
    │   ├── IniciarInspecao
    │   ├── ExecutarInspecao
    │   ├── FinalizarInspecao
    │   └── RelatorioInspecao
    ├── Alertas (Stack)
    │   ├── ListaAlertas
    │   └── DetalhesAlerta
    └── Perfil (Stack)
        └── PerfilScreen
```

### 3.3 Integração com Supabase

**Configuração do Cliente**

```typescript
// src/config/supabase.ts
import { createClient } from '@supabase/supabase-js'
import AsyncStorage from '@react-native-async-storage/async-storage'

const supabaseUrl = process.env.EXPO_PUBLIC_SUPABASE_URL!
const supabaseAnonKey = process.env.EXPO_PUBLIC_SUPABASE_ANON_KEY!

export const supabase = createClient(supabaseUrl, supabaseAnonKey, {
  auth: {
    storage: AsyncStorage,
    autoRefreshToken: true,
    persistSession: true,
    detectSessionInUrl: false,
  },
})
```

**Tabelas do Supabase Utilizadas**

- `usuarios` - Autenticação e perfis
- `empresas` - Dados das empresas
- `predios` - Cadastro de prédios
- `predio_enderecos` - Endereços
- `predio_caracteristicas` - Características
- `predio_medidas_seguranca` - Medidas de segurança
- `sistemas_seguranca` - Sistemas instalados
- `equipamentos` - Equipamentos
- `roteiros_inspecao` - Roteiros
- `roteiro_itens` - Itens dos roteiros
- `inspecoes` - Inspeções realizadas
- `inspecao_itens` - Itens inspecionados
- `inspecoes_respostas` - Respostas das perguntas
- `perguntas_inspecao` - Banco de perguntas
- `alertas` - Sistema de alertas
- `nao_conformidades` - Não conformidades
- `acoes_roteiro` - Ações dos roteiros
- `acoes_roteiro_execucao` - Execução das ações

---

## 4. Requisitos Não Funcionais

### 4.1 Performance

- **RNF-001**: Inicialização do app < 3 segundos
- **RNF-002**: Transição entre telas < 200ms
- **RNF-003**: Sincronização incremental (não recarregar tudo)
- **RNF-004**: Compressão de imagens automática (max 1MB)

### 4.2 Usabilidade

- **RNF-005**: Interface mobile-first, touch-friendly
- **RNF-006**: Feedback visual para todas ações
- **RNF-007**: Mensagens de erro claras em português
- **RNF-008**: Modo escuro opcional

### 4.3 Segurança

- **RNF-009**: Autenticação via Supabase Auth (JWT)
- **RNF-010**: Row Level Security (RLS) no banco
- **RNF-011**: Dados sensíveis criptografados
- **RNF-012**: Sessão expira após 7 dias

### 4.4 Offline

- **RNF-013**: 100% funcional offline (inspeções)
- **RNF-014**: Sincronização automática em background
- **RNF-015**: Resolução de conflitos automática
- **RNF-016**: Feedback claro de status de sync

### 4.5 Compatibilidade

- **RNF-017**: Android 8.0+ (API 26+)
- **RNF-018**: iOS 13.4+
- **RNF-019**: Suporte a tablets (layout responsivo)

---

## 5. Fluxos de Usuário Principais

### 5.1 Fluxo: Realizar Inspeção de Roteiro

```
1. Login no app
2. Navegar para "Inspeções"
3. Clicar em "Iniciar Inspeção"
4. Selecionar Prédio → Roteiro
5. Escolher periodicidade (Mensal, Bimestral, etc.)
6. Confirmar início
7. PARA CADA equipamento do roteiro:
   a. Escanear QR Code (opcional)
   b. Confirmar equipamento
   c. Executar ações "antes" (se houver)
   d. Responder perguntas:
      - Marcar conforme/não conforme
      - Adicionar observações
      - Capturar fotos (se obrigatório)
   e. Se não conforme:
      - Descrever problema
      - Sugerir ação corretiva
      - Definir prioridade
   f. Executar ações "depois" (se houver)
8. Visualizar resumo
9. Adicionar observações finais
10. Finalizar inspeção
11. Sincronizar (se online) ou manter offline
```

### 5.2 Fluxo: Criar Roteiro

```
1. Navegar para "Roteiros"
2. Clicar em "Criar Roteiro"
3. Passo 1: Informações Básicas
   - Nome do roteiro
   - Selecionar prédio
   - Descrição (opcional)
4. Passo 2: Adicionar Equipamentos
   - Opção A: Selecionar da lista
   - Opção B: Escanear QR Code
5. Passo 3: Definir Ordem
   - Arrastar e soltar para ordenar
   - Adicionar observações por equipamento
6. Revisar e Salvar
7. Sincronizar (se online)
```

### 5.3 Fluxo: Resolver Alerta de Validade Vencida

```
1. Receber notificação de alerta crítico
2. Abrir app → Navegar para "Alertas"
3. Ver alerta "Extintor EXT-001 - Validade vencida"
4. Clicar no alerta
5. Ver detalhes:
   - Equipamento: Extintor EXT-001
   - Validade: 15/09/2024 (vencido)
   - Prédio: Edifício ABC
6. Opções de resolução:
   - "Realizar Inspeção Rápida"
   - "Registrar Manutenção"
   - "Atualizar Validade"
7. Escolher "Registrar Manutenção"
8. Preencher:
   - Data de recarga
   - Nova validade
   - Empresa responsável
   - Anexar nota fiscal
9. Salvar
10. Alerta marcado como "Resolvido"
11. Sincronizar
```

---

## 6. Design e Interface

### 6.1 Paleta de Cores

- **Primária**: #0F172A (azul escuro)
- **Secundária**: #10B981 (verde sucesso)
- **Alerta**: #F59E0B (amarelo aviso)
- **Erro**: #EF4444 (vermelho erro)
- **Background**: #F9FAFB (cinza claro)
- **Texto**: #1F2937 (cinza escuro)

### 6.2 Componentes Principais

- **Button**: Primário, Secundário, Outline, Danger
- **Card**: Container de conteúdo com sombra
- **Input**: Text, Select, Date, Camera
- **Modal**: Bottom sheet estilo nativo
- **StatusBadge**: Conforme, Não conforme, Pendente
- **ProgressBar**: Indicador de progresso de inspeção
- **OfflineBanner**: Banner fixo indicando status offline
- **SyncIndicator**: Ícone animado de sincronização

### 6.3 Ícones

- Biblioteca: **Expo Vector Icons** (Ionicons)
- Exemplos:
        - Home: `home-outline`
        - Prédios: `business-outline`
        - Roteiros: `list-outline`
        - Inspeções: `clipboard-outline`
        - Alertas: `notifications-outline`
        - Perfil: `person-outline`
        - QR Code: `qr-code-outline`
        - Câmera: `camera-outline`

---

## 7. Cronograma de Desenvolvimento

### Fase 1: Setup e Autenticação (1 semana)

- Configurar projeto Expo
- Integração Supabase Auth
- Telas de login/recuperação senha
- Context de autenticação

### Fase 2: CRUD de Prédios (2 semanas)

- Listar prédios
- Visualizar detalhes
- Formulário multi-step de criação
- Upload de fotos
- Cache offline

### Fase 3: CRUD de Roteiros (2 semanas)

- Listar roteiros
- Criar/editar roteiros
- Seleção de equipamentos
- QR Code scanner
- Ordenação drag-and-drop

### Fase 4: Sistema de Inspeções (3 semanas)

- Iniciar inspeção
- Interface de execução
- Perguntas dinâmicas
- Captura de evidências
- Registro de não conformidades
- Finalização e relatório

### Fase 5: Sistema de Alertas (1 semana)

- Listar alertas
- Filtros e ordenação
- Resolução de alertas
- Notificações push

### Fase 6: Offline e Sincronização (2 semanas)

- Implementar cache offline
- Sincronização automática
- Resolução de conflitos
- Testes offline extensivos

### Fase 7: Testes e Ajustes (1 semana)

- Testes em dispositivos reais
- Correção de bugs
- Otimização de performance
- Ajustes de UX

**Total Estimado**: 12 semanas (3 meses)

---

## 8. Métricas de Sucesso

### 8.1 KPIs Técnicos

- Taxa de sincronização bem-sucedida: > 99%
- Tempo médio de sincronização: < 10 segundos
- Crash-free rate: > 99.5%
- App size: < 50MB

### 8.2 KPIs de Negócio

- Redução de tempo de inspeção: 40%
- Taxa de adoção por inspetores: > 80%
- Inspeções realizadas offline: > 60%
- NPS (Net Promoter Score): > 50

### 8.3 KPIs de Usabilidade

- Tempo para realizar primeira inspeção: < 5 minutos
- Taxa de erro em formulários: < 5%
- Satisfação do usuário: > 4.5/5

---

## 9. Riscos e Mitigações

| Risco | Probabilidade | Impacto | Mitigação |

|-------|--------------|---------|-----------|

| Conflitos de sincronização offline | Média | Alto | Implementar resolução automática baseada em timestamp |

| Performance com muitos equipamentos | Média | Médio | Paginação e lazy loading |

| Tamanho de imagens impacta storage | Alta | Médio | Compressão automática e upload incremental |

| Limitações de RLS no Supabase | Baixa | Alto | Testar RLS extensivamente, fallback para validação no app |

| Problemas de compatibilidade Android/iOS | Média | Médio | Testar em dispositivos reais desde fase inicial |

---

## 10. Próximos Passos

1. **Aprovação do PRD** pelo cliente
2. **Setup do ambiente** de desenvolvimento
3. **Design de UI/UX** (mockups e protótipos)
4. **Configuração do Supabase** (RLS policies, Storage buckets)
5. **Início do desenvolvimento** seguindo cronograma

---

## 11. Apêndices

### 11.1 Glossário

- **RLS**: Row Level Security - Segurança a nível de linha no PostgreSQL
- **JWT**: JSON Web Token - Token de autenticação
- **QR Code**: Quick Response Code - Código de barras 2D
- **Sync**: Sincronização de dados
- **Offline-first**: Arquitetura que prioriza funcionamento offline

### 11.2 Referências

- Documentação Expo: https://docs.expo.dev/
- Documentação Supabase: https://supabase.com/docs
- React Navigation: https://reactnavigation.org/
- Template base: expo-firebase-starter (adaptado para Supabase)