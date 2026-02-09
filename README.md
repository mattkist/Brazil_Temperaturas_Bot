# 🌤️ Brazil Temperaturas Bot
### n8n Workflow (Gemini Powered)

Este projeto consiste em uma automação avançada desenvolvida no **n8n** que integra o **Telegram**, a **API do OpenWeather** e a inteligência artificial **Google Gemini**. O bot processa solicitações de clima e utiliza IA para gerar respostas naturais, amigáveis e precisas.

---

## 🚀 Funcionalidades

* **Consulta em tempo real:** Integração direta com a API OpenWeather.
* **Processamento de Linguagem Natural:** Uso do Google Gemini para interpretar e formatar a resposta final em tom conversacional.
* **Tratamento de Dados:** Normalização de strings e limpeza de variáveis via nós de *Set* e *Code* para garantir compatibilidade com a API.
* **Fallback de Segurança:** Sistema de erro robusto com resposta determinística caso a IA ou a API principal falhem.

---

## 🛠️ Pré-requisitos

Para rodar este projeto, você precisará configurar as seguintes chaves (não inclusas por segurança):

1.  **Telegram Bot Token:** Gerado via [@BotFather](https://t.me/botfather).
2.  **OpenWeather API Key:** Obtida no painel da [OpenWeather](https://home.openweathermap.org/).
3.  **Google Gemini API Key:** Gerada no [Google AI Studio](https://aistudio.google.com/).

---

## 📥 Como Importar o Workflow

1.  Faça o download do arquivo `workflow-chatbot-telegram.json` presente neste repositório.
2.  No seu n8n, clique no menu no canto superior direito e selecione **"Import from File"**.
3.  Selecione o arquivo `.json` baixado.

---

## 🔐 Configuração de Credenciais

> **⚠️ Importante:** Conforme as boas práticas de desenvolvimento e os requisitos do desafio, este repositório não contém chaves de API reais.

* **Telegram:** No nó `Telegram Trigger`, crie uma nova credencial e insira o seu `TELEGRAM_BOT_TOKEN`.
* **OpenWeather:** No nó `HTTP Request`, localize o parâmetro `appid` e substitua o texto pelo seu token `OPENWEATHER_API_KEY`.
* **Google Gemini:** No nó `Google Gemini Chat Model`, insira sua chave de API.

> **🤖 Teste de Fallback:** Caso você não possua uma chave Gemini ativa, o workflow foi desenhado para desviar o fluxo automaticamente para uma saída de erro (via nó *Basic LLM Chain*), gerando uma resposta determinística via código. Isso garante que o bot responda mesmo sem o uso de créditos de IA.

---

## 🧪 Como Executar e Testar

1.  Ative o workflow no n8n.
2.  No Telegram, envie o nome de uma cidade (Ex: `Rio de Janeiro, RJ`).
3.  **Retorno esperado:** Uma mensagem humanizada. *Ex: "🌤️ Olá! Atualmente em Rio de Janeiro faz 28°C com céu limpo."*
4.  **Teste de Erro:** Envie um termo inválido (Ex: `Teste123`) e verifique a mensagem de instrução: *“❌ Cidade não encontrada. Use o formato Cidade, UF.”*

---

## 📄 Arquivos no Repositório

* `workflow-chatbot-telegram.json`: Exportação completa do fluxo (configurado para não expor segredos).
* `README.md`: Documentação técnica do projeto.

---
*Projeto desenvolvido para o Desafio Fase 2 - **Rocketseat**.*
