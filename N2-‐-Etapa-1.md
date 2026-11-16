[🏠 Home](Home) › [N2](N2-%E2%80%90-Diagramas-de-Sequ%C3%AAncia-e-Classes-de-Projeto) › **Etapa 1**

# Etapa 1 - Login por SMS e apresentação dos planos

**Caso de uso:** Assinar Plano de Refeições  
**Passos do cenário:** 1 a 5  
**Telas do protótipo:** Tela 1 (Login) e Tela 2 (Planos)  
**Fluxo alternativo tratado:** FA1 - Código de confirmação inválido

O Assinante informa o celular e recebe por SMS o PIN de 4 dígitos (CodigoVerificacao). O sistema valida o PIN e o prazo de validade, controla as tentativas e apresenta os planos.

## Estímulos do ator (o sistema deve responder)

| # | Estímulo do Assinante | Objeto que recebe |
|---|---|---|
| 1 | `informarCelular(numeroCelular: String)` | :TelaLogin |
| 2 | `informarPin(pin: String)` | :TelaLogin |
| 3 | `solicitarNovoCodigo()` | :TelaLogin |

## Objetos envolvidos

| Estereótipo | Objeto |
|---|---|
| «Fronteira» | `:TelaLogin` |
| «Controle» | `:ControladorAssinatura` |
| «Colecao» | `:ColecaoAssinantes` |
| «Entidade» | `:Assinante` |
| «Entidade» | `:CodigoVerificacao` |
| «Fronteira» | `:GatewaySMS` |
| «Colecao» | `:ColecaoPlanos` |
| «Fronteira» | `:TelaPlanos` |

## Diagrama de sequência

<a href="https://github.com/user-attachments/assets/5f218ac3-1845-4a19-8742-18785847312a" target="_blank"><img alt="ds1" src="https://github.com/user-attachments/assets/5f218ac3-1845-4a19-8742-18785847312a" /></a>

*🔍 Clique na imagem para abrir em tamanho real.*



## Diagrama de classes de projeto

Classes com borda vermelha são as classes novas de projeto (Fronteira, Controle, Coleção, Processador). As azuis vêm do diagrama de domínio.

<a href="https://github.com/user-attachments/assets/f2c1ddcf-683f-4ffe-8816-f740cc72aa73" target="_blank"><img alt="dcp1" src="https://github.com/user-attachments/assets/f2c1ddcf-683f-4ffe-8816-f740cc72aa73" /></a>

*🔍 Clique na imagem para abrir em tamanho real.*

## Mapeamento das mensagens para as classes

Cada mensagem recebida por um objeto no diagrama de sequência virou um método da classe desse objeto.

| Mensagem no diagrama de sequência | Remetente | Método na classe |
|---|---|---|
| `informarCelular(numeroCelular: String)` | Assinante | TelaLogin.informarCelular() |
| `solicitarCodigo(numeroCelular: String)` | TelaLogin | ControladorAssinatura.solicitarCodigo() |
| `buscarPorCelular(numeroCelular: String): Assinante` | ControladorAssinatura | ColecaoAssinantes.buscarPorCelular() |
| `«create» Assinante(numeroCelular: String)` | ControladorAssinatura | Assinante.Assinante() |
| `adicionar(assinante: Assinante)` | ControladorAssinatura | ColecaoAssinantes.adicionar() |
| `gerarCodigoVerificacao(): CodigoVerificacao` | ControladorAssinatura | Assinante.gerarCodigoVerificacao() |
| `«create» CodigoVerificacao()` | Assinante | CodigoVerificacao.CodigoVerificacao() |
| `obterPin(): String` | ControladorAssinatura | CodigoVerificacao.obterPin() |
| `enviarSMS(numeroCelular: String, pin: String)` | ControladorAssinatura | GatewaySMS.enviarSMS() |
| `exibirCampoPin()` | ControladorAssinatura | TelaLogin.exibirCampoPin() |
| `informarPin(pin: String)` | Assinante | TelaLogin.informarPin() |
| `validarPin(pin: String)` | TelaLogin | ControladorAssinatura.validarPin() |
| `validarPin(pin: String): boolean` | ControladorAssinatura | Assinante.validarPin() |
| `validar(pin: String): boolean` | Assinante | CodigoVerificacao.validar() |
| `ativarConta()` | ControladorAssinatura | Assinante.ativarConta() |
| `listarPlanos(): List<PlanoAssinatura>` | ControladorAssinatura | ColecaoPlanos.listarPlanos() |
| `exibirPlanos(planos: List<PlanoAssinatura>)` | ControladorAssinatura | TelaPlanos.exibirPlanos() |
| `obterTentativas(): int` | ControladorAssinatura | Assinante.obterTentativas() |
| `obterTentativas(): int` | Assinante | CodigoVerificacao.obterTentativas() |
| `exibirMensagem(mensagem: String)` | ControladorAssinatura | TelaLogin.exibirMensagem() |
| `exibirOpcaoNovoCodigo()` | ControladorAssinatura | TelaLogin.exibirOpcaoNovoCodigo() |
| `solicitarNovoCodigo()` | Assinante | TelaLogin.solicitarNovoCodigo() |
| `reenviarCodigo()` | TelaLogin | ControladorAssinatura.reenviarCodigo() |

<details><summary>Código-fonte Mermaid dos diagramas</summary>

```mermaid
sequenceDiagram
    autonumber
    actor A as Assinante
    participant TL as «Fronteira»<br/>:TelaLogin
    participant CT as «Controle»<br/>:ControladorAssinatura
    participant CA as «Colecao»<br/>:ColecaoAssinantes
    participant AS as «Entidade»<br/>:Assinante
    participant CV as «Entidade»<br/>:CodigoVerificacao
    participant SMS as «Fronteira»<br/>:GatewaySMS
    participant CP as «Colecao»<br/>:ColecaoPlanos
    participant TP as «Fronteira»<br/>:TelaPlanos

    Note over A,TL: Passo 1
    A->>TL: informarCelular(numeroCelular: String)
    TL->>CT: solicitarCodigo(numeroCelular: String)
    CT->>CA: buscarPorCelular(numeroCelular: String): Assinante
    opt assinante ainda não cadastrado
        CT->>AS: «create» Assinante(numeroCelular: String)
        CT->>CA: adicionar(assinante: Assinante)
    end
    Note over CT,SMS: Passo 2
    CT->>AS: gerarCodigoVerificacao(): CodigoVerificacao
    AS->>CV: «create» CodigoVerificacao()
    CT->>CV: obterPin(): String
    CT->>SMS: enviarSMS(numeroCelular: String, pin: String)
    CT->>TL: exibirCampoPin()

    loop até o PIN ser validado
        Note over A,TL: Passo 3
        A->>TL: informarPin(pin: String)
        TL->>CT: validarPin(pin: String)
        Note over CT,CV: Passo 4
        CT->>AS: validarPin(pin: String): boolean
        AS->>CV: validar(pin: String): boolean
        Note right of CV: confere o PIN e a dataExpiracao<br/>e soma 1 em tentativas se falhar
        alt PIN correto e dentro do prazo
            CT->>AS: ativarConta()
            Note over CT,TP: Passo 5
            CT->>CP: listarPlanos(): List<PlanoAssinatura>
            CT->>TP: exibirPlanos(planos: List<PlanoAssinatura>)
        else PIN inválido ou expirado (FA1)
            CT->>AS: obterTentativas(): int
            AS->>CV: obterTentativas(): int
            alt tentativas < 3 (FA1 passos 1 a 3)
                CT->>TL: exibirMensagem(mensagem: String)
            else tentativas = 3 (FA1 passo 5)
                CT->>TL: exibirOpcaoNovoCodigo()
                A->>TL: solicitarNovoCodigo()
                TL->>CT: reenviarCodigo()
                CT->>AS: gerarCodigoVerificacao(): CodigoVerificacao
                AS->>CV: «create» CodigoVerificacao()
                CT->>CV: obterPin(): String
                CT->>SMS: enviarSMS(numeroCelular: String, pin: String)
            end
        end
    end
```

```mermaid
classDiagram
    direction TB
    class TelaLogin {
        <<Fronteira>>
        +informarCelular(numeroCelular: String)
        +informarPin(pin: String)
        +solicitarNovoCodigo()
        +exibirCampoPin()
        +exibirMensagem(mensagem: String)
        +exibirOpcaoNovoCodigo()
    }
    class TelaPlanos {
        <<Fronteira>>
        +exibirPlanos(planos: List~PlanoAssinatura~)
    }
    class GatewaySMS {
        <<Fronteira>>
        +enviarSMS(numeroCelular: String, pin: String)
    }
    class ControladorAssinatura {
        <<Controle>>
        -assinanteAtual: Assinante
        -assinaturaAtual: Assinatura
        -pedidoAtual: Pedido
        -categoriaAtual: CategoriaCardapio
        +solicitarCodigo(numeroCelular: String)
        +validarPin(pin: String)
        +reenviarCodigo()
    }
    class ColecaoAssinantes {
        <<Colecao>>
        -assinantes: List~Assinante~
        +buscarPorCelular(numeroCelular: String) Assinante
        +adicionar(assinante: Assinante)
    }
    class ColecaoPlanos {
        <<Colecao>>
        -planos: List~PlanoAssinatura~
        +listarPlanos() List~PlanoAssinatura~
    }
    class Assinante {
        <<Entidade>>
        -numeroCelular: String
        -nome: String
        -statusConta: String
        +Assinante(numeroCelular: String)
        +gerarCodigoVerificacao() CodigoVerificacao
        +validarPin(pin: String) boolean
        +obterTentativas() int
        +ativarConta()
    }
    class CodigoVerificacao {
        <<Entidade>>
        -pin: String
        -dataExpiracao: DateTime
        -validado: boolean
        -tentativas: int
        +CodigoVerificacao()
        +obterPin() String
        +validar(pin: String) boolean
        +obterTentativas() int
    }
    class PlanoAssinatura {
        <<Entidade>>
        -nome: String
        -valor: double
        -periodicidade: String
        -limiteRefeicoes: int
        -popular: boolean
    }
    TelaLogin "1" -- "1" ControladorAssinatura : aciona ▶ / ◀ atualiza
    TelaPlanos "1" -- "1" ControladorAssinatura : aciona ▶ / ◀ atualiza
    ControladorAssinatura "1" --> "1" GatewaySMS : envia SMS
    ControladorAssinatura "1" --> "1" ColecaoAssinantes : consulta
    ControladorAssinatura "1" --> "1" ColecaoPlanos : consulta
    ControladorAssinatura "1" --> "0..1" Assinante : assinanteAtual
    ControladorAssinatura ..> CodigoVerificacao : «usa»
    ColecaoAssinantes "1" o-- "0..*" Assinante : reúne
    ColecaoPlanos "1" o-- "1..*" PlanoAssinatura : reúne
    Assinante "1" *-- "0..*" CodigoVerificacao : recebe
    style TelaLogin fill:#fdecea,stroke:#c0392b,stroke-width:3px
    style TelaPlanos fill:#fdecea,stroke:#c0392b,stroke-width:3px
    style GatewaySMS fill:#fdecea,stroke:#c0392b,stroke-width:3px
    style ControladorAssinatura fill:#fdecea,stroke:#c0392b,stroke-width:3px
    style ColecaoAssinantes fill:#fdecea,stroke:#c0392b,stroke-width:3px
    style ColecaoPlanos fill:#fdecea,stroke:#c0392b,stroke-width:3px
    style Assinante fill:#eef3fb,stroke:#3b5b92,stroke-width:1px
    style CodigoVerificacao fill:#eef3fb,stroke:#3b5b92,stroke-width:1px
    style PlanoAssinatura fill:#eef3fb,stroke:#3b5b92,stroke-width:1px
```

</details>

---

[⬅️ Índice da N2](N2-%E2%80%90-Diagramas-de-Sequ%C3%AAncia-e-Classes-de-Projeto) · [📊 Índice da N2](N2-%E2%80%90-Diagramas-de-Sequ%C3%AAncia-e-Classes-de-Projeto) · [Etapa 2 ➡️](N2-%E2%80%90-Etapa-2)
