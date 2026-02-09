🌤️ Brazil Temperaturas Bot
n8n Workflow (Gemini Powered)

Este projeto consiste em uma automação avançada desenvolvida no n8n que integra o Telegram, a API do OpenWeather e a inteligência artificial Google Gemini. O bot processa solicitações de clima e utiliza IA para gerar respostas naturais, amigáveis e precisas.

🚀 Funcionalidades
Consulta em tempo real: Integração direta com a API OpenWeather.

Processamento de Linguagem Natural: Uso do Google Gemini para interpretar e formatar a resposta final em tom conversacional.

Tratamento de Dados: Normalização de strings e limpeza de variáveis via nós de Set e Code para garantir compatibilidade com a API.

Fallback de Segurança: Sistema de erro robusto com resposta determinística caso a IA ou a API principal falhem.

🛠️ Pré-requisitos
Para rodar este projeto, você precisará configurar as seguintes chaves (não inclusas por segurança):

Telegram Bot Token: Gerado via @BotFather.

OpenWeather API Key: Obtida no painel da OpenWeather.

Google Gemini API Key: Gerada no Google AI Studio.

📥 Como Importar o Workflow
Faça o download do arquivo workflow-chatbot-telegram.json presente neste repositório.

No seu n8n, clique no menu no canto superior direito e selecione "Import from File".

Selecione o arquivo .json baixado.

🔐 Configuração de Credenciais
Importante: Conforme as boas práticas de desenvolvimento e os requisitos do desafio, este repositório não contém chaves de API reais.

Telegram: No nó Telegram Trigger, crie uma nova credencial e insira o seu TELEGRAM_BOT_TOKEN.

OpenWeather: No nó HTTP Request, insira sua OPENWEATHER_API_KEY no parâmetro de query chamado appid.

Google Gemini: No nó Google Gemini Chat Model, insira sua API Key.

🤖 Teste de Fallback: Caso você não possua uma chave Gemini ativa, o workflow foi desenhado para desviar o fluxo automaticamente para uma saída de erro que gera uma resposta determinística via código, garantindo que o bot responda mesmo sem IA.

🧪 Como Executar e Testar
Ative o workflow no n8n.

No Telegram, envie o nome de uma cidade (Ex: Rio de Janeiro, RJ).

Retorno esperado: Uma mensagem humanizada, ex: 🌤️ Olá! Atualmente em Rio de Janeiro faz 28°C com céu limpo..

Teste de Erro: Envie um termo inválido (Ex: Teste123) e verifique a mensagem de instrução: ❌ Cidade não encontrada. Use o formato Cidade, UF..

📄 Arquivos no Repositório
workflow-chatbot-telegram.json: Exportação completa do fluxo (sem credenciais).

README.md: Documentação técnica do projeto.

Projeto desenvolvido para o Desafio Fase 2 - Rocketseat.
