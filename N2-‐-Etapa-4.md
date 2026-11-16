[🏠 Home](Home) › [N2](N2-%E2%80%90-Diagramas-de-Sequ%C3%AAncia-e-Classes-de-Projeto) › **Etapa 4**

# Etapa 4 - Resumo do pedido e endereço de entrega

**Caso de uso:** Assinar Plano de Refeições  
**Passos do cenário:** 19 a 23  
**Telas do protótipo:** Tela 5 (Resumo e Endereço)  
**Fluxo alternativo tratado:** -

O sistema apresenta a composição do pedido. O Assinante confirma o endereço, e a Assinatura passa a Aguardando Pagamento.

## Estímulos do ator (o sistema deve responder)

| # | Estímulo do Assinante | Objeto que recebe |
|---|---|---|
| 1 | `confirmarEndereco(cep: String, rua: String, numero: String, bairro: String, cidade: String)` | :TelaResumo |

## Objetos envolvidos

| Estereótipo | Objeto |
|---|---|
| «Fronteira» | `:TelaResumo` |
| «Controle» | `:ControladorAssinatura` |
| «Entidade» | `:Pedido` |
| «Colecao» | `:ColecaoItensPedido` |
| «Entidade» | `:Assinante` |
| «Entidade» | `:EnderecoEntrega` |
| «Colecao» | `:ColecaoAssinantes` |
| «Entidade» | `:Assinatura` |

## Diagrama de sequência

<a href="https://github.com/user-attachments/assets/7ae7e5d4-b43f-4021-b07c-7017ff72db52" target="_blank"><img alt="ds4" src="https://github.com/user-attachments/assets/7ae7e5d4-b43f-4021-b07c-7017ff72db52" /></a>

*🔍 Clique na imagem para abrir em tamanho real.*

## Diagrama de classes de projeto

Classes com borda vermelha são as classes novas de projeto (Fronteira, Controle, Coleção, Processador). As azuis vêm do diagrama de domínio.

<a href="https://github.com/user-attachments/assets/b2b38f7d-9958-457d-800f-b29d57afb39c" target="_blank"><img alt="dcp4" src="https://github.com/user-attachments/assets/b2b38f7d-9958-457d-800f-b29d57afb39c" /></a>

*🔍 Clique na imagem para abrir em tamanho real.*

## Mapeamento das mensagens para as classes

Cada mensagem recebida por um objeto no diagrama de sequência virou um método da classe desse objeto.

| Mensagem no diagrama de sequência | Remetente | Método na classe |
|---|---|---|
| `listarItens(): List<ItemPedido>` | ControladorAssinatura | Pedido.listarItens() |
| `listar(): List<ItemPedido>` | Pedido | ColecaoItensPedido.listar() |
| `obterValorTotal(): double` | ControladorAssinatura | Pedido.obterValorTotal() |
| `exibirResumo(itens: List<ItemPedido>, valorTotal: double)` | ControladorAssinatura | TelaResumo.exibirResumo() |
| `solicitarEndereco()` | ControladorAssinatura | TelaResumo.solicitarEndereco() |
| `confirmarEndereco(cep: String, rua: String, numero: String, bairro: String, cidade: String)` | Assinante | TelaResumo.confirmarEndereco() |
| `registrarEndereco(cep: String, rua: String, numero: String, bairro: String, cidade: String)` | TelaResumo | ControladorAssinatura.registrarEndereco() |
| `cadastrarEndereco(cep: String, rua: String, numero: String, bairro: String, cidade: String): EnderecoEntrega` | ControladorAssinatura | Assinante.cadastrarEndereco() |
| `«create» EnderecoEntrega(cep: String, rua: String, numero: String, bairro: String, cidade: String)` | Assinante | EnderecoEntrega.EnderecoEntrega() |
| `definirEnderecoEntrega(endereco: EnderecoEntrega)` | ControladorAssinatura | Pedido.definirEnderecoEntrega() |
| `salvar(assinante: Assinante)` | ControladorAssinatura | ColecaoAssinantes.salvar() |
| `alterarStatus(novoStatus: String)` | ControladorAssinatura | Assinatura.alterarStatus() |

<details><summary>Código-fonte Mermaid dos diagramas</summary>

```mermaid
sequenceDiagram
    autonumber
    actor A as Assinante
    participant TR as «Fronteira»<br/>:TelaResumo
    participant CT as «Controle»<br/>:ControladorAssinatura
    participant PD as «Entidade»<br/>:Pedido
    participant CI as «Colecao»<br/>:ColecaoItensPedido
    participant AS as «Entidade»<br/>:Assinante
    participant EN as «Entidade»<br/>:EnderecoEntrega
    participant CA as «Colecao»<br/>:ColecaoAssinantes
    participant AT as «Entidade»<br/>:Assinatura

    Note over CT,CI: Passo 19 (Tela 5)
    CT->>PD: listarItens(): List<ItemPedido>
    PD->>CI: listar(): List<ItemPedido>
    CT->>PD: obterValorTotal(): double
    CT->>TR: exibirResumo(itens: List<ItemPedido>, valorTotal: double)

    Note over CT,TR: Passo 20
    CT->>TR: solicitarEndereco()

    Note over A,TR: Passo 21
    A->>TR: confirmarEndereco(cep: String, rua: String, numero: String, bairro: String, cidade: String)
    TR->>CT: registrarEndereco(cep: String, rua: String, numero: String, bairro: String, cidade: String)

    Note over CT,CA: Passo 22
    CT->>AS: cadastrarEndereco(cep: String, rua: String, numero: String, bairro: String, cidade: String): EnderecoEntrega
    AS->>EN: «create» EnderecoEntrega(cep: String, rua: String, numero: String, bairro: String, cidade: String)
    CT->>PD: definirEnderecoEntrega(endereco: EnderecoEntrega)
    CT->>CA: salvar(assinante: Assinante)

    Note over CT,AT: Passo 23
    CT->>AT: alterarStatus(novoStatus: String)
    Note right of AT: novoStatus = "Aguardando Pagamento"
```

```mermaid
classDiagram
    direction TB
    class TelaResumo {
        <<Fronteira>>
        +exibirResumo(itens: List~ItemPedido~, valorTotal: double)
        +solicitarEndereco()
        +confirmarEndereco(cep: String, rua: String, numero: String, bairro: String, cidade: String)
    }
    class ControladorAssinatura {
        <<Controle>>
        -assinanteAtual: Assinante
        -assinaturaAtual: Assinatura
        -pedidoAtual: Pedido
        -categoriaAtual: CategoriaCardapio
        +registrarEndereco(cep: String, rua: String, numero: String, bairro: String, cidade: String)
    }
    class ColecaoAssinantes {
        <<Colecao>>
        -assinantes: List~Assinante~
        +salvar(assinante: Assinante)
    }
    class ColecaoItensPedido {
        <<Colecao>>
        -itens: List~ItemPedido~
        +listar() List~ItemPedido~
    }
    class Assinante {
        <<Entidade>>
        -numeroCelular: String
        -nome: String
        -statusConta: String
        +cadastrarEndereco(cep: String, rua: String, numero: String, bairro: String, cidade: String) EnderecoEntrega
    }
    class Assinatura {
        <<Entidade>>
        -status: String
        -numeroProtocolo: String
        -dataPrimeiraEntrega: Date
        -valorMensal: double
        +alterarStatus(novoStatus: String)
    }
    class Pedido {
        <<Entidade>>
        -dataCriacao: DateTime
        -qtdSelecionada: int
        -valorTotal: double
        -limiteRefeicoes: int
        -status: String
        +listarItens() List~ItemPedido~
        +obterValorTotal() double
        +definirEnderecoEntrega(endereco: EnderecoEntrega)
    }
    class ItemPedido {
        <<Entidade>>
        -quantidade: int
    }
    class EnderecoEntrega {
        <<Entidade>>
        -cep: String
        -rua: String
        -numero: String
        -bairro: String
        -cidade: String
        +EnderecoEntrega(cep: String, rua: String, numero: String, bairro: String, cidade: String)
    }
    TelaResumo "1" -- "1" ControladorAssinatura : aciona ▶ / ◀ atualiza
    ControladorAssinatura "1" --> "1" ColecaoAssinantes : consulta
    ControladorAssinatura "1" --> "0..1" Assinante : assinanteAtual
    ControladorAssinatura "1" --> "0..1" Assinatura : assinaturaAtual
    ControladorAssinatura "1" --> "0..1" Pedido : pedidoAtual
    ControladorAssinatura ..> EnderecoEntrega : «usa»
    ColecaoAssinantes "1" o-- "0..*" Assinante : reúne
    Pedido "1" *-- "1" ColecaoItensPedido : contém
    ColecaoItensPedido "1" *-- "1..*" ItemPedido : reúne
    Assinante "1" o-- "1..*" EnderecoEntrega : possui
    Pedido "0..*" --> "1" EnderecoEntrega : é entregue em
    Assinante "1" -- "0..1" Assinatura : contrata
    Assinatura "1" *-- "1..*" Pedido : gera
    Pedido ..> ItemPedido : «usa»
    style TelaResumo fill:#fdecea,stroke:#c0392b,stroke-width:3px
    style ControladorAssinatura fill:#fdecea,stroke:#c0392b,stroke-width:3px
    style ColecaoAssinantes fill:#fdecea,stroke:#c0392b,stroke-width:3px
    style ColecaoItensPedido fill:#fdecea,stroke:#c0392b,stroke-width:3px
    style Assinante fill:#eef3fb,stroke:#3b5b92,stroke-width:1px
    style Assinatura fill:#eef3fb,stroke:#3b5b92,stroke-width:1px
    style Pedido fill:#eef3fb,stroke:#3b5b92,stroke-width:1px
    style ItemPedido fill:#eef3fb,stroke:#3b5b92,stroke-width:1px
    style EnderecoEntrega fill:#eef3fb,stroke:#3b5b92,stroke-width:1px
```

</details>

---

[⬅️ Etapa 3](N2-%E2%80%90-Etapa-3) · [📊 Índice da N2](N2-%E2%80%90-Diagramas-de-Sequ%C3%AAncia-e-Classes-de-Projeto) · [Etapa 5 ➡️](N2-%E2%80%90-Etapa-5)
