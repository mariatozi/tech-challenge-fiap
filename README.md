# Tech Challenge FIAP

## Colaboradores do Projeto

- **Gabriel Lopes Guimarães** - [GitHub](https://github.com/Gabriel-lgui)
- **Lucas Muniz Vieira Souto** - [GitHub](https://github.com/Zenny-152)
- **Marcos Pinheiro Moura** - [GitHub](https://github.com/newcocas)
- **Maria Luiza Assumpção Tozi** - [GitHub](https://github.com/mariatozi)
- **Saulo Roberto de Sena** - [GitHub](https://github.com/senasaulo)

## Documentação

[Visualizar ou baixar o PDF](docs/TechChallenge.pdf)


## Estrutura

```
tech-challenge-fiap/
├── src/tech_challenge/      # Código-fonte principal (pacote Python)
│   └── main.py              # Ponto de entrada
├── scripts/                 # Scripts avulsos (ETL, automações, etc.)
├── notebooks/
│   ├── TechC1_Treinamento_Modelos.ipynb  # Modelos tradicionais
│   └── TechC1_Imagens.ipynb              # Deep Learning
├── outputs/
├── data/                    # Dados locais (ignorados pelo git)
├── tests/                   # Testes (pytest)
├── requirements.txt         # Dependências
├── Dockerfile
├── compose.yaml
├── .gitignore
└── .dockerignore
```

## Rodando localmente

```bash
python -m venv .venv
.venv\Scripts\activate        # Windows
python.exe -m pip install --upgrade pip
pip install -r requirements.txt
set PYTHONPATH=src            # Windows (Linux/Mac: export PYTHONPATH=src)
python -m tech_challenge.main
```

## Rodando Treino de Imagens Localmente (Nova Janela de Terminal - Windows)
```bash
jupyter nbconvert --to script notebooks/TechC1_Imagens.ipynb --output TechC1_Imagens.py
Rename-Item -Path "notebooks\TechC1_Imagens.py.txt" -NewName "TechC1_Imagens.py"
Start-Process cmd -ArgumentList '/k "set PYTHONPATH=src && .venv\Scripts\activate && python notebooks/TechC1_Imagens.py"'
```
## Rodando Treinamento de Modelos Localmente (Nova Janela de Terminal — Windows)

```powershell
jupyter nbconvert --to script notebooks/TechC1_Treinamento_Modelos.ipynb --output TechC1_Treinamento_Modelos.py
Rename-Item -Path "notebooks\TechC1_Treinamento_Modelos.py.txt" -NewName "TechC1_Treinamento_Modelos.py"
Start-Process cmd -ArgumentList '/k "set PYTHONPATH=src && .venv\Scripts\activate && python notebooks/TechC1_Treinamento_Modelos.py"'
```

## Rodando os treinamentos com Docker Compose

### Construir a imagem

```bash
docker compose build
```

### Treinamento dos modelos

Executa Regressão Logística, Random Forest, XGBoost e a comparação dos modelos:

```bash
docker compose run --rm treinamento \
  jupyter nbconvert --execute --to notebook \
  --ExecutePreprocessor.timeout=-1 \
  --output-dir=/app/outputs \
  /app/notebooks/TechC1_Treinamento_Modelos.ipynb
```

### Treinamento de imagens

Executa os modelos MobileNet, ResNet50 e EfficientNet:

```bash
docker compose run --rm treinamento \
  jupyter nbconvert --execute --to notebook \
  --ExecutePreprocessor.timeout=-1 \
  --output-dir=/app/outputs \
  /app/notebooks/TechC1_Imagens.ipynb
```

Os notebooks executados serão gravados na pasta local outputs/.

Os arquivos da pasta data/ ficam disponíveis no container em /app/data como somente leitura.

### Após alterar o código, os notebooks ou o arquivo requirements.txt, reconstrua a imagem:

```bash
docker compose build
```

Para interromper um treinamento em execução, pressione Ctrl+C.

### Para remover a rede e outros recursos criados pelo Compose:

```bash
docker compose down
```

## Executar a Tela do Médico localmente no Windows

Tenha o Python 3.12 e o Ollama instalados. Na primeira execução, abra o
PowerShell na raiz do projeto e prepare o ambiente:

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt "scikit-learn==1.7.2" "xgboost==3.4.1"
```

Com o Ollama aberto, baixe o modelo de texto uma vez:

```powershell
ollama pull llama3.2:3b
```

Para iniciar a aplicação, execute na raiz do projeto:

```powershell
.\iniciar_tela.cmd
```

Abra [http://127.0.0.1:8501](http://127.0.0.1:8501). Para usar outro modelo
já instalado no Ollama, defina `$env:OLLAMA_MODEL` na mesma janela do
PowerShell antes de executar o script.

## Usar ou exportar os modelos da Fase 1

Se a pasta `artifacts/` já contém os modelos exportados, use esses
arquivos na interface. Para gerar os artefatos, abra o notebook
correspondente:

- `notebooks/TechC1_Treinamento_Modelos.ipynb` exporta Regressão Logística,
  Random Forest e XGBoost.
- `notebooks/TechC1_Imagens.ipynb` exporta MobileNet, ResNet50 e
  EfficientNetB0.

Os dois notebooks já têm uma célula de exportação no final. Se os modelos
estiverem na memória do mesmo kernel, execute essa célula. Em uma sessão
nova, execute o notebook inteiro. Os artefatos são gravados em
`artifacts/`. Use no Streamlit as mesmas versões de scikit-learn e
XGBoost usadas na exportação dos modelos tabulares e uma versão do
TensorFlow compatível com os modelos de imagem.

Na tela, selecione um classificador tabular e preencha os campos da
Fase 1. Para executar um modelo de imagem, selecione a rede e envie
um JPEG do conjunto de teste. Marque a confirmação de dados fictícios
e clique em **Gerar rascunho para revisão médica**.

A tela exibe as classes e os escores experimentais antes do rascunho.
O Ollama recebe a ficha e as previsões disponíveis para gerar o texto
de apoio à revisão. Se nenhum classificador for selecionado, o rascunho
usa somente os dados da ficha. Para verificar a integração, compare a
classe e o escore exibidos com a saída do notebook para a mesma entrada.
