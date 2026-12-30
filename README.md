# 🤖 QuintaFeira-IA

Assistente virtual de terminal feita em **Python**. Ela responde perguntas a partir de uma base de conhecimento em JSON, **aprende novas respostas** quando você a ensina e executa **comandos por voz** para abrir sites e pesquisar no YouTube.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![JSON](https://img.shields.io/badge/JSON-000000?logo=json&logoColor=white)

## ✨ Funcionalidades

- 💬 **Chat no terminal:** responde às perguntas cadastradas no `faq.json` (mais de 450 perguntas e respostas sobre HTML, CSS, JavaScript e curiosidades gerais)
- 🧠 **Treinamento:** quando não sabe responder, ela pede para você ensinar; as respostas novas são salvas no `faq.json`
- 🎙️ **Comandos por voz:** digite `voz` no chat e fale um comando; a assistente responde falando
  - `abra o youtube`
  - `pesquisar no youtube <assunto>`
  - `abrir <site>` (por exemplo, "abrir github" abre `github.com`)
- ⏱️ **Atalho para bater o ponto:** frases como "bater o ponto" abrem o site de ponto no navegador (veja "Personalização")

## 🛠️ Tecnologias

| Biblioteca | Para que serve |
|---|---|
| `json` | ler e salvar a base de conhecimento |
| `speech_recognition` | reconhecer a fala (serviço de voz do Google, precisa de internet) |
| `pyttsx3` | a assistente responder falando |
| `webbrowser` | abrir sites no navegador |

## 🗂️ Estrutura

```
├── chat.py     programa principal (menu, chat, treino e voz)
└── faq.json    base de perguntas e respostas
```

## ▶️ Como rodar

### Pré-requisitos

- Python 3
- Microfone (só para os comandos por voz)

### 1. Baixe o projeto

```bash
git clone https://github.com/Liipez/QuintaFeira-IA.git
```

```bash
cd QuintaFeira-IA
```

### 2. Instale as dependências

```bash
pip install SpeechRecognition pyttsx3 pyaudio
```

> Se o `pyaudio` der erro de instalação, ele só é necessário para o microfone. No Windows, `pip install pipwin` e depois `pipwin install pyaudio` costuma resolver. No Linux, instale antes o pacote `portaudio19-dev`.

### 3. Execute

Rode dentro da pasta do projeto, para ela encontrar o `faq.json`:

```bash
python chat.py
```

## 🧭 Como usar

Ao iniciar, aparece o menu:

```
1. Iniciar chat
2. Treinar QuintaFeira
3. Sair
```

- **1. Iniciar chat:** converse com a assistente. Digite `sair`, `tchau` ou `adeus` para voltar ao menu.
- **2. Treinar:** digite uma pergunta e a resposta correspondente. Digite `sair` na pergunta para encerrar e salvar.
- Dentro do chat, digite `voz` para falar um comando.

Exemplo:

```
Você: O que é HTML?
QuintaFeira: HTML é a linguagem de marcação usada para estruturar o conteúdo das páginas web.
```

## ⚠️ Limitações

- A pergunta precisa ser digitada **exatamente** como está no `faq.json` (maiúsculas, acentos e pontuação contam). Ainda não há busca por aproximação.
- O reconhecimento de voz usa um serviço online e precisa de internet.

## 🔧 Personalização

- **Atalho "bater o ponto":** o endereço está fixo no `chat.py` (`http://192.168.1.80:4000`, uma rede local). Troque pelo endereço do seu site.
- **Mais respostas:** edite o `faq.json` ou use o modo de treinamento.

## 🛣️ Próximos passos

- [ ] Encontrar respostas parecidas, mesmo com a pergunta escrita de outro jeito
- [ ] Adicionar um `requirements.txt`
- [ ] Mais comandos de voz

## 👨‍💻 Autor

**Luiz Felipe** · [GitHub](https://github.com/Liipez) · [LinkedIn](https://www.linkedin.com/in/luiz-felipe-rodrigues-gusm%C3%A3o-5462b234b)
