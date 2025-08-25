- Cada requisição é rastreada com ID único  
- Feedback imediato ao participante via cache local  
- Envio em lote garante eficiência e menor sobrecarga no Google Sheets  

---

## 6. Estratégias para contornar limitações do Google Sheets
- Pré-carregamento de templates e imagens  
- Envio de respostas em lote  
- Aba de métricas consolidadas para reduzir leituras  
- Cache local para feedback offline  
- Limite de 100 participantes por sessão  
- Redundância e reenvio automático de lotes pendentes  

---

## 7. Tecnologias e Tópicos de Estudo
**Front-end:** React (JS/TS), hooks, props, estado, roteamento, QR code reading, IndexedDB / localStorage  
**Back-end Node.js:** Express, JWT, mensageria, WebSockets, logs estruturados  
**Back-end Java:** Google Sheets API, filas/eventos, hashing (bcrypt), processamento de dados, métricas consolidadas, observabilidade  

**Tópicos de estudo:**  
- Roles e permissões  
- Gamificação estilo Kahoot  
- Cache local e pré-carregamento  
- Comunicação entre serviços via mensageria  
- Logging distribuído e observabilidade  
- Manipulação de JSON/arrays/objetos  
- Testes unitários e de integração  

---

## 8. Checklist de Desenvolvimento
- [ ] Estrutura completa da planilha mestre  
- [ ] Cadastro/login com hash + JWT  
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
