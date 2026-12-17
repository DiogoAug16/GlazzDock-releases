# <img src="icone.png" width="48" align="center" alt="Ícone do GlazzDock: dois Z de vidro" /> GlazzDock

Dock, barra de menu, Painel de apps, Busca e Controles para Windows 11, em vidro fluido.

![Visão geral: barra de menu, dock e Controles](imagens/visao-geral.png)

Este repositório guarda os instaladores e as mudanças de cada versão. É daqui que o GlazzDock se atualiza.

## Instalar

1. Baixe o `GlazzDock-Setup` da [versão mais recente](https://github.com/DiogoAug16/GlazzDock-releases/releases/latest).
2. Abra o arquivo. Não precisa de administrador.

O instalador ainda não tem certificado da Microsoft, então o Windows pode mostrar "O Windows protegeu o computador". Para seguir, clique em Mais informações e em Executar assim mesmo.

Depois de instalado, as versões novas aparecem em Opções › Opções do GlazzDock… › Atualizações.

## Como ele é

O vidro mostra, ao vivo, o que está atrás dele: janelas, ícones e o papel de parede, inclusive os animados.

![Uma janela passando atrás do dock](imagens/vidro-dock.gif)

### Dock

Apps fixos e abertos, que crescem sob o ponteiro. Arraste para mudar a ordem. Ele pode se esconder sozinho, e as janelas minimizadas viram miniaturas.

![O ponteiro passando pelo dock](imagens/dock.gif)

### Prévias das janelas

Pare o ponteiro sobre um app aberto para ver as janelas dele, ao vivo. Vêm desligadas: ligue em Opções do GlazzDock… › Dock.

![Prévias das janelas de um app](imagens/previas.gif)

### Painel de apps

Todos os apps em páginas. Digite para filtrar, ou solte um app sobre outro para criar uma pasta.

![Passando as páginas do Painel de apps](imagens/painel-de-apps.gif)

### Busca

Apps, contas e pesquisa na web, com Alt+Espaço.

![Procurando um app](imagens/busca.png)

### Controles

Wi-Fi, Bluetooth, brilho, volume, tema e o que está tocando, com Alt+Shift+C. Você escolhe o que aparece e em que lugar.

![Ligando um controle e usando o slider](imagens/controles.gif)

### Barra de menu

Os menus do app em uso, ícones ocultos, clima, relógio e calendário, no lugar da barra de tarefas. A original volta quando você sai do GlazzDock.

![Menu Arquivo aberto na barra de menu](imagens/barra-menus.png)

### Opções

![Opções do dock](imagens/opcoes-dock.png)

## Conferir a assinatura

Cada instalador é assinado com [minisign](https://jedisct1.github.io/minisign/), e o GlazzDock recusa uma atualização sem essa assinatura. Para conferir à mão, com o arquivo `.minisig` na mesma pasta:

```powershell
minisign -V -p glazzdock.pub -m GlazzDock-Setup-0.1.0.exe
```
