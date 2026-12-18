# Changelog

Todas as mudanças relevantes desta distribuição são registradas aqui.
O formato segue o [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/).

## [1.0-build-002] - 2026-12-18

Baseada no Wine **12.0-rc2** (commit `2ec53b8025b`).

### Corrigido

- Atalhos que os instaladores criam no menu de aplicativos (por exemplo o do
  WinRAR) não abriam nada: o Wine os gravava como `Exec=... wine ...`, mas este
  Wine fica em `/opt/wine-1.0` e não há `wine` no PATH. O `winemenubuilder`
  agora grava o caminho absoluto do Wine em execução, tanto nos atalhos quanto
  nas associações de arquivo (`.rar`, `.chm`, `.reg`...).
- Atalhos já existentes no formato antigo são corrigidos automaticamente pelo
  novo comando `winebottle repair-menus`, que roda quando um programa iniciado
  pelo `winebottle` termina (como um instalador) e quando o aplicativo abre.
  Só altera atalhos das garrafas do `winebottle`; os de outros prefixos ficam
  intactos.

### Alterado

- O número do build passa a avançar a cada compilação, no nome do pacote, no
  backup e neste arquivo.

## [1.0-build-001] - 2026-12-18

Primeira versão. Baseada no Wine **12.0-rc2** (commit `2ec53b8025b`).

### Adicionado

- **`winebottle`**, gerenciador de garrafas (`tools/bottles/winebottle`):
  - criar, listar, inspecionar, apagar e definir a garrafa padrão;
  - executar `.exe`, `.msi`, `.bat` e `.lnk` numa garrafa;
  - predefinições `default`, `gaming`, `office` e `legacy`;
  - configurações por garrafa: versão do Windows, renderizador Direct3D
    (Vulkan/OpenGL/GDI), área de trabalho virtual, DPI, suavização de fontes,
    substituição de DLLs, canais de depuração e variáveis de ambiente;
  - atalhos no menu de aplicativos do desktop;
  - backup e restauração de garrafas em `.tar.gz`;
  - `doctor`: verifica Vulkan, OpenGL, áudio, GStreamer, WoW64, ntsync,
    sessão gráfica e espaço em disco;
  - `shell`: terminal com o ambiente da garrafa, para usar o winetricks e
    outras ferramentas.
- **Wine 1.0 Garrafas** (`tools/bottles/winebottle-gui`), aplicativo GTK 4 /
  libadwaita:
  - layout em duas colunas que se adapta a telas estreitas, tema claro e escuro;
  - cor de destaque vinho e emblemas coloridos por predefinição;
  - página da garrafa com botão de execução, grade de programas instalados
    (com o ícone real extraído pelo Wine), compatibilidade, ferramentas,
    opções avançadas e gerenciamento;
  - arrastar e soltar `.exe`/`.msi` na janela para executar;
  - diálogo de nova garrafa com cartões de finalidade;
  - verificação do sistema, backup, restauração e confirmação antes de apagar;
  - atalhos Ctrl+N (nova garrafa), Ctrl+O (executar) e Ctrl+Q (sair).
- `winebottle doctor --porcelain`: saída legível por máquina, usada pelo aplicativo.
- Ícone do aplicativo (`org.winebottle.Manager`).
- Entradas de desktop: **Wine 1.0 Garrafas** e a associação de arquivos
  `.exe`, `.msi` e `.lnk` com a garrafa padrão.
- `tools/bottles/build-deb.sh`, que gera o pacote `wine.1.0-build-001_amd64.deb`.
- `README.md` e `CHANGELOG.md` em português.

### Corrigido (atualização do build 001)

- A lista de programas do aplicativo agora se atualiza sozinha ao instalar ou
  desinstalar, sem fechar e reabrir: ela acompanha o Menu Iniciar da garrafa,
  a Área de Trabalho e os atalhos e ícones criados pelo Wine, e também é relida
  quando um instalador, desinstalador ou ferramenta (como o Painel de controle)
  termina e quando a janela volta ao foco. A verificação compara datas de
  modificação das pastas em vez de usar inotify, que falha em silêncio quando o
  limite de monitores do sistema está esgotado.
- Fontes pequenas e diferentes das do sistema nos programas do Windows:
  - nova configuração `fonts` (`system`/`wine`) e o interruptor
    **Fontes do sistema** no aplicativo;
  - usa a fonte da interface do GNOME nos diálogos (MS Shell Dlg), Segoe UI,
    Tahoma, Microsoft Sans Serif e nas fontes de menu, título, mensagem e status;
  - calcula o DPI para o texto de 8 pt dos diálogos ter o tamanho do texto do
    sistema (Inter 10,5 pt → 126 DPI);
  - segue a suavização do sistema e faz os programas desenharem nessa escala em
    vez de serem esticados (`HIGHDPIAWARE`);
  - ligado por padrão nas predefinições Padrão, Jogos e Escritório;
  - `fonts wine` restaura exatamente os valores de um prefixo novo do Wine.
- `winebottle doctor` acusava falsamente a falta de Vulkan, GStreamer e
  PulseAudio (`grep -q` com `pipefail`), e o aplicativo omitia a última verificação.
- Pacote e garrafas 4× menores: as DLLs do Windows são instaladas sem símbolos
  de depuração (pacote de 279 MiB para 93 MiB; garrafa nova de 2,0 GB para 895 MB).

### Compilação

- Compilação **WoW64** (`--enable-archs=i386,x86_64`) com mingw-w64:
  programas de 32 e 64 bits rodam sem bibliotecas multiarch i386.
- Ativados: Vulkan, OpenGL/EGL, X11, Wayland, PulseAudio, GStreamer, FFmpeg,
  VA-API, OpenCL, SDL2, libusb, CUPS, SANE, gPhoto2, PC/SC, Kerberos, D-Bus, udev.
- Instalado em `/opt/wine-1.0`, com comandos de sufixo `-1.0` em `/usr/bin`,
  para não conflitar com o pacote `wine` da distribuição.

### Alterado

- O `README.md` original do Wine foi movido para `documentation/README.upstream.md`.

### Limitações conhecidas

- Não há suporte a ISDN (libcapi20), Samba NetAPI nem OSS v4.
- Jogos com anti-cheat em modo kernel e programas que instalam drivers não funcionam.
- O DXVK/VKD3D-Proton não está incluído; veja o README para instalar.
