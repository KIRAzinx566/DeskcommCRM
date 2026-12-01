---
impacto: exige_acao
secao: adicionado
titulo: Chegam as novidades do upstream 1.121.0 a 1.129.0
---

Destaques: agenda do Outlook bloqueia os horários ocupados; vários responsáveis por consulta, todos ocupando a agenda; cada número pode entrar direto numa fila de atendimento e o envio por telefone escolhe de qual número sai; encerramento seguro e condicional de conversas pela API e pelo MCP; conversão do Google Ads por regra de etapa e origem do anúncio no webhook de saída; aviso quando a IA fica sem saldo; meta de vendas por funil; "Marcar como ganho" pede o motivo; chat no site com teto de respostas da IA para visitante anônimo; período escolhido no painel Desempenho; login com bloqueio crescente por conta. Correções: o custo do Claude Haiku 5.5 deixa de ser cobrado 5× a mais, enviar proposta não troca o valor de um negócio que já tem venda, e o follow-up "cancelar se o lead responder" não cancela com a resposta automática da empresa. A lista completa está nas seções 1.121.0 a 1.129.0 deste arquivo.

No fork, o teto de ferramentas por agente fica em 33 (as duas de cobrança moram em `atender`), o painel continua abrindo dentro do FBhub (sem `X-Frame-Options: DENY`) e a ficha da versão do agente mantém personalidade e endereço do provedor próprio.

## Requer atenção

**Disco e backup na atualização (1.125.0).** A atualização recusa começar se o disco for encher ("Falta espaço em disco"). Rode `bash hostgator-setup-kit/backup.sh --podar` e `docker image prune -f --filter "until=168h"` e repita. Não use `docker image prune -a` nem `docker system prune --volumes`. `BACKUP_KEEP` no `.env` define quantos backups ficam (padrão 14).

**`SENTRY_DSN` vazio desliga a telemetria (1.123.0).** Rodar o `update.sh` converte o valor vazio para `SENTRY_DSN=comunidade`; quem não quer enviar não precisa fazer nada.

**Feriado nacional (1.123.0).** Com "Não atender em feriado nacional" desligado (o padrão), o agente volta a marcar nos horários livres da Agenda na véspera e no dia do feriado. Se a empresa fecha em feriado, ligue essa opção antes de atualizar ou bloqueie o dia na Agenda.

**Várias contas do Google Ads (1.126.0).** Inclua `google_customer_id` no modelo de rastreamento ou no sufixo de URL de cada conta; sem isso, negócios cujo clique não traz o ID da conta não enviam a conversão de etapa.

**API de serviços (1.121.0).** O motivo da recusa em `error.details` passa a ser código, não frase.
