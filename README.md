# Um robô que enxerga a tela

Aula prática de **automação de desktop com Python, VS Code e OpenCV**
(Prof. Augusto César · IFAL Maceió).

Slides: https://augustomaceio.github.io/slides/teipi/automa-desktop.html

O robô acha o editor de texto na tela, clica nele, escreve um relatório e
fotografa a tela, com planos B e uma tecla de emergência (Esc).

## Preparar o ambiente

Python 3.10+ e VS Code com a extensão Python.

```bash
# Windows
python -m venv .venv
.venv\Scripts\activate

# macOS / Linux
python3 -m venv .venv
source .venv/bin/activate

pip install -r requirements.txt
python teste.py
```

Use `opencv-python` (não o `-headless`): a aula abre janelas do OpenCV.

## Arquivos

| Arquivo | Cenário |
|---|---|
| `visao.py` | Funções de visão usadas em toda a aula |
| `teste.py` | Confere a instalação (captura e fator de escala) |
| `01_posicao_fixa.py` | 1 · A posição fixa quebra |
| `02_indicacao.py` | 1 · Posição por indicação (F8) |
| `03_teclado.py` | 2 · O texto vai para a janela errada |
| `04_referencia.py` | 3 · Recortar a imagem de referência |
| `05_localizar.py` | 3 · Template matching e limiar |
| `06_esperar.py` | 4 · Espera com limite de tempo |
| `07_multiescala.py` | 5 · Template matching multiescala |
| `08_alvo_verde.py` | 6 · Botão verde de teste |
| `09_localizar_cor.py` | 6 · Detecção por cor (HSV) |
| `10_projeto.py` | Projeto final: plano B em cadeia + Esc |

## Segurança

O robô controla o computador de verdade. Para parar: `Ctrl+C` no terminal
ou `Esc` nos scripts que usam essa tecla. Use a escala de tela em 100%.
No macOS, libere Acessibilidade e Gravação de Tela; no Linux, use X11.
