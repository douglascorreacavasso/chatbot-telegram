# Climex — chatbot de temperatura brasileira

Projeto acadêmico de pós-graduação: Telegram + n8n + OpenWeather. Recebe mensagens em português, consulta a temperatura atual e responde em graus Celsius. O fluxograma foi modelado e simulado no [Cria Chat Studio (CCS)](https://github.com/douglascorreacavasso/CCS---CRIA-CHAT-STUDIO-V12.3), convertido em nós nativos do n8n e enviado pela integração [New API](https://github.com/douglascorreacavasso/New-API). O CCS foi a ferramenta de autoria, simulação das conversas e revisão de intenções; a New API, a camada de integração para publicar/atualizar o fluxo. A execução do chatbot fica no n8n, sem exigir que o avaliador instale o CCS. Este repositório contém o fluxo exportado do n8n, **sem tokens, credenciais ou endereço privado**.

## Importação

1. Inicie uma instância n8n (ambiente validado: 2.27.5).
2. No editor, importe `workflow-chatbot-telegram.json` (nome da seção Entrega do enunciado) ou `workflow-telegram-chatbot.json` (nome da seção Exportação). São cópias idênticas do mesmo workflow; importe somente uma. O arquivo é inativo por segurança.
3. Configure no ambiente da instância OPENWEATHER_API_KEY com sua própria chave. Permita que os nós acessem essa variável na instância de laboratório (N8N_BLOCK_ENV_ACCESS_IN_NODE=false), sem expor o editor à internet.
4. Em Credentials, crie uma credencial Telegram API com seu TELEGRAM_BOT_TOKEN obtido pelo BotFather. Selecione a mesma credencial no Telegram Trigger e em todos os nós Telegram de envio. Não coloque o token no JSON.
5. Para o Telegram Trigger funcionar, configure uma URL HTTPS pública de webhook com WEBHOOK_URL, mantendo a interface administrativa e API privada. Em ambiente local, use uma ponte HTTPS restrita ao webhook (não disponibilize todo o editor). Para publicação persistente, utilize uma hospedagem HTTPS estável.
6. Publique/ative o workflow e abra a conversa de seu bot no Telegram. Não ative dois workflows com o mesmo bot, pois o Telegram mantém um webhook por token.

## Fluxo

- Telegram Trigger captura o texto e identificador da conversa; os nós Code interpretam a intenção, normalizam a entrada e formam a variável queue.
- Saudações, comandos /start, /help, agradecimentos, confirmações e despedidas geram respostas sem consultar clima. Reconhece frases compostas como “Não. Obrigado”, com variações de resposta.
- Uma cidade pode ser informada com espaços, vírgulas, barras, hífen separador ou nome do estado: Curitiba PR, Curitiba,PR,BR, Curitiba/PR, Curitiba Paraná, qual a temperatura em Curitiba PR?
- A normalização remove acentos, ajusta caixa/espaços e valida UF e país. A consulta usa https://api.openweathermap.org/geo/1.0/direct, verifica município oficial e UF, então consulta https://api.openweathermap.org/data/2.5/weather.
- O parâmetro oficial HTTP é q={{ $json.queue }}, units=metric, lang=pt_br e appid={{ $env.OPENWEATHER_API_KEY }}. Se a consulta por nome não corresponder às coordenadas do município, a consulta usa latitude e longitude.
- O fluxo verifica status HTTP, país, coordenadas e temperatura; arredonda para inteiro. Respostas válidas incluem dicas de temperatura, sem afirmar previsão de chuva ou índice UV. Curitiba possui faixas de conforto local configuradas.
- Para cidade inválida/inexistente: **❌ Cidade não encontrada. Use o formato Cidade,UF,BR (ex.: São Paulo,SP,BR).** Falhas do provedor recebem mensagem diferente.

## Testes de reprodução

Envie /start, Oi!, Curitiba,PR,BR, São Paulo SP, Belo Horizonte MG, qual a temperatura em Curitiba PR?, Cidade Fictícia Zzz,PR,BR, Obrigado. Temperaturas variam conforme o instante da consulta.

Revisão 12: **1.000/1.000 simulações determinísticas** no CCS com dados fictícios: as 500 anteriores e mais 200 variações de intenções, 200 variações de localização, 100 entradas adversas. As 10 temperaturas-limite de Curitiba foram verificadas na revisão 11; também foram executados 12 casos de roteador, 20 de normalizador e 9 casos adicionais no código compilado. Veja testes-resumo.json.

Durante implantação, o Telegram confirmou o webhook e o usuário recebeu **33 °C para Curitiba/PR em 24/12/2026 às 14:25 BRT**, na revisão inicial, e novamente às 14:36 BRT na revisão 11, com resposta conversacional e dica de hidratação. A revisão 12 corrigiu a intenção de despedida e agradecimento, foi publicada no mesmo workflow, com 36 nós, conexões e versão ativa conferidas por leitura de volta. Os 1.000 casos são simulados, não representam chamadas externas. O registro de implantação demonstra o funcionamento do Telegram em Curitiba. Em 24/12/2026, o mesmo JSON exportado foi importado em um perfil isolado do n8n 2.27.5 e executado com três entradas adicionais; apenas o Trigger e o envio Telegram foram substituídos por entrada e captura locais para não alterar o bot ativo. Os nós de normalização, geocodificação, HTTP, validação e formatação originais consultaram a API real do OpenWeather. 

| Entrada | Resultado real | Ambiente |
| --- | --- | --- |
| Curitiba PR | 30 °C (19:00 BRT) | Telegram + n8n ativo; resposta entregue |
| São Paulo SP | 26 °C (20:45 BRT) | n8n isolado + OpenWeather, HTTP 200 |
| Belo Horizonte MG | 27 °C (20:45 BRT) | n8n isolado + OpenWeather, HTTP 200 |
| Cidadeinexistente PR | Cidade não encontrada; sem consulta de temperatura | n8n isolado + geocodificação real |

As três execuções adicionais foram aprovadas (3/3). O [relatório dos testes reais](evidencias-testes-reais.json) contém o SHA-256 do JSON testado, horários, status HTTP e critérios verificados, sem dados pessoais ou segredos. O teste ponta a ponta pelo Telegram foi confirmado em Curitiba; os outros três casos são testes reais de lógica e API no n8n, não mensagens enviadas pelo Telegram.

## Referências

- [Cria Chat Studio (CCS) — repositório do projeto de autoria e simulação](https://github.com/douglascorreacavasso/CCS---CRIA-CHAT-STUDIO-V12.3)
- [New API — repositório da integração CCS/n8n](https://github.com/douglascorreacavasso/New-API)

- [Telegram Bot API](https://core.telegram.org/bots/api)
- [OpenWeather Current Weather](https://openweathermap.org/api/current)
- [OpenWeather Geocoding API](https://openweathermap.org/api/geocoding-api)
- [n8n Telegram Trigger](https://docs.n8n.io/integrations/builtin/trigger-nodes/n8n-nodes-base.telegramtrigger/)
- [n8n Webhook URL](https://docs.n8n.io/hosting/configuration/configuration-examples/webhook-url/)
- [IBGE Localidades](https://servicodados.ibge.gov.br/api/docs/localidades)
