Welcome to the Projeto-de-Engenharia-de-Software wiki!



1. Instagram (domínio da Meta)
Domínio/Negócio: Plataforma de rede social e entretenimento focada em compartilhamento visual (fotos, vídeos, Reels).
Modelo de Negócios: Baseado em publicidade digital direcionada (Instagram Ads), marketing de influenciadores e e-commerce integrado (Instagram Shopping). É um negócio de atenção do usuário, monetizando o tempo gasto na plataforma.
Foco: Conectar pessoas, promover marcas e permitir a venda de produtos/serviços. 
YouTube
YouTube
 +4
2. Blacktag (blacktag.com.br)
Domínio/Negócio: Plataforma de venda de ingressos e gestão de eventos, focada no público jovem e universitário no Brasil.
Modelo de Negócios: Atua como um portal que facilita a organização de festas e eventos, fornecendo ferramentas de venda de ingressos, check-in, e, em alguns casos, produtos, funcionando como um intermediário entre promotores e consumidores finais.
Foco: Simplificar a gestão de vendas para produtores e facilitar a compra de ingressos para festas, atléticas e formaturas. 
Apple
Apple
 +3
Resumo da Diferença:
Instagram: Mídia Social / Publicidade.
Blacktag: Ticketing / Gestão de Eventos. 



Seu projeto transita entre dois domínios principais, criando uma solução híbrida:
Rede Social de Nicho (Social Networking): Focada em conexões baseadas em interesses e atividades em comum (como o Strava ou o Meetup).
Gestão de Eventos e Comunidades (Event Tech): Focada na logística, confirmações (RSVP) e divulgação de informações para grupos ou o público geral.
Domínio Principal
O termo técnico mais adequado para o seu negócio é Social Discovery & Event Management. O foco não é apenas "conversar", mas facilitar que as pessoas se encontrem no mundo real ou virtual através de atividades e programas específicos.
Diferenciais do seu modelo:
C2C (Consumer to Consumer): Pessoas físicas criando atividades (ex: "quem quer jogar vôlei hoje?").

B2C (Business to Consumer): Empresas criando eventos para engajamento e venda.
Privacidade Granular: A capacidade de alternar entre "Aberto", "Grupo Restrito" e "Privado" é o que define o seu diferencial de governança de comunidade.
Você já pensou se o foco inicial do app seria mais voltado para atividades casuais/esportivas ou para eventos corporativos/festas?





1 Objetivo
[O documento tem por objetivo descrever a situação atual do negócio e fornecer uma visão geral do escopo do produto de software a ser desenvolvido.]
1.1 Necessidade de Negócio
<Descrever problema/necessidade que o software irá solucionar/atender>

1.2 Visão atual do Negócio
2 < Realizar uma análise do processo atual denominado “As Is” (como é).> Elaborar um diagrama de Atividades ou BPMN de Como é os Processos Principais do Cenário de negócio definido pelo Grupo.
 









Necessidade de negocio:
 - Organização de atividades e eventos, onde pessoas que buscam fazer atividades fisicas com outras pessoas,organizar eventos com amigos, encontrar atividades por perto, conhecer pessoas novas ou apenas querem organizar sua agenda de eventos possam resolver seus problemas. Nossa solução busca trazer a organização e influenciar novas relações. Empresas de eventos de atividade fisica tambem podem se organizar por aqui, permitindo divulgar suas atividades e ter um controle de quem irá comparecer, engajando um maior publico, visto que quando um usuario confirma pesenca seus amigos sao notificados sobre este evento. tambem sera possivel seguir perfis e temas para que voce seja notificado sobre eventos de seu interesse.
https://miro.com/welcomeonboard/NDh3REJWSDZoRW9NZEZlemJiMXR1b2lTemxhWnJJbm9TRStXVVhyUlIyVU91SHJscFRMVWVZcmhyM29wMVJXcVgvdzhOQTlUbGlFYVBHK3pBT21YNWhYZVFYbVl5bGYyVU1YRlRnVnZabGgxc1UvVVU4TTRRVmZuN080Ym1OblpBS2NFMDFkcUNFSnM0d3FEN050ekl3PT0hdjE=?share_link_id=568362996456 

```mermaid
flowchart LR

%% ===== Pool: Usuários =====
subgraph P1["Pool: Usuários"]
direction LR

  %% Lane: Pessoa
  subgraph L1["Lane: Pessoa"]
    A((Início: Planejar Sábado))
    B[Está em dúvida sobre o que fazer]
    C[Procura eventos no Instagram]
    D{Encontrou evento interessante?}
    E[Pergunta a um amigo]
  end

  %% Lane: Amigos
  subgraph L2["Lane: Amigos"]
    F{Amigo quer ir?}
    G[Confirmam interesse no evento]
    H[Chamam mais amigos]
  end

end

%% ===== Pool: Plataformas Digitais =====
subgraph P2["Pool: Plataformas Digitais"]
direction LR

  %% Lane: Instagram
  subgraph L3["Lane: Instagram"]
    I[Visualizar posts ou stories do evento]
  end

  %% Lane: WhatsApp
  subgraph L4["Lane: WhatsApp"]
    J[Conversar e combinar presença]
    K[Adicionar mais amigos ao grupo/conversa]
  end

end

%% ===== Pool: Empresa Organizadora =====
subgraph P3["Pool: Sephora"]
direction LR

  %% Lane: Website
  subgraph L5["Lane: Site do Evento"]
    L[Acessar site do evento]
    M[Preencher inscrição]
    N[Realizar pagamento]
    O[Receber confirmação de inscrição]
  end

end

%% ===== Fluxo principal =====
A --> B --> C --> I --> D
D -- Não --> C
D -- Sim --> E --> J --> F
F -- Não --> B
F -- Sim --> G --> H --> K --> L
L --> M --> N --> O
O --> P[Guardar confirmação manualmente]
P --> Q((Fim))
