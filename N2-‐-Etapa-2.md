[🏠 Home](Home) › [N2](N2-%E2%80%90-Diagramas-de-Sequ%C3%AAncia-e-Classes-de-Projeto) › **Etapa 2**

# Etapa 2 - Seleção do plano e da preferência alimentar

**Caso de uso:** Assinar Plano de Refeições  
**Passos do cenário:** 6 a 9  
**Telas do protótipo:** Tela 2 (Planos) e Tela 3 (Preferências)  
**Fluxo alternativo tratado:** -

O Assinante escolhe o plano: a Assinatura e o primeiro Pedido são criados. Depois escolhe a preferência alimentar, que é armazenada.

## Estímulos do ator (o sistema deve responder)

| # | Estímulo do Assinante | Objeto que recebe |
|---|---|---|
| 1 | `selecionarPlano(nomePlano: String)` | :TelaPlanos |
| 2 | `selecionarPreferencia(categoria: String)` | :TelaPreferencias |

## Objetos envolvidos

| Estereótipo | Objeto |
|---|---|
| «Fronteira» | `:TelaPlanos` |
| «Fronteira» | `:TelaPreferencias` |
| «Controle» | `:ControladorAssinatura` |
| «Colecao» | `:ColecaoPlanos` |
| «Entidade» | `:PlanoAssinatura` |
| «Entidade» | `:Assinante` |
| «Entidade» | `:Assinatura` |
| «Entidade» | `:Pedido` |
| «Colecao» | `:ColecaoItensPedido` |
| «Colecao» | `:ColecaoPreferencias` |
| «Colecao» | `:ColecaoAssinantes` |

## Diagrama de sequência

<a href="https://github.com/user-attachments/assets/9e796c8f-35e2-4eeb-9c1d-f5ae3094a6cf" target="_blank"><img alt="ds2" src="https://github.com/user-attachments/assets/9e796c8f-35e2-4eeb-9c1d-f5ae3094a6cf" /></a>

*🔍 Clique na imagem para abrir em tamanho real.*

## Diagrama de classes de projeto

Classes com borda vermelha são as classes novas de projeto (Fronteira, Controle, Coleção, Processador). As azuis vêm do diagrama de domínio.

<a href="https://github.com/user-attachments/assets/af1c2cb8-1fcb-48ef-9925-65538dd6b837" target="_blank"><img alt="dcp2" src="https://github.com/user-attachments/assets/af1c2cb8-1fcb-48ef-9925-65538dd6b837" /></a>

*🔍 Clique na imagem para abrir em tamanho real.*

## Mapeamento das mensagens para as classes

Cada mensagem recebida por um objeto no diagrama de sequência virou um método da classe desse objeto.

| Mensagem no diagrama de sequência | Remetente | Método na classe |
|---|---|---|
| `selecionarPlano(nomePlano: String)` | Assinante | TelaPlanos.selecionarPlano() |
| `selecionarPlano(nomePlano: String)` | TelaPlanos | ControladorAssinatura.selecionarPlano() |
| `buscarPorNome(nomePlano: String): PlanoAssinatura` | ControladorAssinatura | ColecaoPlanos.buscarPorNome() |
| `contratar(plano: PlanoAssinatura): Assinatura` | ControladorAssinatura | Assinante.contratar() |
| `«create» Assinatura(plano: PlanoAssinatura)` | Assinante | Assinatura.Assinatura() |
| `obterLimiteRefeicoes(): int` | Assinatura | PlanoAssinatura.obterLimiteRefeicoes() |
| `«create» Pedido(limiteRefeicoes: int)` | Assinatura | Pedido.Pedido() |
| `«create» ColecaoItensPedido()` | Pedido | ColecaoItensPedido.ColecaoItensPedido() |
| `obterPedidoAtual(): Pedido` | ControladorAssinatura | Assinatura.obterPedidoAtual() |
| `listarTodas(): List<PreferenciaAlimentar>` | ControladorAssinatura | ColecaoPreferencias.listarTodas() |
| `exibirPreferencias(preferencias: List<PreferenciaAlimentar>)` | ControladorAssinatura | TelaPreferencias.exibirPreferencias() |
| `selecionarPreferencia(categoria: String)` | Assinante | TelaPreferencias.selecionarPreferencia() |
| `definirPreferencia(categoria: String)` | TelaPreferencias | ControladorAssinatura.definirPreferencia() |
| `buscarPorCategoria(categoria: String): PreferenciaAlimentar` | ControladorAssinatura | ColecaoPreferencias.buscarPorCategoria() |
| `escolherPreferencia(preferencia: PreferenciaAlimentar)` | ControladorAssinatura | Assinante.escolherPreferencia() |
| `salvar(assinante: Assinante)` | ControladorAssinatura | ColecaoAssinantes.salvar() |

<details><summary>Código-fonte Mermaid dos diagramas</summary>

```mermaid
sequenceDiagram
    autonumber
    actor A as Assinante
    participant TP as «Fronteira»<br/>:TelaPlanos
    participant TPF as «Fronteira»<br/>:TelaPreferencias
    participant CT as «Controle»<br/>:ControladorAssinatura
    participant CP as «Colecao»<br/>:ColecaoPlanos
    participant PL as «Entidade»<br/>:PlanoAssinatura
    participant AS as «Entidade»<br/>:Assinante
    participant AT as «Entidade»<br/>:Assinatura
    participant PD as «Entidade»<br/>:Pedido
    participant CI as «Colecao»<br/>:ColecaoItensPedido
    participant CPF as «Colecao»<br/>:ColecaoPreferencias
    participant CA as «Colecao»<br/>:ColecaoAssinantes

    Note over A,TP: Passo 6 (Tela 2)
    A->>TP: selecionarPlano(nomePlano: String)
    TP->>CT: selecionarPlano(nomePlano: String)
    CT->>CP: buscarPorNome(nomePlano: String): PlanoAssinatura
    CT->>AS: contratar(plano: PlanoAssinatura): Assinatura
    AS->>AT: «create» Assinatura(plano: PlanoAssinatura)
    AT->>PL: obterLimiteRefeicoes(): int
    AT->>PD: «create» Pedido(limiteRefeicoes: int)
    PD->>CI: «create» ColecaoItensPedido()
    CT->>AT: obterPedidoAtual(): Pedido

    Note over CT,TPF: Passo 7 (Tela 3)
    CT->>CPF: listarTodas(): List<PreferenciaAlimentar>
    CT->>TPF: exibirPreferencias(preferencias: List<PreferenciaAlimentar>)

    Note over A,TPF: Passo 8
    A->>TPF: selecionarPreferencia(categoria: String)
    TPF->>CT: definirPreferencia(categoria: String)

    Note over CT,CA: Passo 9
    CT->>CPF: buscarPorCategoria(categoria: String): PreferenciaAlimentar
    CT->>AS: escolherPreferencia(preferencia: PreferenciaAlimentar)
    CT->>CA: salvar(assinante: Assinante)
```

```mermaid
classDiagram
    direction TB
    class TelaPlanos {
        <<Fronteira>>
        +selecionarPlano(nomePlano: String)
    }
    class TelaPreferencias {
        <<Fronteira>>
        +exibirPreferencias(preferencias: List~PreferenciaAlimentar~)
        +selecionarPreferencia(categoria: String)
    }
    class ControladorAssinatura {
        <<Controle>>
        -assinanteAtual: Assinante
        -assinaturaAtual: Assinatura
        -pedidoAtual: Pedido
        -categoriaAtual: CategoriaCardapio
        +selecionarPlano(nomePlano: String)
        +definirPreferencia(categoria: String)
    }
    class ColecaoAssinantes {
        <<Colecao>>
        -assinantes: List~Assinante~
        +salvar(assinante: Assinante)
    }
    class ColecaoPlanos {
        <<Colecao>>
        -planos: List~PlanoAssinatura~
        +buscarPorNome(nomePlano: String) PlanoAssinatura
    }
    class ColecaoPreferencias {
        <<Colecao>>
        -preferencias: List~PreferenciaAlimentar~
        +listarTodas() List~PreferenciaAlimentar~
        +buscarPorCategoria(categoria: String) PreferenciaAlimentar
    }
    class ColecaoItensPedido {
        <<Colecao>>
        -itens: List~ItemPedido~
        +ColecaoItensPedido()
    }
    class Assinante {
        <<Entidade>>
        -numeroCelular: String
        -nome: String
        -statusConta: String
        +contratar(plano: PlanoAssinatura) Assinatura
        +escolherPreferencia(preferencia: PreferenciaAlimentar)
    }
    class PlanoAssinatura {
        <<Entidade>>
        -nome: String
        -valor: double
        -periodicidade: String
        -limiteRefeicoes: int
        -popular: boolean
        +obterLimiteRefeicoes() int
    }
    class Assinatura {
        <<Entidade>>
        -status: String
        -numeroProtocolo: String
        -dataPrimeiraEntrega: Date
        -valorMensal: double
        +Assinatura(plano: PlanoAssinatura)
        +obterPedidoAtual() Pedido
    }
    class PreferenciaAlimentar {
        <<Entidade>>
        -categoria: String
        -descricao: String
    }
    class Pedido {
        <<Entidade>>
        -dataCriacao: DateTime
        -qtdSelecionada: int
        -valorTotal: double
        -limiteRefeicoes: int
        -status: String
        +Pedido(limiteRefeicoes: int)
    }
    TelaPlanos "1" -- "1" ControladorAssinatura : aciona ▶ / ◀ atualiza
    TelaPreferencias "1" -- "1" ControladorAssinatura : aciona ▶ / ◀ atualiza
    ControladorAssinatura "1" --> "1" ColecaoAssinantes : consulta
    ControladorAssinatura "1" --> "1" ColecaoPlanos : consulta
    ControladorAssinatura "1" --> "1" ColecaoPreferencias : consulta
    ControladorAssinatura "1" --> "0..1" Assinante : assinanteAtual
    ControladorAssinatura "1" --> "0..1" Assinatura : assinaturaAtual
    ControladorAssinatura "1" --> "0..1" Pedido : pedidoAtual
    ColecaoAssinantes "1" o-- "0..*" Assinante : reúne
    ColecaoPlanos "1" o-- "1..*" PlanoAssinatura : reúne
    ColecaoPreferencias "1" o-- "1..*" PreferenciaAlimentar : reúne
    Pedido "1" *-- "1" ColecaoItensPedido : contém
    Assinante "1" -- "0..1" Assinatura : contrata
    Assinatura "0..*" --> "1" PlanoAssinatura : baseia-se em
    Assinante "0..*" --> "1" PreferenciaAlimentar : escolhe
    Assinatura "1" *-- "1..*" Pedido : gera
    style TelaPlanos fill:#fdecea,stroke:#c0392b,stroke-width:3px
    style TelaPreferencias fill:#fdecea,stroke:#c0392b,stroke-width:3px
    style ControladorAssinatura fill:#fdecea,stroke:#c0392b,stroke-width:3px
    style ColecaoAssinantes fill:#fdecea,stroke:#c0392b,stroke-width:3px
    style ColecaoPlanos fill:#fdecea,stroke:#c0392b,stroke-width:3px
    style ColecaoPreferencias fill:#fdecea,stroke:#c0392b,stroke-width:3px
    style ColecaoItensPedido fill:#fdecea,stroke:#c0392b,stroke-width:3px
    style Assinante fill:#eef3fb,stroke:#3b5b92,stroke-width:1px
    style PlanoAssinatura fill:#eef3fb,stroke:#3b5b92,stroke-width:1px
    style Assinatura fill:#eef3fb,stroke:#3b5b92,stroke-width:1px
    style PreferenciaAlimentar fill:#eef3fb,stroke:#3b5b92,stroke-width:1px
    style Pedido fill:#eef3fb,stroke:#3b5b92,stroke-width:1px
```

</details>

---

[⬅️ Etapa 1](N2-%E2%80%90-Etapa-1) · [📊 Índice da N2](N2-%E2%80%90-Diagramas-de-Sequ%C3%AAncia-e-Classes-de-Projeto) · [Etapa 3 ➡️](N2-%E2%80%90-Etapa-3)
