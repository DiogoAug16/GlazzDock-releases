# GlazzDock

<img src="icone.png" width="96" alt="Ícone do GlazzDock: dois Z de vidro líquido" />

Dock, barra de menu, Launchpad, Busca e Central de Controle para Windows 11, em Liquid Glass.

Este repositório guarda os instaladores e as mudanças de cada versão. É daqui que o GlazzDock se atualiza.

## Instalar

1. Baixe o `GlazzDock-Setup` da [versão mais recente](https://github.com/DiogoAug16/GlazzDock-releases/releases/latest).
2. Abra o arquivo. Não precisa de administrador.

O instalador ainda não tem certificado da Microsoft, então o Windows pode mostrar "O Windows protegeu o computador". Para seguir, clique em Mais informações e em Executar assim mesmo.

Depois de instalado, as versões novas aparecem em Opções › Opções do GlazzDock… › Atualizações.

## Conferir a assinatura

Cada instalador é assinado com [minisign](https://jedisct1.github.io/minisign/), e o GlazzDock recusa uma atualização sem essa assinatura. Para conferir à mão, com o arquivo `.minisig` na mesma pasta:

```powershell
minisign -V -p glazzdock.pub -m GlazzDock-Setup-0.1.0.exe
```
