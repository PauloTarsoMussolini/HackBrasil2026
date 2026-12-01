# ParSoM Smart Fields — Scrum com IA no Azure DevOps

**Português** · [English](README.en.md)

**Desenvolvimento com IA, sob gestão e controle.** Uma extensão do Azure
DevOps que transforma o Epic e a Feature em formulários inteligentes e, com
um clique, prepara o repositório para que uma IA de programação (Claude
Code, OpenAI Codex, Devin ou outra) trabalhe **dentro do Scrum que a equipe
já usa**: lendo decisões estruturadas, registrando cada passo no quadro e
parando quando precisa de uma pessoa.

> **Mais detalhes em https://parsomproject.com.br** (português, inglês e
> espanhol): o papel de cada pessoa do time, as páginas que a equipe
> preenche, a ajuda de cada campo, os arquivos de IA, o quadro e as
> garantias de controle e auditoria, com as telas reais do produto.
>
> - **Manual de instalação, passo a passo:** https://parsomproject.com.br/manual/
> - **Manual em PDF:** https://parsomproject.com.br/manual/Manual-ParSoM-Smart-Fields.pdf
> - **Simulador do Epic (vídeo de 44 s):** https://parsomproject.com.br/#simulador

> **Importante: a extensão é privada.** Ela não aparece para qualquer
> organização na loja da Microsoft. Antes de instalar, a ParSoM precisa
> **compartilhar a extensão com a sua organização** e incluí-la na lista de
> licenças. Peça por e-mail a **contato@parsomsolucoes.com.br**, informando o
> nome da organização (o que aparece em `dev.azure.com/<nome>`). Sem esse
> compartilhamento a extensão não pode ser instalada, e sem a licença o
> catálogo, os arquivos de IA e as regras da IA não são entregues. Veja
> [3.2](#32-antes-de-tudo-pedir-o-compartilhamento).

![Um Epic com as páginas ParSoM](images/marketplace/epic-form.jpg)

---

## Sumário

1. [O problema](#1-o-problema)
2. [A solução](#2-a-solução)
3. [Instalar e usar, passo a passo](#3-instalar-e-usar-passo-a-passo)
   - [3.1 O processo inteiro, numa imagem](#31-o-processo-inteiro-numa-imagem)
   - [3.2 Antes de tudo: pedir o compartilhamento](#32-antes-de-tudo-pedir-o-compartilhamento)
   - [3.3 Instalar na organização (administrador, uma vez)](#33-instalar-na-organização-administrador-uma-vez)
   - [3.4 Usar a extensão no dia a dia (equipe)](#34-usar-a-extensão-no-dia-a-dia-equipe)
   - [3.5 Preparar o computador para a IA (cada desenvolvedor, uma vez)](#35-preparar-o-computador-para-a-ia-cada-desenvolvedor-uma-vez)
   - [3.6 Trabalhar com a IA](#36-trabalhar-com-a-ia)
   - [3.7 Problemas comuns](#37-problemas-comuns)
4. [Exemplos](#4-exemplos)
5. [Como executar o projeto](#5-como-executar-o-projeto)
6. [Estrutura do repositório](#6-estrutura-do-repositório)
7. [Tecnologias](#7-tecnologias)
8. [Segurança e privacidade](#8-segurança-e-privacidade)
9. [Limitações conhecidas](#9-limitações-conhecidas)
10. [Licença e créditos](#10-licença-e-créditos)

---

## 1. O problema

As IAs de programação já escrevem código bem. O que falha é **o que vem
antes e em volta do código**:

- **A IA recebe interpretações, não decisões.** Um Epic típico chega assim:

  > "Sistema web de cadastro de clientes, talvez com IA para busca. Usar a
  > stack de sempre. Segurança padrão. PRs para a branch de desenvolvimento."

  Qual stack? Qual branch? Que "segurança padrão"? Cada sessão de IA
  preenche essas lacunas de um jeito, e cada desenvolvedor corrige de outro.

- **A IA trabalha fora do processo.** Ela cria código numa conversa
  privada; o gestor não sabe o que foi feito, por qual modelo, com quanto
  custo, nem quem aprovou. O quadro do Scrum deixa de contar a verdade.

- **Não há controle nem auditoria.** Itens são "concluídos" sem testes,
  sem revisão de código, sem registro de defeitos. Não dá para medir tempo
  e tokens por fase, nem para melhorar o processo.

- **O Azure DevOps não ajuda a preencher bem.** Não há campo de múltipla
  escolha, não há listas que dependem de outras, não há regras do tipo
  "se a solução é só API, os campos de tela não se aplicam". Quem preenche
  precisa decorar o que cada campo significa.

## 2. A solução

O ParSoM Smart Fields ataca o problema em três camadas, todas dentro do
Azure DevOps que a empresa já tem.

### 2.1 Campos inteligentes no Epic e na Feature

- **Catálogo pronto**: 84 campos no Epic (em 4 páginas: visão e
  governança; aplicação, integração e IA; dados, plataforma e FinOps;
  segurança, qualidade e operação) e 40 na Feature (escopo e experiência;
  construção e entrega), ligados por **249 regras**.
- **Listas em cascata**: um campo oferece só os valores que combinam com
  outro (escolheu "Web SPA"? o framework oferece React, Angular, Vue,
  Svelte).
- **Múltipla escolha**: caixas de seleção desenhadas pela extensão, que o
  Azure DevOps não tem.
- **Regras de aplicabilidade**: tornam campos obrigatórios, escondem grupos
  inteiros ou recomendam valores, conforme as respostas.
- **Ajuda em cada campo**: o "?" explica o que o campo significa e, gerado
  das próprias regras, o que cada resposta provoca no resto do formulário.
- **Instalação em um passo**: a tela de configuração baixa o catálogo do
  servidor da ParSoM (**Load ParSoM catalog**; o cliente não precisa de
  nenhum arquivo), mostra exatamente o que vai criar e cria campos, páginas,
  grupos e regras no processo herdado da organização.

### 2.2 Um clique: o repositório aprende como a equipe trabalha

No Epic, **"…" → Create AI files in the repository** grava no repositório
do projeto um conjunto de arquivos que conduzem a IA pelo processo. Há
quatro conjuntos: **Anthropic Claude**, **OpenAI Codex**, **Devin** e
**Outras IAs** (genérico).

- Uma **prévia** lista cada arquivo antes de gravar.
- **Nenhum arquivo existente é substituído.**
- Repositório vazio: os arquivos viram o primeiro commit. Com conteúdo:
  branch nova e pull request, ligados ao Epic.

![Escolha do conjunto de arquivos de IA](images/marketplace/ai-files.jpg)

### 2.3 O servidor de regras ParSoM

As regras detalhadas de cada etapa (entrevista, fatiamento, implementação
com testes primeiro, revisão de código, defeitos, fechamento) **não ficam
no repositório do cliente**. Elas são servidas à IA, um documento por vez,
por um servidor **MCP** (Model Context Protocol), só para pessoas
confirmadas de organizações licenciadas. O repositório recebe um conjunto
enxuto: a entrada da IA, a configuração do projeto, os ganchos (hooks) e os
scripts que medem, travam e registram.

### 2.4 O resultado: o quadro conta o que a IA está fazendo

| Estado | Quem age | O que acontece |
|---|---|---|
| **Approved** | Arquitetura e Product Owner | Liberam Epic, Feature e cada item. A IA nunca aprova os próprios itens. |
| **Committed** | Desenvolvedores + IA (`implement`) | A IA implementa com testes primeiro, numa branch própria. |
| **Paused** | Desenvolvedores | A IA parou esperando uma resposta; volta sozinha quando ela chega. |
| **Blocked** | Desenvolvedores | O item depende de outro que ainda não terminou. |
| **Done** | QA | Testes passando, revisão de código numa tarefa própria, defeitos como Bugs ligados. |
| **Closed** | Arquitetura e Product Owner | Fechar é sempre decisão de uma pessoa. |

Cada etapa grava no próprio item **o que foi feito, quando, com qual
modelo, com qual esforço e quantos tokens**. Ao fim, a Feature soma tempo e
tokens de cada fase.

### 2.5 Veja funcionando: o simulador do Epic

É possível **simular** o preenchimento de um Epic sem instalar nada. O
simulador mostra uma parte do formulário com as regras reais do catálogo e,
a cada escolha, diz qual regra agiu e por quê: o Frontend que se desliga
quando a solução é só API, combinações que bloqueiam o salvamento, campos
que passam a ser obrigatórios quando se marca RAG.

[![O simulador do Epic: o painel à direita explica cada regra que agiu](images/simulador-capa.jpg)](https://parsomproject.com.br/#simulador)

- **Vídeo, para qualquer pessoa:** na seção "Veja as regras agindo" do
  site, https://parsomproject.com.br/#simulador (ou o arquivo direto, https://parsomproject.com.br/img/simulador.mp4).
- **Simulador interativo:** https://claude.ai/artifact/27WJ1B2r2BmiDmyuJTcVxn. É uma amostra com 11 campos e 18 das 215
  regras do catálogo, de acesso restrito: a ParSoM libera para avaliação.
  Peça em **contato@parsomsolucoes.com.br**.

## 3. Instalar e usar, passo a passo

Esta seção é o roteiro de quem vai usar o produto. O manual, com uma
imagem de cada tela, está em **https://parsomproject.com.br/manual/**
(português, inglês e espanhol); os números entre parênteses, como
*(manual, passo 3)*, levam à parte correspondente dele.

### 3.1 O processo inteiro, numa imagem

![O processo inteiro: do pedido de compartilhamento ao trabalho com a IA](images/processo-parsom.png)

São quatro papéis, um em cada coluna:

| Quem | O que faz | Quando |
|---|---|---|
| **ParSoM** | Compartilha a extensão, libera a licença e mantém o servidor que entrega o catálogo, os arquivos de IA e as regras de cada etapa | Uma vez por organização; o servidor atende sempre |
| **Administrador da organização** | Instala a extensão, prepara o processo e carrega os catálogos | Uma vez por organização |
| **Equipe** (Product Owner, Arquitetura, usuários-chave) | Preenche o Epic e a Feature, aprova o que a IA vai fazer, responde perguntas e fecha | A cada Epic e Feature |
| **Desenvolvedor + IA** | O desenvolvedor prepara o computador e abre a sessão; a IA prepara, fatia e implementa, registrando tudo no quadro | A cada Feature |

As decisões são sempre de uma pessoa: a IA **nunca aprova nem fecha**
os próprios itens. Ela só começa uma etapa quando você manda.

### 3.2 Antes de tudo: pedir o compartilhamento

A extensão **ParSoM Smart Fields** é publicada na loja da Microsoft como
**privada**: só as organizações com quem a ParSoM a compartilhou conseguem
vê-la e instalá-la. Além disso, a cada uso ela confere no servidor da
ParSoM se a organização tem licença.

1. Descubra o nome da sua organização: é o que aparece no endereço
   `https://dev.azure.com/<nome>` (ou `https://<nome>.visualstudio.com`).
2. Envie esse nome para **contato@parsomsolucoes.com.br**, pedindo o
   compartilhamento da extensão.
3. A ParSoM **compartilha a extensão** com a organização e a **inclui na
   lista de licenças**, e avisa você por e-mail.
4. Só então siga para a instalação (3.3).

| Sem o compartilhamento | Sem a licença |
|---|---|
| A extensão não aparece em *Organization settings → Extensions → Shared*, e a página da loja não deixa instalar. | A extensão instala, mas **Load ParSoM catalog**, **Create AI files in the repository** e as regras da IA são recusados. |

### 3.3 Instalar na organização (administrador, uma vez)

Quem faz estes passos precisa ser **administrador da organização** no
Azure DevOps (nuvem; o servidor local não é suportado).

1. **Instalar a extensão** *(manual, passo 2)*. Depois do aviso da
   ParSoM, entre em *Organization settings → Extensions → aba Shared*
   (ou na página da loja,
   `marketplace.visualstudio.com/items?itemName=ParsomProject.azure-devops-fields`),
   clique em **Get it free**, escolha a sua organização e confirme. O aviso
   *High privilege* é esperado: a extensão precisa gravar os arquivos de IA
   no repositório.
2. **Criar o processo** *(manual, passo 1)*. Em *Organization settings →
   Process*, nos três pontos de **Scrum**, escolha *Create inherited
   process* e dê o nome **Scrum ParSoM**.
3. **Incluir os estados do fluxo** *(manual, 3.1)*. Em *Organization
   settings → ParSoM Smart Fields* (no fim do menu), escolha o processo
   *Scrum ParSoM*, aba *Import / Export*, e clique em **Add ParSoM states**.
   São seis estados que o Scrum não tem: Epic **Approved** e **Closed**,
   Feature **Approved** e **Closed**, Product Backlog Item **Paused** e
   **Blocked**. Os passos seguintes esperam por eles.
4. **Carregar o catálogo do Epic** *(manual, 3.2)*. Na mesma tela, tipo
   **Epic**: **Load ParSoM catalog** (o catálogo vem do servidor da ParSoM;
   não é preciso arquivo nenhum), confira a prévia, clique em **Create
   fields and load rules**, espere uns dois minutos e clique em **Save
   configuration**. Sem esse último clique as regras não ficam gravadas.
5. **Carregar o catálogo da Feature** *(manual, 3.3)*. Troque o tipo para
   **Feature** e repita: *Load ParSoM catalog → Create fields and load rules
   → Save configuration*.
6. **Criar o projeto** *(manual, passo 4)*. *New project*, em *Advanced*
   escolha **Git** e o processo **Scrum ParSoM**.

### 3.4 Usar a extensão no dia a dia (equipe)

1. **Preencher o Epic**. Em *Boards → Work items → New Work Item → Epic*,
   salve com um título: aparecem as quatro páginas da ParSoM. Cada campo tem
   um **?** que explica o que preencher e o que cada resposta provoca. As
   listas se ajustam umas às outras, e campos obrigatórios vazios ficam em
   vermelho e impedem o salvamento. Quando o Epic estiver pronto, mude o
   estado para **Approved**.
2. **Criar os arquivos de IA** *(manual, passo 5)*, uma vez por
   repositório. No Epic salvo, **"…" → Create AI files in the repository**,
   escolha o conjunto da ferramenta que a equipe usa e confira a prévia
   antes de clicar em *Create*:

   | Conjunto | Para quem usa |
   |---|---|
   | **Anthropic Claude** | Claude Code (`CLAUDE.md`, habilidades, ganchos e scripts) |
   | **OpenAI Codex** | Codex (`AGENTS.md`, habilidades em `.agents/`, ganchos e scripts) |
   | **Devin** | Devin para a linha de comando (`AGENTS.md`, `.devin/`, scripts) |
   | **Outras IAs** | Qualquer ferramenta que fale MCP, ou uma pessoa (`ORIENTACAO.md`) |

   Nenhum arquivo existente é substituído. Repositório vazio: os arquivos
   viram o primeiro commit. Com conteúdo: vão numa branch
   `parsom/ia-<número do Epic>` com um pull request ligado ao Epic, que
   alguém do time aprova.
3. **Preencher a Feature**. Crie a Feature como **filha do Epic**,
   preencha as duas páginas dela e, quando estiver pronta para a IA, mude
   para **Approved**. É isso que libera a Feature para a IA.
4. **Acompanhar pelo quadro**. A partir daí, a equipe aprova os itens que
   a IA criar, responde quando um item fica em **Paused** e fecha a Feature
   e o Epic (**Closed**) quando tudo estiver **Done** (veja 3.6).

### 3.5 Preparar o computador para a IA (cada desenvolvedor, uma vez)

Cada pessoa que vai trabalhar com a IA faz isto no próprio computador. Não
precisa ser administrador. A IA entra no Azure DevOps **em nome da pessoa**
e nunca consegue fazer mais do que ela pode.

1. **Instalar os programas** *(manual, 6.3 e 7.1)*: Git, Python
   (o comando `python` precisa funcionar no terminal), Node.js, a linha de
   comando do Azure e a ferramenta de IA escolhida, já com o login feito
   (Claude Code, Codex ou Devin).

   ```powershell
   winget install -e --id Microsoft.AzureCLI
   az extension add --name azure-devops
   ```

2. **Criar o token pessoal** *(manual, 6.2)*. No Azure DevOps, *User
   settings → Personal access tokens → New Token*: escolha **só a sua
   organização**, validade de 90 dias e, em *Custom defined*, marque apenas:

   | Permissão | Para quê |
   |---|---|
   | Work Items → **Read, write, & manage** | Ler Epic e Feature, criar e mover itens, comentar |
   | Code → **Read & write** | Ler o código e enviar as branches de trabalho |
   | Project and Team → **Read** | Encontrar o projeto |

   Copie o token na hora (ele só aparece uma vez) e guarde num cofre de
   senhas. Nunca o cole no chat da IA nem num arquivo do repositório.

3. **Entregar o token à linha de comando do Azure** *(manual, 6.4)*:

   ```powershell
   az devops login --organization https://<sua-organização>.visualstudio.com
   # cole o token quando pedir; para conferir:
   az devops project list --organization https://<sua-organização>.visualstudio.com --output table
   ```

4. **Entregar o token às ferramentas da IA e ao servidor de regras**
   *(manual, 6.5)*, pela variável `PERSONAL_ACCESS_TOKEN`. Só para a janela
   aberta (mais seguro):

   ```powershell
   $env:PERSONAL_ACCESS_TOKEN = Read-Host "Cole o token" -MaskInput
   ```

   Ou de forma permanente, nas variáveis de ambiente da sua conta do
   Windows.

5. **Baixar o repositório** *(manual, 7.3)*:

   ```powershell
   git clone https://dev.azure.com/<organização>/<projeto>/_git/<repositório>
   cd <repositório>
   ```

### 3.6 Trabalhar com a IA

**Abrir a sessão**, sempre de dentro da pasta do repositório *(manual,
7.4)*:

| Ferramenta | Comando | Para implementar itens (modelo mais forte) |
|---|---|---|
| Claude Code | `.\scripts\iniciar-sessao.ps1` | `.\scripts\iniciar-sessao.ps1 -Modelo opus` |
| OpenAI Codex | `.\scripts\iniciar-sessao.ps1` | `.\scripts\iniciar-sessao.ps1 -Modelo sol -Esforco high` |
| Devin | `.\scripts\iniciar-sessao.ps1` | `.\scripts\iniciar-sessao.ps1 -Modelo swe-2-high` |
| Outras IAs | ligue a ferramenta ao servidor MCP descrito em `ORIENTACAO.md` | — |

`-Continuar` retoma a última conversa. No Git Bash, use
`scripts/iniciar-sessao.sh`. Se o Windows bloquear scripts:
`powershell -ExecutionPolicy Bypass -File .\scripts\iniciar-sessao.ps1`.

**O que acontece ao abrir** *(manual, 7.5)*: a IA mostra um resumo com o
ambiente da máquina, a ligação com o Azure DevOps, o repositório, o servidor
de regras e o trabalho no quadro. Se faltar algo, a linha aparece como
**FALHA** ou **ATENÇÃO**, com o comando que resolve. Depois a IA pergunta
qual Epic (entre os *Approved*) e qual Feature usar, e termina com
"Aguardo seu próximo passo": ela não começa nada sozinha.

**O ciclo de trabalho, uma Feature por vez** *(manual, 7.6)*. O quadro
*O que fazer agora*, no resumo, diz sempre o próximo comando:

| Etapa | Claude Code / Devin | OpenAI Codex | O que a IA faz | O que a pessoa faz |
|---|---|---|---|---|
| Preparar o projeto | `/project-bootstrap <Feature>` | `$project-bootstrap <Feature>` | Gera os documentos de contexto a partir do Epic e da Feature | Confere |
| Entrevista (se a Feature pedir) | indicado no resumo | indicado no resumo | Pergunta o que ficou em aberto | Responde |
| Fatiar | `/to-tickets <Feature>` | `$mattpocock-skills:to-tickets <Feature>` | Divide a Feature em itens de backlog no quadro | Aprova cada item (**New → Approved**) |
| Implementar | `/implement <item>` | `$mattpocock-skills:implement <item>` | Testes primeiro, branch própria, revisão de código, Bugs ligados; item em **Done** | Revisa e aprova o pull request |
| Fechar | — | — | Registra que a Feature aguarda fechamento | Fecha a Feature e o Epic (**Closed**) |

Quando a IA precisa de uma decisão, o item vai para **Paused** e ela
pergunta; com a resposta, volta para *Committed*. Cada etapa deixa um
comentário no item com o que foi feito, quando, com qual modelo, esforço e
tokens (exemplo em [4.4](#44-o-que-fica-registrado-no-item)).

### 3.7 Problemas comuns

| O que aparece | O que fazer |
|---|---|
| A extensão não aparece em *Extensions → Shared* | O compartilhamento ainda não foi feito, ou foi feito para outro nome de organização. Escreva para contato@parsomsolucoes.com.br. |
| *Load ParSoM catalog* desativado | Faltam os estados: clique em **Add ParSoM states** (3.3, passo 3). |
| Um campo mostra *No options* | O catálogo não foi salvo para o processo do projeto: refaça *Load ParSoM catalog → Load rules → Save configuration* no processo certo e recarregue a página (F5). |
| *Create AI files* recusa e lista estados | O processo do projeto não tem os estados ParSoM: **Add ParSoM states**. |
| No resumo: regras **NAO RECEBIDAS** | Confira a variável `PERSONAL_ACCESS_TOKEN` e se a organização está licenciada. Sem as regras a IA para e avisa. |
| *Failed to authenticate* ou "PAT expirado ou inválido" | Gere outro token, rode de novo o `az devops login` e atualize a variável. |
| A IA não oferece o Epic ou a Feature | Eles precisam estar em **Approved** (a Feature, filha do Epic). |

## 4. Exemplos

### 4.1 O mesmo Epic, escrito de duas maneiras

| Texto livre | Com ParSoM Smart Fields |
|---|---|
| "Sistema web de cadastro de clientes, talvez com IA para busca. Usar a stack de sempre. Segurança padrão. PRs para a branch de desenvolvimento." | **Tipo de Solução**: 01.01.04 - Aplicação Web · **Plataforma de Frontend**: 04.01.09 - Web SPA · **Framework**: 04.02.17 - React · **Branch Alvo dos Pull Requests**: `develop` · **Uso de IA**: RAG (o que torna obrigatórios os campos de base de conhecimento) · … |

A IA lê respostas, e não interpretações.

### 4.2 Uma regra do catálogo

Regra de aplicabilidade (arquivo
`Catalogos/Epic_2.17.0/03-parsom-applicability-rules.json`): uma solução que
é só API não tem tela, então o grupo de Frontend some e os campos de
backend passam a ser obrigatórios.

```json
{
  "ruleId": "APP-001",
  "name": "API ou Backend sem Frontend",
  "mode": "hard",
  "when": { "all": [
    { "field": "Custom.SolutionType", "operator": "equals",
      "value": "01.01.01 - API / Backend" }
  ]},
  "actions": [
    { "type": "disableGroup", "group": "G04" },
    { "type": "clearGroup",   "group": "G04" },
    { "type": "requireField", "field": "Custom.BackendPlatform" },
    { "type": "requireField", "field": "Custom.ApiStyle" }
  ],
  "reason": "Uma solução definida como API/Backend não necessita dos campos de Frontend."
}
```

Regra em cascata (`02-parsom-cascading-rules.json`): a plataforma escolhida
limita os frameworks oferecidos.

```json
{
  "ruleId": "CAS-001",
  "parentField": "Custom.FrontendPlatform",
  "childField": "Custom.FrontendFramework",
  "mappings": {
    "04.01.09 - Web SPA": ["04.02.17 - React", "04.02.03 - Angular", "04.02.23 - Vue", "04.02.20 - Svelte"],
    "04.01.08 - Web .NET": ["04.02.08 - Blazor WebAssembly", "04.02.16 - Razor Pages", "04.02.05 - ASP.NET Core MVC"]
  }
}
```

### 4.3 Uma sessão de trabalho com a IA

Depois que o botão gravou os arquivos e a pessoa clonou o repositório:

```powershell
# Claude Code: abre a sessão com o modelo e o esforço certos para a etapa
.\scripts\iniciar-sessao.ps1 -Modelo sonnet -Esforco high

# OpenAI Codex
.\scripts\iniciar-sessao.ps1 -Modelo sol -Esforco high
```

Ao abrir, um gancho (hook) roda `scripts/session-start.py` e mostra o
briefing: conexão com o Azure DevOps, branch alvo, Feature e PBIs, se o
servidor de regras respondeu, e um quadro "Modelo ideal por etapa do
fluxo". Daí em diante, o analista chama as etapas:

| Etapa | Claude Code | OpenAI Codex |
|---|---|---|
| Preparar o projeto | `/project-bootstrap 655` | `$project-bootstrap 655` |
| Entrevista prévia | `/grill-with-docs 655` | `$mattpocock-skills:grill-with-docs 655` |
| Fatiar a Feature em PBIs | `/to-tickets 655` | `$mattpocock-skills:to-tickets 655` |
| Implementar uma PBI | `/implement 660` | `$mattpocock-skills:implement 660` |

### 4.4 O que fica registrado no item

Cada etapa escreve um comentário padronizado na discussão do work item,
por exemplo, ao começar uma implementação:

```
[ IA ] <DD/MM/AAAA> - <HH:MM>
Start Implement
Modelo: <nome> (<model id>)          ex.: GPT-6.2 Sol (gpt-6.2-sol)
Effort: <valor>/100
Ponytail: full
Modelo divergente: ...               só quando a sessão foge do recomendado
Sessao: <session-id>
```

E, ao fim da Feature, o resumo de tempo e tokens por fase (fatiamento,
implementação, pausas, revisão de código) vai para a própria Feature.

## 5. Como executar o projeto

O projeto tem três partes que rodam separadas: **a extensão** (TypeScript,
roda dentro do Azure DevOps), **o servidor de regras** (ASP.NET Core +
SQL Server) e **os scripts dos conjuntos de IA** (Python, rodam na máquina
de quem programa).

### 5.1 Pré-requisitos

| Para | Precisa de |
|---|---|
| Extensão | Node.js 18 ou mais novo (testado no 24) e npm |
| Servidor de regras | .NET 10 SDK e SQL Server (testado no 2025) |
| Scripts dos conjuntos | Python 3.11 ou mais novo, Git, Azure CLI (`az`) com a extensão `azure-devops` |
| Usar de verdade | Uma organização Azure DevOps Services (nuvem) com um processo herdado de Scrum |

### 5.2 A extensão: testes, compilação e pacote

```bash
npm ci                 # instala as dependências
npm test               # roda os testes (Vitest)
npm run lint           # ESLint
npm run build:release  # compila com webpack para dist/
npx --yes tfx-cli extension create --manifest-globs Azure-DevOps-Fields.json
                       # gera ParSoMProject.azure-devops-fields-<versão>.vsix
```

Para desenvolver com recarga automática:

```bash
npm run start          # servidor de desenvolvimento em https://localhost:44300
npm run build-dev      # compilação de desenvolvimento
```

> Cada pacote publicado precisa de um número de versão novo em
> `Azure-DevOps-Fields.json` e `package.json`: o Azure DevOps guarda em
> cache os arquivos de uma versão já publicada.

### 5.3 Instalar numa organização

O roteiro de instalação e uso está na seção
[3. Instalar e usar, passo a passo](#3-instalar-e-usar-passo-a-passo),
começando pelo pedido de compartilhamento da extensão (3.2). Para publicar
a sua própria cópia, troque o `publisher` em `Azure-DevOps-Fields.json` e
envie o `.vsix` em https://marketplace.visualstudio.com/manage como extensão
privada. No servidor, os catálogos ficam em
`App_Data/parsom-ia-templates/catalogo-epic/` e `catalogo-feature/`, um
arquivo em cada pasta, copiados de `Catalogos/Epic_2.17.0/catalogo-epic.json`
e `Catalogos/Feature_1.2.0/catalogo-feature.json`. A imagem do processo
(3.1) é gerada por `python tools/processo-diagrama.py --png`.

O passo a passo completo, com cada tela, está no manual, em
**https://parsomproject.com.br/manual/** (português, inglês e espanhol).
Em PDF:
[`Manual-ParSoM-Smart-Fields.pdf`](https://parsomproject.com.br/manual/Manual-ParSoM-Smart-Fields.pdf)
(português). Depois de mudar o manual, `npm run manual:pdf` gera o PDF de
novo (Edge ou Chrome, com internet para as fontes) e grava nos dois lugares.

### 5.4 O servidor de regras, localmente

```bash
# 1. Banco
sqlcmd -S "localhost\MSSQLSERVER2025" -E -C -Q "IF DB_ID('ParsomRegras') IS NULL CREATE DATABASE ParsomRegras"
sqlcmd -S "localhost\MSSQLSERVER2025" -E -C -d ParsomRegras -i servidor-mcp/sql/01-esquema.sql
sqlcmd -S "localhost\MSSQLSERVER2025" -E -C -d ParsomRegras -x -f 65001 -i servidor-mcp/sql/02-carga-claude-code.sql

# 2. Serviço, com a conferência de licença desligada (só no ambiente Development)
cd servidor-mcp/ParsomMcp
ASPNETCORE_ENVIRONMENT=Development Parsom__DesligarConferencia=true \
ASPNETCORE_URLS=http://localhost:5181 dotnet run --no-launch-profile
```

Para conferir:

```bash
curl http://localhost:5181/situacao          # {"ok":true,"conjunto":"claude-code","versao":"..."}
curl http://localhost:5181/regras-iniciais   # o documento "inicio" em texto
```

O endereço MCP é `http://localhost:5181/mcp`, com as ferramentas
`parsom_indice` e `parsom_documento(nome)`. Detalhes, instalação na
hospedagem e como mudar uma regra: `servidor-mcp/README.md`.

### 5.5 Os scripts dos conjuntos, sem Azure DevOps

Alguns scripts têm autoteste e rodam sem conexão:

```bash
cd servidor-mcp/conjunto/codex
python scripts/exige-quadro-etapas.py --autoteste   # imprime "ok"
python scripts/atividade.py --autoteste
python scripts/session-start.py --etapas --sem-azure # quadro de modelos por etapa
```

## 6. Estrutura do repositório

| Pasta | O que tem |
|---|---|
| `src/observer/` | Observa o formulário do work item: cascatas, regras de aplicabilidade, mensagens de salvamento |
| `src/multiselect/` | O controle de múltipla escolha |
| `src/fieldhelp/` | A janela de ajuda do "?" de cada campo |
| `src/confighub/` | A tela de configuração: importação de catálogos, editor de regras, histórico, exportação |
| `src/iarepo/` | "Create AI files in the repository" e "Copy AI guidance data" |
| `src/common/` | A lógica pura (regras, cascatas, aplicabilidade, licença) e os testes |
| `Catalogos/` | Os catálogos do Epic (2.17.0) e da Feature (1.2.0): `catalogo-epic.json` e `catalogo-feature.json`, os arquivos copiados para o servidor |
| `servidor-mcp/ParsomMcp/` | O servidor de regras (ASP.NET Core, MCP) |
| `servidor-mcp/conteudo/<conjunto>/` | A fonte das regras servidas, um `.md` por documento |
| `servidor-mcp/conjunto/<conjunto>/` | O conjunto enxuto que o botão grava no repositório |
| `servidor-mcp/sql/` | Esquema do banco e as cargas geradas das regras |
| `licensing/` | Páginas do site da ParSoM: lista de licenças e entrega dos conjuntos de IA e dos catálogos |
| `marketplace/` | Textos da Marketplace: descrição, privacidade, licença |
| `Manual/`, `site/` | Manual em PDF e o site com o manual em três idiomas |
| `Azure-DevOps-Fields.json` | O manifesto da extensão |

## 7. Tecnologias

- **Extensão**: TypeScript, React 16, `azure-devops-extension-sdk`,
  `azure-devops-ui`, webpack, Vitest.
- **Servidor de regras**: .NET 10, ASP.NET Core,
  `ModelContextProtocol.AspNetCore`, SQL Server 2025.
- **Conjuntos de IA**: Python (ganchos de início e fim de sessão, medição de
  tokens, travas de estado), PowerShell e Bash para abrir a sessão.
- **IAs suportadas**: Claude Code (Anthropic), OpenAI Codex, Devin e
  qualquer ferramenta que fale MCP.
- **Habilidades de fluxo**: [mattpocock/skills](https://github.com/mattpocock/skills)
  (MIT), instaladas como plugin em cada ferramenta.

## 8. Segurança e privacidade

- **A IA só faz o que a pessoa que a usa pode fazer**: ela entra com o
  token pessoal da própria pessoa, com acesso ao quadro, ao código e à
  leitura do projeto.
- **Os dados ficam na organização do cliente**: regras, configuração e
  histórico ficam no Azure DevOps do cliente. Conteúdo dos itens, código e
  identidades nunca vão para a ParSoM.
- **Servidor de regras**: confere em cada chamada que a organização está
  licenciada e que o token pertence a uma pessoa daquela organização; o
  token nunca é guardado (só uma impressão SHA-256 em memória, por 10
  minutos). Cada leitura fica registrada com o id da pessoa no Azure DevOps.
- **Travas**: ganchos recusam o comando quando a IA tenta mover uma PBI
  para Done sem a tarefa de revisão de código concluída, sem o resumo da
  implementação ou com defeito em aberto; recusam correção sem Bug
  registrado e comentário com a hora errada; e cobram o quadro de fim de
  etapa.

Detalhes: `marketplace/privacy.md`.

## 9. Limitações conhecidas

- Só **Azure DevOps Services** (nuvem); o servidor local (on-premises) não
  tem a API necessária.
- As telas da extensão estão em inglês; o catálogo e os arquivos de IA, em
  português.
- As regras comparam campos do mesmo item: as regras da Feature não leem o
  Epic pai.
- Campos de texto longo são editados como texto simples.
- Os conjuntos de IA esperam um processo herdado de Scrum com os estados
  extras descritos em 3.3.

## 10. Licença e créditos

O código da extensão nasceu de um fork da extensão
[Cascading Picklists](https://github.com/microsoft/azure-devops-extension-cascading-picklist)
da Microsoft (licença MIT); veja `LICENSE`. Os catálogos, as
regras do servidor e os conjuntos de IA são da ParSoM; os termos de uso da
extensão estão em `marketplace/license.md`.

**Mais detalhes**: https://parsomproject.com.br ·
**Contato**: contato@parsomsolucoes.com.br
