# 🎮 GameTracker & Save Manager - Master Doc

> **Status:** 🔴 Planejamento  
> **Tech Stack:** Next.js (Frontend), Python/FastAPI (Backend), Supabase (Auth/DB/Storage)  
> **Objetivo:** Estudo Fullstack, Gestão de Backlog e Backup de Saves.

---

## 🎨 Identidade Visual e UI

### Paletas de Cores Sugeridas
- **Opção 1 (Teal & Orange):** `#196774` (Principal), `#90A19D`, `#F0941F`, `#EF6024`.
- **Opção 2 (Deep Ocean):** `#025259`, `#007172`, `#F29325`, `#D94F04`, `#F4E2DE`.

### Componentes de Interface (Baseado no Canvas)
- **Dashboard Principal:** - Header com Nome do Usuário.
	- Contador de Jogos e Saves.
	- Seção "Jogos Favoritos": Grid com 4 slots.
	- Seção "Zerados Recente": Grid com 4 slots.
	- Lateral "Watchlist": Lista de jogos para o futuro.
- **Galeria de Jogos:** Grid completo com paginação numérica.
- **Auth:** Telas de Login e Cadastro.

---

## ⚙️ Funcionalidades Logicamente Estruturadas

### 1. Fluxo de Adição de Jogo (Modal Overlay) 
Ao clicar em "Adicionar Game", o usuário escolhe entre:
- **Modo Watchlist (Simples):** Apenas Nome do Jogo e Capa.
- **Modo Registro (Completo):** - Nome e Capa do Jogo.
	- Tempo para zerar.
	- Upload do arquivo de Save.
	- Review textual e Nota (5 estrelas).

### 2. Estados de Interação (Modais)
- **Modo Leitura (Default):** Ao clicar em um card, abre um modal para visualizar detalhes e fazer **Download do Save**.
- **Modo Edição:** Habilita os campos para alterar informações já salvas.
- **Gerador de Card:** Botão para exportar uma imagem estilizada com: *Capa + Nota + Tempo de Jogo*.

---

## 🏗️ Arquitetura Técnica & Dados

### Backend (Python/FastAPI)
- **Metadados:** Integração com API IGDB (Twitch) para busca automática de capas.
- **Files:** Processamento de uploads de saves antes de enviar ao Supabase.

### Estrutura de Banco de Dados (Supabase)
| Tabela | Coluna | Tipo | Descrição |
| :--- | :--- | :--- | :--- |
| **profiles** | `id` | UUID (PK) | Relacionado ao Auth do Supabase. |
| **games** | `id` | INT | ID único da API externa (IGDB). |
| **user_entries** | `id` | UUID | Dados do usuário (Review, Nota, Tempo, URL do Save). |
| **user_entries** | `is_watchlist` | BOOLEAN | Define se o jogo é apenas um desejo ou se foi jogado. |

---

## 🚀 Roteiro de Estudos (To-Do)

### Fase 1: Setup & UI
- [ ] Inicializar Next.js com Tailwind CSS usando a **Paleta 1 ou 2**.
- [ ] Criar o componente `Modal` que alterna entre visualização e edição.
- [ ] Desenvolver a Dashboard conforme o desenho do Canvas.

### Fase 2: Backend & Integração
- [ ] Configurar FastAPI para buscar nomes de jogos via API IGDB.
- [ ] Implementar lógica de upload de arquivos (Multipart/form-data).
- [ ] Configurar Row Level Security (RLS) no Supabase para segurança.

### Fase 3: "O Card Social"
- [ ] Estudar biblioteca `html-to-image` para gerar o card de compartilhamento da nota.

---

## 📝 Notas de Estudo Pessoais
- *Como gerenciar estados complexos de modais no Next.js?*
- *Diferença entre salvar o Save File no DB vs Storage (Bucket).*