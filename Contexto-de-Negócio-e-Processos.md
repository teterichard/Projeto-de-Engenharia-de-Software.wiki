# 2	Contexto de Negócio e Processos

O projeto está inserido no contexto de organização e descoberta de atividades sociais e físicas entre pessoas com interesses semelhantes. Atualmente, muitos eventos e encontros são organizados de maneira informal, principalmente por meio de aplicativos de mensagens ou redes sociais. Essa forma de organização gera dificuldades como perda de informações importantes, falta de controle de participantes e baixa visibilidade dos eventos. Além disso, pessoas interessadas em participar de atividades físicas ou sociais muitas vezes enfrentam dificuldades para encontrar eventos próximos ou grupos com interesses compatíveis. Organizadores de eventos também encaram desafios na divulgação e na gestão de participantes.

Nesse cenário, surge a proposta de uma plataforma digital que permita centralizar a organização de atividades e eventos, facilitando tanto para usuários interessados em participar quanto para organizadores que desejam divulgar suas atividades e até mesmo ampliar seu público. A solução proposta permite que usuários do Topa-aí criem atividades, convidem outras pessoas, confirmem presença em eventos e recebam notificações sobre atividades relevantes. Dessa forma, a plataforma busca melhorar a organização das interações sociais e incentivar a participação em atividades coletivas.

***

### 2.1	Modelo de Negócio Proposto
O modelo de negócio proposto consiste em uma plataforma que conecta pessoas interessados em participar de atividades em coletivo ou organizações que desejam promovê-las. No processo proposto, um usuário pode criar uma atividade informando detalhes e, pós a criação, essa atividade pode ser visualizada por outros usuários da plataforma, dependendo da visibilidade (privada ou pública). Os usuários podem então demonstrar interesse ou confirmar participação na atividade. Além disso, o criador da atividade pode enviar convites para outros usuários, incentivando sua participação.

Sempre que ocorre alguma interação relevante, como o envio de um convite ou confirmação de participação, o sistema pode gerar notificações para os usuários envolvidos, mantendo todos informados sobre atualizações relacionadas às atividades.

Esse fluxo de interação cria um ambiente onde eventos podem ser facilmente organizados, divulgados e acompanhados pelos participantes.  


<img width="1735" height="543" alt="Captura de tela 2026-03-13 204137" src="https://github.com/user-attachments/assets/0fb69baf-6f31-4605-8f6e-70ad354bb919" />
<img width="1708" height="551" alt="Captura de tela 2026-03-13 204112" src="https://github.com/user-attachments/assets/3cc0f200-289d-45f5-9630-985dc443e997" />

Assim, estes fluxos apresentam como o projeto é capaz de solucionar as problemáticas das personas apresentadas anteriormente em [1.2 Visão atual do negócio](https://github.com/teterichard/Projeto-de-Engenharia-de-Software/wiki/Objetivo#12vis%C3%A3o-atual-do-neg%C3%B3cio).  

  
<img width="auto" height="auto" alt="Fluxo Angela" src="https://github.com/user-attachments/assets/a93cb574-d9ba-4dbd-afb4-22cf77f0fb44" />
<img width="auto" height="auto" alt="Fluxo Francisco" src="https://github.com/user-attachments/assets/1c3466a9-7a92-4886-9252-844effb5c35f" />
<img width="auto" height="auto" alt="Fluxo Mariana" src="https://github.com/user-attachments/assets/5159ef1d-4029-41a8-a933-d4a511e78c98" />



***

### 2.2	Diagrama de Classes de Domínio
As classes identificadas no domínio incluem Usuário, Atividade, Convite, Notificação, MembroComunidade, Comunidade, Mensagem e Participação.

```mermaid
classDiagram
    class Usuario {
        +int id
        +string nome
        +string email
        +string senha
        +string bio
        +string localidade
        +string proficiencia
        +criarAtividade()
        +entrarComunidade()
        +avaliar()
    }

    class Comunidade {
        +int id
        +string nome
        +string descricao
        +bool ehPrivada
        +string dataCriacao
        +adicionarMembro()
    }

    class MembroComunidade {
        +int id_usuario
        +int id_comunidade
        +string papel (Admin/Membro)
        +string dataEntrada
    }

    class Atividade {
        +int id
        +string titulo
        +string descricao
        +string tipo
        +string nivel
        +string publicoAlvo     
        +datetime dataHora
        +int capacidadeMaxima
        +string visibilidade
        +string status
    }

    class Participacao {
        +int id
        +string status (Confirmado/Pendente)
        +bool checkInRealizado
        +datetime dataCheckIn
        +realizarCheckIn()
    }

    class CheckIn {
        +int idCheckIn
        +DateTime dataHoraEntrada
        +String status (confirmado/pendente)
        +realizarCheckIn()
        +cancelarCheckIn()
    }

    class Avaliacao {
        +int id
        +int nota (1-5)
        +string comentario
        +string tipoAlvo (Usuario/Atividade/Comunidade)
        +int id_alvo
    }

    class Mensagem {
        +int id
        +string conteudo
        +datetime dataEnvio
    }

    class Convite {
        +int id
        +int id_remetente
        +int id_destinatario
        +datetime dataEnvio
        +string status
        +string titulo
        +string corpo
    }

    class Notificacao {
        +int id
        +datetime dataEnvio
        +string titulo
        +string corpo
        +string tipo
    }

    Usuario "1" --> "0..*" Comunidade : "Cria/Dono"
    Usuario "1" --> "0..*" MembroComunidade : "Participa"
    Comunidade "1" --* "0..*" MembroComunidade : "Possui"
    
    Usuario "1" --> "0..*" Convite : "Envia/Recebe"
    Atividade "1" --> "0..*" Convite : "Referente a"
    
    Usuario "1" --> "0..*" Notificacao : "Recebe"
    Atividade "1" --> "0..*" Notificacao : "Gera"

    Comunidade "1" --> "0..*" Atividade : "Hospeda"
    Usuario "1" --> "0..*" Atividade : "Organiza (Individual)"
    
    Usuario "1" --> "0..*" Participacao : "Inscreve-se"
    Atividade "1" --o "0..*" Participacao : "Recebe"

    Participacao "1" -- "1" CheckIn : "Gera/Confirma"
    
    Usuario "1" --> "0..*" Avaliacao : "Escreve"
    Avaliacao "*" --> "1" Atividade : "Referente a"
    Avaliacao "*" --> "1" Usuario : "Referente a (Perfil)"
    Avaliacao "*" --> "1" Comunidade : "Referente a"
    
    Comunidade "1" --> "0..*" Mensagem : "Possui Chat"
    Usuario "1" --> "0..*" Mensagem : "Envia"
```


> Dicionário de Dados das Classes

* Usuário: representa os indivíduos que utilizam a plataforma. Cada usuário possui informações básicas como id, nome, email, localização, idade, gostos e prificiência, permitindo identificação e personalização da experiência dentro do sistema .

* Atividade: representa os eventos ou atividades organizadas dentro da plataforma, contendo informações como id, título, descrição, tipo de atividade, nível de dificuldade, data, local, visibilidade (privada ou pública) e status. Um usuário pode criar atividades e também participar de atividades criadas por outros usuários.

* Convite: representa os convites enviados entre usuários para participar de uma determinada atividade. Esse elemento permite que organizadores convidem pessoas específicas para eventos, e contem informações como id, id do remetente e do destinatário, data, status, título e corpo.

* Participação: representa a confirmação de presença de um usuário em uma atividade e contem informações como id, id usuario, status de confirmação e a data  de confirmação. Essa classe funciona como uma entidade intermediária que registra quais usuários irão participar de determinada atividade, permitindo que se controle os participantes.

* Notificação: representa as mensagens enviadas pelo sistema para informar os usuários sobre eventos importantes, como convites recebidos, confirmações de participação ou atualizações em atividades. Nela se emcontram o id, data de envio, corpo da notificação, tipo e o título.

* Comunidade: representa grupos de usuários com interesses em comum que se reúnem na plataforma. Cada comunidade possui informações como id, nome, descrição, status de visibilidade (pública ou privada) e data de criação. Elas servem como núcleos onde os membros podem organizar atividades exclusivas e interagir entre si, permitindo uma organização mais segmentada do que as atividades avulsas.

* Avaliação: representa o feedback qualitativo e quantitativo registrado dentro do sistema. contem informações como id, nota (escala numérica), comentário textual e a identificação do alvo (quem ou o que esta sendo avaliado ), Esta classe é versátil, permitindo que usuários avaliem a experiencia em uma atividade especifica ou a conduta de outro usuário, promovendo segurança e confiabilidade na plataforma.

* Mensagem: representa as interações de texto em tempo real entre os usuários, principalmente dentro dos contexto das comunidades, contem o id, o conteúdo da mensagem e o registro de data e hora de envio. ela e fundamental para permitir a comunicação direta e a coordenação de detalhes das atividades sem que o usuario precise sair do aplicativo.
