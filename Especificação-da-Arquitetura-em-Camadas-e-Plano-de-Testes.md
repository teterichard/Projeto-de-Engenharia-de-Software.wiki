---

## Plano de Testes — Caso de Uso Principal: Inscrever-se em Atividade

### Justificativa da escolha do caso de uso principal

O caso de uso **"Inscrever-se em atividade"** foi escolhido como principal por três razões:

1. É o fluxo central que justifica a existência do Topa-aí — sem ele, a proposta de valor não se realiza.
2. Conecta as duas personas principais: participante e organizador.
3. É o caso com maior detalhamento na especificação (fluxo básico + 3 fluxos alternativos documentados).

---

### Estratégia de Teste

**Tipo:** Teste funcional de caixa preta.

**Técnica principal:** Geração de casos de teste a partir da especificação do caso de uso *(Use Case Testing)*. A técnica consiste em mapear diretamente cada passo do fluxo básico e cada ponto de variação dos fluxos alternativos em um caso de teste.

**Estratégia de cobertura:**
- 1 caso de teste para o fluxo básico completo
- 1 caso de teste para cada fluxo alternativo documentado
- 1 caso de teste para a pré-condição não satisfeita (usuário sem login)
- Casos extras para regras de negócio implícitas (duplicidade de inscrição, combinação de filtros)

**Escopo incluído:**
- Fluxo básico de inscrição: login → filtrar → selecionar → solicitar participação → ser aceito
- Filtros e busca de atividades
- Controle de disponibilidade de vagas
- Aprovação e rejeição de solicitação pelo organizador

**Escopo excluído:**
- Testes de desempenho e carga
- Testes de segurança/invasão (penetration testing)
- Funcionalidades de comunidade
- Integração com APIs externas (geolocalização, push)

**Critérios de entrada:**
- Ambiente configurado com banco populado (mínimo: 3 atividades — uma pública com vaga, uma pública sem vaga e uma privada)
- Dois usuários cadastrados: um participante e um organizador

**Critérios de saída:**
- Casos do fluxo básico executados com sucesso
- Todos os fluxos alternativos cobertos por ao menos um caso de teste
- Nenhum defeito crítico em aberto

---

### Especificação dos Casos de Teste

---

#### CT-01 — Fluxo básico: inscrição bem-sucedida

| Campo | Descrição |
|---|---|
| **Caso de uso de origem** | Inscrever em atividades — Fluxo básico (passos 1 a 7) |
| **Objetivo** | Verificar que um usuário logado consegue filtrar, selecionar e solicitar participação em atividade com vagas disponíveis e ser aceito pelo organizador |
| **Pré-condição** | Usuário cadastrado e logado; atividade pública com vagas disponíveis cadastrada |
| **Dados de entrada** | Filtros: modalidade = "futebol", local = "São Paulo", nível = "iniciante" |
| **Passos** | 1. Usuário loga na plataforma<br>2. Acessa a aba de lista de atividades<br>3. Aplica os filtros desejados<br>4. Seleciona a atividade "Futebol no parque"<br>5. Visualiza os detalhes e confirma que há vagas<br>6. Clica em "Solicitar participação"<br>7. Organizador acessa as solicitações e aprova |
| **Resultado esperado** | Inscrição registrada com status "Confirmado"; vaga descontada da capacidade; participante recebe notificação de aceitação |
| **Pós-condição** | Participação com status ACEITO associada ao usuário e à atividade |

---

#### CT-02 — Pré-condição não satisfeita: usuário não logado

| Campo | Descrição |
|---|---|
| **Caso de uso de origem** | Pré-condição: ter login no Topa-aí |
| **Objetivo** | Verificar que o sistema impede a inscrição sem autenticação |
| **Pré-condição** | Usuário não autenticado |
| **Dados de entrada** | Nenhum |
| **Passos** | 1. Usuário tenta acessar a lista de atividades sem login<br>2. Tenta clicar em "Solicitar participação"<br>3. Tenta logar, porém não possui autenticação |
| **Resultado esperado** | Sistema redireciona para tela de login ou exibe mensagem: "Necessário estar logado. Por favor insira suas informações corretamente" |
| **Pós-condição** | Nenhuma inscrição registrada |

---

#### CT-03 — Fluxo alternativo 1: nenhuma atividade encontrada com os filtros

| Campo | Descrição |
|---|---|
| **Caso de uso de origem** | Fluxo alternativo 1 — passo 4: não encontrar atividade com características desejadas |
| **Objetivo** | Verificar o comportamento do sistema quando nenhuma atividade corresponde aos filtros selecionados |
| **Pré-condição** | Usuário logado; nenhuma atividade cadastrada com modalidade "surf" |
| **Dados de entrada** | Filtro: modalidade = "surf" |
| **Passos** | 1. Usuário acessa a lista de atividades<br>2. Aplica filtro: modalidade = "surf" |
| **Resultado esperado** | Sistema exibe mensagem "Nenhuma atividade encontrada"; usuário pode ajustar filtros ou limpar busca |
| **Pós-condição** | Nenhuma inscrição registrada |

---

#### CT-04 — Fluxo alternativo 2: atividade sem vagas disponíveis

| Campo | Descrição |
|---|---|
| **Caso de uso de origem** | Fluxo alternativo 2 — passo 6: não há disponibilidade, não é possível enviar solicitação |
| **Objetivo** | Verificar que o sistema bloqueia a solicitação quando a atividade está com capacidade máxima atingida |
| **Pré-condição** | Usuário logado; atividade com `getVagas() == 0` |
| **Dados de entrada** | Seleção da atividade "Corrida no parque" (capacidade esgotada) |
| **Passos** | 1. Usuário navega até a atividade sem vagas<br>2. Tenta clicar em "Solicitar participação" |
| **Resultado esperado** | Sistema exibe mensagem "Atividade sem vagas"; nenhuma participação a mais é criada |
| **Pós-condição** | Capacidade da atividade permanece inalterada; nenhuma participação registrada |

---

#### CT-05 — Fluxo alternativo 3: solicitação negada pelo organizador

| Campo | Descrição |
|---|---|
| **Caso de uso de origem** | Fluxo alternativo 3 — passo 7: solicitação de participação negada pelo organizador |
| **Objetivo** | Verificar que o sistema trata corretamente a rejeição e notifica o participante |
| **Pré-condição** | Participante com solicitação enviada (status PENDENTE); organizador logado |
| **Dados de entrada** | Organizador seleciona a solicitação do participante e clica em "Recusar" |
| **Passos** | 1. Organizador acessa as solicitações pendentes da sua atividade<br>2. Seleciona a solicitação<br>3. Clica em "Recusar" |
| **Resultado esperado** | Status da participação muda para REJEITADO; participante recebe notificação; vaga não é descontada da capacidade |
| **Pós-condição** | Participação com status REJEITADO; vaga permanece disponível |

---

#### CT-06 — Tentativa de inscrição duplicada

| Campo | Descrição |
|---|---|
| **Caso de uso de origem** | Regra de integridade de dados — pós-condição do caso de uso |
| **Objetivo** | Verificar que o sistema impede que o mesmo usuário envie mais de uma solicitação para a mesma atividade |
| **Pré-condição** | Usuário com solicitação já enviada (status PENDENTE) para a atividade |
| **Dados de entrada** | Segunda tentativa de solicitar participação na mesma atividade |
| **Passos** | 1. Usuário acessa a atividade para a qual já enviou solicitação<br>2. Tenta solicitar participação novamente |
| **Resultado esperado** | Sistema exibe mensagem "Solicitação já enviada"; nova participação não é criada, evitando duplicidade |
| **Pós-condição** | Apenas uma participação registrada para o par (usuário, atividade) |

---

#### CT-07 — Combinação de múltiplos filtros

| Campo | Descrição |
|---|---|
| **Caso de uso de origem** | Fluxo básico — passo 3: filtrar por modalidade, local, horário, público-alvo |
| **Objetivo** | Verificar que a combinação de múltiplos filtros retorna somente atividades que satisfazem todos os critérios — exercitando o padrão Strategy |
| **Pré-condição** | Usuário logado; banco com ao menos 5 atividades de modalidades e níveis variados |
| **Dados de entrada** | Filtros: modalidade = "basquete", local = "São Paulo", nível = "intermediário", público-alvo = "adultos" |
| **Passos** | 1. Usuário aplica os quatro filtros simultaneamente<br>2. Analisa a lista de resultados |
| **Resultado esperado** | Apenas atividades que satisfazem todos os critérios são exibidas; demais atividades são excluídas da lista |
| **Pós-condição** | Nenhuma inscrição registrada — o caso testa somente os filtros (padrão Strategy) |

---

### Resumo dos casos de teste

| ID | Nome resumido | Fluxo coberto | Resultado esperado | Requisito funcional | Padrão GoF |
|---|---|---|---|---|---|
| CT-01 | Inscrição bem-sucedida | Básico completo (passos 1 ao 7) | Participação confirmada | RF-01, RF-09, RF-10 | Facade (InscricaoService) |
| CT-02 | Acesso sem login | Pré-condição falha | Redirecionamento ao login | RF-01, RF-02 |  |
| CT-03 | Sem resultado nos filtros | Alternativo 1 (passo 4) | Mensagem "nenhum resultado" | RF-05 | Strategy (filtros) |
| CT-04 | Atividade sem vagas | Alternativo 2 (passo 6) | Botão bloqueado | RF-06, RF-09 |  |
| CT-05 | Solicitação negada | Alternativo 3 (passo 7) | Notificação de rejeição | RF-10, RF-11 | Observer (notificação) |
| CT-06 | Inscrição duplicada | Regra de negócio | Impedimento de duplicata | RF-05 |  |
| CT-07 | Filtros combinados | Básico (passo 3) | Lista filtrada corretamente | RF-05 (filtros múltiplos) | Strategy (filtros) |

***
# Diagrama de Pacotes

O diagrama abaixo representa a arquitetura em pacotes do sistema, demonstrando a separação entre interface, regras de negócio, entidades do domínio, serviços externos e persistência de dados.

A estrutura foi organizada para facilitar a manutenção, escalabilidade e reutilização de componentes, seguindo princípios de modularização e separação de responsabilidades.

Principais divisões:
- <span style="color:#d4b24c"><strong>Telas e Componentes</strong></span>: responsáveis pela interface do usuário.
- <span style="color:#5b9b5b"><strong>Casos de Uso</strong></span>: gerenciamento das funcionalidades principais do sistema.
- <span style="color:#c96b6b"><strong>Domínio</strong></span>: entidades e interfaces de repositório.
- <span style="color:#8c6bb1"><strong>Infraestrutura e Serviços</strong></span>: integração com banco de dados, autenticação, notificações e geolocalização.
- <span style="color:#d6a85f"><strong>Implementações de Repositório e Serviços</strong></span>: camada responsável pela comunicação com os dados e serviços externos.

***

## Diagrama

<img width="1252" height="840" alt="DiagramaPacotes OFICIAL drawio" src="https://github.com/user-attachments/assets/979cd67a-c6a7-4210-9b58-f47d0e3b70e4" />

