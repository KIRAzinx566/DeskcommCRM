---
impacto: exige_acao
secao: adicionado
titulo: Chegam as novidades do upstream 1.130.0 a 1.139.0
---

Destaques: mensagens diretas do TikTok no Inbox; cada etapa do funil pode ter o seu agente de IA; o agente pode ser obrigado a consultar a base antes de responder e pode decidir sozinho quando responder por nota de voz; editor de agentes com menos etapas; busca do Inbox no texto de qualquer mensagem; cada número de WhatsApp com a sua cor e a sua trava de repetição ajustável em Conexões; dois números Zernio na mesma organização; campanha por número QR com imagem, vídeo ou PDF, e planilha de contatos direto na Nova campanha; importação sem o limite de 500 linhas; compromissos com Microsoft Teams e indo para a agenda do Outlook; follow-up com espera até a data de um campo, condição de motivo da perda e nota de chance de compra; atendente com "Sem limite" de conversas e online a qualquer hora; Desempenho mostra contatos novos por anúncio; inglês como idioma da organização. A lista completa está nas seções 1.130.0 a 1.139.0 deste arquivo.

No fork, o editor de agentes novo mantém o endereço do provedor próprio e a personalidade, o teto de ferramentas por agente continua em 33 e o painel continua abrindo dentro do FBhub.

## Requer atenção

**Provedor personalizado que lê fotos (1.136.0).** A marca "enxerga imagens" agora é da organização. Depois de atualizar, abra **Agente de IA → Provedores** e ligue **"Este modelo enxerga imagens"** no modelo do provedor personalizado; até lá as fotos não são lidas e a Central avisa.

**Versão do WhatsApp Web no WAHA (1.131.0).** O `.env` ganha `WAHA_NOWEB_WA_VERSION` e `WAHA_NOWEB_WA_VERSION_FORCE`. Vazias, o WAHA busca sozinho a versão atual (`auto-web`) e o número deixa de cair em "Connection Failure" (405 `client_too_old`). Só fixe a versão se usar uma imagem do WAHA anterior à 2026.8.1.
