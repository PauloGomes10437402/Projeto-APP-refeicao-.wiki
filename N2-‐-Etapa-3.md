[🏠 Home](Home) › [N2](N2-%E2%80%90-Diagramas-de-Sequ%C3%AAncia-e-Classes-de-Projeto) › **Etapa 3**

# Etapa 3 - Montagem do pedido no cardápio

**Caso de uso:** Assinar Plano de Refeições  
**Passos do cenário:** 10 a 18  
**Telas do protótipo:** Tela 4 (Cardápio)  
**Fluxo alternativo tratado:** FA2 - Quantidade de refeições incompatível com o plano

Em cada aba (Pratos Principais, Acompanhamentos, Sobremesas) o sistema mostra as refeições que atendem à preferência. O Assinante usa os botões + e −, e o Pedido controla o contador e o limite do plano.

## Estímulos do ator (o sistema deve responder)

| # | Estímulo do Assinante | Objeto que recebe |
|---|---|---|
| 1 | `selecionarAba(nomeCategoria: String)` | :TelaCardapio |
| 2 | `adicionarRefeicao(nomeRefeicao: String)` | :TelaCardapio |
| 3 | `removerRefeicao(nomeRefeicao: String)` | :TelaCardapio |
| 4 | `concluirSelecao()` | :TelaCardapio |

## Objetos envolvidos

| Estereótipo | Objeto |
|---|---|
| «Fronteira» | `:TelaCardapio` |
| «Controle» | `:ControladorAssinatura` |
| «Entidade» | `:Assinante` |
| «Colecao» | `:ColecaoCategorias` |
| «Entidade» | `:CategoriaCardapio` |
| «Entidade» | `:Refeicao` |
| «Entidade» | `:Pedido` |
| «Colecao» | `:ColecaoItensPedido` |
| «Entidade» | `:ItemPedido` |

## Diagrama de sequência

<a href="https://github.com/user-attachments/assets/ad033fc7-44cb-4f13-8ea5-1364d6d2756d" target="_blank"><img alt="ds3" src="https://github.com/user-attachments/assets/ad033fc7-44cb-4f13-8ea5-1364d6d2756d" /></a>

*🔍 Clique na imagem para abrir em tamanho real.*

## Diagrama de classes de projeto

Classes com borda vermelha são as classes novas de projeto (Fronteira, Controle, Coleção, Processador). As azuis vêm do diagrama de domínio.

<a href="https://github.com/user-attachments/assets/d9e5a3b6-fa18-4f0d-babf-406707c87053" target="_blank"><img alt="dcp3" src="https://github.com/user-attachments/assets/d9e5a3b6-fa18-4f0d-babf-406707c87053" /></a>

*🔍 Clique na imagem para abrir em tamanho real.*

## Mapeamento das mensagens para as classes

Cada mensagem recebida por um objeto no diagrama de sequência virou um método da classe desse objeto.

| Mensagem no diagrama de sequência | Remetente | Método na classe |
|---|---|---|
| `obterPreferencia(): PreferenciaAlimentar` | ControladorAssinatura | Assinante.obterPreferencia() |
| `selecionarAba(nomeCategoria: String)` | Assinante | TelaCardapio.selecionarAba() |
| `selecionarAba(nomeCategoria: String)` | TelaCardapio | ControladorAssinatura.selecionarAba() |
| `buscarPorNome(nomeCategoria: String): CategoriaCardapio` | ControladorAssinatura | ColecaoCategorias.buscarPorNome() |
| `listarRefeicoes(preferencia: PreferenciaAlimentar): List<Refeicao>` | ControladorAssinatura | CategoriaCardapio.listarRefeicoes() |
| `atende(preferencia: PreferenciaAlimentar): boolean` | CategoriaCardapio | Refeicao.atende() |
| `exibirRefeicoes(refeicoes: List<Refeicao>, qtdSelecionada: int, limite: int)` | ControladorAssinatura | TelaCardapio.exibirRefeicoes() |
| `adicionarRefeicao(nomeRefeicao: String)` | Assinante | TelaCardapio.adicionarRefeicao() |
| `adicionarRefeicao(nomeRefeicao: String)` | TelaCardapio | ControladorAssinatura.adicionarRefeicao() |
| `buscarRefeicao(nomeRefeicao: String): Refeicao` | ControladorAssinatura | CategoriaCardapio.buscarRefeicao() |
| `adicionarRefeicao(refeicao: Refeicao): boolean` | ControladorAssinatura | Pedido.adicionarRefeicao() |
| `temCapacidade(): boolean` | Pedido | Pedido.temCapacidade() |
| `buscarPorRefeicao(refeicao: Refeicao): ItemPedido` | Pedido | ColecaoItensPedido.buscarPorRefeicao() |
| `incrementar()` | Pedido | ItemPedido.incrementar() |
| `adicionarNovo(refeicao: Refeicao): ItemPedido` | Pedido | ColecaoItensPedido.adicionarNovo() |
| `«create» ItemPedido(refeicao: Refeicao)` | ColecaoItensPedido | ItemPedido.ItemPedido() |
| `recalcularTotais()` | Pedido | Pedido.recalcularTotais() |
| `obterQtdSelecionada(): int` | ControladorAssinatura | Pedido.obterQtdSelecionada() |
| `atualizarContador(qtdSelecionada: int, limite: int)` | ControladorAssinatura | TelaCardapio.atualizarContador() |
| `obterLimiteRefeicoes(): int` | ControladorAssinatura | Pedido.obterLimiteRefeicoes() |
| `exibirLimite(limite: int)` | ControladorAssinatura | TelaCardapio.exibirLimite() |
| `solicitarAjuste()` | ControladorAssinatura | TelaCardapio.solicitarAjuste() |
| `removerRefeicao(nomeRefeicao: String)` | Assinante | TelaCardapio.removerRefeicao() |
| `removerRefeicao(nomeRefeicao: String)` | TelaCardapio | ControladorAssinatura.removerRefeicao() |
| `removerRefeicao(refeicao: Refeicao)` | ControladorAssinatura | Pedido.removerRefeicao() |
| `decrementar()` | Pedido | ItemPedido.decrementar() |
| `remover(item: ItemPedido)` | Pedido | ColecaoItensPedido.remover() |
| `concluirSelecao()` | Assinante | TelaCardapio.concluirSelecao() |
| `concluirSelecao()` | TelaCardapio | ControladorAssinatura.concluirSelecao() |

<details><summary>Código-fonte Mermaid dos diagramas</summary>

```mermaid
sequenceDiagram
    autonumber
    actor A as Assinante
    participant TC as «Fronteira»<br/>:TelaCardapio
    participant CT as «Controle»<br/>:ControladorAssinatura
    participant AS as «Entidade»<br/>:Assinante
    participant CC as «Colecao»<br/>:ColecaoCategorias
    participant CAT as «Entidade»<br/>:CategoriaCardapio
    participant RF as «Entidade»<br/>:Refeicao
    participant PD as «Entidade»<br/>:Pedido
    participant CI as «Colecao»<br/>:ColecaoItensPedido
    participant IP as «Entidade»<br/>:ItemPedido

    Note over A,IP: Tela 4. Abas na ordem do cenário: Pratos Principais (passos 10 a 12),<br/>Acompanhamentos (13 a 15) e Sobremesas (16 a 18). A aba Pratos Principais já abre selecionada.
    CT->>AS: obterPreferencia(): PreferenciaAlimentar
    loop para cada aba do cardápio
        A->>TC: selecionarAba(nomeCategoria: String)
        TC->>CT: selecionarAba(nomeCategoria: String)
        Note over CT,RF: Passos 10, 13 e 16
        CT->>CC: buscarPorNome(nomeCategoria: String): CategoriaCardapio
        CT->>CAT: listarRefeicoes(preferencia: PreferenciaAlimentar): List<Refeicao>
        loop para cada refeição da categoria
            CAT->>RF: atende(preferencia: PreferenciaAlimentar): boolean
        end
        CT->>TC: exibirRefeicoes(refeicoes: List<Refeicao>, qtdSelecionada: int, limite: int)

        loop enquanto o Assinante ajustar a seleção (passos 11, 14 e 17)
            alt botão +
                A->>TC: adicionarRefeicao(nomeRefeicao: String)
                TC->>CT: adicionarRefeicao(nomeRefeicao: String)
                CT->>CAT: buscarRefeicao(nomeRefeicao: String): Refeicao
                Note over CT,IP: Passos 12, 15 e 18
                CT->>PD: adicionarRefeicao(refeicao: Refeicao): boolean
                PD->>PD: temCapacidade(): boolean
                alt qtdSelecionada < limiteRefeicoes
                    PD->>CI: buscarPorRefeicao(refeicao: Refeicao): ItemPedido
                    alt refeição já está no pedido
                        PD->>IP: incrementar()
                    else primeira unidade
                        PD->>CI: adicionarNovo(refeicao: Refeicao): ItemPedido
                        CI->>IP: «create» ItemPedido(refeicao: Refeicao)
                    end
                    PD->>PD: recalcularTotais()
                    CT->>PD: obterQtdSelecionada(): int
                    CT->>TC: atualizarContador(qtdSelecionada: int, limite: int)
                else limite do plano atingido (FA2)
                    CT->>PD: obterLimiteRefeicoes(): int
                    CT->>TC: exibirLimite(limite: int)
                    CT->>TC: solicitarAjuste()
                end
            else botão −
                A->>TC: removerRefeicao(nomeRefeicao: String)
                TC->>CT: removerRefeicao(nomeRefeicao: String)
                CT->>CAT: buscarRefeicao(nomeRefeicao: String): Refeicao
                CT->>PD: removerRefeicao(refeicao: Refeicao)
                PD->>CI: buscarPorRefeicao(refeicao: Refeicao): ItemPedido
                PD->>IP: decrementar()
                opt quantidade chegou a zero
                    PD->>CI: remover(item: ItemPedido)
                end
                PD->>PD: recalcularTotais()
                CT->>PD: obterQtdSelecionada(): int
                CT->>TC: atualizarContador(qtdSelecionada: int, limite: int)
            end
        end
    end
    A->>TC: concluirSelecao()
    TC->>CT: concluirSelecao()
```

```mermaid
classDiagram
    direction TB
    class TelaCardapio {
        <<Fronteira>>
        +selecionarAba(nomeCategoria: String)
        +exibirRefeicoes(refeicoes: List~Refeicao~, qtdSelecionada: int, limite: int)
        +adicionarRefeicao(nomeRefeicao: String)
        +removerRefeicao(nomeRefeicao: String)
        +atualizarContador(qtdSelecionada: int, limite: int)
        +exibirLimite(limite: int)
        +solicitarAjuste()
        +concluirSelecao()
    }
    class ControladorAssinatura {
        <<Controle>>
        -assinanteAtual: Assinante
        -assinaturaAtual: Assinatura
        -pedidoAtual: Pedido
        -categoriaAtual: CategoriaCardapio
        +selecionarAba(nomeCategoria: String)
        +adicionarRefeicao(nomeRefeicao: String)
        +removerRefeicao(nomeRefeicao: String)
        +concluirSelecao()
    }
    class ColecaoCategorias {
        <<Colecao>>
        -categorias: List~CategoriaCardapio~
        +buscarPorNome(nomeCategoria: String) CategoriaCardapio
    }
    class ColecaoItensPedido {
        <<Colecao>>
        -itens: List~ItemPedido~
        +buscarPorRefeicao(refeicao: Refeicao) ItemPedido
        +adicionarNovo(refeicao: Refeicao) ItemPedido
        +remover(item: ItemPedido)
    }
    class Assinante {
        <<Entidade>>
        -numeroCelular: String
        -nome: String
        -statusConta: String
        +obterPreferencia() PreferenciaAlimentar
    }
    class PreferenciaAlimentar {
        <<Entidade>>
        -categoria: String
        -descricao: String
    }
    class CategoriaCardapio {
        <<Entidade>>
        -nome: String
        -ordemExibicao: int
        +listarRefeicoes(preferencia: PreferenciaAlimentar) List~Refeicao~
        +buscarRefeicao(nomeRefeicao: String) Refeicao
    }
    class Refeicao {
        <<Entidade>>
        -nome: String
        -descricao: String
        -imagemUrl: String
        +atende(preferencia: PreferenciaAlimentar) boolean
    }
    class Pedido {
        <<Entidade>>
        -dataCriacao: DateTime
        -qtdSelecionada: int
        -valorTotal: double
        -limiteRefeicoes: int
        -status: String
        +adicionarRefeicao(refeicao: Refeicao) boolean
        +removerRefeicao(refeicao: Refeicao)
        -temCapacidade() boolean
        -recalcularTotais()
        +obterQtdSelecionada() int
        +obterLimiteRefeicoes() int
    }
    class ItemPedido {
        <<Entidade>>
        -quantidade: int
        +ItemPedido(refeicao: Refeicao)
        +incrementar()
        +decrementar()
    }
    TelaCardapio "1" -- "1" ControladorAssinatura : aciona ▶ / ◀ atualiza
    ControladorAssinatura "1" --> "1" ColecaoCategorias : consulta
    ControladorAssinatura "1" --> "0..1" Assinante : assinanteAtual
    ControladorAssinatura "1" --> "0..1" Pedido : pedidoAtual
    ControladorAssinatura "1" --> "0..1" CategoriaCardapio : categoriaAtual
    ColecaoCategorias "1" o-- "1..*" CategoriaCardapio : reúne
    Pedido "1" *-- "1" ColecaoItensPedido : contém
    ColecaoItensPedido "1" *-- "1..*" ItemPedido : reúne
    Pedido ..> ItemPedido : «usa»
    Assinante "0..*" --> "1" PreferenciaAlimentar : escolhe
    PreferenciaAlimentar "1..*" -- "0..*" Refeicao : filtra
    CategoriaCardapio "1" o-- "1..*" Refeicao : agrupa
    ItemPedido "0..*" --> "1" Refeicao : refere-se a
    style TelaCardapio fill:#fdecea,stroke:#c0392b,stroke-width:3px
    style ControladorAssinatura fill:#fdecea,stroke:#c0392b,stroke-width:3px
    style ColecaoCategorias fill:#fdecea,stroke:#c0392b,stroke-width:3px
    style ColecaoItensPedido fill:#fdecea,stroke:#c0392b,stroke-width:3px
    style Assinante fill:#eef3fb,stroke:#3b5b92,stroke-width:1px
    style PreferenciaAlimentar fill:#eef3fb,stroke:#3b5b92,stroke-width:1px
    style CategoriaCardapio fill:#eef3fb,stroke:#3b5b92,stroke-width:1px
    style Refeicao fill:#eef3fb,stroke:#3b5b92,stroke-width:1px
    style Pedido fill:#eef3fb,stroke:#3b5b92,stroke-width:1px
    style ItemPedido fill:#eef3fb,stroke:#3b5b92,stroke-width:1px
```

</details>

---

[⬅️ Etapa 2](N2-%E2%80%90-Etapa-2) · [📊 Índice da N2](N2-%E2%80%90-Diagramas-de-Sequ%C3%AAncia-e-Classes-de-Projeto) · [Etapa 4 ➡️](N2-%E2%80%90-Etapa-4)
