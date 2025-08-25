# SkillTrack-Docs

## 1. Contextualização e Motivação
Treinamentos corporativos são essenciais, mas muitas vezes não há métodos claros para validar a absorção de conteúdo ou mapear dúvidas críticas. A **SkillTrack** nasceu da necessidade de rastrear efetividade de treinamentos e mapear dúvidas não sanadas em sala, permitindo que treinadores futuros foquem em tópicos críticos.  

Inspirada no Kahoot, a plataforma adapta quizzes interativos para o ambiente corporativo. Treinadores aplicam quizzes com templates pré-criados no Google Sheets, participantes recebem feedback imediato via cache local, e analistas ou mestres podem acompanhar métricas detalhadas.  

O rastreio cobre:  
- Respostas corretas/incorretas e tempo de resposta  
- Tópicos e categorias com maior dificuldade  
- Desempenho individual e coletivo  

Benefícios:  
- Dúvidas não sanadas em treinamentos teóricos são resolvidas na prática  
- Aprendizado individualizado independente do estilo do treinador  
- Dashboards simples para análises rápidas no front  
- Looker Studio para análises detalhadas e comparações históricas  
- Uso do Google Sheets como banco histórico, com envio em lote e cache local para estabilidade  

---

## 2. Tipos de Usuário, Permissões e Funções

| Role | Funções detalhadas |
|------|------------------|
| Participante | Entrar em sessões via QR code ou ID da sala<br>Responder perguntas do quiz<br>Receber feedback imediato via cache local<br>Visualizar histórico de respostas e métricas pessoais<br>Sem permissão para criar ou alterar sessões/templates |
| Treinador | Criar sessões com templates<br>Visualizar participantes conectados<br>Iniciar quiz manualmente<br>Consultar métricas de suas sessões<br>Participar de quizzes |
| Analista | Acessar métricas consolidadas de qualquer usuário/sessão<br>Filtrar resultados por data, categoria, setor, sessão ou usuário<br>Participar de quizzes |
| Mestre/Admin | Criar, editar e aprovar templates<br>Gerenciar usuários e roles<br>Acessar todas métricas<br>Participar de quizzes |

---

## 3. Estrutura do Google Sheets
- **Usuários:** ID_Funcionario, Nome, Email, Role, Departamento, Hash_Senha, Data_Cadastro  
- **Templates:** ID_Template, Nome, Categoria, Pergunta, Alternativas, Resposta_Correta, Link_Imagem, Ordem, Setor_Foco  
- **Sessões:** ID_Sessao, ID_Treinador, Nome_Sessao, ID_Template, Data_Criacao, Categoria, Setor_Foco  
- **Participantes por Sessão:** ID_Sessao, ID_Funcionario, Nome, Role, Data_Entrada  
- **Respostas:** ID_Sessao, ID_Funcionario, Nome, ID_Pergunta, Alternativa_Selecionada, Tempo_Resposta, Resposta_Correta, Categoria_Pergunta, Setor_Foco, Timestamp_Resposta  
- **Métricas Consolidadas:** ID_Sessao, ID_Treinador, Data_Sessao, Total_Participantes, Taxa_Acertos_Geral, Taxa_Acertos_Por_Categoria, Topicos_Dificuldade  

Extras: Colunas de Categoria e Setor_Foco nas perguntas, timestamps para rastrear histórico e facilitar filtros avançados.

---

## 4. Fluxos de Tela e Interação

### 4.1 Cadastro/Login
- Usuário informa ID_Funcionario + senha  
- Front envia para Node.js → Node envia para microserviço Java  
- **Java valida credenciais, roles e hash da senha, gera JWT**  
- JWT retornado via Node.js ao front-end  

### 4.2 Seleção de Sessão (Participante)
- Entrada via QR code ou ID da sala  
- Template completo carregado simultaneamente para todos os participantes  
- Perguntas exibidas sequencialmente  

### 4.3 Quiz
- Respostas armazenadas localmente (localStorage/IndexedDB)  
- Envio em lote para Node.js → Java → Google Sheets  
- Feedback imediato via cache local  

### 4.4 Criação de Sessão (Treinador)
- Seleção de template pré-carregado  
- Visualização de participantes conectados  
- Início manual do quiz  

### 4.5 Status de Sessão
- Treinador e analista acompanham progresso, respostas parciais e métricas básicas  

### 4.6 Dados por Usuário
- Histórico detalhado de respostas  
- Métricas pessoais ou de sessões aplicadas  
- Tópicos com maior dificuldade  
- Filtros por data, categoria ou setor  

### 4.7 Templates (Mestre/Admin)
- Criação, edição e aprovação de templates  
- Controle de consistência de perguntas e respostas  
- Acesso completo às métricas  

### 4.8 Dashboards
- **Front-end:** gráficos simples para análises rápidas  
- **Looker Studio:** análises detalhadas, comparações históricas, taxa de acertos, tópicos críticos  

---

## 5. Observabilidade e Fluxo de Dados

### 5.1 Front-end
- React (JS/TS), hooks, estado, props, roteamento  
- Cache local para feedback imediato  
- Dashboards simplificados  
- Envio de lotes e logs de interação ao Node.js  

### 5.2 Back-end Node.js + Express
- Recebe requisições do front-end (login, sessões, respostas, métricas)  
- Encaminha autenticação e requisições para microserviço Java  
- Gerencia WebSockets para comunicação em tempo real  
- Valida JWT para reduzir chamadas ao Java  
- Observabilidade: logs de requisições, métricas de performance  

### 5.3 Microserviço Java
- Integra com Google Sheets via API  
- Processa lotes de respostas e calcula métricas consolidadas  
- Autenticação centralizada: valida credenciais, roles e gera JWT  
- Observabilidade completa: logs detalhados, métricas de performance, alertas  
- Expõe endpoints apenas para Node.js  

### 5.4 Google Sheets
- Banco de dados histórico de respostas, templates, sessões e usuários  
- Limite de requisições contornado via envio em lote e aba de métricas consolidadas  

### 5.5 Looker Studio / Dashboards
- Dashboards simplificados no front para análises rápidas de perfis, sessões e usuários  
- Looker Studio para análise detalhada: comparações históricas, taxa de acertos, tópicos críticos  

### 5.6 Resumo do Fluxo de Dados
- Front-end → Node.js (proxy + WebSockets) → Microserviço Java (autenticação + processamento + Google Sheets API) → Node.js → Front-end / Dashboards / Looker Studio

- Cada requisição é rastreada com ID único  
- Feedback imediato via cache local  
- Envio em lote garante eficiência e menor sobrecarga  

---

## 6. Estratégias para Limitações do Google Sheets
- Pré-carregamento de templates e imagens  
- Envio de respostas em lote  
- Aba de métricas consolidadas para reduzir leituras frequentes  
- Cache local para feedback offline  
- Limite de 100 participantes por sessão  
- Redundância e reenvio automático de lotes pendentes  

---

## 7. Tecnologias e Tópicos de Estudo
**Front-end:** React (JS/TS), hooks, props, estado, roteamento, QR code reading, IndexedDB / localStorage  
**Back-end Node.js:** Express, JWT, mensageria, WebSockets, logs estruturados  
**Back-end Java:** Google Sheets API, filas/eventos, hashing (bcrypt), processamento de dados, JWT, observabilidade  

**Tópicos de estudo para colaboradores:**  
- Roles e permissões  
- Gamificação estilo Kahoot  
- Cache local e pré-carregamento  
- Comunicação entre serviços via mensageria  
- Logging distribuído e observabilidade  
- Manipulação de JSON, arrays e objetos  
- Testes unitários e de integração  

---

## 8. Checklist de Desenvolvimento
- [ ] Estrutura completa da planilha mestre  
- [ ] Cadastro/login com hash + JWT (Java)  
- [ ] Front-end mobile-first: login, quiz, dashboards, criação de sessão  
- [ ] Back-end Node.js + Express + WebSockets  
- [ ] Microserviço Java para integração com Google Sheets  
- [ ] Pré-carregamento de templates e imagens  
- [ ] Envio de respostas em lote  
- [ ] Aba de métricas consolidadas  
- [ ] Tela de dados por usuário  
- [ ] Testes de fluxo completo com até 100 participantes  
- [ ] Estratégias de redundância e reenvio de dados pendentes  
- [ ] Observabilidade completa em todas as etapas (Front → Node → Java → Sheets → Dashboards / Looker Studio)
