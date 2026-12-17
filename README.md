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

## Tela do Médico com Ollama no Windows

Com as dependências do projeto instaladas no ambiente Python, inicie o Ollama.
Se o aplicativo do Ollama já estiver aberto, o serviço local deve estar disponível.
No PowerShell, na raiz do repositório:

```powershell
ollama pull llama3.2:3b
$env:PYTHONPATH = "src"
python -m streamlit run streamlit_app.py --server.address=127.0.0.1
```

Para usar outro modelo local instalado, defina `$env:OLLAMA_MODEL` antes de iniciar a tela.
O rascunho usa a ficha preenchida e funciona de forma independente do classificador.
O escore experimental aparece quando o artefato de classificação está disponível.

## Entrega integrada da Fase 1

A partir da raiz da solução no Windows, adicione uma célula ao final de cada
notebook e execute a célula na sessão onde os modelos já foram treinados. Se a
sessão foi encerrada sem exportação, execute o treinamento original para
recriar os modelos.

No notebook tabular:

```python
%run scripts/exportar_tabulares.py
exportar_tabulares(best_model, modelo_rf, best_xgb)
```

No notebook de imagens:

```python
%run scripts/exportar_imagens.py
exportar_imagens(model_mobilenet, model_resnet, model_efficientnet, class_to_idx)
```

Se o diretório atual do kernel for `notebooks`, use `%run ../scripts/...`
em vez de `%run scripts/...`. Use no Streamlit as mesmas versões de
scikit-learn, XGBoost e TensorFlow usadas para exportar os modelos. Carregue
somente artefatos gerados pela equipe.

Com a .venv disponível e o Ollama aberto, rode `./iniciar_tela.cmd` no PowerShell.
Na ficha, selecione o classificador tabular e preencha os campos da Fase 1.
Para analisar uma imagem, selecione a rede e envie um JPEG do conjunto de teste.
As previsões são exibidas antes do rascunho e enviadas ao Ollama como saídas
experimentais separadas. Compare a classe e o escore de cada modelo com a
mesma entrada no notebook.
