[🏠 Home](Home) › [N2](N2-%E2%80%90-Diagramas-de-Sequ%C3%AAncia-e-Classes-de-Projeto) › **Etapa 5**

# Etapa 5 - Pagamento, ativação e protocolo

**Caso de uso:** Assinar Plano de Refeições  
**Passos do cenário:** 24 a 32  
**Telas do protótipo:** Tela 6 (Pagamento) e Tela 7 (Sucesso)  
**Fluxo alternativo tratado:** FA3 - Pagamento não autorizado

O Assinante informa o cartão (crédito ou débito) e a Operadora autoriza. O PagamentoCartao é aprovado, a Assinatura fica Ativa, o Pedido Aprovado e o protocolo é gerado.

## Estímulos do ator (o sistema deve responder)

| # | Estímulo do Assinante | Objeto que recebe |
|---|---|---|
| 1 | `informarDadosCartao(tipoCartao: String, numeroCartao: String, nomeImpresso: String, validade: String, cvv: String)` | :TelaPagamento |
| 2 | `desistir()` | :TelaPagamento |

## Objetos envolvidos

| Estereótipo | Objeto |
|---|---|
| «Fronteira» | `:TelaPagamento` |
| «Fronteira» | `:TelaSucesso` |
| «Controle» | `:ControladorAssinatura` |
| «Entidade» | `:Assinatura` |
| «Entidade» | `:PlanoAssinatura` |
| «Entidade» | `:PagamentoCartao` |
| «Fronteira» | `:InterfaceOperadoraCartao` |
| «Entidade» | `:Pedido` |
| «Processador» | `:GeradorProtocolo` |
| «Colecao» | `:ColecaoAssinantes` |

## Diagrama de sequência

<a href="https://github.com/user-attachments/assets/4efc6c99-3346-42ff-b074-560bdc201fc1" target="_blank"><img alt="ds5" src="https://github.com/user-attachments/assets/4efc6c99-3346-42ff-b074-560bdc201fc1" /></a>

*🔍 Clique na imagem para abrir em tamanho real.*

## Diagrama de classes de projeto

Classes com borda vermelha são as classes novas de projeto (Fronteira, Controle, Coleção, Processador). As azuis vêm do diagrama de domínio.

<a href="https://github.com/user-attachments/assets/db1a7573-42b5-4fee-b37b-5061676dda5b" target="_blank"><img alt="dcp5" src="https://github.com/user-attachments/assets/db1a7573-42b5-4fee-b37b-5061676dda5b" /></a>

*🔍 Clique na imagem para abrir em tamanho real.*

## Mapeamento das mensagens para as classes

Cada mensagem recebida por um objeto no diagrama de sequência virou um método da classe desse objeto.

| Mensagem no diagrama de sequência | Remetente | Método na classe |
|---|---|---|
| `calcularValorMensal(): double` | ControladorAssinatura | Assinatura.calcularValorMensal() |
| `obterValor(): double` | Assinatura | PlanoAssinatura.obterValor() |
| `exibirValorTotal(valorMensal: double)` | ControladorAssinatura | TelaPagamento.exibirValorTotal() |
| `solicitarDadosPagamento()` | ControladorAssinatura | TelaPagamento.solicitarDadosPagamento() |
| `informarDadosCartao(tipoCartao: String, numeroCartao: String, nomeImpresso: String, validade: String, cvv: String)` | Assinante | TelaPagamento.informarDadosCartao() |
| `efetuarPagamento(tipoCartao: String, numeroCartao: String, nomeImpresso: String, validade: String, cvv: String)` | TelaPagamento | ControladorAssinatura.efetuarPagamento() |
| `registrarPagamento(tipoCartao: String, numeroCartao: String, nomeImpresso: String, validade: String, cvv: String): PagamentoCartao` | ControladorAssinatura | Assinatura.registrarPagamento() |
| `«create» PagamentoCartao(tipoCartao: String, numeroCartao: String, nomeImpresso: String, validade: String, cvv: String, valor: double)` | Assinatura | PagamentoCartao.PagamentoCartao() |
| `solicitarAutorizacao(pagamento: PagamentoCartao): boolean` | ControladorAssinatura | InterfaceOperadoraCartao.solicitarAutorizacao() |
| `aprovar()` | ControladorAssinatura | PagamentoCartao.aprovar() |
| `alterarStatus(novoStatus: String)` | ControladorAssinatura | Assinatura.alterarStatus() |
| `alterarStatus(novoStatus: String)` | ControladorAssinatura | Pedido.alterarStatus() |
| `gerarProtocolo(): String` | ControladorAssinatura | GeradorProtocolo.gerarProtocolo() |
| `definirProtocolo(numeroProtocolo: String)` | ControladorAssinatura | Assinatura.definirProtocolo() |
| `calcularDataPrimeiraEntrega(): Date` | ControladorAssinatura | Assinatura.calcularDataPrimeiraEntrega() |
| `salvar(assinante: Assinante)` | ControladorAssinatura | ColecaoAssinantes.salvar() |
| `exibirConfirmacao(assinatura: Assinatura)` | ControladorAssinatura | TelaSucesso.exibirConfirmacao() |
| `recusar()` | ControladorAssinatura | PagamentoCartao.recusar() |
| `exibirMensagem(mensagem: String)` | ControladorAssinatura | TelaPagamento.exibirMensagem() |
| `oferecerNovaTentativa()` | ControladorAssinatura | TelaPagamento.oferecerNovaTentativa() |
| `desistir()` | Assinante | TelaPagamento.desistir() |
| `encerrarAssinatura()` | TelaPagamento | ControladorAssinatura.encerrarAssinatura() |

<details><summary>Código-fonte Mermaid dos diagramas</summary>

```mermaid
sequenceDiagram
    autonumber
    actor A as Assinante
    participant TPG as «Fronteira»<br/>:TelaPagamento
    participant TS as «Fronteira»<br/>:TelaSucesso
    participant CT as «Controle»<br/>:ControladorAssinatura
    participant AT as «Entidade»<br/>:Assinatura
    participant PL as «Entidade»<br/>:PlanoAssinatura
    participant PG as «Entidade»<br/>:PagamentoCartao
    participant IO as «Fronteira»<br/>:InterfaceOperadoraCartao
    actor OP as Operadora de Cartão de Crédito
    participant PD as «Entidade»<br/>:Pedido
    participant GP as «Processador»<br/>:GeradorProtocolo
    participant CA as «Colecao»<br/>:ColecaoAssinantes

    Note over CT,TPG: Passo 24 (Tela 6)
    CT->>AT: calcularValorMensal(): double
    AT->>PL: obterValor(): double
    CT->>TPG: exibirValorTotal(valorMensal: double)
    CT->>TPG: solicitarDadosPagamento()

    loop até o pagamento ser aprovado ou o Assinante desistir (FA3 passo 4)
        Note over A,TPG: Passo 25
        A->>TPG: informarDadosCartao(tipoCartao: String, numeroCartao: String, nomeImpresso: String, validade: String, cvv: String)
        TPG->>CT: efetuarPagamento(tipoCartao: String, numeroCartao: String, nomeImpresso: String, validade: String, cvv: String)
        CT->>AT: registrarPagamento(tipoCartao: String, numeroCartao: String, nomeImpresso: String, validade: String, cvv: String): PagamentoCartao
        AT->>PG: «create» PagamentoCartao(tipoCartao: String, numeroCartao: String, nomeImpresso: String, validade: String, cvv: String, valor: double)
        Note right of PG: status = "Pendente"
        Note over CT,OP: Passos 26 e 27
        CT->>IO: solicitarAutorizacao(pagamento: PagamentoCartao): boolean
        IO->>OP: autorizarTransacao(numeroCartao: String, validade: String, cvv: String, valor: double)
        OP-->>IO: aprovado ou recusado
        IO-->>CT: autorizado: boolean
        alt pagamento aprovado
            Note over CT,PG: Passo 28
            CT->>PG: aprovar()
            Note over CT,PD: Passo 29
            CT->>AT: alterarStatus(novoStatus: String)
            Note right of AT: "Ativa"
            CT->>PD: alterarStatus(novoStatus: String)
            Note right of PD: "Aprovado"
            Note over CT,GP: Passo 30
            CT->>GP: gerarProtocolo(): String
            CT->>AT: definirProtocolo(numeroProtocolo: String)
            CT->>AT: calcularDataPrimeiraEntrega(): Date
            CT->>CA: salvar(assinante: Assinante)
            Note over CT,TS: Passo 31 (Tela 7)
            CT->>TS: exibirConfirmacao(assinatura: Assinatura)
            Note over A,TS: Passo 32: o caso de uso é encerrado
        else pagamento recusado (FA3 passos 1 a 3)
            CT->>PG: recusar()
            CT->>TPG: exibirMensagem(mensagem: String)
            Note right of AT: status continua "Aguardando Pagamento"
            CT->>TPG: oferecerNovaTentativa()
            opt o Assinante não deseja tentar novamente (FA3 passo 6)
                A->>TPG: desistir()
                TPG->>CT: encerrarAssinatura()
                CT->>AT: alterarStatus(novoStatus: String)
                Note right of AT: "Cancelada" (plano não é ativado)
                CT->>CA: salvar(assinante: Assinante)
                CT->>TPG: exibirMensagem(mensagem: String)
            end
        end
    end
```

```mermaid
classDiagram
    direction TB
    class TelaPagamento {
        <<Fronteira>>
        +exibirValorTotal(valorMensal: double)
        +solicitarDadosPagamento()
        +informarDadosCartao(tipoCartao: String, numeroCartao: String, nomeImpresso: String, validade: String, cvv: String)
        +exibirMensagem(mensagem: String)
        +oferecerNovaTentativa()
        +desistir()
    }
    class TelaSucesso {
        <<Fronteira>>
        +exibirConfirmacao(assinatura: Assinatura)
    }
    class InterfaceOperadoraCartao {
        <<Fronteira>>
        +solicitarAutorizacao(pagamento: PagamentoCartao) boolean
    }
    class ControladorAssinatura {
        <<Controle>>
        -assinanteAtual: Assinante
        -assinaturaAtual: Assinatura
        -pedidoAtual: Pedido
        -categoriaAtual: CategoriaCardapio
        +efetuarPagamento(tipoCartao: String, numeroCartao: String, nomeImpresso: String, validade: String, cvv: String)
        +encerrarAssinatura()
    }
    class ColecaoAssinantes {
        <<Colecao>>
        -assinantes: List~Assinante~
        +salvar(assinante: Assinante)
    }
    class GeradorProtocolo {
        <<Processador>>
        -ultimoNumero: long
        +gerarProtocolo() String
    }
    class Assinante {
        <<Entidade>>
        -numeroCelular: String
        -nome: String
        -statusConta: String
    }
    class PlanoAssinatura {
        <<Entidade>>
        -nome: String
        -valor: double
        -periodicidade: String
        -limiteRefeicoes: int
        -popular: boolean
        +obterValor() double
    }
    class Assinatura {
        <<Entidade>>
        -status: String
        -numeroProtocolo: String
        -dataPrimeiraEntrega: Date
        -valorMensal: double
        +alterarStatus(novoStatus: String)
        +calcularValorMensal() double
        +registrarPagamento(tipoCartao: String, numeroCartao: String, nomeImpresso: String, validade: String, cvv: String) PagamentoCartao
        +definirProtocolo(numeroProtocolo: String)
        +calcularDataPrimeiraEntrega() Date
    }
    class Pedido {
        <<Entidade>>
        -dataCriacao: DateTime
        -qtdSelecionada: int
        -valorTotal: double
        -limiteRefeicoes: int
        -status: String
        +alterarStatus(novoStatus: String)
    }
    class PagamentoCartao {
        <<Entidade>>
        -tipoCartao: String
        -numeroCartao: String
        -nomeImpresso: String
        -validade: String
        -cvv: String
        -valor: double
        -status: String
        +PagamentoCartao(tipoCartao: String, numeroCartao: String, nomeImpresso: String, validade: String, cvv: String, valor: double)
        +aprovar()
        +recusar()
    }
    TelaPagamento "1" -- "1" ControladorAssinatura : aciona ▶ / ◀ atualiza
    ControladorAssinatura "1" --> "1" TelaSucesso : exibe
    ControladorAssinatura "1" --> "1" InterfaceOperadoraCartao : solicita autorização
    ControladorAssinatura "1" --> "1" GeradorProtocolo : usa
    ControladorAssinatura "1" --> "1" ColecaoAssinantes : consulta
    ControladorAssinatura "1" --> "0..1" Assinatura : assinaturaAtual
    ControladorAssinatura "1" --> "0..1" Pedido : pedidoAtual
    ControladorAssinatura ..> PagamentoCartao : «usa»
    InterfaceOperadoraCartao ..> PagamentoCartao : «usa»
    ColecaoAssinantes "1" o-- "0..*" Assinante : reúne
    Assinatura "0..*" --> "1" PlanoAssinatura : baseia-se em
    Assinatura "1" *-- "1..*" Pedido : gera
    Assinatura "1" -- "1..*" PagamentoCartao : é paga por
    ControladorAssinatura "1" --> "0..1" Assinante : assinanteAtual
    Assinante "1" -- "0..1" Assinatura : contrata
    style TelaPagamento fill:#fdecea,stroke:#c0392b,stroke-width:3px
    style TelaSucesso fill:#fdecea,stroke:#c0392b,stroke-width:3px
    style InterfaceOperadoraCartao fill:#fdecea,stroke:#c0392b,stroke-width:3px
    style ControladorAssinatura fill:#fdecea,stroke:#c0392b,stroke-width:3px
    style ColecaoAssinantes fill:#fdecea,stroke:#c0392b,stroke-width:3px
    style GeradorProtocolo fill:#fdecea,stroke:#c0392b,stroke-width:3px
    style Assinante fill:#eef3fb,stroke:#3b5b92,stroke-width:1px
    style PlanoAssinatura fill:#eef3fb,stroke:#3b5b92,stroke-width:1px
    style Assinatura fill:#eef3fb,stroke:#3b5b92,stroke-width:1px
    style Pedido fill:#eef3fb,stroke:#3b5b92,stroke-width:1px
    style PagamentoCartao fill:#eef3fb,stroke:#3b5b92,stroke-width:1px
```

</details>

---

[⬅️ Etapa 4](N2-%E2%80%90-Etapa-4) · [📊 Índice da N2](N2-%E2%80%90-Diagramas-de-Sequ%C3%AAncia-e-Classes-de-Projeto) · [🏠 Home](Home)
