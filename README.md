# SkillTrack-Docs

## 1. Contextualização e Motivação
Esta plataforma tem como objetivo validar a efetividade de treinamentos corporativos.  
A ideia é mapear o desempenho de participantes e treinadores, identificando tópicos e categorias com maior dificuldade e fornecendo métricas para análise posterior.

O projeto foi inspirado no Kahoot, mas adaptado para o ambiente corporativo: quizzes são aplicados em sessões específicas, com templates pré-criados armazenados em Google Sheets. Os participantes recebem feedback imediato via cache local, evitando dependência de internet para visualização das respostas.

Na prática, a plataforma permite que:
- Treinadores apliquem treinamentos rapidamente usando templates prontos
- Participantes respondam quizzes de forma intuitiva, com feedback imediato
- Analistas e mestres/admins consultem métricas consolidadas, facilitando decisões sobre capacitação e foco em tópicos críticos

A utilização da planilha do Google Sheets como banco de dados histórico permite rastrear resultados sem sobrecarregar servidores, embora limite o número de requisições. Estratégias como envio em lote, pré-carregamento de templates e cache local ajudam a contornar essas limitações.

## 2. Tipos de Usuário, Permissões e Funções

| Role           | Funções detalhadas                                                                                  |
|----------------|----------------------------------------------------------------------------------------------------|
| Participante   | Entrar em sessões via QR code ou ID da sala<br>Responder perguntas do quiz<br>Receber feedback imediato via cache local<br>Visualizar histórico de respostas e métricas pessoais<br>Não pode criar ou alterar sessões/templates |
| Treinador      | Criar sessões usando templates pré-carregados<br>Visualizar participantes conectados<br>Iniciar quiz manualmente<br>Consultar métricas de suas sessões<br>Participar de quizzes normalmente |
| Analista       | Acessar métricas consolidadas de qualquer usuário ou sessão<br>Filtrar resultados por data, categoria, setor, sessão ou usuário<br>Participar de quizzes normalmente |
| Mestre/Admin   | Criar, editar e aprovar templates<br>Gerenciar usuários e roles<br>Acessar todas métricas<br>Participar de quizzes normalmente |

## 3. Estrutura do Google Sheets

- **Usuários:** ID_Funcionario, Nome, Email, Role, Departamento, Hash_Senha, Data_Cadastro  
- **Templates:** ID_Template, Nome, Categoria, Pergunta, Alternativas, Resposta_Correta, Link_Imagem, Ordem, Setor_Foco  
- **Sessões:** ID_Sessao, ID_Treinador, Nome_Sessao, ID_Template, Data_Criacao, Categoria, Setor_Foco  
- **Participantes por Sessão:** ID_Sessao, ID_Funcionario, Nome, Role, Data_Entrada  
- **Respostas:** ID_Sessao, ID_Funcionario, Nome, ID_Pergunta, Alternativa_Selecionada, Tempo_Resposta, Resposta_Correta, Categoria_Pergunta, Setor_Foco, Timestamp_Resposta  
- **Métricas Consolidadas:** ID_Sessao, ID_Treinador, Data_Sessao, Total_Participantes, Taxa_Acertos_Geral, Taxa_Acertos_Por_Categoria, Topicos_Dificuldade  

> Adicionamos coluna de **Categoria** e **Setor_Foco** nas perguntas, timestamps para rastrear histórico e facilitar filtros avançados.

## 4. Fluxos de Tela e Interação

- **Cadastro/Login:** ID_Funcionario + senha, retorna JWT + role  
- **Seleção de Sessão:** Participante entra via QR code ou ID da sala; template completo é carregado para todos os participantes simultaneamente  
- **Quiz:** Perguntas exibidas sequencialmente; respostas armazenadas localmente em cache e enviadas em lote ao final; feedback imediato fornecido  
- **Criação de Sessão (Treinador):** Seleciona template, visualiza participantes conectados e inicia manualmente o quiz  
- **Status de Sessão:** Treinador e analista acompanham progresso, respostas parciais e métricas básicas  
- **Dados por Usuário:** Tela detalhada mostrando histórico de respostas, métricas pessoais ou de sessões aplicadas, tópicos com maior dificuldade, filtragem por data, categoria ou setor  
- **Templates (Mestre/Admin):** Criação, edição e aprovação de templates; gerenciamento de consistência de perguntas e respostas; acesso completo às métricas

## 5. Estratégias para contornar limitações do Google Sheets

- Envio em lote: respostas acumuladas localmente e enviadas de uma vez  
- Aba de métricas consolidadas: cálculos antecipados para reduzir leituras frequentes  
- Pré-carregamento de templates e imagens: reduz requisições durante quizzes  
- Cache local (IndexedDB / localStorage): feedback imediato, persistência offline  
- Limite de participantes: máximo 100 para manter estabilidade  
- Timestamps e colunas de categoria/setor: permitem filtros sem recalcular toda a planilha  
- Redundância: reenvio automático de lotes pendentes em caso de falha de conexão

## 6. Back-end (Node.js + Express)

- **Autenticação:** `/auth/login`, `/auth/register` (JWT + role)  
- **Sessões:** `/sessions` (POST), `/sessions/:id` (GET), `/sessions/:id/participants` (GET), `/sessions/:id/start` (POST)  
- **Templates:** `/templates` (GET/POST), `/templates/:id` (PUT)  
- **Respostas:** `/responses/batch` (POST), `/responses/:idSessao` (GET)  
- **Métricas:** `/metrics/sessions`, `/metrics/trainers`, `/metrics/participants` (GET)  

> Exemplos de payloads e retornos podem ser incluídos durante a fase de codificação para facilitar testes

## 7. Tecnologias e Tópicos de Estudo

**Front-end:** React (JS/TS), hooks, estado, props, roteamento, HTML/CSS responsivo, QR code reading, IndexedDB / localStorage  

**Back-end:** Node.js + Express, JWT, Google Sheets API, hashing de senha (bcrypt), manipulação de dados em lote  

**Tópicos de estudo para contribuir com facilidade:**  
- Roles e permissões  
- Fluxo estilo Kahoot  
- Estratégias para limitações de requisições da Google API  
- Cache local e pré-carregamento  
- Manipulação de JSON, arrays e objetos no JS/TS  
- Testes locais  
- Uso da planilha como banco de dados

## 8. Checklist de Desenvolvimento

- [ ] Estrutura completa da planilha mestre  
- [ ] Cadastro/login com hash + JWT  
- [ ] Front-end mobile-first: login, quiz, dashboards, criação de sessão  
- [ ] Back-end Node.js + Express + Google Sheets API  
- [ ] Pré-carregamento de templates e imagens  
- [ ] Envio de respostas em lote  
- [ ] Aba de métricas consolidadas  
- [ ] Tela de dados por usuário  
- [ ] Testes de fluxo completo com até 100 participantes  
- [ ] Estratégias de redundância e reenvio de dados pendentes

