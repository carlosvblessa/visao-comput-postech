# POSTECH MLE - Módulo 4: Visão Computacional

Conjunto de notebooks, imagens de apoio e slides utilizados nas aulas de Visão Computacional do curso de Machine Learning Engineering da POSTECH. O material cobre desde manipulação básica de pixels até detecção de bordas, linhas e faces com OpenCV, sempre acompanhado das apresentações oficiais do módulo.

## Estrutura
- `aula_1.ipynb` / `aula_1.html`: notebook convertido do HTML original com operações fundamentais (separação de canais, inversão, recorte, rotação, translação, ajustes de cor e ruído). O HTML fica registrado dentro do notebook para referência rápida.
- `aula_2.ipynb` / `aula_2.html`: continuação prática com segmentação, máscaras, localização de objetos, Canny, Transformada de Hough e uso de classificadores Haar. Também mantém o HTML original em um `<details>`.
- `aula 1 - fundamentos.pdf` a `aula 5 - multimodais.pdf`: versões em PDF das cinco aulas (Fundamentos, Processamento, Interpretação, Generativo e Multimodais). Use-as como roteiro de teoria/suporte em sala.
- `image1.png`, `orange*.png`, `face.png`, `people.png`, `boxed.png`, `canny.png`, `mascarado*.png`, `original*.png`, `position.png`, `grayg.png`, `hough.png`, `haarg.png`, `haarp.png`: outputs e imagens de entrada utilizadas pelos notebooks. Todos os caminhos são relativos à raiz da pasta.
- `haarcascade_frontalface_alt.xml`, `haarcascade_eye.xml`: classificadores pré-treinados necessários para os exemplos de detecção de rostos e olhos.
- `requirements.txt`: dependências mínimas (Matplotlib, NumPy, OpenCV e componentes básicos do Jupyter).
- `venv/`: ambiente virtual opcional (não é necessário, pode ser recriado do zero via `requirements.txt`).

## Conteúdo das aulas
- **Aula 01 – Fundamentos de imagem digital:** revisão de cores RGB vs. canais individuais, criação de composições, inversão, recortes, rotações/translações e manipulação de ruído para demonstrar operações matriciais básicas em imagens.
- **Aula 02 – Processamento de imagens:** construção de pipelines com máscaras HSV, escolha de limiares, criação de *bounding boxes*, contagem de blobs, detecção de bordas com Canny, extração de linhas com Hough e introdução aos detectores Haar para rostos/olhos.
- **Aula 03 – Interpretação:** conteúdo disponível nos slides (`aula 3 - interpretação.pdf`) focando métricas, pipelines de visão e leitura semântica de cenas.
- **Aula 04 – IA Generativa aplicada à visão:** guia conceitual sobre stable diffusion, controle de estilos e integração com fluxos de visão computacional (ver `aula 4 - generativo.pdf`).
- **Aula 05 – Modelos multimodais:** panorama sobre CLIP, BLIP e arquiteturas que combinam texto e imagem, com exercícios propostos nos slides (`aula 5 - multimodais.pdf`).

## Requisitos e preparação
- Python 3.10+.
- Bibliotecas listadas em `requirements.txt`:
  - `matplotlib`
  - `numpy`
  - `opencv-python`
  - `jupyter_client`
  - `jupyter_core`
- Jupyter Lab/Notebook para executar os `.ipynb`.

### Setup rápido (venv + pip)
```bash
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
python -m pip install --upgrade pip
pip install -r requirements.txt
```

## Como executar os exemplos
1. Ative o ambiente virtual (se estiver usando) e abra Jupyter:
   ```bash
   jupyter lab  # ou jupyter notebook
   ```
2. Carregue `aula_1.ipynb` ou `aula_2.ipynb` e execute as células sequencialmente. As imagens de entrada estão todas na mesma pasta, portanto nenhuma alteração de caminho é necessária.
3. Para repetir o fluxo completo:
   - Verifique se `image1.png` (250×250) e os demais `*.png` permanecem no diretório.
   - Confirme que os arquivos Haar (`haarcascade_*.xml`) estão acessíveis; os notebooks usam caminhos relativos (`./haarcascade_frontalface_alt.xml`).
4. As versões HTML podem ser abertas no navegador caso queira apenas revisar o resultado final sem rodar código.

## Dicas e boas práticas
- Caso substitua alguma imagem, mantenha o mesmo nome e dimensão esperada ou ajuste as células de reshape/máscaras para evitar erros de `ValueError`.
- Os limiares de segmentação e Canny foram definidos para as imagens de exemplo. Ajuste `threshold`, `minLineLength` e `maxLineGap` conforme o novo conteúdo.
- Se os classificadores Haar não carregarem, garanta que está executando a partir da raiz da pasta (ou atualize os caminhos no notebook).
- Para demonstrações ao vivo, desabilite a criação de múltiplas janelas Matplotlib e use `imshow` embutido no notebook para reduzir ruído visual.

## Licença
Material educacional destinado ao curso de Machine Learning Engineering da POSTECH. Respeite os termos e políticas definidos pela instituição ao reutilizar o conteúdo.
