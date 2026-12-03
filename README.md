# Chatbot IA agendamento automático: como evitar dois clientes no mesmo horário, quanto custa cada lembrete e qual plano escolher

Um chatbot de agendamento só resolve o problema quando consulta a agenda real, trava o horário escolhido e confirma tudo dentro da janela de 24 horas do WhatsApp. Se uma dessas três peças falhar, o cliente recebe um horário que não existe ou dois clientes aparecem às 14h. Para você ter uma referência de mercado: ferramentas brasileiras do mesmo tipo publicam mensalidades entre R$ 189,90 e R$ 1.294,90 (valores da Responza, outra ferramenta, não da CloseBot). A CloseBot, que é o produto que analiso aqui, tem um plano gratuito de 100 mensagens por mês e planos pagos por volume.

O resto do texto responde três coisas: como o agendamento roda de ponta a ponta, onde ele costuma quebrar e quanto sai por mês.

> **Resumo rápido:** para testar se a IA agenda bem pelo WhatsApp, comece pelo plano gratuito da CloseBot (100 mensagens/mês, sem cartão de crédito). Se já é operação real, com CRM e calendário integrados, o Business é o plano em que as mensagens até o limite contratado entram no preço da assinatura. Quem revende atendimento para vários clientes fica no Agency, com portal white label.
>
> 👉 [Ver planos e preços atuais da CloseBot](https://closebot.com/plans?fpr=li87)

## O caminho entre o "oi" e a cadeira do cliente

O cliente escreve "tem horário quinta à tarde?". Quem decide se quinta à tarde existe é a agenda, não o modelo de linguagem. O modelo só interpreta o pedido e chama ferramentas; a resposta sobre disponibilidade vem do calendário.

Na prática, são cinco etapas:

1. **O pedido abre a janela de 24 horas.** A partir da última mensagem do cliente, você pode responder livremente por um dia.
2. **O agente extrai serviço, período e preferências.** Se faltar informação, ele pergunta antes de consultar.
3. **A consulta vai para a agenda real.** A ferramenta devolve três ou quatro opções livres, já filtradas por duração do serviço, intervalo entre atendimentos e horário de funcionamento.
4. **O cliente escolhe por botão ou lista.** Não se manda um bloco de texto para o cliente copiar. Botão tem pouco espaço, então a data costuma sair abreviada.
5. **A reserva é gravada com trava e confirmada na conversa**, com data, hora, endereço e o caminho para remarcar.

Depois disso entra a régua de lembrete: uma confirmação logo após agendar, um aviso na véspera com botões de confirmar, cancelar ou remarcar, e outro algumas horas antes. Na CloseBot, a ação de booking escolhe a agenda por nome ou por ID dentro da fonte conectada. O fuso horário usado é o do contato no CRM; se o contato não tem fuso definido, vale o fuso da sua conta. Para um negócio local isso resolve sozinho. Para atendimento que recebe gente de outro estado, é preciso criar um passo anterior na conversa para coletar e atualizar esse fuso, senão a IA marca 15h achando que o cliente está em outro horário.

## Planos da CloseBot: o que cada um cobre

A CloseBot trabalha com três tipos de plano. Um detalhe que muda a conta: ela exige um CRM compatível (HighLevel ou HubSpot) e fornece uma subconta gratuita do HighLevel se você não tiver. O calendário vem dessa fonte conectada.

| Plano | Para quem | O que inclui | Preço e cobrança | Assinar |
| --- | --- | --- | --- | --- |
| **Free** | Teste e volume baixo, negócio de uma pessoa | 100 mensagens/mês, 15+ templates, biblioteca de conhecimento com 1 MB, CRM compatível | US$ 0, sem cartão; excedente a US$ 0,08 por mensagem | [Começar no plano gratuito](https://closebot.com/plans?fpr=li87) |
| **Business** | Operação real, com agenda e CRM rodando | Mensagens até o limite contratado incluídas na assinatura, sem custo extra por mensagem; 50+ templates; ações avançadas do agente; assentos e uploads ilimitados; suporte humano 24/7 | Assinatura mensal; o valor e o limite de mensagens aparecem na página de planos | [Ver o plano Business](https://closebot.com/plans?fpr=li87) |
| **Agency** | Agências que revendem atendimento | Portal white label para o cliente, 50+ templates, até 100 mil respostas de IA, assentos ilimitados, repasse de custos | US$ 0,012 por mensagem cobrado da agência, com margem livre para revender | [Ver o plano Agency](https://closebot.com/plans?fpr=li87) |

Não vou chutar a mensalidade do Business: ela acompanha o volume de mensagens contratado e é exibida no momento da compra. A documentação de ajuda ainda mostra US$ 0,006 por mensagem no Agency, contra US$ 0,012 na página de planos. Vale o valor da página de planos na data da compra.

Dois pontos que costumam passar batido. O primeiro: qualquer plano pago tem 7 dias de teste antes da cobrança, e **não há reembolso** depois disso. Use a semana de teste para fazer um agendamento de verdade, com o seu calendário, não só para conversar com o agente. O segundo: na versão 2, a CloseBot **não cobre o custo de tokens** da OpenAI ou da Anthropic. Você usa a sua própria chave de API. A mensalidade paga a plataforma; o consumo do modelo é fatura separada, e quem agenda muito sente essa diferença no fim do mês.

## Como evitar dois clientes no mesmo horário

Este é o ponto em que quase toda landing page de fornecedor fica vaga. A frase "verificamos a disponibilidade antes de criar o evento" descreve duas operações separadas: consultar e gravar. Entre uma e outra, alguém pode reservar o mesmo horário.

Se o seu sistema faz "busca, confere, grava", dois clientes que escrevem ao mesmo tempo podem receber o mesmo slot. A gravação precisa ser atômica: uma única instrução que só grava se o horário ainda estiver livre.

sql
UPDATE horarios SET status = 'reservado'
WHERE id = $1 AND status = 'livre'
RETURNING id;


Se a consulta não devolver nenhuma linha, o horário foi tomado no meio do caminho. Aí o agente não inventa desculpa nem confirma nada: ele retorna `horario_ocupado`, pede desculpa e chama a busca de horários de novo para oferecer as alternativas que sobraram. O mesmo vale para o calendário externo: se a API do Google não responde, a resposta correta é "não consegui confirmar agora", nunca "agendado".

Na CloseBot, falha de reserva é tratada como um dos dois casos: o CRM ou a integração de calendário não respondeu na checagem de disponibilidade, ou a resposta veio ambígua. A plataforma permite marcar o contato com uma tag quando isso acontece, o que dá à sua equipe uma fila de casos para revisar em vez de um cliente perdido no silêncio.

Cuidado com uma confusão comum: a "verificação bidirecional" que alguns fornecedores anunciam descreve a ida e volta da consulta (pergunta, recebe confirmação, cria o evento), não sincronização nos dois sentidos entre plataformas. O Chatfuel, por exemplo, declara abertamente que a sincronização com o Google Agenda é de mão única: eventos do Google bloqueiam horários lá, mas agendamentos feitos na ferramenta não aparecem no Google. Se a sua recepção continua marcando por telefone no Google, isso vira horário duplicado na certa.

## Lembrete, janela de 24 horas e por que a confirmação pode custar

A regra que mais afeta a fatura: no WhatsApp, você responde livremente por 24 horas após a última mensagem do cliente. Depois disso, só template aprovado. Um lembrete de véspera quase sempre cai fora da janela, então ele é template, e template tem categoria.

| Mensagem | Quando sai | Categoria |
| --- | --- | --- |
| Confirmação logo após agendar | Dentro da janela | Mensagem livre (service) |
| Lembrete de véspera com "Confirmo" e "Remarcar" | Na maioria das vezes, fora da janela | Utilidade |
| Aviso de cancelamento | Quando ocorre | Utilidade |
| "Faz 6 meses desde a última consulta, quer marcar de novo?" | Fora da janela | Marketing, exige opt-in |

Desde 1º de outubro de 2026, templates de utilidade enviados **dentro** da janela também passaram a ser cobrados. A resposta livre tem franquia de 1.000 mensagens de serviço por número por mês. A consequência prática: a confirmação imediata deve sair como mensagem livre, e o template fica reservado para o que realmente está fora da janela. Quem dispara template para tudo paga duas vezes pelo mesmo aviso.

O agente também não "lembra" sozinho. O lembrete de véspera é disparado por um agendador de tarefas, não gerado pelo modelo no meio da conversa. Se a sua ferramenta não tem esse componente, nenhum prompt resolve.

## Quanto a IA decide sozinha

O Chatfuel, outra ferramenta do mesmo segmento, publica cinco níveis de autonomia que servem para entender o padrão do mercado: reservar com total autonomia (coleta, agenda, confirma, remarca e cancela); reservar com revisão de um colega depois; reservar com aprovação de um colega antes; apenas coletar a intenção e passar para uma pessoa; e não reservar, só responder dúvidas. O padrão de fábrica é autonomia total, e a recomendação do próprio fornecedor é começar pela revisão do colega quando você ainda não confia no fluxo.

Na CloseBot, o equivalente prático é o reagendamento conversacional, que vem **desativado** por padrão. Ligando essa opção nas configurações de Job Flow, o agente passa a remarcar qualquer compromisso que encontre para o contato, inclusive os que ele não criou. É útil e é perigoso na mesma medida: se a sua recepção mexe na agenda por fora, o agente pode remarcar algo que alguém já tinha ajustado. Para quem está começando, deixe desligado e faça a remarcação passar por uma pessoa nas primeiras semanas.

## Onde costuma dar errado

- **Fuso horário.** Grave em UTC e converta na hora de mostrar. Um erro aqui manda o cliente no dia errado.
- **Áudio.** Boa parte dos pedidos chega por mensagem de voz. Transcreva antes de o agente interpretar, ou peça texto.
- **Pedido vago.** "Depois do almoço" precisa virar um intervalo fechado, com confirmação antes de reservar.
- **Agenda desatualizada.** Se a recepção marca por telefone, isso tem de refletir no sistema em tempo real.
- **Assunto sensível.** Em saúde, o agente agenda, mas não orienta tratamento.
- **Falta de saída para humano.** A política do WhatsApp Business exige caminho claro para falar com uma pessoa. Inclua essa opção em toda conversa.
- **Sinal ou depósito.** A maioria dessas plataformas não processa pagamento. O jeito é colocar o link de cobrança nas instruções do agente e deixá-lo enviar no chat.

## Vários profissionais e serviços de durações diferentes

A lógica que funciona é cadastrar serviço com duração e vincular cada serviço aos profissionais habilitados a executá-lo. Na prática: corte 30 minutos, coloração 2 horas, consulta 50 minutos. O agente só oferece slot compatível com a duração do serviço escolhido e com a jornada de quem executa aquilo. O EnviaAI descreve exatamente esse modelo, com a opção de lista de espera preencher o horário que vagou. O Chatfuel trabalha com grade de 30 minutos e permite que cada especialista conecte o próprio Google Agenda, para que compromissos pessoais bloqueiem horários.

Números de efeito existem, mas vêm de página de fornecedor. O Yup Chat afirma reduzir no-shows em 75%, aumentar agendamentos em 60% e cortar 90% do tempo de marcação. A página não informa amostra nem metodologia. Trate como propaganda, não como benchmark. A Responza declara 5 milhões de mensagens processadas na plataforma, na mesma categoria de informação.

## Perguntas que aparecem sempre

**A IA consegue remarcar sozinha?**
Consegue, se você ativar. Na CloseBot o recurso vem desligado por padrão e precisa ser habilitado nas configurações de Job Flow. Ativado, o agente remarca qualquer compromisso que encontrar para aquele contato.

**Vou ter dois clientes no mesmo horário?**
Só se a gravação não for atômica. Consultar e depois gravar, sem trava, permite colisão quando duas pessoas escrevem juntas. O sintoma de uma implementação correta é o agente voltar com "esse horário acabou de ser ocupado" e oferecer outra opção.

**O lembrete custa extra?**
Depende de onde ele cai. Dentro da janela de 24 horas, mensagem livre tem franquia de 1.000 por número/mês; template de utilidade passou a ser cobrado dentro da janela desde 1º de outubro de 2026. Fora da janela, é template e é cobrado de qualquer forma.

**Funciona com serviços de durações diferentes?**
Sim, desde que a duração esteja cadastrada no serviço e o profissional esteja vinculado a ele. Sem isso, o agente oferece horário que não cabe na agenda.

**Preciso de CRM para usar a CloseBot?**
Sim. Ela conecta com HighLevel e HubSpot, e fornece uma subconta gratuita do HighLevel para quem não tem. Os canais disponíveis (SMS, chat no site, Messenger, Instagram DM, WhatsApp, e-mail) dependem do CRM conectado e da configuração de cada canal.

**A IA recebe o sinal do agendamento?**
Não. A plataforma não processa pagamentos. O link de cobrança vai nas instruções do agente, que o envia durante a conversa.

## Qual plano escolher

Se você tem uma cadeira, um serviço e quer descobrir se a IA agenda bem antes de pagar: plano gratuito, 100 mensagens por mês, sem cartão. Rode o teste com um agendamento real no seu calendário, incluindo uma remarcação.

Se a agenda já tem movimento, mais de um profissional e serviços de durações diferentes: Business. É o plano em que as mensagens até o limite contratado entram na assinatura, e você deixa de contar mensagem como quem conta moeda.

Se você presta serviço de atendimento para outras empresas e quer revender com a sua marca: Agency, com portal white label e repasse de custos.

Antes de assinar qualquer um deles, confirme duas coisas. Primeira: se o seu calendário e o seu CRM estão entre os compatíveis, porque a CloseBot exige um dos dois e o calendário vem de lá. Segunda: se você está confortável com o custo de tokens à parte, já que a versão 2 usa a sua própria chave de API. Some esses dois na conta antes de comparar com qualquer mensalidade de mercado.

👉 [Conferir os planos da CloseBot e começar o teste de 7 dias](https://closebot.com/plans?fpr=li87)
