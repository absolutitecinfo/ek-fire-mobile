# 📋 CRUD de Prédios - Especificação Completa para Mobile

## 🎯 Objetivo
Replicar **TODAS** as funcionalidades do cadastro de prédios da versão web no mobile, mantendo a mesma lógica de negócio, validações e fluxo de trabalho.

---

## 📊 Visão Geral do Formulário

O cadastro de prédios é dividido em **6 abas/etapas**:

1. **Informações Básicas** - Nome, processo, alvará, ART de projeto
2. **Fotos do Prédio** - Upload de até 10 fotos
3. **Endereço** - Localização completa com busca por CEP
4. **Características** - Ocupação, CNAE, dimensões físicas
5. **Medidas de Segurança** - Sistemas obrigatórios e opcionais
6. **Documentos Diversos** - Declarações opcionais (CLCB, etc)

---

## 🔐 Validações Obrigatórias

### Aba 0: Informações Básicas
```typescript
// SEMPRE OBRIGATÓRIO:
- Nome do prédio

// SE possuiProcesso = true:
- Tipo de processo (dropdown: "PPCI Completo", "PSPCI risco médio", "PSPCI risco baixo", "Evento temporário")
- Número do processo
- Número da ART de projeto *OBRIGATÓRIO*
- Upload documento ART de projeto *OBRIGATÓRIO*

// SE possuiProcesso = true E status = "aprovado":
- Data de aprovação
- Upload certificado de aprovação *OBRIGATÓRIO*
- Upload plantas aprovadas *OBRIGATÓRIO* (múltiplos arquivos)

// SE temAlvara = true:
- Validade do alvará (data)
- Upload documento do alvará *OBRIGATÓRIO*
```

**Campos Opcionais:**
- Data de protocolo
- Data de visita técnica
- Data de obtenção do alvará
- Observações do processo (textarea)

### Aba 2: Endereço
```typescript
// SEMPRE OBRIGATÓRIO:
- Rua/Avenida
- Número
- Bairro
- Cidade
- Estado (dropdown estados brasileiros)

// OPCIONAL:
- CEP (mas se preenchido, busca automática via ViaCEP)
- Divisão/Local (dropdown das divisões da empresa)
```

**Funcionalidade ViaCEP:**
- Ao digitar CEP válido (8 dígitos), preenche automaticamente: rua, bairro, cidade, estado
- Máscara: `00000-000`
- API: `https://viacep.com.br/ws/{cep}/json/`

### Aba 3: Características
```typescript
// SEMPRE OBRIGATÓRIO:
- Ocupação (string livre)
- Grau de risco (dropdown: "baixo", "medio", "alto")
- Área total (m²) - aceita vírgula como decimal
- População total (número inteiro)
- Pavimentos acima (número)
- Pavimentos abaixo (número)
- Altura descendente (m) - aceita vírgula
- Altura ascendente (m) - aceita vírgula

// OPCIONAL:
- Código CNAE (array, pode adicionar múltiplos)
- Possui subsolo (boolean)
- Riscos específicos (textarea)
```

**Funcionalidade CNAE:**
- Busca automática na base do IBGE ao digitar 7 dígitos
- Formato: `0000-0/00` (exemplo: `4711-3/01`)
- Preenche descrição automaticamente
- Pode adicionar múltiplos CNAEs
- API: Base local `cnaeDatabase.ts` com 1.332 CNAEs

### Aba 4: Medidas de Segurança
```typescript
// SEMPRE OBRIGATÓRIAS (5 medidas):
1. Extintores de Incêndio
2. Sinalização de Emergência
3. Iluminação de Emergência
4. Brigada de Incêndio
5. Saída de Emergência

// ADICIONAIS (23 medidas opcionais):
- Alarme de Incêndio
- Detecção de Incêndio
- Hidrantes e Mangotinhos
- Isolamento de Risco
- Plano de Emergência
- Acesso de Viaturas
- Compartimentação Horizontal
- Compartimentação Vertical
- Controle de Materiais
- Chuveiros Automáticos
- Segurança Estrutural
- Análise de Riscos
- Aspersores de Água
- Controle de Fumaça
- Controle de Pó
- Controle de Temperatura
- Fontes de Ignição
- Hidrante Urbano
- Plano de Limpeza
- Sistema de Abafamento
- Sistema de Alívio de Explosão
- Sistema de Espuma
- Sistema de Proteção SPDA
- Resfriamento
```

**Medidas com Cabeçalho (Especificações Técnicas):**
Algumas medidas requerem configuração adicional após salvar o prédio:
- Extintores, Hidrantes, Alarme, etc.
- Exibe alerta: "Após salvar, você poderá configurar os detalhes desta medida"

**Medidas Compensatórias:**
```typescript
// SE possuiLaudoInviabilidade = true:
- Upload laudo de inviabilidade *OBRIGATÓRIO*
- Array de medidas compensatórias (mínimo 1) *OBRIGATÓRIO*
  - Cada medida tem: descricao (textarea)
```

**ART/RRT de Execução:**
```typescript
// SE status = "aprovado":
- Array de ARTs de execução (mínimo 1) *OBRIGATÓRIO*
  - Número da ART
  - Tipo: "total" ou "parcial"
  - SE tipo = "parcial":
    - Selecionar medidas cobertas (checkbox múltiplo)
    - Validar que não há sobreposição com outras ARTs
  - Upload documento da ART *OBRIGATÓRIO*

// REGRAS:
1. Só pode ter 1 ART total OU múltiplas ARTs parciais
2. ARTs parciais não podem cobrir mesmas medidas
3. Todas as medidas ativas devem estar cobertas por pelo menos 1 ART
4. Se ART parcial cobre todas as medidas, sugerir mudar para "total"
```

### Aba 1: Fotos do Prédio
```typescript
// OPCIONAL (máximo 10 fotos):
- Upload via câmera ou galeria
- Primeira foto = foto principal (automático)
- Pode reordenar fotos
- Pode marcar qualquer foto como principal
- Compressão automática antes do upload
```

### Aba 5: Documentos Diversos
```typescript
// TODOS OPCIONAIS:
- Declaração de tramitação PPCI
- Declaração de isenção PPCI
- CLCB (Certificado de Licença do Corpo de Bombeiros)
- Outros documentos relevantes
```

---

## 🔄 Fluxo de Salvamento

### 1. Validação por Aba
Ao clicar em "Próximo", valida apenas a aba atual:
- Aba 0: Informações básicas
- Aba 2: Endereço
- Aba 3: Características
- Aba 4: Medidas de segurança

### 2. Validação Final (ao salvar)
Valida TODAS as abas obrigatórias e exibe erros específicos:
```
"Formulário incompleto - Por favor, preencha os seguintes campos:
- Informações Básicas: Nome do prédio, Tipo de processo
- Endereço: Bairro, Cidade
- Características: Área total
- Medidas de Segurança: ART de execução"
```

### 3. Ordem de Salvamento
```typescript
1. Inserir prédio principal → retorna predio_id
2. Inserir endereço
3. Inserir processo
4. Inserir características
5. Inserir medidas de segurança
6. Inserir ARTs de execução
7. Inserir sistema de alarme (se houver)
8. Upload e vincular documentos
9. Upload e vincular fotos
10. Atualizar status e retornar sucesso
```

### 4. Após Salvamento
- Exibe mensagem: "Prédio cadastrado com sucesso! Configure as especificações das medidas de segurança abaixo."
- Redireciona para Aba 4 (Medidas) para configurar cabeçalhos
- Mostra dropdown "Adicionar Equipamento" no topo

---

## 📱 Adaptações para Mobile

### Navegação entre Abas
**WEB**: Sidebar com lista de abas  
**MOBILE**: 
- Tab horizontal superior (swipeable)
- OU Wizard com steps no topo
- OU Accordion expansível

### Upload de Fotos
**WEB**: Drag-and-drop + file input  
**MOBILE**:
- Botão "Tirar Foto" (abre câmera)
- Botão "Escolher da Galeria"
- Preview thumbnail
- Compressão antes do upload (Expo ImageManipulator)

### Upload de Documentos
**WEB**: File input múltiplo  
**MOBILE**:
- Expo DocumentPicker
- Suporta PDF, DOCX, imagens
- Validação de tamanho (max 10MB por arquivo)

### Busca de CEP
**WEB**: Input + fetch  
**MOBILE**:
- Mesmo funcionamento
- Loading indicator durante busca
- Toast em caso de erro

### Busca de CNAE
**WEB**: Input + base local  
**MOBILE**:
- Mesma base local (importar `cnaeDatabase.ts`)
- Input com máscara
- Autocomplete/suggestions

### Seleção de Medidas (ART Parcial)
**WEB**: Checkboxes em scroll  
**MOBILE**:
- Modal bottom sheet
- Checkboxes touch-friendly (min 44px)
- Busca/filtro no topo

---

## 🗂️ Estrutura de Dados

### Tipo Principal
```typescript
interface CadastroPredioData {
  // Informações Básicas
  nome: string;
  possuiProcesso: boolean;
  tipoProcesso?: string;
  numeroProcesso?: string;
  temAlvara: boolean;
  validadeAlvara?: string;
  numeroArtProjeto?: string;
  
  // Histórico do Processo
  dataProtocolo?: string;
  dataVisitaTecnica?: string;
  dataAlvara?: string;
  observacoesProcesso?: string;
  
  // Status
  status: "tramitacao" | "aprovado";
  dataAprovacao?: string;
  
  // Endereço
  endereco: {
    cep?: string;
    rua: string;
    numero: string;
    bairro: string;
    cidade: string;
    estado: string;
    divisao_id?: number;
  };
  
  // Características
  ocupacao: string;
  codigoCnae: Array<{ codigo: string; descricao: string }>;
  grauRisco: "baixo" | "medio" | "alto";
  areaTotalM2: string; // Aceita vírgula
  pavimentosAcima: string;
  pavimentosAbaixo: string;
  alturaDescendente: string; // Aceita vírgula
  alturaAscendente: string; // Aceita vírgula
  populacaoTotal: string;
  possuiSubsolo: boolean;
  riscosEspecificos?: string;
  
  // Medidas Compensatórias
  possuiLaudoInviabilidade: boolean;
  medidasCompensatorias?: Array<{ descricao: string }>;
  
  // Medidas de Segurança (28 booleans)
  extintoresIncendio: boolean;
  sinalizacaoEmergencia: boolean;
  iluminacaoEmergencia: boolean;
  brigadaIncendio: boolean;
  saidaEmergencia: boolean;
  alarmeIncendio: boolean;
  deteccaoIncendio: boolean;
  hidrantesMangotinhos: boolean;
  isolamentoRisco: boolean;
  planoEmergencia: boolean;
  acessoViaturas: boolean;
  compartimentacaoHorizontal: boolean;
  compartimentacaoVertical: boolean;
  controleMateriais: boolean;
  chuveirosAutomaticos: boolean;
  segurancaEstrutural: boolean;
  analiseRiscos: boolean;
  aspersoresAgua: boolean;
  controleFumaca: boolean;
  controlePo: boolean;
  controleTemperatura: boolean;
  fontesIgnicao: boolean;
  hidranteUrbano: boolean;
  planoLimpeza: boolean;
  sistemaAbafamento: boolean;
  sistemaAlivioExplosao: boolean;
  sistemaEspuma: boolean;
  sistemaProtecaoSPDA: boolean;
  resfriamento: boolean;
  
  // ARTs de Execução
  artExecucao?: Array<{
    numero: string;
    tipo: "total" | "parcial";
    medidasCobertas?: string[];
  }>;
  
  // Fotos
  fotos?: PhotoData[];
}
```

### Tabelas do Supabase
```sql
-- Principais
predios (id, empresa_id, nome, created_at, updated_at)
predio_enderecos (id, predio_id, rua, numero, bairro, cidade, estado, divisao_id)
predio_processos (id, predio_id, possui_processo, tipo, numero, status, data_aprovacao, validade_alvara, numero_art_projeto, data_protocolo, data_visita_tecnica, data_alvara, observacoes_processo, tem_alvara)
predio_caracteristicas (id, predio_id, ocupacao, codigos_cnae, area, populacao, pavimentos_acima, pavimentos_abaixo, altura_descendente, altura_ascendente, risco, possui_subsolo, riscos_especificos, possui_laudo_inviabilidade, medidas_compensatorias)
predio_medidas_seguranca (id, predio_id, + 28 campos boolean das medidas)
art_execucao (id, predio_id, numero, tipo, medidas_cobertas)
sistemas_seguranca (id, predio_id, tipo_sistema, configuracao_alarme)
documentos (id, predio_id, tipo_documento, descricao, data_validade)
documento_anexos (id, documento_id, url_arquivo, nome_arquivo)
predio_fotos (id, predio_id, url_arquivo, nome_arquivo, descricao, is_principal, ordem)
```

---

## 🎨 Componentes Customizados Necessários

### 1. InputCep
```typescript
// Props
value: string
onChange: (value: string) => void
onAddressFound: (address: { rua, bairro, cidade, estado }) => void

// Funcionalidades
- Máscara: 00000-000
- Busca automática na API ViaCEP
- Loading indicator
- Tratamento de erro (CEP não encontrado)
```

### 2. InputCnae
```typescript
// Props
value: string
onChange: (value: string) => void
onDescriptionFound: (descricao: string) => void

// Funcionalidades
- Máscara: 0000-0/00
- Busca na base local (cnaeDatabase.ts)
- Autocomplete com sugestões
- Validação de formato
```

### 3. PhotoUpload
```typescript
// Props
photos: PhotoData[]
onPhotosChange: (photos: PhotoData[]) => void
maxPhotos: number
required: boolean

// Funcionalidades
- Tirar foto (câmera)
- Escolher da galeria
- Reordenar (drag/long-press)
- Marcar como principal
- Remover foto
- Preview fullscreen
- Compressão automática
```

### 4. FileUpload
```typescript
// Props
label: string
description: string
accept: string
files: File[]
onFilesChange: (files: File[]) => void
multiple: boolean
required: boolean

// Funcionalidades
- Expo DocumentPicker
- Preview de arquivos
- Validação de tipo
- Validação de tamanho
- Remove arquivo
```

### 5. MedidaSegurancaCard
```typescript
// Props
medida: ConfigMedidaSeguranca
checked: boolean
onChange: (checked: boolean) => void
obrigatoria: boolean
requerCabecalho: boolean

// Layout
[Switch] | Título | Badge "OBRIGATÓRIO"
          Descrição (opcional)
          
// Se requerCabecalho E checked:
- Exibe alerta: "Após salvar, configure os detalhes"
```

---

## ⚙️ Serviços (predio.service.ts)

### Funções Principais
```typescript
// Salvar novo prédio
salvarPredio(
  data: CadastroPredioData, 
  files: Record<string, File[]>,
  empresaId?: number
): Promise<{ success: boolean; predioId: number; message: string }>

// Buscar prédio completo para edição
buscarPredioCompleto(predioId: number): Promise<PredioCompletoData>

// Atualizar prédio existente
atualizarPredio(
  predioId: number,
  data: CadastroPredioData,
  files: Record<string, File[]>
): Promise<{ success: boolean; predioId: number; message: string }>

// Deletar prédio (soft delete)
deletarPredio(predioId: number): Promise<void>

// Upload de fotos
uploadPredioFotos(predioId: number, fotos: PhotoData[]): Promise<PredioFoto[]>

// Buscar fotos do prédio
buscarFotosPredio(predioId: number): Promise<PredioFoto[]>

// Atualizar fotos (smart update - não duplica)
atualizarFotosPredio(predioId: number, fotos: PhotoData[]): Promise<PredioFoto[]>

// Buscar documentos
buscarDocumentosPredio(predioId: number): Promise<DocumentoPredio[]>

// Buscar resumo de equipamentos
buscarResumoEquipamentos(predioId: number): Promise<ResumoEquipamentos>
```

### Lógica de Upload de Arquivos
```typescript
// 1. Upload para Supabase Storage (bucket: 'documentos')
// 2. Obter URL pública
// 3. Criar registro em 'documentos'
// 4. Criar registros em 'documento_anexos'

// Estrutura de pastas no Storage:
// /documentos/predio-{id}/{tipo}/{timestamp}-{random}.{ext}
// Exemplo: /documentos/predio-123/alvara/1705843200000-a1b2c3.pdf
```

---

## 🐛 Tratamento de Erros

### Erros Comuns
```typescript
// 1. Usuário não autenticado
if (!user) {
  toast({
    title: "Acesso negado",
    description: "Você precisa estar logado para cadastrar prédios.",
    variant: "destructive",
  });
  navigate('/auth');
}

// 2. Empresa não encontrada
if (!empresaId) {
  throw new Error('Usuário não encontrado ou sem empresa associada');
}

// 3. Upload de arquivo falhou
catch (uploadError) {
  console.error(`Erro no upload de ${tipo}:`, uploadError);
  // Continue com outros uploads
}

// 4. CEP não encontrado
if (error na busca ViaCEP) {
  toast({
    title: "CEP não encontrado",
    description: "Verifique o CEP digitado e tente novamente.",
    variant: "destructive",
  });
}

// 5. CNAE inválido
if (codigo.length !== 7) {
  toast({
    title: "Código CNAE inválido",
    description: "O código deve ter 7 dígitos no formato 0000-0/00",
    variant: "destructive",
  });
}

// 6. Validação de formulário
if (validationErrors.length > 0) {
  toast({
    title: "Formulário incompleto",
    description: errorMessages, // Lista de campos faltantes
    variant: "destructive",
    duration: 8000,
  });
  return; // Não salva
}
```

---

## 🎯 Estados e Loading

### Estados Principais
```typescript
const [activeTab, setActiveTab] = useState(0); // Aba atual (0-5)
const [isSubmitting, setIsSubmitting] = useState(false); // Salvando
const [uploadedFiles, setUploadedFiles] = useState<Record<string, File[]>>({}); // Arquivos
const [fotos, setFotos] = useState<PhotoData[]>([]); // Fotos do prédio
const [divisoes, setDivisoes] = useState<EmpresaDivisao[]>([]); // Divisões da empresa
const [configMedidas, setConfigMedidas] = useState<ConfigMedidaSeguranca[]>([]); // Config das medidas
const [predioSalvo, setPredioSalvo] = useState<{ id: number; nome: string } | null>(null); // Após salvar
```

### Loading States
```typescript
// 1. Carregando usuário
if (loading) return <LoadingSpinner />;

// 2. Carregando divisões (useEffect)
const [loadingDivisoes, setLoadingDivisoes] = useState(false);

// 3. Carregando medidas (useEffect)
const [loadingMedidas, setLoadingMedidas] = useState(false);

// 4. Buscando CEP
const [loadingCep, setLoadingCep] = useState(false);

// 5. Salvando prédio
const [isSubmitting, setIsSubmitting] = useState(false);

// 6. Fazendo upload de fotos
const [uploadingPhotos, setUploadingPhotos] = useState(false);
```

---

## 📋 Checklist de Implementação Mobile

### Fase 1: Estrutura Base
- [ ] Criar navigation stack para prédios
- [ ] Telas: ListaPredios, CriarPredio, EditarPredio, DetalhesPredio
- [ ] Configurar React Hook Form + Zod
- [ ] Implementar wizard/stepper de 6 abas

### Fase 2: Componentes Customizados
- [ ] InputCep com máscara e busca ViaCEP
- [ ] InputCnae com máscara e busca IBGE
- [ ] PhotoUpload com câmera e galeria
- [ ] FileUpload com DocumentPicker
- [ ] MedidaSegurancaCard com switch

### Fase 3: Aba 0 (Informações Básicas)
- [ ] Campo nome
- [ ] Switch possui processo
- [ ] Dropdown tipo processo
- [ ] Input número processo
- [ ] Datas (protocolo, visita, alvará, aprovação)
- [ ] Textarea observações
- [ ] Switch tem alvará
- [ ] Date picker validade alvará
- [ ] Input ART projeto
- [ ] Upload documentos (condicional)

### Fase 4: Aba 1 (Fotos)
- [ ] PhotoUpload component
- [ ] Integração com câmera
- [ ] Integração com galeria
- [ ] Reordenação de fotos
- [ ] Marcar foto principal
- [ ] Compressão de imagens

### Fase 5: Aba 2 (Endereço)
- [ ] InputCep com busca
- [ ] Inputs endereço
- [ ] Dropdown estados
- [ ] Dropdown divisões
- [ ] Auto-preenchimento via CEP

### Fase 6: Aba 3 (Características)
- [ ] Input ocupação
- [ ] Array de CNAEs com busca
- [ ] Dropdown grau risco
- [ ] Inputs dimensões (com vírgula)
- [ ] Switch subsolo
- [ ] Textarea riscos específicos

### Fase 7: Aba 4 (Medidas de Segurança)
- [ ] Lista de 28 medidas (switches)
- [ ] Badges obrigatório
- [ ] Alertas medidas com cabeçalho
- [ ] Switch laudo inviabilidade
- [ ] Upload laudo
- [ ] Array medidas compensatórias
- [ ] Array ARTs execução
- [ ] Modal seleção medidas (ART parcial)
- [ ] Validação cobertura de medidas
- [ ] Upload documentos ARTs

### Fase 8: Aba 5 (Documentos Diversos)
- [ ] Upload declaração tramitação
- [ ] Upload declaração isenção
- [ ] Upload CLCB
- [ ] Outros documentos

### Fase 9: Validações
- [ ] Validação por aba (ao avançar)
- [ ] Validação completa (ao salvar)
- [ ] Mensagens de erro específicas
- [ ] Highlights de campos com erro

### Fase 10: Salvamento
- [ ] Integração predio.service.ts
- [ ] Upload de arquivos para Storage
- [ ] Inserção em múltiplas tabelas
- [ ] Tratamento de erros
- [ ] Feedback de sucesso
- [ ] Redirecionamento pós-salvar

### Fase 11: Offline
- [ ] Cache de divisões
- [ ] Cache de medidas
- [ ] Cache de fotos (local)
- [ ] Sincronização posterior
- [ ] Indicador de pending uploads

### Fase 12: Testes
- [ ] Teste criação completa
- [ ] Teste com/sem processo
- [ ] Teste com/sem alvará
- [ ] Teste medidas compensatórias
- [ ] Teste ARTs total/parcial
- [ ] Teste upload fotos
- [ ] Teste busca CEP
- [ ] Teste busca CNAE
- [ ] Teste validações
- [ ] Teste offline

---

## 📝 Notas Importantes

### Performance
1. **Lazy Load** - Carregar configurações apenas quando necessário
2. **Memoização** - React.memo para componentes pesados (lista de medidas)
3. **Debounce** - Busca de CEP e CNAE (500ms)
4. **Compressão** - Imagens antes do upload (max 1920px, quality 0.7)
5. **Paginação** - Se lista de prédios > 50 itens

### UX Mobile
1. **Touch Targets** - Mínimo 44px para botões e switches
2. **Scroll Behavior** - Scroll suave ao focar inputs
3. **Keyboard** - Dismiss ao tocar fora
4. **Feedback Visual** - Loading, success, error states claros
5. **Confirmações** - Modal antes de deletar/descartar

### Segurança
1. **RLS Policies** - Usuário só vê prédios da sua empresa
2. **Validação Backend** - Não confiar apenas no frontend
3. **Storage Rules** - Apenas authenticated users fazem upload
4. **Sanitização** - Inputs antes de salvar no banco

---

## 🚀 Exemplo de Uso

```typescript
// src/screens/predios/CriarPredioScreen.tsx
import { usePredioForm } from '@/hooks/usePredioForm';

export default function CriarPredioScreen() {
  const {
    activeTab,
    goToNextTab,
    goToPrevTab,
    form,
    isSubmitting,
    handleSubmit,
    // ... outros estados
  } = usePredioForm();
  
  return (
    <SafeAreaView>
      <Stepper currentStep={activeTab} totalSteps={6} />
      
      <ScrollView>
        {activeTab === 0 && <Aba0InformacoesBasicas form={form} />}
        {activeTab === 1 && <Aba1Fotos form={form} />}
        {activeTab === 2 && <Aba2Endereco form={form} />}
        {activeTab === 3 && <Aba3Caracteristicas form={form} />}
        {activeTab === 4 && <Aba4MedidasSeguranca form={form} />}
        {activeTab === 5 && <Aba5DocumentosDiversos form={form} />}
      </ScrollView>
      
      <View style={styles.footer}>
        <Button onPress={goToPrevTab} disabled={activeTab === 0}>
          Anterior
        </Button>
        
        {activeTab < 5 ? (
          <Button onPress={goToNextTab}>
            Próximo
          </Button>
        ) : (
          <Button onPress={handleSubmit} loading={isSubmitting}>
            Salvar Prédio
          </Button>
        )}
      </View>
    </SafeAreaView>
  );
}
```

---

## 📚 Referências

- **Código Web**: `ek-fire-guard/src/pages/CadastrarPredio.tsx`
- **Serviço**: `ek-fire-guard/src/services/predioService.ts`
- **Validação**: `zod` para schemas
- **Formulários**: `react-hook-form`
- **Upload**: `expo-image-picker`, `expo-document-picker`
- **Compressão**: `expo-image-manipulator`
- **API CEP**: https://viacep.com.br/
- **Base CNAE**: `src/utils/cnaeDatabase.ts` (1.332 registros)

---

**Documento criado em**: 18/10/2024  
**Versão**: 1.0  
**Autor**: Agente de Desenvolvimento  
**Status**: ✅ Completo e pronto para implementação

