# Wine 1.0 (build 002)

Uma distribuição pronta para uso do **Wine 12.0-rc2**, com um gerenciador de
garrafas (*bottles*) no estilo do CrossOver: cada aplicativo do Windows pode
morar no seu próprio ambiente isolado, com configurações próprias, atalhos no
menu, backup e diagnóstico do sistema.

> **Expectativas realistas:** nenhuma versão do Wine (nem o CrossOver) roda
> *todos* os programas do Windows sem erros. Programas com anti-cheat em
> modo kernel, drivers de dispositivo, DRM agressivo ou dependências muito
> novas do Windows podem não funcionar. Consulte o
> [AppDB do WineHQ](https://appdb.winehq.org/) antes de instalar um programa
> importante e use o `winebottle doctor` para verificar o seu sistema.

## O que vem nesta versão

| Recurso | Detalhes |
|---|---|
| Motor Wine 12.0-rc2 | Compilação **WoW64**: roda programas de 64 e 32 bits no mesmo prefixo |
| Instalação isolada | Instalado em `/opt/wine-1.0`; não substitui o `wine` da distribuição |
| Garrafas | Um prefixo isolado por aplicativo, em `~/.local/share/winebottles` |
| Predefinições | `default`, `gaming`, `office` e `legacy` aplicam as configurações certas de uma vez |
| Atalhos | Adiciona programas do Windows ao menu de aplicativos do desktop |
| Abrir com duplo clique | Arquivos `.exe`, `.msi` e `.lnk` abrem na garrafa padrão |
| Backup e restauração | Uma garrafa inteira vira um `.tar.gz` portátil |
| Aplicativo **Wine 1.0 Garrafas** | Interface nativa GTK 4 / libadwaita, adaptável a telas estreitas, tema claro e escuro |
| Grade de programas | Os programas instalados aparecem com o ícone real, prontos para abrir com um clique |
| Diagnóstico | Verificação do sistema: Vulkan, OpenGL, áudio, GStreamer, ntsync e mais |
| Mídia e gráficos | Vulkan, OpenGL, Wayland, GStreamer, FFmpeg, VA-API, OpenCL, PulseAudio, SDL2 (controles), USB, CUPS (impressão), SANE (scanners) |

## Instalação

```sh
sudo apt install ./wine.1.0-build-002_amd64.deb
```

O pacote instala:

- `/opt/wine-1.0/` – o Wine completo, o `winebottle` e o `winebottle-gui`
- `/usr/bin/winebottle` – o gerenciador de garrafas pela linha de comando
- `/usr/bin/winebottle-gui` – o aplicativo gráfico
- `/usr/bin/wine-1.0`, `winecfg-1.0`, `regedit-1.0`, `msiexec-1.0`, … – os comandos do Wine com sufixo, para conviver com outro Wine instalado
- entradas no menu: **Wine 1.0 Garrafas** e a associação de arquivos `.exe`/`.msi`

Para remover: `sudo apt remove wine-1.0` (as suas garrafas ficam em `~/.local/share/winebottles`).

## O aplicativo Wine 1.0 Garrafas

Abra **Wine 1.0 Garrafas** no menu de aplicativos (ou rode `winebottle-gui`).

- **Barra lateral:** todas as garrafas, com a cor da predefinição; a estrela marca a garrafa padrão.
- **Página da garrafa:**
  - **Executar programa…** roda um instalador ou `.exe`. Você também pode arrastar arquivos para a janela.
  - **Programas** mostra o que foi instalado. Clique para abrir; com o botão direito, crie um atalho no menu.
    A lista se atualiza sozinha ao instalar ou desinstalar, sem reabrir o aplicativo.
  - **Compatibilidade:** versão do Windows, renderizador, fontes do sistema, suavização, área de trabalho virtual e escala.
  - **Ferramentas:** configuração do Wine, explorador, gerenciador de tarefas, registro e painel de controle.
  - **Avançado:** registro de depuração, substituição de DLLs e variáveis de ambiente.
  - **Gerenciar:** garrafa padrão, backup, encerrar programas e apagar.
- **Nova garrafa (Ctrl+N):** escolha o nome, a finalidade (Padrão, Jogos, Escritório ou Legado) e a versão do Windows.
- **Menu principal:** executar programa (Ctrl+O), restaurar backup, verificação do sistema e sobre.

O aplicativo não guarda estado próprio: toda mudança passa pelo comando
`winebottle`, então a linha de comando e a interface sempre concordam.

## Linha de comando

```sh
winebottle doctor                       # o sistema está pronto?
winebottle create jogos --preset gaming # cria uma garrafa para jogos
winebottle run jogos ~/Downloads/setup.exe
winebottle shortcut jogos 'C:\Games\Jogo\jogo.exe' "Meu Jogo"
```

## Comandos do `winebottle`

### Garrafas

| Comando | O que faz |
|---|---|
| `create NOME [--winver VER] [--preset P]` | cria uma garrafa (padrão: Windows 10, predefinição `default`) |
| `list` | lista as garrafas (`*` marca a padrão) |
| `info [NOME]` | mostra caminho, tamanho e configurações |
| `default [NOME]` | mostra ou define a garrafa padrão |
| `delete NOME [--yes]` | apaga a garrafa |
| `backup NOME [ARQUIVO]` | salva a garrafa num `.tar.gz` |
| `restore ARQUIVO [NOVONOME]` | restaura uma garrafa de um backup |

### Executar programas

| Comando | O que faz |
|---|---|
| `run NOME PROGRAMA [ARGS]` | executa `.exe`, `.msi`, `.bat` ou `.lnk` |
| `open ARQUIVO` | executa na garrafa padrão (usado pelo duplo clique) |
| `shortcut NOME PROGRAMA [RÓTULO]` | cria atalho no menu de aplicativos |
| `kill [NOME]` | encerra todos os programas da garrafa |
| `shell [NOME]` | abre um terminal com o ambiente da garrafa (`WINEPREFIX` etc.) |
| `config`, `regedit`, `taskmgr`, `control`, `explorer` `[NOME]` | ferramentas do Wine na garrafa |

### Configurações (`winebottle set NOME CHAVE VALOR`)

| Chave | Valores | Efeito |
|---|---|---|
| `winver` | `win11` `win10` `win81` `win8` `win7` `vista` `winxp64` `winxp` | versão do Windows informada aos programas |
| `renderer` | `vulkan` `gl` `gdi` | backend do Direct3D (wined3d) |
| `desktop` | `1920x1080` ou `off` | janela de área de trabalho virtual |
| `dpi` | `72`–`480` | escala de fontes e interface |
| `fonts` | `system` `wine` | fonte e tamanho do sistema (padrão) ou a Tahoma original do Wine |
| `fontsmoothing` | `on` `off` | suavização de fontes (ClearType) |
| `override` | `dll=n,b`, `dll=b`, `dll=d` | substituição de DLL (ex.: `d3d11=n,b` para DXVK) |
| `preset` | `default` `gaming` `office` `legacy` | reaplica uma predefinição |
| `debug` | canais do `WINEDEBUG` | ex.: `+seh,err+all` para depurar |
| `env` | `CHAVE=VALOR` | variável de ambiente extra para a garrafa |

### Predefinições

- **default** – Windows 10, fontes do sistema.
- **gaming** – Direct3D sobre Vulkan, captura do mouse em tela cheia.
- **office** – Direct3D sobre OpenGL (mais estável para aplicativos 2D), suavização de fontes.
- **legacy** – Windows 7, sem suavização, OpenGL: para programas antigos.

## Fontes iguais às do sistema

Por padrão o Wine desenha os programas com a Tahoma a 96 DPI, por isso o texto
fica menor e diferente do Ubuntu. Com **Fontes do sistema** (ligado em toda
garrafa nova, exceto a predefinição Legado) a garrafa:

- usa a fonte da interface do sistema (por exemplo Inter ou Ubuntu Sans) nos
  diálogos, menus, títulos e mensagens dos programas do Windows;
- calcula a escala (DPI) para o texto dos programas ter o mesmo tamanho do texto
  do sistema, respeitando o fator de texto e a escala fracionária do GNOME;
- segue a suavização do sistema (subpixel RGB/BGR ou tons de cinza);
- faz os programas desenharem direto nessa escala, em vez de serem esticados (borrados).

Em garrafas criadas antes desta versão, ligue **Fontes do sistema** no aplicativo
ou rode `winebottle set NOME fonts system`. Se mudar a fonte do sistema, aplique de
novo. Programas que já estavam abertos precisam ser reabertos.
`winebottle set NOME fonts wine` volta exatamente ao visual original do Wine.

## Dicas de compatibilidade

- **Jogos DirectX 9/10/11:** para o melhor desempenho, instale o
  [DXVK](https://github.com/doitsujin/dxvk) na garrafa (copiando as DLLs para
  `drive_c/windows/system32` e `syswow64`) e use
  `winebottle set NOME override d3d11=n,b` (repita para `d3d9`, `d3d10core`, `dxgi`).
- **ntsync:** com kernel 6.14 ou mais novo, `sudo modprobe ntsync` acelera a
  sincronização e melhora o desempenho em jogos. O `doctor` indica se está ativo.
- **Bibliotecas do Windows** (vcrun, .NET, fontes core): use o
  [winetricks](https://github.com/Winetricks/winetricks) dentro do `winebottle shell NOME`.
- **Uma garrafa por aplicativo importante** evita que a configuração de um quebre o outro.
- **Logs:** `winebottle set NOME debug err+all` e depois `winebottle run …` no terminal.

## Compilar a partir do código-fonte

Requisitos (Ubuntu/Debian): `gcc`, `flex`, `bison`, `gcc-mingw-w64-x86-64`,
`gcc-mingw-w64-i686`, `g++-mingw-w64-*` e os pacotes `-dev` de X11, Wayland,
Vulkan, FreeType, Fontconfig, GnuTLS, PulseAudio, GStreamer, FFmpeg, SDL2,
libusb, CUPS, SANE, VA-API e OpenCL.

```sh
mkdir ../build && cd ../build
../wine/configure --prefix=/opt/wine-1.0 --enable-archs=i386,x86_64
make -j"$(nproc)"
../wine/tools/bottles/build-deb.sh . ..      # gera ../wine.1.0-build-NNN_amd64.deb
```

Os arquivos próprios desta distribuição ficam em `tools/bottles/`:

| Arquivo | Papel |
|---|---|
| `winebottle` | linha de comando (Bash); a única fonte de verdade sobre as garrafas |
| `winebottle-gui` | aplicativo GTK 4 / libadwaita (Python); chama o `winebottle` |
| `icons/org.winebottle.Manager.svg` | ícone do aplicativo |
| `*.desktop` | entradas do menu e associação de arquivos `.exe`/`.msi` |
| `build-deb.sh` | gera o pacote `.deb` a partir da árvore compilada |

O aplicativo precisa de `python3-gi`, `gir1.2-gtk-4.0` e `gir1.2-adw-1` (libadwaita 1.7 ou mais novo).

## Licença

O Wine é software livre sob a GNU LGPL 2.1 ou posterior; veja `LICENSE`.
O `winebottle` segue a mesma licença. Esta distribuição não é afiliada à
CodeWeavers nem ao projeto WineHQ. O README original do Wine está em
`documentation/README.upstream.md`.
# wine-12.0-rc2-fork
# wine-12.0-rc2-fork
# wine-12.0-rc2-fork
