[🏠 Home](Home) › **N2**

# N2 – Diagramas de Sequência e Classes de Projeto

**Integrantes:** Matheus Eduardo Campos Rocca (RA 10737308) · Paulo M. O. Gomes (RA 10437402) · Pedro Zangari Faria (RA 10736900)

**Cenário de uso:** Assinar Plano de Refeições. **Ator principal:** Assinante. **Ator secundário:** Operadora de Cartão de Crédito.

Os diagramas partem do [Diagrama de Classes do Domínio](N1-%E2%80%90-Diagrama-de-Classes-do-Dom%C3%ADnio) da N1 e das 7 telas do protótipo. O cenário tem 32 passos e três fluxos alternativos; para os diagramas ficarem legíveis, ele foi dividido em cinco etapas, na ordem dos passos e das telas. Cada etapa tem o seu diagrama de sequência e o diagrama de classes de projeto correspondente. No fim há o diagrama de classes de projeto consolidado.

## Etapas

| Etapa | Passos | Telas | Fluxo alternativo | Página |
|---|---|---|---|---|
| 1 | 1 a 5 | Tela 1 (Login) e Tela 2 (Planos) | FA1 - Código de confirmação inválido | [Login por SMS e apresentação dos planos](N2-%E2%80%90-Etapa-1) |
| 2 | 6 a 9 | Tela 2 (Planos) e Tela 3 (Preferências) | - | [Seleção do plano e da preferência alimentar](N2-%E2%80%90-Etapa-2) |
| 3 | 10 a 18 | Tela 4 (Cardápio) | FA2 - Quantidade de refeições incompatível com o plano | [Montagem do pedido no cardápio](N2-%E2%80%90-Etapa-3) |
| 4 | 19 a 23 | Tela 5 (Resumo e Endereço) | - | [Resumo do pedido e endereço de entrega](N2-%E2%80%90-Etapa-4) |
| 5 | 24 a 32 | Tela 6 (Pagamento) e Tela 7 (Sucesso) | FA3 - Pagamento não autorizado | [Pagamento, ativação e protocolo](N2-%E2%80%90-Etapa-5) |

## Cenário de uso: Assinar Plano de Refeições

**Ator principal:** Assinante · **Ator secundário:** Operadora de Cartão de Crédito

**Objetivo:** realizar a assinatura de um plano de refeições, permitindo ao assinante definir a quantidade de refeições, a periodicidade de entrega e selecionar as refeições que deseja receber em seu endereço.

**Pré-condição:** planos de assinatura disponíveis e cardápio atualizado.

**Pós-condição:** dados do assinante validados e armazenados, plano selecionado, periodicidade definida, preferências alimentares registradas, refeições selecionadas, endereço de entrega armazenado e pagamento confirmado.

### Fluxo principal

| Passo | Descrição | Tela | Etapa |
|---|---|---|---|
| 1 | O Assinante informa seu número de celular. | 1 – Login | 1 |
| 2 | O Sistema envia um código de confirmação por SMS. | 1 – Login | 1 |
| 3 | O Assinante informa o código recebido. | 1 – Login | 1 |
| 4 | O Sistema valida o código informado. | 1 – Login | 1 |
| 5 | O Sistema apresenta os planos de assinatura disponíveis, contendo quantidade de refeições, periodicidade de entrega e valor. | 2 – Planos | 1 |
| 6 | O Assinante seleciona um plano e confirma. | 2 – Planos | 2 |
| 7 | O Sistema solicita que o Assinante informe suas preferências alimentares. | 3 – Preferências | 2 |
| 8 | O Assinante informa suas preferências, como tradicional, vegetariana ou sem lactose. | 3 – Preferências | 2 |
| 9 | O Sistema armazena as preferências informadas. | 3 – Preferências | 2 |
| 10 | O Sistema apresenta os pratos principais disponíveis no cardápio, considerando o plano e as preferências alimentares do Assinante. | 4 – Cardápio | 3 |
| 11 | O Assinante seleciona os pratos principais que deseja receber. | 4 – Cardápio | 3 |
| 12 | O Sistema adiciona os pratos selecionados ao pedido. | 4 – Cardápio | 3 |
| 13 | O Sistema apresenta os acompanhamentos disponíveis. | 4 – Cardápio | 3 |
| 14 | O Assinante seleciona os acompanhamentos desejados. | 4 – Cardápio | 3 |
| 15 | O Sistema adiciona os acompanhamentos ao pedido. | 4 – Cardápio | 3 |
| 16 | O Sistema apresenta as sobremesas disponíveis. | 4 – Cardápio | 3 |
| 17 | O Assinante seleciona as sobremesas desejadas. | 4 – Cardápio | 3 |
| 18 | O Sistema adiciona as sobremesas ao pedido. | 4 – Cardápio | 3 |
| 19 | O Sistema apresenta a composição completa do pedido ao Assinante. | 5 – Resumo e Endereço | 4 |
| 20 | O Sistema solicita o endereço de entrega. | 5 – Resumo e Endereço | 4 |
| 21 | O Assinante informa e confirma o endereço. | 5 – Resumo e Endereço | 4 |
| 22 | O Sistema armazena o endereço de entrega. | 5 – Resumo e Endereço | 4 |
| 23 | O Sistema altera o status da assinatura para Aguardando Pagamento. | 5 – Resumo e Endereço | 4 |
| 24 | O Sistema apresenta o valor total da assinatura e solicita os dados de pagamento. | 6 – Pagamento | 5 |
| 25 | O Assinante informa os dados do cartão de crédito. | 6 – Pagamento | 5 |
| 26 | O Sistema solicita a autorização do pagamento à Operadora de Cartão de Crédito. | 6 – Pagamento | 5 |
| 27 | A Operadora de Cartão de Crédito confirma o pagamento. | 6 – Pagamento | 5 |
| 28 | O Sistema registra o pagamento. | 6 – Pagamento | 5 |
| 29 | O Sistema altera o status da assinatura para Ativa e o status do pedido para Aprovado. | 7 – Sucesso | 5 |
| 30 | O Sistema gera um número de protocolo. | 7 – Sucesso | 5 |
| 31 | O Sistema apresenta uma mensagem de confirmação contendo o plano contratado, as refeições selecionadas, a periodicidade, o endereço de entrega, a previsão da primeira entrega e o número do protocolo. | 7 – Sucesso | 5 |
| 32 | O caso de uso é encerrado. | 7 – Sucesso | 5 |

### Fluxos alternativos

**FA1 – Código de confirmação inválido** (passos 3 e 4, etapa 1)
1. O Assinante informa um código de confirmação inválido.
2. O Sistema informa que o código não é válido.
3. O Sistema permite que o Assinante tente novamente.
4. Caso o código seja validado, o fluxo retorna ao passo 5 do cenário principal.
5. Após três tentativas inválidas, o Sistema encerra a validação e solicita o envio de um novo código.

**FA2 – Quantidade de refeições incompatível com o plano** (passos 10 a 18, etapa 3)
1. Durante a seleção das refeições, o Assinante tenta selecionar uma quantidade superior à permitida pelo plano contratado.
2. O Sistema informa o limite de refeições disponível para o plano.
3. O Sistema solicita que o Assinante ajuste sua seleção.
4. Após a correção, o fluxo retorna ao ponto correspondente da seleção de refeições.

**FA3 – Pagamento não autorizado** (passos 26 e 27, etapa 5)
1. A Operadora de Cartão de Crédito não autoriza o pagamento.
2. O Sistema informa ao Assinante que o pagamento não foi aprovado.
3. A assinatura permanece com o status Aguardando Pagamento.
4. O Sistema permite que o Assinante informe outro cartão ou tente novamente.
5. Caso o pagamento seja aprovado, o fluxo retorna ao passo 28 do cenário principal.
6. Caso o Assinante não deseje tentar novamente, o processo de assinatura é encerrado sem ativação do plano.

## Estímulos do Assinante em todo o cenário

| Etapa | Passo | Estímulo |
|---|---|---|
| 1 | 1 | `informarCelular(numeroCelular: String)` |
| 1 | 3 | `informarPin(pin: String)` |
| 1 | FA1.5 | `solicitarNovoCodigo()` |
| 2 | 6 | `selecionarPlano(nomePlano: String)` |
| 2 | 8 | `selecionarPreferencia(categoria: String)` |
| 3 | 10, 13, 16 (troca de aba) | `selecionarAba(nomeCategoria: String)` |
| 3 | 11, 14, 17 (botão +) | `adicionarRefeicao(nomeRefeicao: String)` |
| 3 | 11, 14, 17 (botão −) | `removerRefeicao(nomeRefeicao: String)` |
| 3 | fim da seleção (Próxima) | `concluirSelecao()` |
| 4 | 21 | `confirmarEndereco(cep: String, rua: String, numero: String, bairro: String, cidade: String)` |
| 5 | 25 | `informarDadosCartao(tipoCartao: String, numeroCartao: String, nomeImpresso: String, validade: String, cvv: String)` |
| 5 | FA3.6 | `desistir()` |

## Distribuição de responsabilidades

- **Fronteira:** uma classe por tela do protótipo (`TelaLogin`, `TelaPlanos`, `TelaPreferencias`, `TelaCardapio`, `TelaResumo`, `TelaPagamento`, `TelaSucesso`) e uma para cada sistema externo (`GatewaySMS` e `InterfaceOperadoraCartao`, que conversa com a Operadora de Cartão de Crédito). A tela recebe o estímulo do ator e repassa ao controlador.
- **Controle:** `ControladorAssinatura`, um para o caso de uso. Ele coordena a sequência e guarda o assinante, a assinatura, o pedido e a aba da sessão, mas não guarda regra de negócio.
- **Coleção:** guarda e busca os objetos de uma classe (`ColecaoAssinantes`, `ColecaoPlanos`, `ColecaoPreferencias`, `ColecaoCategorias`, `ColecaoItensPedido`).
- **Processador:** `GeradorProtocolo` gera o número de protocolo (passo 30).
- **Entidade:** as classes do diagrama de domínio da N1. Cada regra fica com quem tem a informação: `CodigoVerificacao` confere o PIN, o prazo e as tentativas; `Refeicao` diz se atende à preferência; `Pedido` controla o contador e o limite do plano; `PagamentoCartao` guarda o resultado (aprovado ou recusado); `Assinatura` calcula o valor mensal e a data da primeira entrega.

## Classes novas de projeto (geradas a partir dos diagramas de sequência)

| Classe | Estereótipo | Métodos |
|---|---|---|
| TelaLogin | «Fronteira» | informarCelular(numeroCelular: String); informarPin(pin: String); solicitarNovoCodigo(); exibirCampoPin(); exibirMensagem(mensagem: String); exibirOpcaoNovoCodigo() |
| TelaPlanos | «Fronteira» | exibirPlanos(planos: List&lt;PlanoAssinatura&gt;); selecionarPlano(nomePlano: String) |
| TelaPreferencias | «Fronteira» | exibirPreferencias(preferencias: List&lt;PreferenciaAlimentar&gt;); selecionarPreferencia(categoria: String) |
| TelaCardapio | «Fronteira» | selecionarAba(nomeCategoria: String); exibirRefeicoes(refeicoes: List&lt;Refeicao&gt;, qtdSelecionada: int, limite: int); adicionarRefeicao(nomeRefeicao: String); removerRefeicao(nomeRefeicao: String); atualizarContador(qtdSelecionada: int, limite: int); exibirLimite(limite: int); solicitarAjuste(); concluirSelecao() |
| TelaResumo | «Fronteira» | exibirResumo(itens: List&lt;ItemPedido&gt;, valorTotal: double); solicitarEndereco(); confirmarEndereco(cep: String, rua: String, numero: String, bairro: String, cidade: String) |
| TelaPagamento | «Fronteira» | exibirValorTotal(valorMensal: double); solicitarDadosPagamento(); informarDadosCartao(tipoCartao: String, numeroCartao: String, nomeImpresso: String, validade: String, cvv: String); exibirMensagem(mensagem: String); oferecerNovaTentativa(); desistir() |
| TelaSucesso | «Fronteira» | exibirConfirmacao(assinatura: Assinatura) |
| GatewaySMS | «Fronteira» | enviarSMS(numeroCelular: String, pin: String) |
| InterfaceOperadoraCartao | «Fronteira» | solicitarAutorizacao(pagamento: PagamentoCartao) boolean |
| ControladorAssinatura | «Controle» | solicitarCodigo(numeroCelular: String); validarPin(pin: String); reenviarCodigo(); selecionarPlano(nomePlano: String); definirPreferencia(categoria: String); selecionarAba(nomeCategoria: String); adicionarRefeicao(nomeRefeicao: String); removerRefeicao(nomeRefeicao: String); concluirSelecao(); registrarEndereco(cep: String, rua: String, numero: String, bairro: String, cidade: String); efetuarPagamento(tipoCartao: String, numeroCartao: String, nomeImpresso: String, validade: String, cvv: String); encerrarAssinatura() |
| ColecaoAssinantes | «Colecao» | buscarPorCelular(numeroCelular: String) Assinante; adicionar(assinante: Assinante); salvar(assinante: Assinante) |
| ColecaoPlanos | «Colecao» | listarPlanos() List&lt;PlanoAssinatura&gt;; buscarPorNome(nomePlano: String) PlanoAssinatura |
| ColecaoPreferencias | «Colecao» | listarTodas() List&lt;PreferenciaAlimentar&gt;; buscarPorCategoria(categoria: String) PreferenciaAlimentar |
| ColecaoCategorias | «Colecao» | buscarPorNome(nomeCategoria: String) CategoriaCardapio |
| ColecaoItensPedido | «Colecao» | ColecaoItensPedido(); buscarPorRefeicao(refeicao: Refeicao) ItemPedido; adicionarNovo(refeicao: Refeicao) ItemPedido; remover(item: ItemPedido); listar() List&lt;ItemPedido&gt; |
| GeradorProtocolo | «Processador» | gerarProtocolo() String |

## O que mudou em relação ao diagrama de domínio

Os nomes das classes, os atributos e as multiplicidades são os do domínio da N1. No projeto foram acrescentados só os atributos que os diagramas de sequência exigem:

- `CodigoVerificacao.tentativas: int`, para o FA1 (três tentativas inválidas);
- `Pedido.limiteRefeicoes: int`, copiado do plano, para validar o contador (ex.: 12/15) e o FA2;
- `Pedido.status: String`, porque o passo 29 muda o status do pedido para Aprovado.

Entre `Pedido` e `ItemPedido` entrou a coleção `ColecaoItensPedido`, que mantém a composição do domínio (Pedido 1 ◆ 1..* ItemPedido).

## Diagrama de classes de projeto consolidado

<a href="https://github.com/user-attachments/assets/dad7b970-52a4-448f-9cb6-121152a74555" target="_blank"><img alt="dcp_completo" src="https://github.com/user-attachments/assets/dad7b970-52a4-448f-9cb6-121152a74555" /></a>

*🔍 Clique na imagem para abrir em tamanho real.*

<details><summary>Código-fonte Mermaid</summary>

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
        +selecionarPlano(nomePlano: String)
    }
    class TelaPreferencias {
        <<Fronteira>>
        +exibirPreferencias(preferencias: List~PreferenciaAlimentar~)
        +selecionarPreferencia(categoria: String)
    }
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
    class TelaResumo {
        <<Fronteira>>
        +exibirResumo(itens: List~ItemPedido~, valorTotal: double)
        +solicitarEndereco()
        +confirmarEndereco(cep: String, rua: String, numero: String, bairro: String, cidade: String)
    }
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
    class GatewaySMS {
        <<Fronteira>>
        +enviarSMS(numeroCelular: String, pin: String)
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
        +solicitarCodigo(numeroCelular: String)
        +validarPin(pin: String)
        +reenviarCodigo()
        +selecionarPlano(nomePlano: String)
        +definirPreferencia(categoria: String)
        +selecionarAba(nomeCategoria: String)
        +adicionarRefeicao(nomeRefeicao: String)
        +removerRefeicao(nomeRefeicao: String)
        +concluirSelecao()
        +registrarEndereco(cep: String, rua: String, numero: String, bairro: String, cidade: String)
        +efetuarPagamento(tipoCartao: String, numeroCartao: String, nomeImpresso: String, validade: String, cvv: String)
        +encerrarAssinatura()
    }
    class ColecaoAssinantes {
        <<Colecao>>
        -assinantes: List~Assinante~
        +buscarPorCelular(numeroCelular: String) Assinante
        +adicionar(assinante: Assinante)
        +salvar(assinante: Assinante)
    }
    class ColecaoPlanos {
        <<Colecao>>
        -planos: List~PlanoAssinatura~
        +listarPlanos() List~PlanoAssinatura~
        +buscarPorNome(nomePlano: String) PlanoAssinatura
    }
    class ColecaoPreferencias {
        <<Colecao>>
        -preferencias: List~PreferenciaAlimentar~
        +listarTodas() List~PreferenciaAlimentar~
        +buscarPorCategoria(categoria: String) PreferenciaAlimentar
    }
    class ColecaoCategorias {
        <<Colecao>>
        -categorias: List~CategoriaCardapio~
        +buscarPorNome(nomeCategoria: String) CategoriaCardapio
    }
    class ColecaoItensPedido {
        <<Colecao>>
        -itens: List~ItemPedido~
        +ColecaoItensPedido()
        +buscarPorRefeicao(refeicao: Refeicao) ItemPedido
        +adicionarNovo(refeicao: Refeicao) ItemPedido
        +remover(item: ItemPedido)
        +listar() List~ItemPedido~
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
        +Assinante(numeroCelular: String)
        +gerarCodigoVerificacao() CodigoVerificacao
        +validarPin(pin: String) boolean
        +obterTentativas() int
        +ativarConta()
        +contratar(plano: PlanoAssinatura) Assinatura
        +escolherPreferencia(preferencia: PreferenciaAlimentar)
        +obterPreferencia() PreferenciaAlimentar
        +cadastrarEndereco(cep: String, rua: String, numero: String, bairro: String, cidade: String) EnderecoEntrega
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
        +obterLimiteRefeicoes() int
        +obterValor() double
    }
    class Assinatura {
        <<Entidade>>
        -status: String
        -numeroProtocolo: String
        -dataPrimeiraEntrega: Date
        -valorMensal: double
        +Assinatura(plano: PlanoAssinatura)
        +obterPedidoAtual() Pedido
        +alterarStatus(novoStatus: String)
        +calcularValorMensal() double
        +registrarPagamento(tipoCartao: String, numeroCartao: String, nomeImpresso: String, validade: String, cvv: String) PagamentoCartao
        +definirProtocolo(numeroProtocolo: String)
        +calcularDataPrimeiraEntrega() Date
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
        +Pedido(limiteRefeicoes: int)
        +adicionarRefeicao(refeicao: Refeicao) boolean
        +removerRefeicao(refeicao: Refeicao)
        -temCapacidade() boolean
        -recalcularTotais()
        +obterQtdSelecionada() int
        +obterLimiteRefeicoes() int
        +listarItens() List~ItemPedido~
        +obterValorTotal() double
        +definirEnderecoEntrega(endereco: EnderecoEntrega)
        +alterarStatus(novoStatus: String)
    }
    class ItemPedido {
        <<Entidade>>
        -quantidade: int
        +ItemPedido(refeicao: Refeicao)
        +incrementar()
        +decrementar()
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
    TelaLogin "1" -- "1" ControladorAssinatura : aciona ▶ / ◀ atualiza
    TelaPlanos "1" -- "1" ControladorAssinatura : aciona ▶ / ◀ atualiza
    TelaPreferencias "1" -- "1" ControladorAssinatura : aciona ▶ / ◀ atualiza
    TelaCardapio "1" -- "1" ControladorAssinatura : aciona ▶ / ◀ atualiza
    TelaResumo "1" -- "1" ControladorAssinatura : aciona ▶ / ◀ atualiza
    TelaPagamento "1" -- "1" ControladorAssinatura : aciona ▶ / ◀ atualiza
    ControladorAssinatura "1" --> "1" TelaSucesso : exibe
    ControladorAssinatura "1" --> "1" GatewaySMS : envia SMS
    ControladorAssinatura "1" --> "1" InterfaceOperadoraCartao : solicita autorização
    ControladorAssinatura "1" --> "1" GeradorProtocolo : usa
    ControladorAssinatura "1" --> "1" ColecaoAssinantes : consulta
    ControladorAssinatura "1" --> "1" ColecaoPlanos : consulta
    ControladorAssinatura "1" --> "1" ColecaoPreferencias : consulta
    ControladorAssinatura "1" --> "1" ColecaoCategorias : consulta
    ControladorAssinatura "1" --> "0..1" Assinante : assinanteAtual
    ControladorAssinatura "1" --> "0..1" Assinatura : assinaturaAtual
    ControladorAssinatura "1" --> "0..1" Pedido : pedidoAtual
    ControladorAssinatura "1" --> "0..1" CategoriaCardapio : categoriaAtual
    ControladorAssinatura ..> CodigoVerificacao : «usa»
    ControladorAssinatura ..> EnderecoEntrega : «usa»
    ControladorAssinatura ..> PagamentoCartao : «usa»
    InterfaceOperadoraCartao ..> PagamentoCartao : «usa»
    ColecaoAssinantes "1" o-- "0..*" Assinante : reúne
    ColecaoPlanos "1" o-- "1..*" PlanoAssinatura : reúne
    ColecaoPreferencias "1" o-- "1..*" PreferenciaAlimentar : reúne
    ColecaoCategorias "1" o-- "1..*" CategoriaCardapio : reúne
    Pedido "1" *-- "1" ColecaoItensPedido : contém
    ColecaoItensPedido "1" *-- "1..*" ItemPedido : reúne
    Pedido ..> ItemPedido : «usa»
    Assinante "1" *-- "0..*" CodigoVerificacao : recebe
    Assinante "1" -- "0..1" Assinatura : contrata
    Assinatura "0..*" --> "1" PlanoAssinatura : baseia-se em
    Assinante "0..*" --> "1" PreferenciaAlimentar : escolhe
    PreferenciaAlimentar "1..*" -- "0..*" Refeicao : filtra
    CategoriaCardapio "1" o-- "1..*" Refeicao : agrupa
    Assinatura "1" *-- "1..*" Pedido : gera
    ItemPedido "0..*" --> "1" Refeicao : refere-se a
    Assinante "1" o-- "1..*" EnderecoEntrega : possui
    Pedido "0..*" --> "1" EnderecoEntrega : é entregue em
    Assinatura "1" -- "1..*" PagamentoCartao : é paga por
    style TelaLogin fill:#fdecea,stroke:#c0392b,stroke-width:3px
    style TelaPlanos fill:#fdecea,stroke:#c0392b,stroke-width:3px
    style TelaPreferencias fill:#fdecea,stroke:#c0392b,stroke-width:3px
    style TelaCardapio fill:#fdecea,stroke:#c0392b,stroke-width:3px
    style TelaResumo fill:#fdecea,stroke:#c0392b,stroke-width:3px
    style TelaPagamento fill:#fdecea,stroke:#c0392b,stroke-width:3px
    style TelaSucesso fill:#fdecea,stroke:#c0392b,stroke-width:3px
    style GatewaySMS fill:#fdecea,stroke:#c0392b,stroke-width:3px
    style InterfaceOperadoraCartao fill:#fdecea,stroke:#c0392b,stroke-width:3px
    style ControladorAssinatura fill:#fdecea,stroke:#c0392b,stroke-width:3px
    style ColecaoAssinantes fill:#fdecea,stroke:#c0392b,stroke-width:3px
    style ColecaoPlanos fill:#fdecea,stroke:#c0392b,stroke-width:3px
    style ColecaoPreferencias fill:#fdecea,stroke:#c0392b,stroke-width:3px
    style ColecaoCategorias fill:#fdecea,stroke:#c0392b,stroke-width:3px
    style ColecaoItensPedido fill:#fdecea,stroke:#c0392b,stroke-width:3px
    style GeradorProtocolo fill:#fdecea,stroke:#c0392b,stroke-width:3px
    style Assinante fill:#eef3fb,stroke:#3b5b92,stroke-width:1px
    style CodigoVerificacao fill:#eef3fb,stroke:#3b5b92,stroke-width:1px
    style PlanoAssinatura fill:#eef3fb,stroke:#3b5b92,stroke-width:1px
    style Assinatura fill:#eef3fb,stroke:#3b5b92,stroke-width:1px
    style PreferenciaAlimentar fill:#eef3fb,stroke:#3b5b92,stroke-width:1px
    style CategoriaCardapio fill:#eef3fb,stroke:#3b5b92,stroke-width:1px
    style Refeicao fill:#eef3fb,stroke:#3b5b92,stroke-width:1px
    style Pedido fill:#eef3fb,stroke:#3b5b92,stroke-width:1px
    style ItemPedido fill:#eef3fb,stroke:#3b5b92,stroke-width:1px
    style EnderecoEntrega fill:#eef3fb,stroke:#3b5b92,stroke-width:1px
    style PagamentoCartao fill:#eef3fb,stroke:#3b5b92,stroke-width:1px
```

</details>

---

[⬅️ N1 – Diagrama de Classes do Domínio](N1-%E2%80%90-Diagrama-de-Classes-do-Dom%C3%ADnio) · [🏠 Home](Home) · [Etapa 1 ➡️](N2-%E2%80%90-Etapa-1)
