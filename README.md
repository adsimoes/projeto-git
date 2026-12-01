# Projeto Git-GitHub

# Aula 02 – Introdução ao GitHub e Repositórios Remotos

Resumo da aula sobre como usar um repositório remoto (GitHub) para colaborar, ter backup e manter o histórico do projeto acessível a outras pessoas.

## 🎯 Objetivos

- Entender as limitações de trabalhar apenas com Git local
- Conhecer as principais plataformas de repositório remoto
- Configurar conta e autenticação SSH no GitHub
- Enviar um projeto local para o GitHub
- Colaborar com Pull Requests, `.gitignore` e `README.md`

## ⚠️ Por que só o Git local não basta?

| Problema | Consequência |
|---|---|
| Colaboração limitada | Compartilhar código por e-mail é lento e sujeito a erros |
| Sem backup | Falha no disco = perda do trabalho |
| Histórico restrito | Outros colaboradores não acompanham o progresso |

## 🌐 Plataformas de repositório remoto

- **GitHub**: mais popular, forte integração com CI/CD e grande comunidade
- **GitLab**: foco em DevOps e CI/CD avançado
- **Bitbucket**: integrado ao ecossistema Atlassian (Jira, Confluence)

**Principais recursos do GitHub:** Pull Requests (revisão de código), Issues (tarefas e bugs) e Actions (automação CI/CD).

## 🔑 Configurando SSH

```bash
ssh-keygen -t rsa              # gera o par de chaves (id_rsa e id_rsa.pub)
cat ~/.ssh/id_rsa.pub          # exibe a chave pública para copiar
ssh -T git@github.com          # testa a conexão
```

1. Gere a chave e aceite o caminho padrão (`~/.ssh/id_rsa`)
2. Copie a chave **pública** (`id_rsa.pub`) e nunca compartilhe a privada
3. No GitHub: **Settings → SSH and GPG keys → New SSH key** e cole a chave
4. Teste a conexão com `ssh -T git@github.com`

## 🚀 Enviando o projeto para o GitHub

```bash
git remote add origin https://github.com/usuario/repo.git
git push -u origin main
```

- `origin`: nome padrão do repositório remoto
- `-u`: associa a branch local à remota, permitindo usar apenas `git push` / `git pull` depois
- Via HTTPS, o GitHub exige um **Personal Access Token** no lugar da senha

## 🔀 Fluxo com Pull Requests

```bash
git checkout -b feature-1
git commit -am "Adiciona nova funcionalidade"
git push -u origin feature-1
# Abrir Pull Request feature-1 → main no GitHub
```

**Boas práticas:** nomes de branch que descrevam a tarefa, processo de revisão com revisores designados e *squash* de commits antes do merge.

**Ciclo completo:** Diretório de trabalho → Staging (`git add`) → Repositório local (`git commit`) → `git push` → Pull Request → Review e merge → `git pull` na `main`.

## 📥 Clonando um repositório

```bash
git clone https://github.com/usuario/repo.git
cd repo
```

## 🙈 .gitignore

Define arquivos e pastas que o Git não deve rastrear (temporários, dados sensíveis, configurações de ambiente).

```gitignore
__pycache__/
*.py[cod]
venv/
.env
*.log
.vscode/
.idea/
```

Se o arquivo já estava sendo rastreado: `git rm --cached nome_do_arquivo`.

**Dica:** crie o `.gitignore` no início do projeto e não ignore arquivos importantes.

## 📝 README.md

É a "porta de entrada" do projeto. Um bom README inclui:

1. Título do projeto
2. Descrição (o que faz e que problema resolve)
3. Instalação
4. Uso (exemplos de código ou comandos)
5. Contribuição
6. Licença
7. Referências e créditos

## 📚 Comandos da aula

| Comando | Função |
|---|---|
| `git remote add origin <url>` | Vincula o repositório local ao remoto |
| `git push -u origin main` | Envia a `main` e define o upstream |
| `git checkout -b <branch>` | Cria e muda para uma nova branch |
| `git clone <url>` | Copia um repositório remoto |
| `git pull` | Traz atualizações do remoto |
| `git rm --cached <arquivo>` | Para de rastrear um arquivo |
