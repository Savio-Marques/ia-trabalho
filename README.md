# Assistente da UFC

Trabalho final de Inteligência Artificial (UFC). Um classificador de tema treinado com trechos dos sites oficiais da UFC, usado por um assistente que responde com o trecho oficial mais relevante e o link de origem.

> **Vídeo de Apresentação — [Projeto Final IA (Assistir no YouTube)](https://www.youtube.com/watch?v=H7D7PEmZrqg)**
>
> [![Projeto Final IA - Assistir no YouTube](https://img.youtube.com/vi/H7D7PEmZrqg/hqdefault.jpg)](https://www.youtube.com/watch?v=H7D7PEmZrqg)

- [docs/DATASHEET.md](docs/DATASHEET.md): documentação formal do dataset final (coleta, rotulagem, Kappa, splits sem vazamento, LGPD e verificação de ausência de dataset público).

## Como rodar na sua máquina

### Pré-requisitos
- **Python 3.10+**
- **Git**

### 1. Início rápido (interface do assistente em Gradio)

Para testar o assistente localmente, **não é necessário rodar o scraping nem baixar o modelo do spaCy**: `data/dataset.csv`, `data/faq_perguntas.csv` e `modelos/baseline.joblib` já vêm prontos no repositório.

**Windows (PowerShell):**
```powershell
git clone https://github.com/Savio-Marques/ia-trabalho.git
cd ia-trabalho
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python src/app.py
```

**Linux / macOS:**
```bash
git clone https://github.com/Savio-Marques/ia-trabalho.git
cd ia-trabalho
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python src/app.py
```

Depois de iniciar, acesse **http://127.0.0.1:7860** no navegador (a primeira inicialização leva ~20–25 s enquanto carrega o Gradio e o classificador).

- Por padrão, `src/app.py` usa `modelos/bertimbau/` se a pasta existir; caso contrário, usa automaticamente `modelos/baseline.joblib`.

### 2. Como usar o modelo principal (BERTimbau)

Os pesos do **BERTimbau** (`modelos/bertimbau/`, ~420 MB) não ficam versionados no GitHub pelo limite de tamanho. Para treinar/baixar e usar o modelo principal na sua máquina:

1. Abra o notebook direto no Google Colab (GPU T4 gratuita):
   [Abrir `03_bertimbau.ipynb` no Google Colab](https://colab.research.google.com/github/Savio-Marques/ia-trabalho/blob/main/notebooks/03_bertimbau.ipynb)
2. Execute todas as células (no Colab, ative GPU em *Ambiente de execução → Alterar tipo de ambiente de execução → GPU T4*).
3. Ao final, o notebook gera e baixa `bertimbau.zip`. Descompacte-o na **raiz do projeto** (para criar `modelos/bertimbau/`).
4. Rode `python src/app.py` novamente — o assistente detectará o BERTimbau automaticamente.

### 3. Como rodar os notebooks localmente

Com o ambiente virtual `.venv` ativado, instale o Jupyter e abra o JupyterLab:

**Windows (PowerShell):**
```powershell
pip install jupyter
jupyter lab
```

**Linux / macOS:**
```bash
pip install jupyter
jupyter lab
```

Para testar `notebooks/03_bertimbau.ipynb` localmente sem GPU usando uma amostra minúscula:
- **Windows (PowerShell):** `$env:SMOKE="1"; jupyter lab`
- **Linux / macOS:** `SMOKE=1 jupyter lab`

### 4. Pipeline completo (opcional — scraping e anonimização)

Só é necessário se você quiser refazer a coleta dos sites da UFC do zero. Além do `requirements.txt`, baixe o modelo em português do spaCy usado para mascarar nomes de pessoas:

```bash
python -m spacy download pt_core_news_md
```

| passo | comando | entrada → saída |
|-------|---------|-----------------|
| 1. Raspar os sites | `python src/scraper.py` | `data/raw/seeds.csv` → `data/raw/paginas.jsonl` |
| 2. Gerar trechos pré-rotulados | `python src/trechos.py` | `paginas.jsonl` + `data/raw/regras_tema.csv` → `data/trechos.csv`, `data/faq_perguntas.csv` |
| 3. Gerar a planilha de revisão | `python src/planilha.py` | `trechos.csv` → `data/rotulagem.xlsx` |
| 4. Revisão e rotulagem | `rotulagem.xlsx` + `faq_perguntas.csv` | `rotulagem.xlsx` revisada (1.794 trechos + 199 kappa + 395 FAQs) |
| 5. Consolidar | `python src/consolidar.py --fundir estagio=vida_academica --remover outros` | `rotulagem.xlsx` → `data/dataset.csv` (1.685 trechos, 8 temas) + `resultados/rotulagem_resumo.json` |

> Os passos 1 a 5 já foram executados e congelados. `data/raw/paginas.jsonl` **não vai para o repositório** por conter nomes de pessoas (LGPD). **Não rode o passo 3 com `--forcar`**, pois isso sobrescreve a planilha revisada.

## Modelos e avaliação

| passo | onde | o que faz |
|-------|------|-----------|
| 6. Separar treino/validação/teste | `python src/prepare.py` | `data/splits/` (por página, sem vazamento). Hashes `sha256`: `train=493baceca43a`, `val=6c7b8b61630f`, `test=43cece03c127` |
| 7. Análise exploratória (EDA) | `notebooks/01_eda.ipynb` | contagens por tema, auditoria LGPD, tamanho dos trechos → `resultados/eda_*.png` |
| 8. Baseline | `notebooks/02_baseline.ipynb` | TF-IDF + Regressão Logística (`C=1`) → `modelos/baseline.joblib` |
| 9. BERTimbau | `notebooks/03_bertimbau.ipynb` (**Colab GPU T4**) | fine-tuning (`lr=2e-5`, 4 épocas) → `modelos/bertimbau/` |
| 10. Avaliação com perguntas reais | `notebooks/04_avaliacao.ipynb` | avaliação em 394 FAQs, busca (`acerto@1`/`acerto@3`), limiar τ = `0.40` |
| 11. Assistente | `python src/app.py` | interface Gradio em http://127.0.0.1:7860 (BERTimbau se existir, senão baseline) |

## Resultados principais (splits revisados)

| Avaliação | Modelo / Métrica | Macro-F1 | Acurácia |
|-----------|------------------|---------:|---------:|
| Trechos — Teste (`n=241`) | Baseline (TF-IDF + Reg. Logística) | 0,901 | 89,2% |
| Trechos — Teste (`n=241`) | **BERTimbau base (`lr=2e-5`)** | **0,910** | **91,3%** |
| Perguntas de FAQ (`n=394`) | BERTimbau (domínio cruzado) | 0,448 | 63,2% |
| Rotulagem (Kappa de Cohen) | 181 trechos às cegas (pós-congelamento) | **0,858** | — |

Métricas completas, matrizes de confusão, análise de erros e gráficos ficam em `resultados/`.
