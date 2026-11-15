[🏠 Home](Home) › N2 › **Entrega 4**

# N2 - Entrega 4 - Implementação do Cenário do Caso de Uso

**Integrantes:** Matheus Eduardo Campos Rocca (RA 10737308) · Paulo M. O. Gomes (RA 10437402) · Pedro Zangari Faria (RA 10736900)

**Caso de uso implementado:** Assinar Plano de Refeições (modelado na [Entrega 3](N2-%E2%80%90-Diagramas-de-Sequ%C3%AAncia-e-Classes-de-Projeto)).

🎥 **Vídeo de explicação do código com os diagramas UML:** https://youtu.be/nf_TJmKkV0I

💻 **Código-fonte em Java:** enviado pelo Moodle junto com esta entrega (pasta `marmitapp`, com o `README.md` de execução). A estrutura do projeto e o passo a passo para executar estão nas seções 4 e 8 desta página.

---

## 1. O que foi implementado

- Linguagem: Java 17, sem bibliotecas externas, com interface em console.
- Camadas do diagrama: **fronteira**, **controle**, **coleção** e **entidade (domínio)**.
- Persistência em **arquivos CSV** na pasta `dados/`.
- Cada método do código traz no comentário o número da mensagem do diagrama de sequência (ex.: `[msg 34]`), para rastrear diagrama e código.

## 2. Diagrama de sequência implementado

Este é o diagrama de sequência do cenário revisado para a implementação: o código segue exatamente estas mensagens, na mesma ordem e com os mesmos nomes. A imagem e o código-fonte Mermaid também estão na pasta `docs/` do projeto.

```mermaid
sequenceDiagram
    autonumber
    actor ator as Assinante
    box rgb(255,236,214) «Fronteira»
        participant app as appAssinante
    end
    box rgb(222,235,255) «Controle»
        participant ctl as ctlAssinatura
    end
    box rgb(255,236,214) «Fronteira» externa
        participant sms as operadoraSMS
        participant cartao as operadoraCartao
    end
    box rgb(226,245,226) «Collection»
        participant planos as :ColecaoPlanos
        participant card as :Cardapio
    end
    box rgb(250,244,205) «Entidade»
        participant ass as :Assinante
        participant cod as :CodigoVerificacao
        participant assin as :Assinatura
        participant ped as :Pedido
        participant pag as :PagamentoCartao
    end

    rect rgb(235,243,255)
    Note over ator,pag: 1. VALIDAR CELULAR E CÓDIGO SMS
    ator->>app: informarCelular(celular: String)
    app->>ctl: solicitarCodigo(celular: String)
    opt conta já bloqueada
        ctl-->>app: exibirBloqueio()
    end
    ctl->>ass: gerarCodigo(): CodigoVerificacao
    ass-->>cod: «create» CodigoVerificacao()
    ctl->>cod: obterPin(): String
    ctl-)sms: enviarSMS(celular: String, pin: String)
    ator->>app: informarCodigo(pin: String)
    app->>ctl: validarCodigo(pin: String)
    ctl->>ass: validarCodigo(pin: String): boolean
    ass->>cod: validar(pin: String): boolean
    alt código válido
        ctl->>ass: ativarConta()
        ctl->>planos: listarTodos(): List[PlanoAssinatura]
        ctl-->>app: exibirPlanos(planos: List[PlanoAssinatura])
    else código inválido (restam tentativas)
        ctl-->>app: exibirErro("Código inválido")
    else limite de 3 tentativas atingido
        ctl->>ass: bloquearAcesso()
        ctl-->>app: exibirBloqueio()
    end
    end

    rect rgb(240,250,240)
    Note over ator,pag: 2. ESCOLHER PLANO E PREFERÊNCIA
    ator->>app: selecionarPlano(nomePlano: String)
    app->>ctl: selecionarPlano(nomePlano: String)
    ctl->>planos: buscarPorNome(nomePlano: String): PlanoAssinatura
    ctl->>ass: contratar(plano: PlanoAssinatura): Assinatura
    ass-->>assin: «create» Assinatura(plano)
    ator->>app: selecionarPreferencia(categoria: String)
    app->>ctl: definirPreferencia(categoria: String)
    ctl->>ass: escolherPreferencia(categoria: String)
    end

    rect rgb(255,248,230)
    Note over ator,pag: 3. MONTAR O PEDIDO (limite do plano)
    ator->>app: abrirCardapio()
    app->>ctl: iniciarPedido()
    ctl->>assin: criarPedido(): Pedido
    assin-->>ped: «create» Pedido(limiteRefeicoes: int, valorTotal: double)
    ctl->>card: listarPorPreferencia(preferencia: PreferenciaAlimentar): List[Refeicao]
    ctl-->>app: exibirCardapio(refeicoes: List[Refeicao], qtd: int, limite: int)
    loop enquanto o assinante escolher refeições
        ator->>app: adicionarRefeicao(nomeRefeicao: String)
        app->>ctl: adicionarRefeicao(nomeRefeicao: String)
        ctl->>ped: adicionarRefeicao(nomeRefeicao: String): boolean
        alt qtdSelecionada menor que o limite
            ctl-->>app: atualizarContador(qtd: int, limite: int)
        else limite do plano atingido
            ctl-->>app: exibirAviso("Limite do plano atingido")
        end
    end
    end

    rect rgb(250,240,250)
    Note over ator,pag: 4. ENDEREÇO E AGUARDANDO PAGAMENTO
    ator->>app: informarEndereco(cep, rua, numero, bairro, cidade: String)
    app->>ctl: registrarEndereco(cep, rua, numero, bairro, cidade: String)
    ctl->>ass: definirEndereco(cep, rua, numero, bairro, cidade: String): boolean
    alt endereço válido
        ctl->>assin: aguardarPagamento()
        ctl-->>app: exibirPagamento()
    else endereço inválido
        ctl-->>app: exibirErro("Endereço inválido")
    end
    end

    rect rgb(255,236,236)
    Note over ator,pag: 5. PAGAR E ATIVAR ASSINATURA
    ator->>app: confirmarPagamento(tipo, nrCartao, nome, validade, cvv: String)
    app->>ctl: pagar(tipo, nrCartao, nome, validade, cvv: String)
    ctl->>assin: iniciarPagamento(tipo, nrCartao, nome, validade, cvv: String): PagamentoCartao
    assin-->>pag: «create» PagamentoCartao(tipo, nrCartao, nome, validade, cvv, valor)
    ctl->>pag: obterValor(): double
    ctl->>cartao: autorizar(nrCartao, nome, validade, cvv: String, valor: double): String
    cartao-->>ctl: status
    ctl->>pag: registrarResultado(status: String)
    alt status = Aprovado
        ctl->>assin: ativar(): String
        ctl->>ped: aprovar()
        ctl-->>app: exibirConfirmacao(protocolo: String, dataPrimeiraEntrega: LocalDate)
    else status = Recusado
        ctl-->>app: exibirErro("Pagamento não autorizado")
    end
    end
```

## 3. Correspondência entre o diagrama e o código

| Parte do diagrama | Mensagens | Ação do Assinante (`AppAssinante`) | Método do `CtlAssinatura` | Classes chamadas |
|---|---|---|---|---|
| 1. Validar celular e código SMS | 1 a 17 | `informarCelular`, `informarCodigo` | `solicitarCodigo` [msg 2], `validarCodigo` [msg 9] | `Assinante`, `CodigoVerificacao`, `OperadoraSMS`, `ColecaoPlanos` |
| 2. Escolher plano e preferência | 18 a 25 | `selecionarPlano`, `selecionarPreferencia` | `selecionarPlano` [msg 19], `definirPreferencia` [msg 24] | `ColecaoPlanos`, `Assinante`, `Assinatura` |
| 3. Montar o pedido | 26 a 36 | `abrirCardapio`, `adicionarRefeicao` | `iniciarPedido` [msg 27], `adicionarRefeicao` [msg 33] | `Assinatura`, `Pedido`, `Cardapio` |
| 4. Endereço e aguardando pagamento | 37 a 42 | `informarEndereco` | `registrarEndereco` [msg 38] | `Assinante`, `Assinatura` |
| 5. Pagar e ativar a assinatura | 43 a 54 | `confirmarPagamento` | `pagar` [msg 44] | `Assinatura`, `PagamentoCartao`, `OperadoraCartao`, `Pedido` |

## 4. Classes do código

| Pacote | Classe | Estereótipo | Responsabilidade |
|---|---|---|---|
| `fronteira` | `AppAssinante` | «Fronteira» | Telas 1 a 7 em console: lê o que o Assinante digita e mostra as respostas |
| `fronteira` | `OperadoraSMS` | «Fronteira» externa | Envio do PIN por SMS (simulado) |
| `fronteira` | `OperadoraCartao` | «Fronteira» externa | Autorização do cartão (simulada) |
| `controle` | `CtlAssinatura` | «Controle» | Coordena o cenário e delega às entidades; não guarda regra de negócio |
| `colecao` | `ColecaoPlanos` | «Collection» | Lista e busca os planos |
| `colecao` | `Cardapio` | «Collection» | Lista as refeições filtradas pela preferência alimentar |
| `dominio` | `Assinante`, `CodigoVerificacao`, `PlanoAssinatura`, `PreferenciaAlimentar`, `Assinatura`, `Pedido`, `ItemPedido`, `Refeicao`, `EnderecoEntrega`, `PagamentoCartao` | «Entidade» | Classes do domínio da N1, com as regras de negócio |
| `persistencia` | `BancoCSV` | infraestrutura | Leitura e gravação dos arquivos CSV (não aparece no diagrama) |

**Onde fica cada regra do cenário:**

| Regra | Classe | Método |
|---|---|---|
| PIN correto e dentro do prazo | `CodigoVerificacao` | `validar(pin)` |
| Limite de 3 tentativas e bloqueio (FA1) | `CtlAssinatura` conta as tentativas; `Assinante` muda o status | `validarCodigo` / `bloquearAcesso()` |
| Cardápio filtrado pela preferência | `Cardapio` e `Refeicao` | `listarPorPreferencia` / `atende` |
| Limite de refeições do plano (FA2) | `Pedido` | `adicionarRefeicao(nome)` |
| Endereço válido | `EnderecoEntrega` (via `Assinante`) | `validar()` / `definirEndereco` |
| Status "Aguardando Pagamento" | `Assinatura` | `aguardarPagamento()` |
| Autorização do cartão (FA3) | `OperadoraCartao` | `autorizar(...)` |
| Protocolo, 1ª entrega e status "Ativa" | `Assinatura` | `ativar()` |
| Pedido "Aprovado" | `Pedido` | `aprovar()` |

## 5. O que mudou em relação à Entrega 3

A Entrega 3 dividia o cenário em [5 etapas](N2-%E2%80%90-Etapa-1). Na implementação, o diagrama foi revisado e unificado (mensagens 1 a 54), e os nomes foram simplificados:

| Entrega 3 | Código (Entrega 4) |
|---|---|
| `ControladorAssinatura` | `CtlAssinatura` |
| `TelaLogin`, `TelaPlanos`, ..., `TelaSucesso` (uma por tela) | `AppAssinante` (uma fronteira para as 7 telas do console) |
| `GatewaySMS` | `OperadoraSMS` |
| `InterfaceOperadoraCartao` | `OperadoraCartao` |
| `validarPin` / `efetuarPagamento` | `validarCodigo` / `pagar` |
| `GeradorProtocolo.gerarProtocolo()` | `Assinatura.ativar()`, que gera o protocolo e a data da 1ª entrega |
| `ColecaoAssinantes` | `BancoCSV` (`buscarAssinante` / `salvarAssinante`) |

Mensagens acrescentadas ao diagrama porque a implementação precisou delas:

1. **[msg 3]** `exibirBloqueio()`: um celular já bloqueado não recebe novo código.
2. **[msg 13 e 14]** `listarTodos()` e `exibirPlanos(planos)`: a tela precisa receber os planos para mostrá-los.
3. **[msg 30 e 31]** `listarPorPreferencia(...)` e `exibirCardapio(refeicoes, qtd, limite)`: o cardápio é filtrado pela preferência.
4. **[msg 53]** `exibirConfirmacao(protocolo, dataPrimeiraEntrega)`: a Tela 7 mostra a data da 1ª entrega.

## 6. Persistência dos dados (pasta `dados/`)

| Arquivo | Conteúdo |
|---|---|
| `planos.csv` | Planos Semanal, Mensal e Trimestral (valor, periodicidade, limite de refeições, popular) |
| `refeicoes.csv` | Cardápio: nome, descrição, aba e preferências atendidas |
| `assinantes.csv` | Celular, status da conta (Pendente, Ativa, Bloqueada), preferência e endereço |
| `assinaturas.csv` | Plano, status, valor mensal, protocolo e data da 1ª entrega |
| `pedidos.csv` / `itens_pedido.csv` | Pedido (quantidade, limite, status) e as refeições escolhidas |
| `pagamentos.csv` | Todas as tentativas de pagamento, aprovadas ou recusadas |
| `sms_enviados.txt` | Registro dos SMS simulados |

O cartão é gravado mascarado (`**** **** **** 1111`) e o CVV nunca é gravado.

## 7. Fluxo principal e fluxos alternativos

Os roteiros da pasta `cenarios/` exercitam o cenário completo (`testar_cenarios.bat` no Windows ou `./testar_cenarios.sh` no Linux/macOS). A saída de cada um fica em `saidas/`.

| Fluxo | Roteiro | O que acontece |
|---|---|---|
| Fluxo principal | `1_fluxo_principal.txt` | Celular, PIN, plano Mensal, preferência Vegetariana, 4 refeições, endereço, cartão aprovado, assinatura Ativa e protocolo gerado |
| FA1 - Código de confirmação inválido | `2_pin_invalido_e_bloqueio.txt` | 3 PINs errados e acesso bloqueado |
| FA1, FA2 e FA3 | `3_limite_endereco_e_pagamento_recusado.txt` | 1 PIN errado e depois o certo; plano Semanal (5 refeições) com a 6ª recusada; CEP inválido; cartão recusado e depois aprovado |

**Cartões de teste:** `4111 1111 1111 1111` é aprovado; `4000 0000 0000 0002` é recusado.

## 8. Como executar

1. Instale o Java 17 ou superior (JDK).
2. Na pasta do projeto, rode `executar.bat` (Windows) ou `./executar.sh` (Linux/macOS).
3. O PIN aparece no console, dentro do "SMS" simulado.

**Pela IDE (IntelliJ, Eclipse, NetBeans, VS Code):** abra a pasta do projeto, marque `src` como pasta de código-fonte e rode a classe `marmitapp.Main` com o diretório de trabalho na raiz do projeto (onde fica `dados/`).

**Estrutura do projeto:**

```
marmitapp/
├── README.md                  instruções de execução
├── executar.bat / .sh         compila e roda no modo interativo
├── testar_cenarios.bat / .sh  roda os 3 roteiros automáticos
├── cenarios/                  roteiros do fluxo principal e alternativos
├── saidas/                    saída de cada roteiro
├── dados/                     arquivos CSV (persistência)
├── docs/                      diagrama de sequência (PNG e Mermaid)
└── src/marmitapp/
    ├── Main.java
    ├── fronteira/             AppAssinante, OperadoraSMS, OperadoraCartao
    ├── controle/              CtlAssinatura
    ├── colecao/               ColecaoPlanos, Cardapio
    ├── dominio/               entidades
    └── persistencia/          BancoCSV
```

---

[⬅️ Entrega 3: Etapa 5](N2-%E2%80%90-Etapa-5) · [🏠 Home](Home)
