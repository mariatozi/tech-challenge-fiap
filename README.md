# Tech Challenge FIAP

## Colaboradores do Projeto

- **Gabriel Lopes Guimarães** - [GitHub](https://github.com/Gabriel-lgui)
- **Lucas Muniz Vieira Souto** - [GitHub](https://github.com/Zenny-152)
- **Marcos Pinheiro Moura** - [GitHub](https://github.com/newcocas)
- **Maria Luiza Assumpção Tozi** - [GitHub](https://github.com/mariatozi)
- **Saulo Roberto de Sena** - [GitHub](https://github.com/senasaulo)

## Documentação

[Visualizar ou baixar o PDF](docs/TechChallenge.pdf)


## Sobre o projeto

A Fase 1 treina modelos tabulares e de imagem para o estudo de osteoporose.
A Fase 2 usa esses modelos na Tela do Médico, uma aplicação Streamlit
que recebe a ficha e usa o Ollama para gerar um rascunho para revisão médica.

Use fichas fictícias e imagens de teste sem dados identificáveis.

## Estrutura do projeto

```text
tech-challenge-fiap/
├── streamlit_app.py
├── iniciar_tela.cmd
├── src/tech_challenge/
│   ├── clinical/                 # Preparação dos dados e inferência
│   └── llm/clinical_opinion.py    # Integração com o Ollama
├── scripts/
│   ├── exportar_tabulares.py
│   └── exportar_imagens.py
├── notebooks/
│   ├── TechC1_Treinamento_Modelos.ipynb
│   └── TechC1_Imagens.ipynb
├── artifacts/                     # Modelos exportados
├── outputs/                       # Notebooks executados
├── data/
├── docs/
├── tests/
├── requirements.txt
├── Dockerfile
└── compose.yaml
```

## Executar a aplicação com Docker Compose

Esta modalidade requer o perfil `entrega` no arquivo `compose.yaml`.

Abra o Docker Desktop e confirme que os modelos exportados estão em
artifacts/. Execute os comandos abaixo no PowerShell, na raiz do projeto.

```powershell
docker compose --profile entrega config --quiet
docker compose --profile entrega up -d --build aplicacao
docker compose --profile entrega ps -a
```

Abra [http://127.0.0.1:8501](http://127.0.0.1:8501) no navegador. Na
primeira execução, o serviço baixar-modelo baixa o llama3.2:3b e deve
terminar com Exited (0). O Streamlit inicia depois que o modelo
estiver disponível. O volume do Docker guarda o modelo para as
próximas execuções.

O Ollama roda no contêiner e usa a API local. Quem executa a entrega
precisa do Docker Desktop e dos artefatos do projeto, sem instalar o
Ollama diretamente no Windows ou configurar uma chave de API.

Acompanhe a inicialização com o comando abaixo.

```powershell
docker compose --profile entrega logs -f baixar-modelo aplicacao
```

Encerre a aplicação com o comando abaixo.

```powershell
docker compose --profile entrega down
```

## Executar a aplicação localmente no Windows

Esta opção usa Python e o Ollama instalados no Windows. Na raiz do
projeto, execute no PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

Com o Ollama aberto, execute os comandos abaixo.

```powershell
ollama pull llama3.2:3b
.\iniciar_tela.cmd
```

A tela abre em [http://127.0.0.1:8501](http://127.0.0.1:8501).
Para usar outro modelo local instalado, defina $env:OLLAMA_MODEL
na mesma janela antes de iniciar a aplicação.

## Modelos e artefatos da Fase 1

| Tipo | Modelo | Arquivo ou pasta em `artifacts/` |
|---|---|---|
| Tabular | Regressão Logística | `fase1_logistica.joblib` |
| Tabular | Random Forest | `fase1_random_forest.joblib` |
| Tabular | XGBoost | `fase1_xgboost.joblib` |
| Imagem | MobileNet | `fase1_mobilenet/` |
| Imagem | ResNet50 | `fase1_resnet50/` |
| Imagem | EfficientNetB0 | `fase1_efficientnet/` |

Distribua o projeto com os artefatos usados na demonstração. Para carregar
os modelos tabulares exportados nesta entrega, use scikit-learn==1.7.2
e xgboost==3.4.1. Para cada modelo de imagem, inclua a pasta exportada
completa, com classes.json, e use uma versão do TensorFlow compatível
com a exportação.

## Treinar e exportar os modelos

Os dois notebooks têm uma célula final de exportação. Se os modelos
já estiverem na memória do kernel, execute somente essa célula.
Em uma sessão nova, execute o notebook inteiro.

### Treinamento com Docker Compose

Para treinar Regressão Logística, Random Forest e XGBoost:

```powershell
docker compose run --build --rm treinamento jupyter nbconvert --execute --to notebook --ExecutePreprocessor.timeout=-1 --output-dir=/app/outputs /app/notebooks/TechC1_Treinamento_Modelos.ipynb
```

Para treinar MobileNet, ResNet50 e EfficientNetB0:

```powershell
docker compose run --build --rm treinamento jupyter nbconvert --execute --to notebook --ExecutePreprocessor.timeout=-1 --output-dir=/app/outputs /app/notebooks/TechC1_Imagens.ipynb
```

Os notebooks executados são gravados em outputs/ e os modelos
exportados ficam em artifacts/. O serviço de treinamento monta
data/ em /app/data para leitura.

### Treinamento local no Windows

Com as dependências instaladas na .venv, execute na raiz do projeto:

```powershell
.\.venv\Scripts\python.exe -m nbconvert --execute --to notebook --ExecutePreprocessor.timeout=-1 --output-dir=outputs --output=TechC1_Treinamento_Modelos_executado.ipynb notebooks\TechC1_Treinamento_Modelos.ipynb
```

```powershell
.\.venv\Scripts\python.exe -m nbconvert --execute --to notebook --ExecutePreprocessor.timeout=-1 --output-dir=outputs --output=TechC1_Imagens_executado.ipynb notebooks\TechC1_Imagens.ipynb
```

## Gerar o rascunho para revisão médica

1. Preencha uma ficha fictícia. A aplicação calcula o IMC quando há peso
   e altura e o campo de IMC informado fica em branco.
2. Para executar uma previsão tabular, selecione o classificador e
   preencha os campos específicos da Fase 1.
3. Para executar uma previsão de imagem, selecione a rede e envie um JPEG
   do conjunto de teste.
4. Marque a confirmação de dados fictícios e clique em
   **Gerar rascunho para revisão médica**.
5. Confira as classes e os escores exibidos e revise o rascunho.

### Como a previsão chega ao parecer

Os classificadores geram as classes e os escores experimentais. O Python
monta o resumo factual e os achados com os valores da ficha. O Ollama
recebe a ficha e as previsões disponíveis, identifica pontos de atenção,
prioriza perguntas de revisão e apresenta a interpretação e as
limitações do caso.

A aplicação valida a estrutura do retorno do Ollama e confere os IDs das
perguntas selecionadas. O profissional responsável revisa a interpretação
com base na ficha e nas previsões exibidas. A explicabilidade individual,
como contribuições SHAP por paciente, é uma etapa futura da integração.

## Validar a entrega

Use uma ficha e uma imagem de referência. Compare a classe e o escore
da tela com o retorno dos notebooks para as mesmas entradas. Teste
também o envio sem imagem e confira se a interpretação do rascunho
preserva os dados informados e identifica a origem das previsões.
