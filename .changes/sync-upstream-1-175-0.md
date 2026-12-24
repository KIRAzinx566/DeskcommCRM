---
impacto: exige_acao
secao: adicionado
titulo: Chegam as novidades do upstream 1.140.0 a 1.175.0
---

Destaques: canal de SMS na Inbox, com IA, follow-ups e automações; responder no privado quem comentou a palavra-chave no Instagram, e automação por comentário com palavra-chave; comentário do YouTube vira conversa; transferir a conversa para uma fila; responder ao lead sem sair do funil; etiquetar várias conversas de uma vez e marcar conversa como não lida; o agente responde citando a mensagem do cliente, enxerga as outras pessoas do negócio e pode ficar calado quando o cliente manda áudio; cada campo do card pode ser preenchido pela IA a partir da conversa; cada empresa escolhe o próprio serviço de transcrição de áudio; Desempenho separa o ganho do agente de IA do ganho do atendente e mostra vendas por anúncio e campanha; proxy de saída por número; duplicar automação, gatilho de dia da semana e hora, nota de 1 a 5 pedida ao cliente; Yampi, Loja Integrada, Feegow e hotelaria como módulos opcionais; o administrador agenda a atualização do sistema para um dia e uma hora; temas Jade e Estúdio; interface em francês e em português de Portugal. A lista completa está nas seções 1.140.0 a 1.175.0 deste arquivo.

No fork, o painel de desempenho tem as duas colunas novas juntas ("Com agente de IA" e "Em atendimento agora"), a ponte antiga de IA continua aceitando NVIDIA, o grupo de vendas no caixa convive com a chave "Ligar grupos novos automaticamente", e o aviso de cobrança do ASAAS passa a ter tamanho máximo como os outros avisos. O provedor personalizado nos pontos de material (embedding) usa o endereço cadastrado na credencial.

## Requer atenção

**Token de API de quem saiu da empresa (1.175.0).** O token passa a acompanhar o acesso de quem o criou. Se uma integração responder 401 depois de atualizar, gere um token novo em **Configurações → Tokens de API** com uma pessoa ativa e troque na integração; se responder 403, gere com uma pessoa que tenha o papel necessário.

**Integrações pelo MCP (1.169.0 e 1.171.0).** Chamada com argumento que a ferramenta não tem passa a ser recusada, e parte das recusas passa a vir marcada como erro. Quem usa o CRM só pelas telas ou pelo assistente do próprio CRM não precisa fazer nada; integração própria que parar deve tirar o argumento que sobrou (a mensagem de erro diz qual).

**Números de Leads por origem e Conversas e vendas (1.155.0).** Meses já fechados passam a mostrar a origem que a entrada tinha na data dela. Número copiado ou exportado antes desta versão não bate mais com a tela.

**Feegow (1.159.0).** Se a clínica escolheu um profissional para a IA, ela deixa de oferecer horários de outros médicos.
