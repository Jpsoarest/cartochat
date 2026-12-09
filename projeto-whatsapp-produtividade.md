# Projeto: Produtividade de Atendimento no WhatsApp

> Documento-resumo da ideia, decisões e plano de implantação.
> Atualizado em 09/12/2026.

**Status atual:** verificação da empresa **aprovada** na Meta. Próximo passo: onboarding de Tech Provider, App Review e backend no Supabase (ainda não criado; o pacote `whatsapp-produtividade.zip` não foi encontrado no computador e o código será refeito).

---

## 1. Objetivo

Medir a **produtividade dos atendentes** no WhatsApp Business da empresa, lendo as conversas automaticamente.

- **Somente leitura:** o sistema **não envia** nenhuma mensagem e não interfere no atendimento.
- Os atendentes continuam usando o **app WhatsApp Business no celular**, como hoje.

## 2. Contexto da operação

| Item | Situação |
|---|---|
| Número | Um único número de WhatsApp Business |
| Atendentes | Dois, por turno: um de **manhã** e um à **tarde** |
| Ferramenta de atendimento | App WhatsApp Business (celular / aparelhos vinculados) |
| Identificação do atendente | Pelo **horário** da mensagem, cruzado com a escala de turnos |

## 3. Decisões tomadas

| Decisão | Escolha | Motivo |
|---|---|---|
| Forma de acesso às conversas | **API oficial da Meta (Cloud API) em modo Coexistência** | Mantém o app no celular e entrega as mensagens por webhook, sem risco de banimento |
| APIs não oficiais (Evolution, Baileys, WPPConnect) | **Descartadas** | Violam os termos do WhatsApp e o número pode ser banido |
| Como conectar o número | **Virar Tech Provider** (em vez de contratar um BSP) | Evita mensalidade de intermediário |
| Infraestrutura | **Supabase** (Postgres + Edge Functions) | HTTPS e banco prontos, plano gratuito deve atender o volume |
| Atribuição ao atendente | **Escala de turnos** no banco | Um atendente por turno torna o horário um identificador confiável |

## 4. Como funciona a API (pontos-chave)

- A Cloud API **não tem endpoint para "buscar conversas"**: a Meta **envia** cada evento ao nosso servidor (webhook) no momento em que acontece.
- Com a **Coexistência**, o número fica no app e na API ao mesmo tempo. Recebemos:

| Webhook | O que traz |
|---|---|
| `messages` | Mensagens que os **clientes** enviam |
| `smb_message_echoes` | Mensagens que os **atendentes** enviam pelo app |
| `history` | Histórico das conversas dos **últimos 6 meses** (carga única) |
| `smb_app_state_sync` | Agenda de contatos do app |

**Regras importantes da Meta:**
- O histórico e os contatos só podem ser sincronizados **uma vez**, em até **24 h** após a conexão. Se perder a janela, é preciso desconectar e conectar de novo.
- Na hora de conectar, o celular precisa **aceitar compartilhar o histórico**.
- Mídias antigas do histórico só trazem o arquivo se forem dos últimos 14 dias.
- O app precisa ser aberto **pelo menos a cada 13 dias** para a coexistência continuar ativa.
- Algumas funções do app mudam com a coexistência (ex.: listas de transmissão ficam só leitura).

## 5. Custos

| Item | Custo |
|---|---|
| Receber webhooks (mensagens, ecos, histórico) | **Grátis** |
| Mensagens enviadas pelos atendentes no app | **Grátis** (continuam fora da cobrança da API) |
| Mensagens enviadas pela API | Pagas, mas **o sistema não envia nada** |
| Tornar-se Tech Provider | Sem custo da Meta (só processo e burocracia) |
| Supabase / servidor | Plano gratuito deve atender; se não, plano pago básico |

> A mudança de preços da Meta de out/2026 (cobrança de mensagens de atendimento) só afeta quem **responde pela API**. Não é o nosso caso.

## 6. Arquitetura

```
Celular (app WhatsApp Business)
        │  atendentes respondem normalmente
        ▼
Meta Cloud API ──webhooks──▶ Edge Function "whatsapp-webhook" ──▶ Postgres (Supabase)
                                                                    ├─ mensagens
Página "conectar.html" ──▶ Edge Function "whatsapp-onboard"         ├─ contatos
   (Embedded Signup, usada uma vez)   ├─ troca code por token       ├─ atendentes + escala
                                      ├─ inscreve webhooks          ├─ eventos brutos
                                      └─ dispara sync do histórico  └─ views de métricas
```

**Componentes já desenvolvidos** (pacote `whatsapp-produtividade.zip`):

| Arquivo | Função |
|---|---|
| `supabase/migrations/…_schema.sql` | Tabelas, função de turno e views de métricas |
| `supabase/functions/whatsapp-webhook` | Recebe webhooks, valida a assinatura da Meta e grava |
| `supabase/functions/whatsapp-onboard` | Finaliza a conexão e pede o histórico |
| `supabase/functions/_shared/parse.ts` | Converte os payloads da Meta em registros |
| `web/conectar.html` | Botão "Conectar" (Embedded Signup com Coexistência) |
| `tests/parse.test.ts` | Testes automatizados do parser (7 testes passando) |
| `README.md` | Passo a passo técnico de implantação |

## 7. Métricas

**Definições:**
- **Atendimento:** começa quando o cliente escreve depois de uma mensagem da empresa (ou é a primeira mensagem). Várias mensagens seguidas do cliente = **um** atendimento.
- **Tempo de resposta:** do início do atendimento até a próxima mensagem enviada pela empresa.
- **Responsável:** quem estava de turno **quando o cliente escreveu**. Fora do horário → "Fora do expediente".
- Reações, edições e mensagens apagadas **não contam** como resposta.
- Na sobreposição de turnos, vale quem começou mais tarde.
- Corrigir a escala corrige também os relatórios passados.

**Indicadores disponíveis (por dia e atendente):**
- Número de atendimentos e de clientes
- Respondidos e sem resposta
- Tempo de resposta: média, mediana e p90 (os 10% mais lentos)
- Respondidos em até 5 min / após 1 h
- Mensagens enviadas
- Fila atual: quem está esperando e há quanto tempo

**Escala:** semanal (dia, início, fim) + exceções por data (folga, troca de turno, feriado).

## 8. Plano de implantação

### Etapa 1 — Meta for Developers
- [x] Portfólio empresarial criado e **empresa verificada** (CNPJ e comprovantes) — aprovado em 12/2026
- [ ] Criar app tipo Empresa com **um** caso de uso: **"Conectar-se com clientes pelo WhatsApp"**
  - Facebook Login for Business e Webhooks entram automaticamente
  - Não adicionar outros casos de uso
- [ ] Vincular o app ao portfólio da empresa
- [ ] Casos de uso → Personalizar → **Tech Provider onboarding** e cumprir as etapas
- [ ] App Review: acesso avançado a `whatsapp_business_management` e `whatsapp_business_messaging`
- [ ] Facebook Login for Business → Configurações → criar com a variação **"WhatsApp Embedded Signup"** e anotar o **config_id**
- [ ] Cadastrar o domínio da página de conexão (HTTPS) nas configurações de login

### Etapa 2 — Supabase
- [ ] Aplicar o schema (`supabase db push`)
- [ ] Configurar segredos: `META_APP_ID`, `META_APP_SECRET`, `WHATSAPP_VERIFY_TOKEN`, `ONBOARD_KEY`, `GRAPH_API_VERSION`, `ALLOWED_ORIGIN`
- [ ] Publicar as funções `whatsapp-webhook` e `whatsapp-onboard`

### Etapa 3 — Webhook na Meta
- [ ] URL de callback apontando para `whatsapp-webhook` + token de verificação
- [ ] Assinar os campos: `messages`, `smb_message_echoes`, `history`, `smb_app_state_sync`, `account_update`
- [ ] Testar pelo painel e conferir a tabela `eventos_webhook`

### Etapa 4 — Conexão do número (uma única vez)
- [ ] Preencher as constantes de `conectar.html` e publicar em HTTPS
- [ ] Conectar, escanear o QR code no celular e **aceitar compartilhar o histórico**
- [ ] Acompanhar `conexao_whatsapp.historico_status` (pendente → recebendo)

### Etapa 5 — Operação
- [ ] Cadastrar atendentes e escala (manhã / tarde)
- [ ] Validar as primeiras métricas com casos reais

## 9. Riscos e pontos de atenção

| Risco | Mitigação |
|---|---|
| A Meta não oferecer a Coexistência quando o número é do **mesmo portfólio** do app | Manter a empresa do número num portfólio separado ou abrir chamado no suporte da Meta |
| Perder a janela de 24 h do histórico | Webhook no ar e testado **antes** de conectar |
| Celular recusar o compartilhamento do histórico | Orientar quem vai escanear o QR code |
| Nono dígito de celulares BR dividir uma conversa em duas | Número normalizado como chave do cliente (já implementado) |
| App sem abrir por 13 dias | Uso diário já resolve |
| Aprovação de App Review / verificação demorar | Começar essa etapa primeiro |

## 10. Privacidade (LGPD)

- Avisar os atendentes sobre o monitoramento.
- Definir prazo de retenção (sugestão: mensagens por 12 meses, eventos brutos por 30 dias).
- Todas as tabelas com RLS ativo: só as funções do servidor acessam os dados.
- O token de acesso fica guardado só no banco, com acesso restrito.

## 11. Alternativas avaliadas (sem Tech Provider)

| Opção | Custo | Automático? | Risco de banimento | Problema |
|---|---|---|---|---|
| Exportar conversa do app (.txt) | Grátis | Não (manual, conversa por conversa) | Nenhum | Trabalhoso; horário só com minuto |
| Estatísticas do próprio app | Grátis | Sim | Nenhum | Só totais; sem tempo de resposta nem atendente |
| Extensão que lê o WhatsApp Web | Grátis | Quase (PC com WhatsApp Web aberto) | Baixo, não zero | Área cinzenta nos termos; quebra com mudanças de layout |
| APIs não oficiais (Baileys, Evolution) | Grátis | Sim | **Alto** | Descartadas |
| Cloud API **sem** Coexistência | Pago (ver abaixo) | Sim | Nenhum | Número sai do app; respostas saem pela API |
| BSP com Coexistência | Mensalidade do BSP | Sim | Nenhum | Custo do intermediário |

**Conclusão:** manter a Coexistência via Tech Provider (custo ≈ R$ 0). A exportação manual serve para validar as métricas enquanto isso; a Cloud API sem Coexistência fica como plano B.

### Cloud API sem Coexistência (opção 5) — detalhes

- O número é removido do app e registrado só na API; atendentes respondem por um sistema de atendimento (ex.: **Chatwoot**, código aberto).
- Vantagens: não precisa de Tech Provider/App Review/Embedded Signup; o Chatwoot identifica o atendente de cada mensagem e já tem relatórios (dispensa a escala de turnos).
- Desvantagens: todas as respostas saem pela API (pagas); histórico do app não é migrado; atendentes mudam de ferramenta e perdem recursos do app; servidor para o Chatwoot (~2 GB RAM); volta ao app é trabalhosa.

### Estimativa de custo da opção 5

Preço no Brasil desde 01/10/2026 (fontes de terceiros — confirmar na tabela oficial da Meta):
- Mensagens recebidas: grátis.
- Respostas na janela de 24 h: **1.000 grátis/mês por número**, depois **R$ 0,035** (US$ 0,0068) cada.
- Templates fora da janela: utilidade R$ 0,035; marketing ≈ R$ 0,32.
- Conversas iniciadas por anúncio Click-to-WhatsApp ou botão da página do Facebook: grátis por 72 h.

Volume considerado: 40 atendimentos/dia, ~10 respostas da empresa por atendimento.

| Cenário | 22 dias úteis | 30 dias |
|---|---|---|
| 10 respostas/atendimento | ≈ R$ 273 | ≈ R$ 385 |
| 5 respostas/atendimento | ≈ R$ 119 | ≈ R$ 175 |
| 3 respostas/atendimento | ≈ R$ 57 | ≈ R$ 91 |
| + servidor Chatwoot | + R$ 30–60 (ou R$ 0 no Oracle Cloud Always Free) | |

**Formas de reduzir:** agrupar respostas numa mensagem só, respostas prontas, mensagens interativas (lista/botões contam como uma), PDF em vez de várias mensagens, tráfego via anúncio Click-to-WhatsApp, servidor gratuito.
**Não ajudam:** desconto por volume (não vale para atendimento), mais números (economia ≈ R$ 35), BSP (acrescenta taxa).

**Comparação anual:** opção 5 custa ≈ R$ 700–5.400/ano conforme o cenário; Coexistência ≈ R$ 0.

## 12. App Review — gravações de tela

Um vídeo por permissão, sem cortes, 1–3 min, interface em inglês ou com legendas em inglês.

**Vídeo 1 — `whatsapp_business_management`** (Embedded Signup):
1. Abrir `conectar.html` (HTTPS visível) e clicar em "Conectar WhatsApp".
2. Login na Meta, escolher o portfólio e a opção de conectar o **app WhatsApp Business existente** (Coexistência).
3. Escanear o QR code no celular e **aceitar compartilhar o histórico** (gravar o celular também).
4. Mostrar a confirmação na página e o registro da conexão no sistema.

**Vídeo 2 — `whatsapp_business_messaging`** (recebimento):
1. Celular de "cliente" envia mensagem ao número conectado.
2. Atendente responde pelo app no celular.
3. Mostrar no sistema as duas mensagens recebidas (cliente + eco).
4. Mostrar as métricas (atendimento, tempo de resposta, atendente do turno).

Na descrição: deixar claro que o app **só recebe** mensagens e não envia nada.

**Pré-requisitos:** backend no Supabase, `conectar.html` e uma tela simples de mensagens + métricas.

**Onde fica o App Secret:** developers.facebook.com → app → Configurações do app → Básico → "Chave secreta do aplicativo" (Mostrar). Cadastrar direto nos segredos do Supabase; nunca colar em chat ou código; se vazar, usar "Redefinir".

## 13. Gravar com o número real

Não é obrigatório comprar um número de teste: a conexão do vídeo pode ser a **conexão definitiva**.

| Risco | Como evitar |
|---|---|
| Perder a janela de 24 h do histórico | Backend testado antes com o número de teste gratuito do painel da Meta (WhatsApp → Configuração da API) |
| Conversas reais no vídeo (LGPD) | Usar um celular pessoal como "cliente" e filtrar/borrar os demais |
| Mudanças no app com a Coexistência | Avisar os atendentes antes |
| Conexão falhar | Dá para desconectar e conectar de novo |
| App Review recusado | Ajustar o vídeo e reenviar |

- Antes da aprovação do App Review, o Embedded Signup só funciona para quem tem função no app: a conta usada precisa ser admin do app e do portfólio do número.
- Alternativa gratuita de número de teste: **telefone fixo** da empresa (o WhatsApp Business confirma por ligação).

**Plano:** montar backend → testar com o número de teste da Meta → em horário de pouco movimento, conectar o número real gravando o vídeo 1 → conferir o histórico → gravar o vídeo 2.

### O histórico do celular não é afetado

- A Coexistência **copia** os últimos 6 meses para a API; as conversas continuam no app.
- Perder a janela de 24 h perde só a cópia no nosso sistema.
- Desconectar da API depois não afeta o app.
- O histórico do celular só corre risco fora da Coexistência: desinstalar/trocar de celular sem backup, ou migrar o número para a API sem Coexistência.
- **Precaução:** antes de conectar, fazer backup (Configurações → Conversas → Backup de conversas). Talvez seja preciso reconectar o WhatsApp Web/Desktop depois.

## 14. Próximos passos

1. Concluir a Etapa 1 (Tech Provider + App Review + config_id do Embedded Signup).
2. Subir o backend no Supabase.
3. Conectar o número e validar o recebimento do histórico.
4. Construir um **painel visual** com as métricas.
