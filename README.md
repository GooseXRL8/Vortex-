# Vortex Cloud Manager

Painel web de demonstração para gerenciar servidores de nuvem — tudo em um único arquivo `index.html`, sem backend, sem build e sem dependências externas.

> **Atenção:** este é um ambiente de **demonstração**. Os dados são **simulados** e ficam apenas na memória do navegador: não há conexão com nenhum serviço de nuvem real, e tudo o que for cadastrado, editado ou excluído se perde ao recarregar a página.

## Sobre o projeto

O Vortex Cloud Manager é uma console web em português (pt-BR) com tema escuro, criada para acompanhar uma infraestrutura de servidores em um só lugar. A aplicação é um arquivo HTML único, com o CSS embutido em `<style>` e a lógica em JavaScript puro em `<script>`, pronta para abrir direto no navegador.

O painel tem quatro telas, acessíveis pelo menu lateral:

| Tela | O que mostra |
| --- | --- |
| **Visão geral** | Resumo da infraestrutura: total de servidores, quantos estão online, offline e em manutenção, status de cada servidor e uso de armazenamento |
| **Servidores** | Lista completa de servidores, com busca, filtro por status e ações de cadastrar, editar e excluir |
| **Armazenamento** | Capacidade total da conta, espaço utilizado e espaço disponível |
| **Histórico** | Registro das operações realizadas durante a demonstração |

## Como abrir

Não é preciso instalar nada.

**Opção 1 — abrir o arquivo direto:**

Basta abrir o arquivo `index.html` no navegador (duplo clique no arquivo).

**Opção 2 — servir por HTTP local (recomendado):**

```bash
# dentro da pasta do repositório
python3 -m http.server 8000
```

Depois acesse `http://localhost:8000` no navegador.

## Funcionalidades

### Visão geral (dashboard)

- Quatro cartões de resumo: **Servidores cadastrados (4)**, **Online (2)**, **Offline (1)** e **Em manutenção (1)** — os números são recalculados automaticamente a cada alteração.
- Lista de **status dos servidores**, com indicador colorido (verde = online, vermelho = offline, amarelo = em manutenção) e os recursos de cada um.
- Cartão de **armazenamento da conta**: 620 GB utilizados de 1 TB (62%), com barra de progresso e 380 GB disponíveis.

### Servidores

- **Cadastrar servidor** — formulário em janela modal com nome, sistema operacional, recursos e status.
- **Editar servidor** — abre o mesmo formulário já preenchido com os dados atuais.
- **Excluir servidor** — pede confirmação antes de remover.
- **Buscar** — filtra por nome ou sistema operacional, em tempo real, enquanto você digita.
- **Filtrar por status** — todos, Online, Offline ou Em manutenção.
- Os sistemas operacionais disponíveis no formulário são: Ubuntu 24.04 LTS, Debian 12, Windows Server 2022 e Rocky Linux 9.
- Ao salvar, aparece uma notificação ("Registro salvo com sucesso") e a operação é registrada no histórico.

### Armazenamento

- **Capacidade total:** 1.000 GB.
- **Utilizado:** 620 GB (62%).
- **Disponível:** 380 GB.
- Os valores são ilustrativos e fixos: não mudam conforme os servidores cadastrados.

### Histórico de operações

- Lista as operações realizadas na demonstração (cadastros, edições, exclusões e consultas), com o horário relativo ("Agora", "Hoje, 09:42", "Ontem, 16:18" etc.).
- Já vem com três registros iniciais de exemplo.

## Servidores de exemplo

O projeto já vem com quatro servidores simulados carregados na abertura:

| ID | Servidor | Sistema operacional | Recursos | Status |
| --- | --- | --- | --- | --- |
| 101 | vortex-api-01 | Ubuntu 24.04 LTS | 4 vCPU · 16 GB RAM | Online |
| 102 | database-prod | Debian 12 | 8 vCPU · 32 GB RAM | Online |
| 103 | backup-storage | Windows Server 2022 | 2 vCPU · 8 GB RAM | Offline |
| 104 | staging-app | Ubuntu 24.04 LTS | 2 vCPU · 8 GB RAM | Em manutenção |

Novos servidores recebem um ID sequencial a partir do maior ID existente.

## Estrutura do projeto

```text
Vortex-/
├── index.html   # Aplicação completa (HTML + CSS + JavaScript)
└── README.md    # Este arquivo
```

Não há pastas de código, arquivos de configuração, gerenciador de pacotes nem etapa de build: tudo vive dentro do `index.html` (12.841 bytes).

## Tecnologias

- **HTML5** — estrutura das quatro telas, tabela de servidores, formulário modal e notificações.
- **CSS3** — tema escuro com variáveis CSS, gradientes, cartões, barra de progresso e layout responsivo (a grade de estatísticas passa de 4 para 2 colunas até 850 px, e o menu lateral vira uma barra horizontal até 620 px).
- **JavaScript puro (vanilla)** — sem frameworks ou bibliotecas: renderização das listas, contagem de status, busca e filtro, CRUD em memória e registro do histórico. Os dados ficam em dois arrays no script (`servers` e `logs`).

## Limitações conhecidas

- **Os dados não são salvos:** tudo fica em memória e é perdido ao recarregar a página. Não há `localStorage`, banco de dados ou API.
- **Não há conexão com nuvem real:** servidores, status e armazenamento são valores de demonstração.
- **Não há autenticação nem controle de acesso:** qualquer pessoa com o arquivo pode abrir o painel.
- **O armazenamento é fixo:** os 620 GB utilizados não mudam quando servidores são cadastrados ou excluídos.
- A exclusão usa a caixa de confirmação nativa do navegador (`confirm`).

## Ideias para evoluir

- Salvar os servidores em `localStorage` (ou em uma API) para não perder os dados ao recarregar.
- Ligar o painel a uma API real de nuvem para status e métricas de verdade.
- Adicionar gráficos de uso de CPU, memória e disco ao longo do tempo.
- Adicionar paginação, ordenação e mais filtros à tabela de servidores.
- Adicionar autenticação e perfis de usuário.
- Transformar o armazenamento em um valor calculado a partir dos servidores.

## Repositório

- **Repositório:** [GooseXRL8/Vortex-](https://github.com/GooseXRL8/Vortex-)
- **Branch principal:** `main`
- **Licença:** nenhuma licença definida neste repositório.
