# Axol5519

Português · [English](README.en.md)

O notch para Windows. Arraste uma imagem, link, arquivo ou texto até a borda da tela, e ele fica guardado ali até a hora de usar.

![Uma imagem é arrastada até o alto da tela, o notch abre com as opções e guarda a imagem](docs/midia/demo.gif)

**[Baixar para Windows](https://github.com/caiopousa/axol5519/releases/latest/download/Axol5519-instalador.exe)** · [Como usar](COMO-USAR.md) · [Novidades](CHANGELOG.md)

Gratuito, sem conta e sem anúncio, em português e em inglês. **Nova na 0.2.0:** a imagem da ref abre na tela toda, as refs ganham ordem por data e o app avisa quando o arquivo já está guardado.

## O que faz

- **Guarda refs** em pastas comuns do Windows, e acha de novo pela palavra ou pela cor.
- **Tira print** e já finaliza, com fundo, seta e desfoque.
- **Grava a tela** com zoom nos cliques.
- **Junta itens num mural** e leva todos de uma vez para uma conversa.
- **Cuida de notas e tarefas**, e avisa na hora marcada.

![O Axol5519 aberto no topo da tela, com pastas e imagens guardadas, os ícones de cada função e a música que está tocando](docs/midia/tela.png)

## Por que existe

Quem junta referência para trabalhar encontra tudo espalhado: uma imagem no navegador, um link na conversa, um arquivo na área de trabalho. O Axol5519 fica na borda da tela, que está sempre a um arraste de distância, e some quando não é preciso. O que você guarda são arquivos comuns, na sua pasta Documentos: se um dia você desinstalar o app, eles continuam lá.

## Instalar

Precisa de Windows 10 ou 11, de 64 bits.

1. [Baixe o instalador](https://github.com/caiopousa/axol5519/releases/latest/download/Axol5519-instalador.exe), sempre na versão mais recente. Baixe só daqui.
2. Abra o arquivo. Se aparecer **O Windows protegeu o computador**, escolha **Mais informações** e **Executar assim mesmo**. O aviso aparece porque o instalador ainda não tem assinatura digital, um certificado pago que identifica quem fez.
3. Ele instala só para você, sem pedir senha de administrador, e abre em seguida.

As versões novas chegam sozinhas. Quando uma está pronta, o notch avisa, e **Reiniciar e atualizar** aparece no menu `⋯`.

## Como usar

1. Arraste uma imagem até o topo da tela. O notch abre e guarda.
2. Encoste o mouse nele para ver o que está guardado, e comece a digitar para buscar.
3. Segure o notch e arraste para levá-lo a qualquer borda da tela.

| Atalho | O que faz |
| --- | --- |
| `Ctrl+Alt+N` | Abre o notch |
| `Ctrl+Alt+P` | Tira um print |
| `Ctrl+Alt+G` | Grava a tela |
| `Ctrl+Alt+T` | Anota uma tarefa |

Dá para trocar os atalhos em `⋯` e **Atalhos**. O resto está em [como usar](COMO-USAR.md), e no próprio app, em `⋯` e **Sobre**.

## Privacidade

- **Sem conta, sem servidor e sem medição de uso.** Quem fez o app não recebe nada do que você guarda.
- **Suas refs e notas** ficam em `Documentos\Axol5519`, e os ajustes, em `%APPDATA%\Axol5519`. Para apagar tudo, desinstale o app, em `⋯` e **Desinstalar**, e exclua as duas pastas.
- **Sem você pedir**, o app só fala com o GitHub, para procurar e baixar versões novas. Fora o endereço IP, que todo site vê, nada no pedido identifica você ou o computador.
- **Ao guardar um link ou uma imagem do navegador**, ele busca a prévia no site de origem.
- **A IA e o Raindrop** só recebem algo se você conectar um deles.
- **O microfone** vem desligado e só grava se você ligar. **A área de transferência** só é lida quando você cola.

A lista completa está em [privacidade](PRIVACIDADE.md).

## Limites conhecidos

- Só para Windows de 64 bits. Não há versão para Mac, Linux ou celular.
- O instalador não tem assinatura digital, por isso o aviso do Windows.
- As tarefas só avisam com o app aberto. O que passou aparece quando ele volta.
- Uma janela é gravada pelo lugar em que estava: se ela sair dali, o vídeo não vai atrás.
- As gravações têm 30 quadros por segundo, em até 4K e por até 1 hora.
- O Raindrop é só de ida: o que mudar lá não volta para cá.
- As refs e as notas não são cifradas. Quem usa a sua conta do Windows consegue abri-las.

## Como foi feito

O Axol5519 é feito com **Electron**: a interface é uma página web, em HTML, CSS e JavaScript, dentro de uma janela sem bordas presa à borda da tela. Não usa framework de interface.

| Parte | Como é feita | Por quê |
| --- | --- | --- |
| Interface e animações | HTML, CSS e JavaScript puros | Cada interação é ajustada à mão, sem depender de biblioteca |
| Buraco negro | Desenhado pela placa de vídeo | Fica em movimento sem pesar no processador |
| Print | Uma cópia congelada da tela | Você escolhe o pedaço com calma, sem nada mudar por baixo |
| Gravação | Comprimida pelo próprio app, em MP4 comum (H.264 e AAC) | Abre em qualquer lugar, e cortar não perde qualidade |
| Texto na imagem e música tocando | Recursos do próprio Windows | Nada sai do computador |
| Refs e notas | Arquivos comuns, em pastas comuns | Continuam seus sem o app: as notas são `.md`, e as refs, os arquivos originais |
| Chaves da IA e do Raindrop | Cifradas pelo Windows | Só a sua conta do Windows consegue abrir |
| Atualização | Pelas Releases desta página | Baixa só o que mudou entre uma versão e outra |

O preço dessa escolha é o tamanho: o instalador passa de 100 MB porque leva um navegador inteiro dentro. As bibliotecas usadas estão nos [créditos](CREDITOS.txt).

## Achou um problema?

[Conte o que aconteceu](https://github.com/caiopousa/axol5519/issues/new/choose). A página é pública, então não ponha senhas, chaves nem dados pessoais.

## Termos e créditos

O app é gratuito, e o código não é aberto. Leia os [termos de uso](LICENSE), o que pode com [o nome e o logo](MARCA.md) e os [créditos](CREDITOS.txt) das bibliotecas e das letras.

Windows, GitHub, Raindrop, Anthropic, OpenAI, OpenRouter e Spotify são marcas dos seus donos. O Axol5519 não tem vínculo com nenhum deles.
