# Privacidade

O Axol5519 funciona no seu computador. Não tem conta, anúncio, estatística de uso nem servidor próprio: quem fez o app não recebe nada do que você guarda.

Alguns recursos falam com a internet. Esta página diz quais, quando e o que vai em cada um.

## O que sai do computador

| Quando | Para quem | O que vai |
| --- | --- | --- |
| Você guarda ou cola um link | O site do link | Um pedido da página e da imagem dela, para montar a prévia. Se a prévia falhar, o app tenta de novo mais tarde |
| Você arrasta uma imagem do navegador | O site da imagem | Um pedido da imagem |
| Você conecta uma IA e pede uma sugestão, ou liga **Sugerir ao guardar** | Anthropic, OpenAI ou OpenRouter, o que você escolher | A imagem reduzida (até 1024 px) ou o começo do texto, o tipo, o título, o endereço, a descrição da página e os nomes das suas pastas e etiquetas |
| Você conecta o Raindrop | Raindrop | Os links, imagens e arquivos que você enviar, com título, pasta, etiquetas, descrição e data. Textos não vão |
| O app procura uma versão nova, ao abrir e a cada seis horas | GitHub | Um pedido do arquivo que diz qual é a versão atual e, quando há uma nova, o download do instalador dela. Fora o endereço IP, nada ali identifica você ou o computador |

Como em qualquer acesso à internet, o serviço do outro lado vê o seu endereço IP. Os pedidos das prévias não levam cookies nem o nome do app.

Sem IA e sem Raindrop, nenhuma ref, nota, print ou gravação sai do computador. O que cada serviço faz com o que recebe está na política dele. O OpenRouter repassa o pedido à empresa do modelo escolhido.

## O que fica só no computador

- **Notas e tarefas.** Nunca saem daqui, nem para a IA. Um link escrito em uma nota só abre quando você clica nele.
- **Prints e gravações**, com o som e o microfone. O microfone vem desligado e só grava se você ligar.
- **Leitura de texto e busca por cor.** Quem lê o texto é o próprio Windows, e as cores são calculadas pelo app.
- **O que está tocando.** O app lê os controles de mídia do Windows para mostrar a música. Para parar, desligue **Mostrar data e música**.
- **A área de transferência.** O app só a lê quando você cola, e escreve quando você copia.

## Onde ficam os dados

- **Refs**: em `Documentos\Axol5519`, como arquivos comuns.
- **Notas**: na mesma pasta, em `Notas`, como arquivos `.md`. Se você já tinha uma pasta com esse nome, em `Notas do Axol`.
- **Tarefas**: em `.notch\notas.json`, com uma cópia do texto das notas.
- **Ajustes, mural e conexões**: em `%APPDATA%\Axol5519`.
- **Cópias temporárias** do mural, dos prints e das gravações: na pasta temporária do Windows. O app as exclui a partir de um dia depois de saírem de uso.

Se você já usava o app com um nome antigo, como Notch Win, as pastas continuam com aquele nome.

A chave da IA e o token do Raindrop ficam cifrados pelo Windows, ligados à sua conta. As refs e as notas não são cifradas: quem tem acesso à sua conta do Windows consegue abri-las. Se a pasta Documentos é copiada para a nuvem, como no OneDrive, as refs vão junto.

## Como parar e excluir

- **IA e Raindrop**: desconecte no menu `⋯`. A chave é excluída do computador. Para ela deixar de valer, cancele-a também no site do serviço. O que já foi enviado ao Raindrop continua lá.
- **Tudo**: desinstale o app, em `⋯` e **Desinstalar**, e exclua as duas pastas acima. Desinstalar sozinho não exclui as refs nem os ajustes.

## Mudanças

Se um recurso novo passar a enviar algo, esta página muda na mesma versão, e o histórico dela fica na página de downloads.
