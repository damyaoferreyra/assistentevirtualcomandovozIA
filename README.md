# 🎙️ Assistente Virtual com PLN (Processamento de Linguagem Natural)

Este repositório contém o projeto de um **Assistente Virtual por voz** desenvolvido do zero, projetado para rodar de forma interativa no ambiente em nuvem do **Google Colab**. 

O objetivo principal é explorar técnicas básicas e intermediárias de Processamento de Linguagem Natural (PLN), Speech-to-Text (STT), Text-to-Speech (TTS) e mapeamento de intenções a partir de fluxos contínuos de áudio.

---

## 💡 A Ideia do Projeto

A proposta central do projeto é criar um assistente virtual capaz de manter uma conversa básica por comandos de voz diretamente pelo navegador. O fluxo de funcionamento da solução segue as seguintes etapas:

```
[ Usuário fala ] ──► ( Ponte JavaScript ) ──► [ Áudio WebM convertido para WAV ]
                                                            │
[ Ação executada ] ◄── ( Roteador de Comandos ) ◄── [ Transcrição de Texto (PLN) ]
```

1. **Captura e Conversão de Voz (Speech-to-Text):** 
   Como ambientes de nuvem (como o Google Colab) não têm acesso direto ao microfone físico do computador, o projeto utiliza uma ponte integrada de JavaScript e HTML5 que grava o áudio no navegador e o repassa para o interpretador Python em tempo real, contornando a limitação física da máquina virtual.
2. **Processamento do Comando (PLN):**
   A fala capturada é processada pelo motor do assistente para extrair termos de busca e disparar gatilhos para diferentes intenções previamente configuradas.
3. **Automação de Tarefas:**
   A partir das intenções reconhecidas, o sistema realiza ações nativas e automatizadas na máquina do usuário, tais como:
   * **Wikipedia:** Extração automática de palavras-chave para realizar pesquisas na enciclopédia online.
   * **YouTube:** Acesso automatizado à plataforma de vídeos.
   * **Google Maps:** Busca contextualizada de rotas de serviços (como farmácias) mais próximas do usuário.
4. **Resposta por Voz Síncrona (Text-to-Speech):**
   O assistente responde ao usuário usando síntese de voz, calculando dinamicamente a duração do áudio de retorno para bloquear o microfone temporariamente, evitando que a inteligência artificial capture e transcreva a própria fala.

---

## 🛠️ Tecnologias e Recursos Utilizados

Para viabilizar as soluções de PLN e processamento multimídia, foram integradas as seguintes tecnologias:

* **SpeechRecognition:** Biblioteca em Python utilizada para capturar o sinal de áudio e enviá-lo ao motor do Google Cloud Speech-to-Text, convertendo a voz em texto formatado em português (`pt-BR`).
* **gTTS (Google Text-to-Speech):** Biblioteca que realiza a síntese de voz, responsável por traduzir as respostas escritas do assistente em arquivos de áudio naturais e dinâmicos.
* **PyDub:** Ferramenta para manipulação de áudio, crucial no projeto para ler dados de contêineres web (`WebM`) capturados pelo navegador e convertê-los perfeitamente no formato padrão de amostragem PCM (`WAV`) exigido pela biblioteca de reconhecimento de voz.
* **IPython (JavaScript Integration):** Utilizado para injetar e executar códigos Javascript assíncronos diretamente na interface Web, expondo a API de mídia do navegador do usuário (`navigator.mediaDevices.getUserMedia`) e controlando o player de áudio do sistema.
* **Webbrowser & Urllib:** Bibliotecas nativas do Python utilizadas para sanitizar os inputs e enviar os comandos de redirecionamento dinâmicos para pesquisas web e localizações geográficas.
