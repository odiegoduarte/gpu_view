# GPU View - Dashboard para KDE System Monitor
Dashboard de GPU para o System Monitor do KDE Plasma: uso, VRAM, temperatura, potência e clocks em tempo real.

![Preview](assets/preview.png)

Página personalizada para o **System Monitor** do KDE Plasma com uma dashboard completa da GPU em tempo real: uso, VRAM, temperatura, potência, clocks e histórico em gráficos coloridos.

Testado no Fedora 45 KDE, Plasma 6.8.4, RTX 5060 Ti.

## Download

- [KDE Store](https://store.kde.org/p/2384566/)
- [OpenDesktop](https://www.opendesktop.org/p/2384566/)

## Recursos

- Medidores de uso da GPU, VRAM, temperatura e potência
- Gráficos de atividade, clocks, temperatura e potência
- Card de detalhes com modelo da GPU, VRAM usada/total e clocks
- Cores distintas para cada métrica

## Requisitos

- KDE Plasma 6 com `plasma-systemmonitor`


## Personalização

Abra a página **GPU View** e clique em **Edit Page** para mudar títulos, sensores, cores, ranges e ordem das linhas/colunas.

## Observações

- O histórico dos gráficos começa a ser preenchido ao abrir o app (janela de 2 minutos).
- O plugin de GPU do KDE para NVIDIA não expõe fan speed nem encoder/decoder.
- Os sensores assumem uma única GPU (`gpu/gpu0`).

<br>