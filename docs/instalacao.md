# Instalação do Marketing Hub

Escolha o caminho conforme o que você quer fazer: experimentar o prompt, usar o Studio local, instalar a skill em um agente ou importar o pacote de plugin. Os pacotes da versão 2.4.2 estão separados por finalidade abaixo.

## Downloads da versão 2.4.2

Na [release oficial](https://github.com/paulopizzatto-del/marketing-hub/releases/tag/v2.4.2), cada ZIP tem uma finalidade:

- [`marketing-hub-plugin.zip`](https://github.com/paulopizzatto-del/marketing-hub/releases/download/v2.4.2/marketing-hub-plugin.zip): pacote de plugin para o fluxo de importação disponível na plataforma.
- [`marketing-hub-repository.zip`](https://github.com/paulopizzatto-del/marketing-hub/releases/download/v2.4.2/marketing-hub-repository.zip): repositório completo, com o instalador, o Studio e a documentação.
- [`skill.zip`](https://github.com/paulopizzatto-del/marketing-hub/releases/download/v2.4.2/skill.zip): apenas os arquivos de runtime da skill; para instalação guiada, prefira o repositório completo.
- [`SHA256SUMS.txt`](https://github.com/paulopizzatto-del/marketing-hub/releases/download/v2.4.2/SHA256SUMS.txt): verificação opcional de integridade.

## Studio local (arquivo HTML)

O Studio é uma página HTML independente. Ele funciona **localmente, sem cadastro ou instalação de pacotes**. O GitHub exibe arquivos `.html` como código-fonte, e não como uma demonstração executável. Para usá-lo:

1. Abra [`docs/studio.html`](studio.html) no repositório.
2. No GitHub, clique em **Download raw file** (ícone de download) para salvar `studio.html` no computador. Não copie o código exibido no navegador.
3. Abra o arquivo baixado com o navegador (Chrome, Firefox, Edge ou Safari).
4. Preencha o briefing, clique em **Gerar prompt**, copie o resultado e cole no assistente de IA. Se quiser guardar o contexto, use **Baixar briefing .json**.

O arquivo prepara textos e JSON localmente; ele não conecta uma IA nem publica conteúdos. Evite inserir dados confidenciais de clientes em perfis ou exemplos que serão compartilhados. Se o projeto ativar o GitHub Pages, um endereço online poderá ser oferecido **após sua verificação**.

## 1. Sem instalação (qualquer chat com entrada de texto)

1. Abra `prompts/marketinghub-universal.md`.
2. Copie o texto completo e cole como instrução da conversa ou do assistente, se houver campo apropriado.
3. Envie sua marca, público, canal e tema. Pode começar com duas ou três frases.
4. Opcional: forneça uma ficha JSON de marca ou três exemplos aprovados.

**Importante:** o prompt não baixa automaticamente arquivos adicionais. Para respostas mais personalizadas, forneça o briefing e o perfil de marca na conversa. Não há memória permanente garantida.

## 2. Skill nativa (ambientes de agente)

Se baixou `marketing-hub-repository.zip`, extraia o arquivo e abra a pasta `marketing-hub`. Rode os comandos abaixo a partir da raiz do repositório, onde está a pasta `scripts/`. Se clonou o GitHub, entre na pasta que contém `scripts/` antes de continuar.

```bash
python scripts/install.py --platform codex --scope user
```

Troque `codex` por `claude`, `gemini`, `copilot` ou `cursor`. Codex, Gemini, Copilot e Cursor convergem para o caminho interoperável `.agents/skills`; Claude Code usa `.claude/skills`. Para instalar somente no projeto corrente:

```bash
python scripts/install.py --platform gemini --scope project --project .
```

O instalador copia somente os arquivos de runtime e metadados. `--force` prepara uma nova cópia e preserva a instalação anterior em uma pasta de backup. Não pede credenciais nem executa modelo de IA.

### Caminhos usados

| Plataforma/alias | Projeto | Usuário |
|---|---|---|
| Codex / Gemini CLI / GitHub Copilot / Cursor | `.agents/skills/marketinghub` | `~/.agents/skills/marketinghub` |
| Claude Code | `.claude/skills/marketinghub` | `~/.claude/skills/marketinghub` |

Se baixar somente `skill.zip`, extraia e copie a pasta `marketinghub` para o caminho da plataforma: `.agents/skills/marketinghub` (ou `~/.agents/skills/marketinghub` para o usuário) em Codex, Gemini CLI, Copilot e Cursor; ou `.claude/skills/marketinghub` (ou `~/.claude/skills/marketinghub`) no Claude Code.


**Cursor e outros editores:** o instalador usa `.agents/skills` para Cursor local compatível. Cloud Agents e outras superfícies podem ter regras próprias; o prompt universal continua como fallback. Não garantimos autoativação sem teste de ponta a ponta.

## 3. Plugin ChatGPT/Codex

`plugin.json` e `.codex-plugin/plugin.json` estão preparados para o formato de plugin. Rode `python scripts/build_release.py` e use o arquivo `dist/marketing-hub-plugin.zip` no fluxo de importação disponível na plataforma. Um ZIP criado localmente não significa que o plugin foi aprovado ou publicado no diretório.

## 4. Validação

```bash
python scripts/check_repo.py
python -m unittest discover -s tests -v
python scripts/build_release.py
```

Antes de instalar, leia as instruções de skills e não execute scripts de repositórios desconhecidos sem revisão. Perfis de marcas reais devem permanecer em arquivos privados.

## Schema completo (desenvolvimento)

`python -m pip install -r requirements-dev.txt`

`python skills/marketinghub/scripts/validate_brand_profile.py --require-full examples/brand-profile-ficticio.json`

O modo essencial continua funcionando sem essa dependência.
