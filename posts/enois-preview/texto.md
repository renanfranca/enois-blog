ÉNÓIS // OPEN SOURCE

Development / Open source

# Énóis Preview

Finalmente fiz o que eu mais gosto: criei uma ferramenta para auxiliar no workflow de desenvolvimento!

PREVIEW ENGINE // WORKFLOW

Normalmente, primeiro eu faço pra mim e depois compartilho com os outros, se achar interessante. Essa, em específico, é pra ajudar as pessoas que estão contribuindo com o Énóis no open source.

Review / Frontend

## Qual foi o problema que eu enxerguei?

Quando uma pessoa fazia uma contribuição na parte do frontend, ela tinha que colocar prints e vídeos pra comprovar as alterações. Mas, mesmo assim, isso não era suficiente, porque ela poderia ter alterado outras partes do sistema, e quem estava fazendo o review queria ter uma confirmação visual de que tudo estava funcionando corretamente.

Issue / Prototipação

Outro ponto que observei é que algumas pessoas com habilidade de programação, ao abrirem uma issue, faziam um protótipo e gravavam um vídeo para demonstrá-lo. Aí eu pensei que isso também poderia ser resolvido.

A solução

Então, criei o [Énóis Preview](https://github.com/renanfranca/enois-preview)! E ele já está disponível como open source também.

**O que é que ele faz?** Ele cria uma imagem de um cenário que você montou com as versões que quiser dos projetos do Énóis.

Ou seja, você consegue disponibilizar para quem vai revisar seu pull request exatamente o cenário em que fez a correção. A pessoa vai ter acesso, por meio de um link, ao cenário real, podendo interagir com o sistema e visualizar as alterações que você fez.

Você também pode criar um protótipo na sua máquina e disponibilizá-lo por meio de um link junto à sua issue.

R$ 0

**Isso tudo de graça!** Nenhum custo, apenas utilizando ferramentas que disponibilizam cotas gratuitas e respeitando os limites dessas cotas.

Infraestrutura sob demanda

## O ciclo de vida do ambiente

1. 01 / Inicialização**Até 3 min**

   O ambiente é montado assim que alguém clica no link. Esse processo leva até 3 minutos.
2. 02 / Ambiente pronto**Imediato**

   Depois que o ambiente está montado, quem clicar no link terá acesso imediato enquanto ele estiver ativo.
3. 03 / Inatividade**10 min**

   Após 10 minutos sem ninguém utilizar o link, todo o ambiente é destruído para não gastar a cota gratuita.

Representação ilustrativa do ciclo, não um indicador do estado atual do ambiente.

Manual interativo

## Como utilizar

Agora vou entrar na parte técnica e explicar como usar a ferramenta, o que é bem tranquilo. Para não ficar muito longo, não vou explicar como ela funciona por trás.

00**Instalação**npm / Expandir instruções

Para começar, instale o Énóis Preview usando o npm:

Bash / Install

```
npm install -g enois-preview
```

Por enquanto, não vamos utilizá-lo. Em seguida, você vai criar, no seu ambiente local, um cenário que simule o bug ou a feature que deseja demonstrar.


AI**Preparação do cenário**Repositórios / H2 / Conversa com a IA

**Como é que eu faço isso?**

Eu crio uma pasta chamada `enois` e, dentro dela, faço o clone dos seguintes repositórios:

* [enois-frontend ↗](https://github.com/rede-enois/enois-frontend)
* [enois-backend ↗](https://github.com/rede-enois/enois-backend)
* [enois-design-system ↗](https://github.com/rede-enois/enois-design-system)

Aí eu vou até o meu agente de IA. Atualmente, estou usando o Claude, mas funcionaria com o GPT ou qualquer outro agente que você utilize.

Conversa com o agente

Começo a conversar com ele. Vamos usar um bug como exemplo:

> "Olhe, eu detectei um bug. Ele acontece nessa situação, nesse determinado cenário..."

Você vai conversando até que a IA demonstre que entendeu o bug. Quando isso acontecer, você pede:

> "Agora eu quero que você crie esse cenário que descrevi utilizando o H2 em disco. Não se esqueça de utilizar a branch `qa` atualizada com a `upstream/qa`."

Depois que a IA criar o cenário, você pede:

> "Teste esse cenário para mim e tire prints da tela que comprovem o comportamento."

**Pronto!** Agora você tem um cenário funcionando e evidências de que ele reproduz o comportamento que deseja demonstrar.

É nesse momento que entra o Énóis Preview. São apenas dois passos: um para realizar o setup e outro para publicar o cenário, conforme os comandos a seguir.

01**1. Fazer o setup**Configuração privada / setup

Peça ao agente para preparar um arquivo de configuração privado com os caminhos absolutos dos três repositórios, do banco de dados H2 e do driver H2 correspondente.

Peça também para incluir os IDs e os nomes das contas fictícias que poderão ser utilizadas para acessar a demonstração. Depois, execute o comando de setup, informando o caminho desse arquivo, e siga as instruções do terminal.

Bash / Setup

```
enois-preview setup --config /caminho/absoluto/enois/preview.config.json
```

Documentação / GitHub[Receita de configuração com seu próprio banco de dados: ↗](https://github.com/renanfranca/enois-preview/blob/main/docs/pt-BR/RECIPES.md#8-usar-meus-próprios-dados)


02**2. Publicar o cenário**Publish / Validação / Compartilhamento

Escolha um nome para o cenário. Se houver alterações no código que você queira demonstrar, faça o commit delas antes de publicar, porque o Énóis Preview utiliza o commit atual de cada repositório.

Na primeira publicação com esse nome, ele captura os dados do H2 configurado.

Bash / Publish

```
enois-preview publish reproducao-do-bug
```

Quando o comando retornar `status: "validated"`, abra a `url` retornada e confira o cenário.

Depois, coloque o link no PR ou na issue, junto com os passos para reproduzir o cenário e o resultado esperado. As contas e as senhas da demonstração aparecem na página de entrada do preview.

Documentação / GitHub[Receita para compartilhar o preview: ↗](https://github.com/renanfranca/enois-preview/blob/main/docs/pt-BR/RECIPES.md#9-mostrar-no-pr-que-o-problema-foi-resolvido)

Énóis Preview / Screening room

## Veja em funcionamento.

Por fim, seguem duas demonstrações em vídeo de cenários que criei utilizando essa ferramenta:

Demonstração 01 / CorreçãoPR #1188

### Um pull request que fiz para corrigir um bug:



ÉNÓIS PREVIEW01 / MP4

[Seu navegador não suporta este vídeo.](https://renanfranca.github.io/enois/enois-pr-1188-demonstracao.mp4)

[Vídeo: assistir em outra aba ↗](https://renanfranca.github.io/enois/enois-pr-1188-demonstracao.mp4)REPRODUÇÃO / TELA CHEIA

[PR #1188 ↗](https://github.com/Rede-ENois/enois-frontend/pull/1188) [Issue de origem #1147 ↗](https://github.com/Rede-ENois/enois-frontend/issues/1147) [Link do Énóis Preview ↗](https://enois-preview-launcher.renan-andradefranca.workers.dev/preview/pr-1188-novas-fbf08830eb0e363d)

Primeiro acesso: até 3 minutos para montar o ambiente. Se já estiver ativo, o acesso é imediato.

Demonstração 02 / ReproduçãoISSUE #1230

### Uma issue que abri para demonstrar um comportamento incorreto do sistema:



ÉNÓIS PREVIEW02 / MP4

[Seu navegador não suporta este vídeo.](https://renanfranca.github.io/enois/enois-issue-1230-demonstracao.mp4)

[Vídeo: assistir em outra aba ↗](https://renanfranca.github.io/enois/enois-issue-1230-demonstracao.mp4)REPRODUÇÃO / TELA CHEIA

[Issue #1230 ↗](https://github.com/Rede-ENois/enois-backend/issues/1230) [Link do Énóis Preview ↗](https://enois-preview-launcher.renan-andradefranca.workers.dev/preview/issue-filtro-novas-2e704bbf71b7fc9d)

Primeiro acesso: até 3 minutos para montar o ambiente. Se já estiver ativo, o acesso é imediato.

[PROGRAMO PORQUE GOSTO! // CONTINUE EXPLORANDO**se tiver a fim, leia os outros posts do meu blog.**enois.ia.br/blog/renanfranca ↗**↗**](https://enois.ia.br/blog/renanfranca)
