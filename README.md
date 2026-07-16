# 🚀 DIO | RESULMOS GIT  E GITHUB
Repositorio para armazenar resulmos sobre Git e GitHub do curso Versionamento de Código com Git e GitHub da
[Digital Innovation One](https://www.dio.me/)

## 📖Documentação📖
. [Documentação Git](https://git-scm.com/docs/git/pt_BR)

. [Documentação GitHub](https://docs.github.com/pt)

## 📗Resulmo das aulas📗

| Aulas | Resulmos |
|-----|--------|
| Gravação Alterações no Repositorio| [Resumos]() |

## 🤔Comandos para o Git

### 01-Navegação de arquivos

| Comando | O que faz? | Exemplo de Uso |
|---------|------------|----------------|
| pwd | Mostra o caminho e pasta onde você está | pwd |
| ls | Lista os arquivos e pastas do diretório atual | ls ou ls -la (mostra arquivos ocultos) |
| cd | Entra em uma pasta especifica | cd meu-projeto |
| cd.. | Volta para a pasta anterior (um nível acima) | cd.. |
| mkdir | Cria uma pasta nova no diretório atual | mkdir novo-repositorio |
| touch | Cria um novo arquivo no diretório atual | touch novoArquivo.rm |
| clear | limpa toda a tela do termional | clear |

### 02-Configuração e inicialização (Git)

| Comando | O que faz? | Exemplo de Uso |
|---------|------------|----------------|
| git config | Define suas credenciais de autor | git config --global user.name (Seu Nome) |
| git init | Inicializa um repositório Git local na pasta atual | git init |
| git clone | Baixa um novo projeto que já existe na nuvem para sua maquina | git clone [https://github.com/usuario/projeto.git](https://github.com/GuiDores) |

### 03-Fluxo de trabalho diário (Git)
| Comando | O que faz? | Exemplo de Uso |
|---------|------------|----------------|
| git status | Mostra o estado dos arquivos (quais mudaram, o que está salvo) | git status |
| git add | Adiciona arquivos ao estágio de preparação (staging area) | git add . (tudo) ou git add main.py |
| git restore | Desfaz alterações locais ou tira do git add voltando para o ultimo commit | git restore <arquivo> |
| git commit | Grava suas alterações na linha do tempo localmente | git commit -m "feat: cria tela de login" |
| git push | Enviar seus commits locais para o servidor remoto | git push origin main |
| git pull | Baixar as atualizações do servidor remoto e junta no seu código | git pull origin main |

### 04-Ramificações e Histórico (Git)
| Comando | O que faz? | Exemplo de Uso |
|---------|------------|----------------|
| git branch | Lista as branches existentes (ou cria uma nova se passar o nome) | git branch ou git branch nova-feature |
| git switch | Alterna de uma branch para outra | git switch nova-feature |
| git merge | Mescla o histórico da branch especificada na sua branch atual | git merge nova-feature |
| git log | Mostra o histórico de commits feitos no projeto | git log --oneline (resumido em uma linha por commit) |