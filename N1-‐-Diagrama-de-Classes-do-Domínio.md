[🏠 Home](Home) › [N1](N1-%E2%80%90-Classes-Candidatas) › **Diagrama de Classes do Domínio**

# N1 – Diagrama de Classes (MARMITAPP)

**Integrantes:** Matheus Eduardo Campos Rocca (RA 10737308) · Paulo M. O. Gomes (RA 10437402) · Pedro Zangari Faria (RA 10736900)

**Cenário de uso:** assinatura de marmitas, do login por SMS até a confirmação da assinatura (7 telas do protótipo: Login → Planos → Preferências → Cardápio → Resumo/Endereço → Pagamento → Sucesso).

---

## 1. Diagrama de Classes do Domínio

```mermaid
classDiagram
    direction LR

    class Assinante {
        -numeroCelular : String
        -nome : String
        -statusConta : String
    }
    class CodigoVerificacao {
        -pin : String
        -dataExpiracao : DateTime
        -validado : boolean
    }
    class PlanoAssinatura {
        -nome : String
        -valor : double
        -periodicidade : String
        -limiteRefeicoes : int
        -popular : boolean
    }
    class PreferenciaAlimentar {
        -categoria : String
        -descricao : String
    }
    class CategoriaCardapio {
        -nome : String
        -ordemExibicao : int
    }
    class Refeicao {
        -nome : String
        -descricao : String
        -imagemUrl : String
    }
    class Pedido {
        -dataCriacao : DateTime
        -qtdSelecionada : int
        -valorTotal : double
    }
    class ItemPedido {
        <<classe associativa>>
        -quantidade : int
    }
    class EnderecoEntrega {
        -cep : String
        -rua : String
        -numero : String
        -bairro : String
        -cidade : String
    }
    class PagamentoCartao {
        -tipoCartao : String
        -numeroCartao : String
        -nomeImpresso : String
        -validade : String
        -cvv : String
        -valor : double
        -status : String
    }
    class Assinatura {
        -status : String
        -numeroProtocolo : String
        -dataPrimeiraEntrega : Date
        -valorMensal : double
    }

    Assinante "1" *-- "0..*" CodigoVerificacao : recebe ▶
    Assinante "1" -- "0..1" Assinatura : contrata ▶
    Assinatura "0..*" -- "1" PlanoAssinatura : baseia-se em ▶
    Assinante "0..*" -- "1" PreferenciaAlimentar : escolhe ▶
    PreferenciaAlimentar "1..*" -- "0..*" Refeicao : filtra ▶
    CategoriaCardapio "1" o-- "1..*" Refeicao : agrupa ▶
    Assinatura "1" *-- "1..*" Pedido : gera ▶
    Pedido "1" *-- "1..*" ItemPedido : contém ▶
    ItemPedido "0..*" -- "1" Refeicao : refere-se a ▶
    Assinante "1" o-- "1..*" EnderecoEntrega : possui ▶
    Pedido "0..*" -- "1" EnderecoEntrega : é entregue em ▶
    Assinatura "1" -- "1..*" PagamentoCartao : é paga por ▶
```

**Legenda:**

| Símbolo | Significado |
|---|---|
| Linha simples | Associação simples |
| ◇ Losango vazio | Agregação (a parte existe sem o todo) |
| ◆ Losango cheio | Composição (a parte só existe com o todo) |
| ▶ | Sentido de leitura da associação |
| `<<classe associativa>>` | ItemPedido: classe associativa entre Pedido e Refeicao, que guarda a quantidade de cada refeição |

---

## 2. Dicionário de Classes

| Classe | Descrição | Tela |
|---|---|---|
| **Assinante** | Cliente que se cadastra no app pelo número de celular. | 1 – Login |
| **CodigoVerificacao** | PIN de 4 dígitos enviado por SMS, com prazo de validade. | 1 – Login |
| **PlanoAssinatura** | Planos Semanal, Mensal e Trimestral, com valor e limite de refeições. | 2 – Planos |
| **PreferenciaAlimentar** | Tradicional, Vegetariana ou Sem Lactose; filtra o cardápio. | 3 – Preferências |
| **CategoriaCardapio** | Abas do cardápio: Pratos Principais, Acompanhamentos, Sobremesas. | 4 – Cardápio |
| **Refeicao** | Item do cardápio (nome, descrição, imagem). | 4 – Cardápio |
| **Pedido** | Refeições escolhidas no ciclo; controla o contador (ex.: 12/15) e o valor total. | 4 e 5 |
| **ItemPedido** | Classe associativa Pedido–Refeicao; guarda a quantidade (botões + e −). | 4 e 5 |
| **EnderecoEntrega** | Local de entrega das marmitas. | 5 – Resumo/Endereço |
| **PagamentoCartao** | Transação por cartão de crédito ou débito e seu status. | 6 – Pagamento |
| **Assinatura** | Serviço contratado: status, protocolo, 1ª entrega e valor mensal. | 7 – Sucesso |

---

## 3. Atributos

| Classe | Atributo | Tipo | Descrição |
|---|---|---|---|
| Assinante | numeroCelular | String | Identificador de login |
| | nome | String | Nome do cliente |
| | statusConta | String | Ativa / Pendente |
| CodigoVerificacao | pin | String | Código de 4 dígitos |
| | dataExpiracao | DateTime | Fim da validade do código |
| | validado | boolean | Se o código já foi confirmado |
| PlanoAssinatura | nome | String | Semanal, Mensal, Trimestral |
| | valor | double | Preço do plano |
| | periodicidade | String | Frequência de cobrança |
| | limiteRefeicoes | int | Máximo de refeições por ciclo |
| | popular | boolean | Destaque "mais popular" |
| PreferenciaAlimentar | categoria | String | Tradicional, Vegetariana, Sem Lactose |
| | descricao | String | Texto explicativo |
| CategoriaCardapio | nome | String | Nome da aba |
| | ordemExibicao | int | Posição da aba |
| Refeicao | nome | String | Nome do prato |
| | descricao | String | Ingredientes / descrição |
| | imagemUrl | String | Foto do prato |
| Pedido | dataCriacao | DateTime | Início do ciclo |
| | qtdSelecionada | int | Contador de refeições (ex.: 12) |
| | valorTotal | double | Total calculado |
| ItemPedido | quantidade | int | Unidades daquela refeição |
| EnderecoEntrega | cep, rua, numero, bairro, cidade | String | Dados do endereço |
| PagamentoCartao | tipoCartao | String | Crédito / Débito |
| | numeroCartao, nomeImpresso, validade, cvv | String | Dados do cartão |
| | valor | double | Valor cobrado |
| | status | String | Aprovado / Recusado / Pendente |
| Assinatura | status | String | Ativa / Aguardando Pagamento |
| | numeroProtocolo | String | Protocolo gerado |
| | dataPrimeiraEntrega | Date | Data da 1ª entrega |
| | valorMensal | double | Valor mensal |

---

## 4. Associações

| # | Classe A | Mult. A | Nome (sentido ▶) | Mult. B | Classe B | Tipo | Justificativa |
|---|---|---|---|---|---|---|---|
| 1 | Assinante | 1 | recebe ▶ | 0..* | CodigoVerificacao | Composição | O código só existe vinculado ao assinante; pode receber vários (reenvio). |
| 2 | Assinante | 1 | contrata ▶ | 0..1 | Assinatura | Associação | Um assinante tem no máximo uma assinatura ativa. |
| 3 | Assinatura | 0..* | baseia-se em ▶ | 1 | PlanoAssinatura | Associação | Cada assinatura segue um plano; um plano atende várias assinaturas. |
| 4 | Assinante | 0..* | escolhe ▶ | 1 | PreferenciaAlimentar | Associação | Cada assinante escolhe uma preferência. |
| 5 | PreferenciaAlimentar | 1..* | filtra ▶ | 0..* | Refeicao | Associação | Uma refeição pode atender a várias preferências. |
| 6 | CategoriaCardapio | 1 | agrupa ▶ | 1..* | Refeicao | Agregação | A categoria organiza refeições, que existem independentemente dela. |
| 7 | Assinatura | 1 | gera ▶ | 1..* | Pedido | Composição | Os pedidos de cada ciclo pertencem à assinatura. |
| 8 | Pedido | 1 | contém ▶ | 1..* | ItemPedido | Composição | Itens não existem sem o pedido. |
| 9 | ItemPedido | 0..* | refere-se a ▶ | 1 | Refeicao | Associação | Cada item aponta para uma refeição do cardápio. |
| — | Pedido | 0..* | inclui ▶ | 1..* | Refeicao | **Classe associativa ItemPedido** | A relação N:N precisa guardar a quantidade. |
| 10 | Assinante | 1 | possui ▶ | 1..* | EnderecoEntrega | Agregação | O assinante pode cadastrar mais de um endereço. |
| 11 | Pedido | 0..* | é entregue em ▶ | 1 | EnderecoEntrega | Associação | Cada pedido tem um endereço de entrega. |
| 12 | Assinatura | 1 | é paga por ▶ | 1..* | PagamentoCartao | Associação | Pode haver várias tentativas/cobranças por assinatura. |

---

[⬅️ N1 – Classes Candidatas](N1-%E2%80%90-Classes-Candidatas) · [🏠 Home](Home) · [N2 – Sequência e Classes de Projeto ➡️](N2-%E2%80%90-Diagramas-de-Sequ%C3%AAncia-e-Classes-de-Projeto)
