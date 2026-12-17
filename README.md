# Python Chatbot

Projeto de estudo com três abordagens para criar chatbots em Python, em português.

## Arquivos

| Arquivo | Descrição |
|---|---|
| `01-chat_nltk.py` | Chatbot baseado em regras (regex) usando `nltk.chat.util.Chat`. Responde a saudações, nome, idade, recomendações de formação e tecnologias. Digite `quit` para sair. |
| `02-chatterbot.py` | Chatbot com [ChatterBot](https://github.com/gunthercox/ChatterBot) treinado com `ListTrainer` a partir de uma lista de frases. Só responde quando a confiança é maior que 0.4. Digite `quit` ou `sair` para encerrar. O aprendizado é salvo em `db.sqlite3`. |
| `03-pergunta_resposta.py` | Em construção. Importa `goose3`, `random` e `nltk.tokenize.sent_tokenize` para um futuro bot de perguntas e respostas. O arquivo tem um erro de sintaxe (`from random` sem `import`) e ainda não roda. |
| `db.sqlite3` | Banco de dados criado pelo ChatterBot. |

## Requisitos

- Python 3.8 ou superior
- [nltk](https://www.nltk.org/)
- [chatterbot](https://pypi.org/project/ChatterBot/)
- [spacy](https://spacy.io/) (o script 02 baixa o modelo `en_core_web_sm`)
- [goose3](https://pypi.org/project/goose3/) (script 03)

## Instalação

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install nltk chatterbot spacy goose3
```

## Uso

```powershell
python 01-chat_nltk.py
python 02-chatterbot.py
```

## Próximos passos

- Corrigir e finalizar `03-pergunta_resposta.py`.
- Adicionar um `requirements.txt` com versões fixas.
