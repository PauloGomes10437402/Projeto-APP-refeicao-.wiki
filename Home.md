# Bem-vindo(a) à Wiki do MARMITAPP

Bem-vindo(a) à documentação oficial do **MARMITAPP**! 

Nosso projeto tem como objetivo desenvolver um aplicativo prático e intuitivo para a **assinatura de marmitas**, facilitando a rotina, o planejamento alimentar e trazendo mais conveniência para o dia a dia dos nossos usuários.

---

## GRUPO DISCIPLINA (Equipe de Desenvolvimento)

* **Matheus Eduardo Campos Rocca** – RA: `10737308`
* **Paulo M. O. Gomes** – RA: `10437402`
* **Pedro Zangari Faria** - RA: `10736900`
---

## 🔗 Recursos e Apresentação

**Protótipo e Sequência de Telas (UI/UX):**
  https://www.figma.com/make/N4zXhDnS386CM1nCppXbEi/Minha-Refeição-App-UI-UX?code-node-id=0-6&p=f&t=4IPSwoYeDzUFjhr8-0&fullscreen=1
<img width="976" height="549" alt="imagem_2026-09-13_210133935" src="https://github.com/user-attachments/assets/21c3aaa8-aeac-42ac-b8f0-5af50d7396ea" />

## Lista de Classes Candidatas Identificadas

As classes abaixo foram levantadas a partir da análise das 7 telas do protótipo (substantivos do domínio que possuem dados próprios e responsabilidades no fluxo de assinatura).

| Classe | Responsabilidade / Descrição | Tela de origem |
| :--- | :--- | :--- |
| **Assinante** | Armazena os dados do cliente que se cadastra no aplicativo (número de celular, nome e status da conta). | 1 – Login |
| **CodigoVerificacao** | Representa o código PIN de 4 dígitos enviado por SMS, com o prazo de validade e o controle de validação do acesso. | 1 – Login |
| **PlanoAssinatura** | Define os planos disponíveis (Semanal, Mensal e Trimestral), com valor, periodicidade, quantidade limite de refeições e destaque do plano popular. | 2 – Planos |
| **PreferenciaAlimentar** | Guarda a categoria alimentar escolhida pelo assinante (Tradicional, Vegetariana ou Sem Lactose), usada para filtrar o cardápio. | 3 – Preferências |
| **CategoriaCardapio** | Organiza o cardápio nas abas de navegação (Pratos Principais, Acompanhamentos e Sobremesas). | 4 – Cardápio |
| **Refeicao** | Representa cada item do cardápio (nome, descrição, imagem e categoria a que pertence). | 4 – Cardápio |
| **Pedido** | Reúne as refeições selecionadas no ciclo, controla o contador de refeições (ex.: 12/15), valida o limite do plano contratado e calcula o valor total. | 4 e 5 – Cardápio / Resumo |
| **ItemPedido** | Relaciona cada refeição escolhida ao pedido, guardando a quantidade definida pelos botões + e −. | 4 e 5 – Cardápio / Resumo |
| **EnderecoEntrega** | Dados do local onde as marmitas serão entregues (CEP, Rua, Número, Bairro e Cidade). | 5 – Resumo e Endereço |
| **PagamentoCartao** | Dados da transação por cartão de crédito ou débito (número do cartão, nome impresso, validade, CVV) e o status do pagamento. | 6 – Pagamento |
| **Assinatura** | Gerencia o serviço contratado: status ("Ativa" ou "Aguardando Pagamento"), número de protocolo gerado, data da primeira entrega e valor mensal. | 7 – Sucesso |

### Observações sobre a identificação

- **`CodigoVerificacao`** foi separada de `Assinante` porque possui ciclo de vida próprio (geração, expiração e validação), ainda que na modelagem final possa ser tratada como atributo de `Assinante`.
- **`CategoriaCardapio`** é candidata por aparecer como agrupador na navegação da Tela 4; caso a equipe opte por um conjunto fixo de valores, pode ser implementada como enumeração em vez de classe.
- **`Pedido`** e **`ItemPedido`** foram separadas porque a quantidade de cada refeição (botões + e −) é um dado do relacionamento, e não da refeição em si.
- Foram **descartados** como classes os elementos que representam apenas navegação ou apresentação (barra de progresso, abas, botões "Próxima"/"Anterior", ícone de cadeado da Tela 6), por não possuírem dados nem comportamento de domínio.



* 🎥 **Vídeo de Explicação da entrega 1**
 https://youtu.be/AQdQiqniNNA

📐 **Diagrama de Classes (N1):** [[Diagrama de Classes do Domínio]]

📊 **Entrega 3 (N2) – Diagramas de Sequência e Diagramas de Classes de Projeto:** [Acessar a Entrega 3](Entrega-3-%E2%80%90-Diagramas-de-Sequencia-e-Classes-de-Projeto)

---