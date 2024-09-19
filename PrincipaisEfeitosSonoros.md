# SoundPag - Efeitos Sonoros

Este projeto é uma página em Flutter dedicada à reprodução de efeitos sonoros para um jogo. Os sons são acionados através de botões que permitem ao usuário ouvir diferentes efeitos.

<img src="https://github.com/MariSantiago0/Tapper_ProjetoFlutter/blob/main/imgsreadme/efeitosSonoros.png">


## Estrutura do Código

### Dependências

- `audioplayers`: Utilizado para a reprodução de áudio.

### Classes

- **SoundPag**: Classe principal que contém a lógica e a interface da página de efeitos sonoros.

### Estado

- **_SoundPagState**: Classe de estado que gerencia a reprodução de áudio.
  - **player**: Instância de `AudioPlayer` para gerenciar a reprodução de som.

### Métodos

- **initState()**: Inicializa o `AudioPlayer`.
- **_runAudio(String path)**: Reproduz o som `tip_appear.mp3`.
- **_runAudio1(String path)**: Reproduz o som `tune_win.mp3`.
- **_runAudio2(String path)**: Reproduz o som `sfx_fill1.mp3`.
- **dispose()**: Libera recursos do `AudioPlayer`.

### Interface

- Um `AppBar` personalizado com um fundo vermelho.
- Uma lista de botões que reproduzem diferentes efeitos sonoros:
  - **Tip Appear**
  - **Win Level Tune**
  - **Fill Beer**


