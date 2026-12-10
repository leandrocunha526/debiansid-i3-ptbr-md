# i3 Window Manager — Debian Sid

![Debian](https://img.shields.io/badge/Debian-Sid-A81D33?logo=debian&logoColor=white)
![i3](https://img.shields.io/badge/WM-i3-5294E2)
![Display](https://img.shields.io/badge/Display-X11-444444)
![Shell](https://img.shields.io/badge/Configuration-Dotfiles-181920)

Configuração personalizada do **i3 Window Manager** para Debian GNU/Linux Sid, combinando a produtividade do gerenciamento de janelas em mosaico (*tiling*) com a flexibilidade das janelas flutuantes (*floating*).

A configuração mantém os atalhos tradicionais do i3, uma interface minimalista, comentários em inglês e integrações com ferramentas do ambiente gráfico Linux.

## Índice

- [Características](#características)
- [Instalação](#instalação)
- [Arquivos de configuração](#arquivos-de-configuração)
- [Atalhos de teclado](#atalhos-de-teclado)
- [Janelas flutuantes](#janelas-flutuantes)
- [Aparência](#aparência)
- [Barra de status](#barra-de-status)
- [Menu de aplicações](#menu-de-aplicações)
- [Wallpaper](#wallpaper)
- [Inicialização](#inicialização)
- [Manutenção e diagnóstico](#manutenção-e-diagnóstico)

## Características

- Gerenciamento híbrido de janelas: tiling e floating.
- Dez áreas de trabalho numeradas.
- Menu de aplicações Rofi com ícones e tema Arc-Dark.
- Barra superior com i3blocks e bandeja do sistema.
- Tipografia Open Sans e paleta escura personalizada.
- Controle de áudio via PulseAudio ou PipeWire com pipewire-pulse.
- Wallpaper padrão do Debian via Feh.
- Integração com NetworkManager e agente PolicyKit do MATE.
- Captura de tela com GNOME Screenshot.

## Instalação

### Dependências

```bash
sudo apt update
sudo apt install i3-wm i3blocks rofi feh desktop-base \
    fonts-open-sans mate-polkit network-manager-gnome \
    pavucontrol pulseaudio-utils gnome-screenshot \
    x11-xserver-utils x11-utils
```

> [!NOTE]
> O Debian Sid é uma distribuição de desenvolvimento contínuo. Nomes de pacotes, caminhos e disponibilidade podem mudar. Confira os pacotes na sua instalação caso o APT apresente erros.

### Aplicar a configuração

```bash
mkdir -p ~/.config/i3
cp -a ~/.config/i3/config ~/.config/i3/config.bak
nano ~/.config/i3/config
```

O comando de backup pressupõe que já exista uma configuração. Cole a configuração personalizada no editor, salve e valide:

```bash
i3 -C -c ~/.config/i3/config
```

Se não houver erros, execute `i3-msg reload` dentro da sessão do i3.

## Arquivos de configuração

| Caminho | Finalidade |
| --- | --- |
| `~/.config/i3/config` | Configuração principal |
| `/etc/i3/config` | Configuração fornecida pelo sistema |
| `~/.config/i3blocks/config` | Blocos da barra de status |
| `~/.config/rofi/config.rasi` | Configuração pessoal do Rofi, se existente |
| `~/.local/bin/dmenu-i3-logout` | Script personalizado de encerramento |
| `/usr/share/images/desktop-base/desktop-background` | Wallpaper padrão do Debian |

## Atalhos de teclado

> **Super** corresponde à tecla Windows (`Mod4`). **Alt** corresponde a `Mod1`. As combinações abaixo descrevem a configuração personalizada, não necessariamente o padrão de fábrica do i3.

### Aplicações

| Atalho | Ação |
| --- | --- |
| `Super + Enter` | Abrir terminal |
| `Super + D` | Abrir Rofi |
| `Super + Shift + Q` | Fechar janela |
| `Print Screen` | Capturar tela |
| `XF86HomePage` | Abrir Pavucontrol |

### Foco e movimentação

| Direção | Alterar foco | Mover janela |
| --- | --- | --- |
| Esquerda | `Super + ←` ou `Super + J` | `Super + Shift + ←` ou `Super + Shift + J` |
| Direita | `Super + →` ou `Super + ;` | `Super + Shift + →` ou `Super + Shift + ;` |
| Acima | `Super + ↑` ou `Super + L` | `Super + Shift + ↑` ou `Super + Shift + L` |
| Abaixo | `Super + ↓` ou `Super + K` | `Super + Shift + ↓` ou `Super + Shift + K` |

| Atalho | Ação |
| --- | --- |
| `Super + A` ou `Super + Page Up` | Focar contêiner pai |
| `Super + Page Down` | Focar contêiner filho |
| `Super + U` | Focar última janela urgente |

### Layout e floating

| Atalho | Ação |
| --- | --- |
| `Super + H` | Divisão horizontal |
| `Super + V` | Divisão vertical |
| `Super + S` | Layout empilhado |
| `Super + W` | Layout em abas |
| `Super + E` | Alternar layout de divisão |
| `Super + F` | Alternar tela cheia |
| `Super + B` | Alternar estilo da borda |
| `Super + Shift + Espaço` | Alternar floating e tiling |
| `Super + Espaço` | Alternar foco entre floating e tiling |
| `Super + Shift + Enter` | Centralizar janela flutuante |
| `Alt + botão esquerdo do mouse` | Arrastar janela flutuante |
| `Alt + botão direito do mouse` | Redimensionar janela flutuante |

### Áreas de trabalho

| Atalho | Ação |
| --- | --- |
| `Super + 1–9` | Acessar área correspondente |
| `Super + 0` | Acessar área 10 |
| `Super + Shift + 1–9` | Mover janela e acompanhar até a área correspondente |
| `Super + Shift + 0` | Mover janela e acompanhar até a área 10 |
| `Ctrl + Alt + →` | Próxima área |
| `Ctrl + Alt + ←` | Área anterior |
| `Super + número da área atual` | Retornar à área anterior |

### Redimensionamento

Pressione `Super + R` para entrar no modo de redimensionamento.

| Tecla no modo resize | Ação |
| --- | --- |
| `←` ou `J` | Diminuir largura |
| `→` ou `;` | Aumentar largura |
| `↑` ou `L` | Diminuir altura |
| `↓` ou `K` | Aumentar altura |
| `Enter`, `Esc` ou `Super + R` | Sair do modo |

Também é possível redimensionar diretamente:

| Atalho | Ação |
| --- | --- |
| `Super + Ctrl + ←` | Diminuir largura |
| `Super + Ctrl + →` | Aumentar largura |
| `Super + Ctrl + ↑` | Aumentar altura |
| `Super + Ctrl + ↓` | Diminuir altura |

### Scratchpad

| Atalho | Ação |
| --- | --- |
| `Super + Shift + -` | Enviar janela para o Scratchpad |
| `Super + -` | Exibir ou ocultar janela do Scratchpad |

### Multimídia

| Tecla | Ação |
| --- | --- |
| `XF86AudioRaiseVolume` | Aumentar volume em 5% |
| `XF86AudioLowerVolume` | Diminuir volume em 5% |
| `XF86AudioMute` | Alternar mudo |
| `XF86HomePage` | Abrir controle de áudio |
| `Caps Lock` (ao soltar) | Solicitar atualização do indicador no i3blocks |

### Sessão

| Atalho | Ação |
| --- | --- |
| `Super + Shift + C` | Recarregar configuração |
| `Super + Shift + R` | Reiniciar i3 sem encerrar a sessão |
| `Super + Shift + E` | Encerrar sessão com confirmação |
| `Super + Shift + F12` | Abrir menu personalizado de logout |

## Janelas flutuantes

O i3 organiza normalmente as janelas em mosaico. As regras `for_window` permitem abrir ferramentas auxiliares em floating automaticamente.

| Aplicação ou tipo de janela | Comportamento previsto |
| --- | --- |
| Navegadores, editores, terminais e gerenciadores de arquivos | Tiling, salvo regras ou diálogos específicos |
| Pavucontrol | Floating, centralizado, 800 × 500 |
| Editor de conexões do NetworkManager | Floating, centralizado, 700 × 500 |
| Gerenciador de tarefas XFCE | Floating, centralizado, 800 × 500 |
| Synaptic | Floating, centralizado, 1000 × 650 |
| Calculadoras GNOME e Galculator | Floating, centralizado |
| GNOME Screenshot, LXAppearance, Blueman e ARandR | Floating, centralizado |
| Janelas de autenticação e do nm-applet | Floating, centralizado quando a classe corresponder |
| Diálogos, utilitários, toolbars e splash screens | Floating quando o tipo corresponder |
| Preferências, pop-ups e seletores de arquivos | Floating quando a função da janela corresponder |

Exemplo de regra:

```i3
# Float and center the audio control application
for_window [class="(?i)^pavucontrol$"] floating enable, resize set 800 500, move position center
```

Para identificar uma aplicação, execute `xprop WM_CLASS` e clique na janela. As classes podem variar conforme a versão e o ambiente.

## Aparência

| Elemento | Configuração |
| --- | --- |
| Fonte das janelas | Open Sans Semibold 10 |
| Fonte da barra | Open Sans 10 |
| Borda tiling | Pixel, 2 px |
| Borda floating | Normal, 2 px, com título |
| Tamanho mínimo floating | 100 × 75 |
| Tamanho máximo floating | Sem limite configurado pelo i3 |
| Foco seguindo o mouse | Desativado |
| Foco circular | Desativado |

### Paleta de cores

| Variável | Hexadecimal | Amostra |
| --- | --- | --- |
| darker | `#080910` | ![cor](https://img.shields.io/badge/--080910) |
| dark | `#181920` | ![cor](https://img.shields.io/badge/--181920) |
| black | `#2C323E` | ![cor](https://img.shields.io/badge/--2C323E) |
| darkgray | `#3B4252` | ![cor](https://img.shields.io/badge/--3B4252) |
| gray | `#E7E8EB` | ![cor](https://img.shields.io/badge/--E7E8EB) |
| white | `#F5F6F7` | ![cor](https://img.shields.io/badge/--F5F6F7) |
| red | `#BF616A` | ![cor](https://img.shields.io/badge/--BF616A) |
| orange | `#DBAB6B` | ![cor](https://img.shields.io/badge/--DBAB6B) |
| yellow | `#EBCB8B` | ![cor](https://img.shields.io/badge/--EBCB8B) |
| green | `#A3BE8C` | ![cor](https://img.shields.io/badge/--A3BE8C) |
| cyan | `#88C0D0` | ![cor](https://img.shields.io/badge/--88C0D0) |
| blue | `#91B1D1` | ![cor](https://img.shields.io/badge/--91B1D1) |
| darkblue | `#416181` | ![cor](https://img.shields.io/badge/--416181) |
| purple | `#B48EAD` | ![cor](https://img.shields.io/badge/--B48EAD) |

## Barra de status

A i3bar fica no topo da tela, em modo dock, com i3blocks como provedor de status. A rolagem do mouse sobre a barra não alterna áreas de trabalho.

Os sinais `SIGRTMIN+10` e `SIGRTMIN+11` solicitam atualização dos blocos de volume e Caps Lock. Para funcionarem como esperado, os respectivos blocos precisam estar configurados com `signal=10` e `signal=11`.

## Menu de aplicações

O Rofi é iniciado com `Super + D`, no modo `drun`, exibindo ícones e usando o tema Arc-Dark.

```i3
# Launch the Rofi application menu
bindsym $mod+d exec --no-startup-id rofi -show drun -show-icons -theme /usr/share/rofi/themes/Arc-Dark.rasi
```

Caso o tema não esteja disponível, confira os arquivos em `/usr/share/rofi/themes/` ou execute `rofi-theme-selector`.

## Wallpaper

O Feh utiliza a imagem padrão fornecida pelo pacote `desktop-base`. A variante abaixo reaplica o wallpaper quando o i3 é reiniciado:

```i3
# Set the default Debian wallpaper
exec_always --no-startup-id feh --bg-fill /usr/share/images/desktop-base/desktop-background
```

Para utilizar uma imagem pessoal, substitua o caminho pelo arquivo desejado. O comando `feh --bg-fill` também pode ser executado diretamente no terminal.

## Inicialização

| Componente | Finalidade |
| --- | --- |
| `xset b off` | Desativar campainha do sistema |
| `polkit-mate-authentication-agent-1` | Solicitações gráficas de autenticação |
| `feh` | Definir wallpaper |
| `nm-applet` | Gerenciar conexões pela bandeja |

O script de logout é acionado por atalho e precisa existir separadamente. Esta documentação não inclui sua implementação nem a configuração interna do i3blocks.

## Manutenção e diagnóstico

| Comando | Finalidade |
| --- | --- |
| `i3 --version` | Consultar versão instalada |
| `i3 -C -c ~/.config/i3/config` | Validar configuração |
| `i3-msg reload` | Recarregar configuração |
| `i3-msg restart` | Reiniciar i3 |
| `i3-msg exit` | Encerrar sessão |
| `xprop WM_CLASS` | Identificar classe de janela |
| `pactl get-default-sink` | Consultar saída de áudio padrão |
| `command -v feh rofi i3blocks` | Conferir executáveis |

### Restaurar backup

```bash
cp -a ~/.config/i3/config.bak ~/.config/i3/config
i3 -C -c ~/.config/i3/config && i3-msg reload
```

### Referências oficiais

- [i3 User’s Guide](https://i3wm.org/docs/userguide.html)
- [i3blocks](https://github.com/vivien/i3blocks)
- [Rofi](https://github.com/davatorium/rofi)
- [Feh](https://feh.finalrewind.org/)
- [Debian](https://www.debian.org/)

---

**Ambiente:** Debian GNU/Linux Sid · i3 · X11

Documentação da configuração personalizada. Os caminhos locais, classes de aplicações e a sintaxe devem ser validados na instalação de destino. Os selos e amostras de cores utilizam imagens externas do Shields.io; o restante do documento pode ser lido offline.
