# 🤖 Agente de IA - Atendimento Automatizado para Clínica de Dermatologia

Este projeto implementa um agente de IA para atendimento automatizado e humanizado via WhatsApp para clínicas de dermatologia, desenvolvido com n8n (plataforma de automação low-code).

## 📋 Sobre o Projeto

O agente foi desenvolvido para proporcionar um atendimento eficiente, humanizado e disponível 24/7 aos pacientes de clínicas de dermatologia. Ele é capaz de:

- ✅ Responder perguntas frequentes sobre procedimentos dermatológicos
- ✅ Processar mensagens de texto, áudio e imagens
- ✅ Manter contexto de conversação para um atendimento mais natural
- ✅ Fornecer informações sobre tratamentos e serviços
- ✅ Enviar mensagens fracionadas para uma comunicação mais humanizada e natural

## 🛠️ Tecnologias Utilizadas

### Principais Ferramentas

- **[n8n](https://n8n.io/)** - Plataforma de automação de workflows (low-code)
- **[WhatsApp Business API](https://developers.facebook.com/docs/whatsapp)** - API oficial do WhatsApp para comunicação
- **[OpenAI API](https://openai.com/api/)** - Inteligência artificial para processamento de linguagem natural
- **[Supabase](https://supabase.com/)** - Banco de dados e backend para armazenamento de dados
- **JavaScript** - Código customizado para lógica específica do negócio

### Funcionalidades Técnicas

- **Processamento de Múltiplos Formatos**: Texto, áudio e imagens
- **Transcrição de Áudio**: Conversão de mensagens de voz em texto
- **Análise de Imagens**: Processamento de imagens enviadas pelos pacientes
- **Persistência de Dados**: Armazenamento de conversas e informações no Supabase
- **Respostas Contextualizadas**: Utilização de histórico de conversas para respostas mais precisas

## 📁 Estrutura do Projeto

```
agente-ia/
├── Projeto base - clínica de estética.json    # Workflow completo do n8n
└── README.md                                   # Este arquivo
```

## 💡 Funcionalidades Principais

### 1. Recepção de Mensagens

- Webhook do WhatsApp recebe mensagens em tempo real
- Suporte para texto, áudio e imagens

### 2. Processamento Inteligente

- Mensagens de texto são processadas diretamente
- Áudios são transcritos usando a API da OpenAI (Whisper)
- Imagens são analisadas usando GPT-4 Vision

### 3. Geração de Respostas

- Contexto da conversa é mantido no Supabase
- Prompts personalizados para atendimento dermatológico
- Respostas humanizadas e empáticas

### 4. Armazenamento de Dados

- Histórico completo de conversas
- Informações de agendamentos

## 📊 Estrutura do Banco de Dados (Supabase)

### Tabela: `conversations`

```sql
CREATE TABLE conversations (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  phone_number VARCHAR(20) NOT NULL,
  message TEXT NOT NULL,
  role VARCHAR(10) NOT NULL, -- 'user' ou 'assistant'
  created_at TIMESTAMP DEFAULT NOW()
);
```

### Tabela: `appointments`

```sql
CREATE TABLE appointments (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  phone_number VARCHAR(20) NOT NULL,
  patient_name VARCHAR(100),
  appointment_date TIMESTAMP,
  service VARCHAR(100),
  status VARCHAR(20) DEFAULT 'pending',
  created_at TIMESTAMP DEFAULT NOW()
);
```
