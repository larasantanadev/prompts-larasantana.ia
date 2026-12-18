# Agente de clínica 24h — guia de montagem

## O que você vai ter
Paciente manda texto ou áudio no WhatsApp → o agente transcreve, entende, consulta a agenda, oferece 2 horários, marca, registra na planilha e manda a localização. Todo dia às 18h, lembra os pacientes que têm consulta no dia seguinte.

## O que você precisa (contas)
1. **n8n** (n8n Cloud, ou próprio em VPS).
2. **WhatsApp Business Platform (API oficial da Meta)** com um número dedicado da clínica. Não use API não oficial: o número pode ser banido.
3. **Anthropic** (chave de API do Claude).
4. **OpenAI** (só para transcrever áudio com Whisper).
5. **Google** (Agenda e Planilhas).

## Passo a passo
1. No n8n: Importar de arquivo → `agente-clinica-atendimento.json`. Repita com `agente-clinica-lembretes.json`.
2. Crie as credenciais (WhatsApp Business Cloud, WhatsApp Trigger, Anthropic, OpenAI, Google Calendar, Google Sheets) e ligue em cada nó.
3. Nó **Baixar áudio**: crie uma credencial "Header Auth" com `Authorization` = `Bearer SEU_TOKEN_DA_META`. O link do áudio expira em minutos, por isso o download vem logo depois de pegar o link.
4. Nó **Config e normalizar**: edite só o bloco do topo (nome da clínica, horário, duração, ID do número, e-mail da agenda, localização).
5. Nós **Registrar paciente**: cole o ID da planilha. Crie a aba `Pacientes` com as colunas Paciente, WhatsApp, Motivo, Classificação, Consulta.
6. Na Meta: aponte o webhook do WhatsApp para o URL do nó WhatsApp Trigger.
7. **Lembrete**: crie na Meta o modelo `lembrete_consulta` (categoria Utilidade, pt_BR) com 3 variáveis: nome, dia, hora. Só depois de aprovado o segundo fluxo funciona.
8. Ative os dois fluxos e teste mandando um áudio do seu celular.

## Cuidados (não pule)
- **Não é diagnóstico.** O prompt proíbe diagnóstico e indicação de remédio. Urgência grave manda procurar pronto-atendimento/SAMU 192.
- **Janela de 24 horas.** Fora dela, só modelos aprovados. Por isso o lembrete usa modelo.
- **Custos da Meta.** A cobrança por mensagem mudou em 2026; confira a tabela atual da Meta antes de passar preço ao cliente.
- **LGPD.** Dado de saúde é dado sensível. O agente avisa que é assistente virtual e pede o mínimo (nome, motivo). Combine com a clínica a base legal e quem é o controlador dos dados.
- **Humano no circuito.** Quando o agente escreve [[HUMANO]] ou o caso é urgente, a equipe deve ser avisada (adicione um nó de e-mail/Telegram depois do agente se quiser).
- Teste com 10 conversas reais antes de entregar ao cliente.
