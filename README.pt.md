# LPFR APP Window

O mapa da aproximação de Faro no radar de solo.

[English](README.md) · **Português** · [Descarregar](https://github.com/pmlgdfp/LPFR-APP-Window/releases/latest) · [Manual em PDF](manual/LPFR-APP-Window-Manual-PT.pdf)

![Downloads](https://img.shields.io/github/downloads/pmlgdfp/LPFR-APP-Window/total?label=downloads)

![LPFR APP Window](images/lpfr-app-window.png)

## Instalar e usar, em resumo

1. Descarrega [`LPFR-APP-Window-Quick.exe`](https://github.com/pmlgdfp/LPFR-APP-Window/releases/latest/download/LPFR-APP-Window-Quick.exe), fecha o EuroScope e dá-lhe dois cliques. Ele instala tudo sozinho.
2. Abre o EuroScope: já está ligado.
3. A janela aparece no radar. Escreve `.LFRAPP` e carrega em <kbd>Enter</kbd> para a fechar ou voltar a abrir.

Também há o instalador normal, o `.zip` e os ficheiros soltos: está tudo em [Instalar](#instalar).

## Introdução

### O que é

A **janela APP** mostra, dentro do radar de solo, os aviões à volta de Faro.

### Para que serve

- Ver quem está na final sem mudar de ecrã.
- Assumir, passar ou dar a stand a partir daí.

### O que é preciso

- O EuroScope 3.2 (Windows) com o pacote da tua vACC a funcionar.

## Instalar

### O que há para descarregar

Está tudo na página do projeto, nos [Releases](https://github.com/pmlgdfp/LPFR-APP-Window/releases/latest). Escolhe **um** destes ficheiros:

| Ficheiro | Para que serve |
|---|---|
| [`LPFR-APP-Window-Quick.exe`](https://github.com/pmlgdfp/LPFR-APP-Window/releases/latest/download/LPFR-APP-Window-Quick.exe) | Rápido. Dois cliques e fica pronto: encontra o EuroScope, instala e liga. Com mais dois cliques, tira. |
| [`LPFR-APP-Window-Setup.exe`](https://github.com/pmlgdfp/LPFR-APP-Window/releases/latest/download/LPFR-APP-Window-Setup.exe) | Normal. Instalador em que escolhes a pasta. |
| [`LPFR-APP-Window.zip`](https://github.com/pmlgdfp/LPFR-APP-Window/releases/latest/download/LPFR-APP-Window.zip) | O plugin, este manual e as licenças, para copiar à mão. |
| [`LPFR-APP-Window.dll`](https://github.com/pmlgdfp/LPFR-APP-Window/releases/latest/download/LPFR-APP-Window.dll) | Só o plugin. |

### Rápido

1. Fecha o EuroScope.
2. Dá dois cliques em **LPFR-APP-Window-Quick.exe** e aceita o pedido de permissão do Windows. Se o Windows disser «O Windows protegeu o PC», clica em **Mais informações** e depois em **Executar mesmo assim**: o programa não tem uma assinatura paga.
3. Quando disser **Feito**, abre o EuroScope: o **LPFR APP Window** já está ligado em todos os perfis do pacote da tua vACC.

> [!TIP]
> Para tirar, abre outra vez o **LPFR-APP-Window-Quick.exe** e responde **Sim**. Se a vACC mandar um pacote novo e a ferramenta deixar de aparecer, abre-o também: volta a ligá-la.

### Normal, com o instalador

1. Fecha o EuroScope.
2. Abre **LPFR-APP-Window-Setup.exe**.
3. Escolhe a pasta **Plugins** do pacote da tua vACC, dentro da pasta do EuroScope (por exemplo, `EuroScope\LPPC\Plugins`).
4. Carrega em **Install** e espera pelo fim. Depois liga o plugin no EuroScope, como está mais abaixo.

### À mão

1. Fecha o EuroScope.
2. Copia **LPFR-APP-Window.dll** para a pasta **Plugins** do pacote da tua vACC. Não mudes o nome do ficheiro: é o nome que diz ao plugin que parte tem de ligar.

### Linhas das definições

Só à mão. O rápido e o instalador já as juntam.

Assim a janela APP do Ground Radar fica fechada em Faro.

| Ficheiro | Onde | O que escrever |
|---|---|---|
| `GRpluginSettingsLocal.txt` (pasta do Ground Radar) | No fim | `[LPFR]` `Window_APP=1,0` |

### Ligar o plugin no EuroScope

Só no modo normal e à mão. O rápido já faz isto.

1. Abre o EuroScope e carrega em **OTHER SET** e depois em **Plug-ins...**
2. Carrega em **Load** e escolhe **LPFR-APP-Window.dll**.
3. Clica em **LPFR APP Window** na lista de cima. Em baixo, passa os ecrãs onde o queres ver (por exemplo, **Ground Radar display**) da lista **Forbidden to draw on types** para a lista **Allowed to draw on types**, com o botão **<<**.
4. Carrega em **Close**. Ao fechar o EuroScope, aceita guardar o perfil.

> [!TIP]
> Podes ter várias partes ligadas ao mesmo tempo: juntam-se sozinhas e não se atrapalham. Se quiseres todas de uma vez, usa o projeto **Radar-Tools**, que traz tudo num só ficheiro.

### Atualizar e tirar

**Atualizar:** abre o **LPFR-APP-Window-Quick.exe** da versão nova, ou fecha o EuroScope e instala por cima. As posições das janelas ficam guardadas.

**Tirar:** abre o **LPFR-APP-Window-Quick.exe** outra vez e responde **Sim**. À mão: em **OTHER SET** > **Plug-ins...**, escolhe **LPFR APP Window**, carrega em **Unload** e apaga o ficheiro. O EuroScope volta a ficar como estava.

## A janela

### A janela APP

![A janela APP](images/lpfr-app-window-numbered.png)

| N.º | O que é |
|---|---|
| **1** | **-** e **+** fazem zoom. **X** fecha. |
| **2** | Etiqueta: clica no indicativo para abrir o menu. Arrasta para a mudar de sítio. |
| **3** | Mapa: arrasta para mover, roda do rato para o zoom. |
| **4** | Puxa para mudar o tamanho. |

### O menu do voo

| O que se vê | Significado |
|---|---|
| **Assume / Refuse** | Assumir, ou recusar o que te estão a passar. |
| **Trans ...** | Passar ao órgão seguinte. |
| **Man Tfr** | Escolher a quem passar. |
| **Free** | Largar o voo. |
| **FPL** | Abrir o plano de voo. |
| **Stand** | Escolher a stand. |

## Passo a passo

### Abrir e fechar

1. Escreve `.LFRAPP` e carrega em <kbd>Enter</kbd>. A janela aparece.
2. Arrasta a barra de título para o sítio onde a queres.
3. Da próxima vez abre no mesmo sítio, aberta ou fechada como a deixaste.

### Assumir um avião

1. Clica no indicativo.
2. Clica em **Assume**.

### Mudar a stand

1. Clica na stand, ou em **Stand** no menu.
2. Anda na lista com a roda do rato. As ocupadas dizem por quem.
3. Clica na que queres. **AUTO** volta à escolha automática.

## Comandos

| Comando | O que faz |
|---|---|
| `.LFRAPP` | Abre ou fecha a janela. |
| `.LFRTIDY` | Arruma as janelas do radar de solo. |

## Se algo correr mal

| Problema | O que fazer |
|---|---|
| Não aparece nada no radar. | Em **OTHER SET** > **Plug-ins...** confirma que o ecrã que estás a usar está na lista **Allowed to draw on types**. |
| O EuroScope diz que não consegue carregar o plugin. | Botão direito no ficheiro `.dll` > **Propriedades** > visto em **Desbloquear** > **OK**. O Windows bloqueia ficheiros que vêm da internet. |

Se nada disto resolver, abre um **Issue** na página do projeto (https://github.com/pmlgdfp/LPFR-APP-Window/issues) e diz a versão do EuroScope, o que fizeste e o que apareceu. Uma imagem do ecrã ajuda muito.

## Código

O código está em [`src`](src). Todas as ferramentas saem do mesmo código: o nome da DLL diz que parte se liga (a tabela está em `core/parts.h`).

Para compilar: Python 3 com `pip install ziglang`, o ficheiro `EuroScopePlugIn.h` (ficheiros de desenvolvimento de plugins do EuroScope) na pasta `src/inc`, e depois

```
bash src/build.sh LPFR-APP-Window
```

Os instaladores estão em [`installer`](installer) (NSIS). O [`plugon.cpp`](installer/plugon.cpp) é o que liga os plugins nos perfis do EuroScope.

## Licença

GPL-3.0: [LICENSE](LICENSE). O trabalho de outras pessoas está em [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). Só para simulação de voo.
