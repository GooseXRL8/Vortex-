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


## Escopo

**O que o protótipo faz:**

- Apresenta um painel de demonstração para acompanhar servidores de nuvem simulados em um só lugar.
- Permite cadastrar, consultar, editar e excluir servidores simulados, com busca e filtro por status.
- Exibe o resumo da infraestrutura (totais por status) e o uso de armazenamento da conta demonstrativa.
- Registra as operações realizadas durante a demonstração em um histórico.

**O que está fora do escopo:**

- Não há conexão com nenhum serviço de nuvem real: servidores, status e armazenamento são valores simulados.
- Não há persistência de dados: tudo fica em memória e se perde ao recarregar a página (não há `localStorage`, banco de dados ou API).
- Não há autenticação, controle de acesso ou papéis com permissões diferentes.
- Não há monitoramento real (CPU, memória, rede), alertas, nem execução de ações nos servidores.

## Atores

| Ator | O que faz no protótipo |
| --- | --- |
| **Usuário da demonstração** | Navega pelas quatro telas, consulta o resumo da infraestrutura e o armazenamento, cadastra, edita, exclui, busca e filtra servidores simulados e consulta o histórico de operações. |
| **Administrador da conta demonstrativa** | É o responsável pela conta "Vortex Demo" exibida no painel. No protótipo, não há nenhuma função exclusiva de administrador: ele usa as mesmas telas e ações do usuário da demonstração. |

Não há papéis com permissões diferentes no protótipo: qualquer pessoa que abra o arquivo tem acesso a todas as funções, incluindo excluir servidores.

## Regras

Regras do sistema, derivadas do comportamento real do `index.html`:

| Código | Regra |
| --- | --- |
| R1 | Os contadores do dashboard (total de servidores, online, offline e em manutenção) são recalculados a partir da lista de servidores a cada renderização. |
| R2 | Os status possíveis de um servidor são apenas: Online, Offline e Em manutenção (exibidos em verde, vermelho e amarelo, respectivamente). |
| R3 | Um novo servidor recebe um ID sequencial igual ao maior ID existente mais 1 (os servidores iniciais têm IDs 101 a 104). |
| R4 | O armazenamento é fixo: capacidade total de 1.000 GB, 620 GB utilizados (62%) e 380 GB disponíveis. Os valores não mudam quando servidores são cadastrados ou excluídos. |
| R5 | A busca filtra os servidores por nome ou por sistema operacional, sem diferenciar maiúsculas de minúsculas, em tempo real enquanto o usuário digita. |
| R6 | O filtro por status (Todos, Online, Offline ou Em manutenção) é combinado com a busca: só aparecem os servidores que atendem aos dois critérios. |
| R7 | A exclusão de um servidor pede confirmação antes de remover. Se o usuário cancelar, nada é removido. |
| R8 | As operações de cadastro, edição e exclusão são registradas no histórico, com o horário relativo da operação. O histórico já vem com três registros iniciais de exemplo. |
| R9 | Ao salvar um servidor (cadastro ou edição), é exibida a notificação "Registro salvo com sucesso" por cerca de 2 segundos. |
| R10 | Todos os dados ficam apenas na memória do navegador e se perdem ao recarregar a página. Não há salvamento, sincronização ou envio de dados a nenhum servidor. |

## Instruções de execução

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


## Cenários de teste

Cenários manuais de teste do protótipo. Para executá-los, abra o `index.html` no navegador conforme as Instruções de execução e use os dados de exemplo carregados na abertura.

| Código | Objetivo | Passos | Resultado esperado |
| --- | --- | --- | --- |
| CT1 | Verificar os contadores do dashboard | Abrir o `index.html` e observar a tela Visão geral. | Quatro cartões: Servidores 4, Online 2, Offline 1, Em manutenção 1. A lista de status mostra os 4 servidores de exemplo e o armazenamento indica 620 GB utilizados de 1 TB (62%). |
| CT2 | Cadastrar um servidor | Em Servidores, clicar em "＋ Cadastrar servidor", preencher nome `vortex-teste-01`, sistema operacional Ubuntu 24.04 LTS, recursos `2 vCPU · 8 GB RAM`, status Online e clicar em Salvar. | O servidor aparece na tabela, o total de servidores passa a 5, é exibida a notificação "Registro salvo com sucesso" e o histórico registra "Servidor vortex-teste-01 cadastrado". |
| CT3 | Editar um servidor | Na tabela, clicar em Editar no servidor `staging-app`, mudar o status para Online e clicar em Salvar. | O status do `staging-app` passa a Online, o contador de Online passa a 3 e o de Em manutenção passa a 0, e o histórico registra a atualização. |
| CT4 | Excluir um servidor | Na tabela, clicar em Excluir no servidor `backup-storage` e confirmar a exclusão. | O servidor some da tabela, o total de servidores passa a 3 e o histórico registra a exclusão. Ao cancelar a confirmação, nada é removido. |
| CT5 | Buscar servidores | No campo de busca, digitar `database`. Depois, apagar e digitar `ubuntu`. | Com `database`, só aparece o `database-prod`. Com `ubuntu`, aparecem `vortex-api-01` e `staging-app`. A busca não diferencia maiúsculas de minúsculas. |
| CT6 | Filtrar por status | No seletor de status, escolher Offline. Depois, combinar o filtro com a busca por `backup`. | Com o filtro Offline, só aparece o `backup-storage`. Combinado com a busca, só aparecem servidores que atendem aos dois critérios. |
| CT7 | Visualizar o armazenamento | Abrir a tela Armazenamento. | Capacidade total de 1.000 GB, 620 GB utilizados (62%) e 380 GB disponíveis, com a barra de progresso em 62%. Os valores não mudam ao cadastrar ou excluir servidores. |
| CT8 | Consultar o histórico | Abrir a tela Histórico. Depois, cadastrar um servidor e voltar ao Histórico. | Inicialmente há três registros de exemplo. Após o cadastro, um novo registro aparece no topo com o horário "Agora". |
| CT9 | Verificar o layout responsivo | Reduzir a largura da janela do navegador para menos de 850 px e depois para menos de 620 px. | Até 850 px, os cartões de estatísticas passam de 4 para 2 colunas. Até 620 px, o menu lateral vira uma barra horizontal e os cartões de rodapé do menu somem. |
| CT10 | Confirmar que os dados se perdem ao recarregar | Cadastrar um servidor e recarregar a página. | Após recarregar, o painel volta aos 4 servidores de exemplo e o servidor cadastrado não aparece mais. |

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
