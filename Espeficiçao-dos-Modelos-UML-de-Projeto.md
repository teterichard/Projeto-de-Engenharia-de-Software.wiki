## Modelos de Interação para realização dos casos de uso
### Caso de Uso 1: inscrever em atividade
<img width="568" height="392" alt="image" src="https://github.com/user-attachments/assets/dbc2a877-37ed-4c24-9131-c3aa3e08969d" />

### Caso de Uso 2: inscrever em comunidade
<img width="509" height="404" alt="image" src="https://github.com/user-attachments/assets/2e02102b-cc09-4d93-87d7-02e9a26a3acf" />


### Caso de Uso 3: criar atividade
<img width="698" height="392" alt="image" src="https://github.com/user-attachments/assets/4d38f670-466b-4da5-98ee-40e712e1573c" />


### Caso de Uso 4: criar comunidade
<img width="632" height="386" alt="image" src="https://github.com/user-attachments/assets/231d427e-77f5-4773-9e9c-0d4bbdd35bf9" />


## Diagrama de Classes de Projeto

```mermaid

classDiagram
    direction TB

    %% --------------------------------------------------------
    %% ENUMERAÇÕES
    %% --------------------------------------------------------

    class TipoVisibilidadeEnum {
        <<enumeration>>
        PUBLICA
        PRIVADA
    }

    class StatusAtividadeEnum {
        <<enumeration>>
        AGENDADA
        ATIVA
        CANCELADA
        CONCLUIDA
    }

    class StatusParticipacaoEnum {
        <<enumeration>>
        PENDENTE
        ACEITO
        REJEITADO
    }

    class StatusConviteEnum {
        <<enumeration>>
        PENDENTE
        ACEITO
        RECUSADO
    }

    class PapelEnum {
        <<enumeration>>
        ADMIN
        MEMBRO
    }

    class TipoNotificacaoEnum {
        <<enumeration>>
        SOLICITACAO
        CONVITE
        ACEITO
        REJEITADO
        ATUALIZACAO
    }

    class TipoAvaliacaoEnum {
        <<enumeration>>
        ATIVIDADE
        USUARIO
        COMUNIDADE
    }

    %% --------------------------------------------------------
    %% CLASSES AUXILIARES (pedido da professora)
    %% --------------------------------------------------------

    class Local {
        -Long id
        -String logradouro
        -String bairro
        -String cidade
        -String estado
        -String cep
        -Double latitude
        -Double longitude
        +Local(logradouro: String, cidade: String, estado: String)
        +getEnderecoCompleto() String
        +filtrar_local(filtro: String) List~Local~
        +getLatitude() Double
        +getLongitude() Double
    }

    class Data {
        -Long id
        -LocalDate data
        -LocalTime horarioInicio
        -LocalTime horarioFim
        -String recorrencia
        +Data(data: LocalDate, horarioInicio: LocalTime)
        +filtrar_data(filtro: LocalDate) List~Data~
        +getDataFormatada() String
        +getHorarioFormatado() String
        +isDisponivel() boolean
    }

    class Visibilidade {
        -Long id
        -TipoVisibilidadeEnum tipo
        -boolean exigeAprovacao
        +Visibilidade(tipo: TipoVisibilidadeEnum)
        +isPublica() boolean
        +isPrivada() boolean
        +exigeAprovacao() boolean
        +getTipo() TipoVisibilidadeEnum
    }

    %% --------------------------------------------------------
    %% USUARIO
    %% --------------------------------------------------------

    class Usuario {
        -Long id
        -String nome
        -String email
        -String senhaHash
        -String bio
        -String localidade
        -int idadeAnos
        -String proficiencia
        -LocalDate dataCadastro
        +Usuario(nome: String, email: String, senha: String)
        +getNome() String
        +getEmail() String
        +getSenhaHash() String
        +setLocalidade(local: String) void
        +get_usuario_e_valida(email: String, senha: String) Usuario
        +criarAtividade(modalidade: String, local: Local, horario: Data, nivel: String, publico: String, vis: Visibilidade) Atividade
        +criarComunidade(modalidade: String, vagas: int, descricao: String, vis: Visibilidade) Comunidade
        +convidarParticipantes(ids: List~Long~, id_atividade: Long, titulo: String, corpo: String) void
        +avaliar(nota: int, comentario: String, tipo: TipoAvaliacaoEnum, idAlvo: Long) Avaliacao
        +enviarMensagem(comunidade: Comunidade, conteudo: String) Mensagem
    }

    %% --------------------------------------------------------
    %% ATIVIDADE
    %% --------------------------------------------------------

    class Atividade {
        -Long id
        -String titulo
        -String descricao
        -String modalidade
        -String nivel
        -String publicoAlvo
        -int capacidadeMaxima
        -StatusAtividadeEnum status
        -Usuario organizador
        -Local local
        -Data horario
        -Visibilidade visibilidade
        -List~Participacao~ participacoes
        -List~Convite~ convites
        +Atividade(organizador: Usuario, modalidade: String, local: Local, horario: Data, nivel: String, publico: String, vis: Visibilidade)
        +filtrar_local() Atividade 
        +filtrar_data() Atividade 
        +filtrar_disponibilidade() Atividade 
        +getVagas() int
        +temVaga() boolean
        +cancelar() void
        +concluir() void
        +getStatus() StatusAtividadeEnum
        +adicionarParticipacao(p: Participacao) void

    }

    %% --------------------------------------------------------
    %% COMUNIDADE
    %% --------------------------------------------------------

    class Comunidade {
        -Long id
        -String nome
        -String modalidade
        -String descricao
        -int vagasMaximas
        -LocalDate dataCriacao
        -Visibilidade visibilidade
        -Usuario dono
        -List~MembroComunidade~ membros
        -List~Mensagem~ mensagens
        +Comunidade(dono: Usuario, modalidade: String, descricao: String, vagas: int, vis: Visibilidade)
        +getDetalhes() String
        +getVagas() int
        +adicionarMembro(usuario: Usuario, papel: PapelEnum) MembroComunidade
        +removerMembro(usuario: Usuario) void
        +getQtdMembros() int
    }

    %% --------------------------------------------------------
    %% MEMBRO COMUNIDADE
    %% --------------------------------------------------------

    class MembroComunidade {
        -Long id
        -PapelEnum papel
        -LocalDate dataEntrada
        -Usuario usuario
        -Comunidade comunidade
        +MembroComunidade(usuario: Usuario, comunidade: Comunidade, papel: PapelEnum)
        +getPapel() PapelEnum
        +setPapel(papel: PapelEnum) void
        +adicionarParticipacao(id_usuario: Long, id_participacao: Long) void
    }

    %% --------------------------------------------------------
    %% PARTICIPACAO
    %% --------------------------------------------------------

    class Participacao {
        -Long id
        -StatusParticipacaoEnum status
        -boolean checkInRealizado
        -LocalDateTime dataCheckIn
        -LocalDateTime dataSolicitacao
        -Usuario participante
        -Atividade atividade
        +Participacao(participante: Usuario, atividade: Atividade, status: StatusParticipacaoEnum)
        +confirmar() void
        +rejeitar() void
        +realizarCheckIn() void
        +getStatus() StatusParticipacaoEnum
        +adicionarParticipacao(id_usuario: Long, id_participacao: Long) void
    }

    %% --------------------------------------------------------
    %% CONVITE
    %% --------------------------------------------------------

    class Convite {
        -Long id
        -StatusConviteEnum status
        -LocalDateTime dataEnvio
        -String titulo
        -String corpo
        -Usuario remetente
        -Usuario destinatario
        -Atividade atividade
        +Convite(remetente: Usuario, destinatario: Usuario, atividade: Atividade, titulo: String, corpo: String)
        +aceitar() void
        +recusar() void
        +getStatus() StatusConviteEnum
        +resposta_do_convite() StatusConviteEnum
    }

    %% --------------------------------------------------------
    %% NOTIFICACAO
    %% --------------------------------------------------------

    class Notificacao {
        -Long id
        -String titulo
        -String corpo
        -TipoNotificacaoEnum tipo
        -LocalDateTime dataEnvio
        -boolean lida
        -Usuario destinatario
        +Notificacao(destinatario: Usuario, titulo: String, corpo: String, tipo: TipoNotificacaoEnum)
        +marcarComoLida() void
        +isLida() boolean
        +envio_solicitacao() void
        +resposta_solicitacao() void
    }

    %% --------------------------------------------------------
    %% AVALIACAO
    %% --------------------------------------------------------

    class Avaliacao {
        -Long id
        -int nota
        -String comentario
        -TipoAvaliacaoEnum tipoAlvo
        -Long idAlvo
        -LocalDateTime dataAvaliacao
        -Usuario autor
        +Avaliacao(autor: Usuario, nota: int, comentario: String, tipo: TipoAvaliacaoEnum, idAlvo: Long)
        +getNota() int
        +getTipoAlvo() TipoAvaliacaoEnum
    }

    %% --------------------------------------------------------
    %% MENSAGEM
    %% --------------------------------------------------------

    class Mensagem {
        -Long id
        -String conteudo
        -LocalDateTime dataEnvio
        -Usuario remetente
        -Comunidade comunidade
        +Mensagem(remetente: Usuario, comunidade: Comunidade, conteudo: String)
        +getDataEnvio() LocalDateTime
    }

    %% --------------------------------------------------------
    %% RELACIONAMENTOS - USUARIO
    %% --------------------------------------------------------

    Usuario "1" --> "0..*" Atividade        : organiza
    Usuario "1" --> "0..*" Comunidade       : cria
    Usuario "1" --> "0..*" Participacao     : solicita
    Usuario "1" --> "0..*" Convite          : envia / recebe
    Usuario "1" --> "0..*" Notificacao      : recebe
    Usuario "1" --> "0..*" Avaliacao        : escreve
    Usuario "1" --> "0..*" MembroComunidade : pertence
    Usuario "1" --> "0..*" Mensagem         : envia

    %% --------------------------------------------------------
    %% RELACIONAMENTOS - ATIVIDADE
    %% --------------------------------------------------------

    Atividade "1" --> "1"    Local        : possui
    Atividade "1" --> "1"    Data         : possui
    Atividade "1" --> "1"    Visibilidade : define
    Atividade "1" *-- "0..*" Participacao : composta por
    Atividade "1" --> "0..*" Convite      : referenciada em
    Atividade "1" --> "0..*" Notificacao  : gera
    Atividade "1" --> "0..*" Avaliacao    : avaliada por

    %% --------------------------------------------------------
    %% RELACIONAMENTOS - COMUNIDADE
    %% --------------------------------------------------------

    Comunidade "1" --> "1"    Visibilidade     : define
    Comunidade "1" *-- "0..*" MembroComunidade : composta por
    Comunidade "1" --> "0..*" Mensagem         : possui chat
    Comunidade "1" --> "0..*" Avaliacao        : avaliada por

    %% --------------------------------------------------------
    %% DEPENDÊNCIAS COM ENUMERAÇÕES
    %% --------------------------------------------------------

    Visibilidade     ..> TipoVisibilidadeEnum   : usa
    Atividade        ..> StatusAtividadeEnum    : usa
    Participacao     ..> StatusParticipacaoEnum : usa
    Convite          ..> StatusConviteEnum      : usa
    MembroComunidade ..> PapelEnum              : usa
    Notificacao      ..> TipoNotificacaoEnum    : usa
    Avaliacao        ..> TipoAvaliacaoEnum      : usa
 ```
## Diagrama de classe com interfaces explícitas

<img width="896" height="869" alt="DiagramaComponentes drawio" src="https://github.com/user-attachments/assets/955a0494-db8a-4fd1-ac7b-e08d7f079a8f" />
