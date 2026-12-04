<p align="center">
  <img src="projeto-jogo1.8/assets/titulo.png" alt="Guitarra Herói" width="500">
</p>

<p align="center">
  Jogo de ritmo no estilo <i>Guitar Hero</i>, feito em Python com Pygame.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white" alt="Python 3.11">
  <img src="https://img.shields.io/badge/Pygame-2.x-green" alt="Pygame">
  <img src="https://img.shields.io/badge/OpenCV-vídeo%20de%20fundo-5C3EE8?logo=opencv&logoColor=white" alt="OpenCV">
</p>

---

## Sobre

As notas caem em 4 pistas e o jogador precisa apertar a tecla certa quando a nota passa pela barra de ativação. Cada música tem vídeo de fundo próprio, e o ritmo das notas é calculado a partir do BPM da música.

## Funcionalidades

- **8 músicas** com vídeo de fundo, cada uma com BPM, acordes e contratempos próprios
- **3 dificuldades**: fácil, médio e difícil
- **Notas geradas pelo BPM**: a velocidade de queda e o intervalo entre notas saem do BPM da música
- **Acordes** (duas notas ao mesmo tempo) e **contratempos** (nota extra meia batida depois), sorteados por chance definida em cada música
- **Feedback visual**: efeito de fogo na pista ao acertar a nota
- **Tela final** com acertos, erros e aproveitamento (%)

## Como rodar

Pré-requisito: Python 3.11 ou mais recente.

```bash
git clone https://github.com/Boarreto/Guitarra-Heroi-1.8.git
cd Guitarra-Heroi-1.8/projeto-jogo1.8
pip install pygame opencv-python numpy
python src/main.py
```

> Rode o jogo de dentro da pasta `projeto-jogo1.8`: os caminhos dos assets (`assets/...`) são relativos a ela.

## Controles

| Tecla | Ação |
|-------|------|
| `A` | Nota verde |
| `S` | Nota vermelha |
| `D` | Nota amarela |
| `F` | Nota azul |
| `ESC` | Volta ao menu |

**Menu:** número da música (`1`–`8`), depois a dificuldade (`1` fácil, `2` médio, `3` difícil).

**Fim da música:** `R` reinicia, `N` escolhe nova música, `ESC` fecha o jogo.

## Dificuldades

| Dificuldade | Ritmo das notas | Acordes | Contratempos |
|-------------|-----------------|---------|--------------|
| Fácil | metade do BPM, intervalo dobrado | não | 10% de chance |
| Médio | BPM da música | sim | chance da música |
| Difícil | dobro do BPM | sim | chance da música |

## Estrutura

```
projeto-jogo1.8/
├── assets/            # imagens, músicas e vídeos de fundo
└── src/
    ├── main.py              # loop do jogo, classe Hit e spawn das notas
    ├── menu.py              # menu de músicas, dificuldade e tela final
    ├── hud.py               # contadores de acertos/erros e desenho do HUD
    ├── coletaneamusicas.py  # classe abstrata Musica e uma subclasse por música
    ├── tempo.py             # cálculos de BPM, velocidade de queda e spawn
    ├── video_utils.py       # leitura dos vídeos de fundo com OpenCV
    └── var.py               # constantes e configurações
```

## Conceitos aplicados

- **POO**: classe abstrata `Musica` (`ABC`) com herança e polimorfismo, já que cada música define seu próprio `get_fundo()` e `__str__()`
- **Encapsulamento**: contadores de acertos e erros usam `@property`
- **Game loop com delta time** (`dt`), então a velocidade das notas não depende do FPS
- **Vídeo como textura**: frames do OpenCV convertidos em `pygame.Surface`
