# Simple Chat Bot with Python

Um chatbot de terminal simples, desenvolvido em Python como projeto de aprendizado. O **Aid** conversa com você, tenta adivinhar sua idade, conta até o número escolhido e termina com uma pergunta sobre programação.

## O que o bot faz

- Apresenta-se e pergunta seu nome.
- Calcula sua idade a partir dos restos da divisão por `3`, `5` e `7`.
- Conta de `0` até o número informado.
- Faz uma pergunta de múltipla escolha sobre funções e métodos.

## Requisitos

- Python 3.10 ou superior.
- Terminal/linha de comando.

O chatbot usa apenas a biblioteca padrão do Python. As dependências de `requirements.txt` são necessárias somente para executar os testes do projeto.

## Como executar

Na pasta raiz do projeto, execute:

```powershell
python ".\Simple Chat Bot with Python\task\bot\bot.py"
```

Responda às perguntas no terminal. Para o quiz, a alternativa correta é `2`.

## Executar os testes

Instale a dependência de testes indicada pelo projeto:

```powershell
python -m pip install -r requirements.txt
```

Depois, execute:

```powershell
python ".\Simple Chat Bot with Python\task\tests.py"
```

## Estrutura do projeto

```text
Simple Chat Bot with Python/
├── README.md
├── requirements.txt
└── Simple Chat Bot with Python/
    └── task/
        ├── bot/
        │   └── bot.py
        ├── test/
        │   └── tests.py
        └── tests.py
```

## Observação

Este projeto é um exercício educacional de interação pelo terminal; ele não se conecta a serviços externos nem armazena as respostas.

O `.gitignore` ajuda a evitar que arquivos locais e credenciais sejam adicionados ao Git, mas **não deixa de rastrear arquivos que já fazem parte do repositório** nem apaga informações do histórico. Antes de compartilhar, confira `git status` e revise os arquivos já versionados; nunca publique senhas ou tokens. Se uma credencial já foi compartilhada, revogue-a e gere outra.