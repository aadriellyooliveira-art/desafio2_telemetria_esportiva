# 🏁 Telemetria Esportiva — Simulador Online

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Análise_de_Dados-150458?logo=pandas&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-Visualização-3F4F75?logo=plotly&logoColor=white)
![Colab](https://img.shields.io/badge/Google_Colab-Notebook-F9AB00?logo=googlecolab&logoColor=white)
![Status](https://img.shields.io/badge/Status-Concluído-2ea44f)

**Autora:** Adrielly Oliveira · equipe Álvaro Corrêa, Marcos M1, Roberta S3 e Adrielly

Análise exploratória de dados de telemetria de uma liga de automobilismo virtual, com foco em **desempenho**, **consistência de ritmo** e **gestão de combustível**, para apoiar a direção esportiva nas regras de pit-stop e no balanceamento de categorias.

## 🎯 Objetivo

Responder a três perguntas de negócio:

1. Os pilotos são consistentes ou apenas rápidos em média?
2. Em que momento da corrida existe risco de pane seca? Qual a janela ideal de pit-stop?
3. As categorias (`kart`, `formula_sim`, `stock_sim`, `rally_sim`) estão equilibradas?

## 📁 Estrutura do repositório

```
├── README.md
├── dados/
│   ├── pilotos.csv                          # 10.800 pilotos
│   └── voltas.csv                           # 55.000 voltas
├── notebooks/
│   └── Desafio_telemetria_esportiva.ipynb   # análise completa (etapas 1 a 4)
└── relatorio/
    └── Relatorio_Executivo_Telemetria_Esportiva_Adrielly.pdf
```

## 🗂️ Bases de dados

| Arquivo | Linhas | Principais colunas |
|---|---|---|
| `pilotos.csv` | 10.800 | `piloto_id`, `equipe`, `categoria`, `pais` |
| `voltas.csv` | 55.000 | `piloto_id`, `corrida_id`, `numero_volta`, `tempo_volta_seg`, `velocidade_media_kmh`, `combustivel_restante_pct` |

Chave de ligação: `piloto_id`.

## 🛠️ Ferramentas

Python · Pandas · NumPy · Plotly (express e graph_objects) · Google Colab

## 🔎 Etapas da análise

1. **Raio-X e qualidade dos dados**: tipos, nulos, integridade de `piloto_id`, limites de volta (1–50) e combustível (0–100%).
2. **Análise estatística**: média, mediana, moda, desvio padrão, variância e amplitude; combustível por faixa de volta; comparação por categoria e equipe.
3. **Insights e recomendações**: consistência por piloto, janela de pit-stop e balanceamento.
4. **Diferencial**: histograma do tempo de volta com curva normal sobreposta.

## 📊 Principais números

- **55.000 voltas**, **3.000 corridas** e **10.739 pilotos** com telemetria (61 pilotos cadastrados não têm voltas registradas).
- Tempo de volta: média **75,04 s**, mediana **75,02 s**, desvio padrão **8,33 s**. A distribuição é praticamente simétrica (normal).
- Combustível: consumo de **~1,8 ponto percentual por volta**; **1.839 voltas** abaixo de 5% e **854** com tanque zerado, todas no fim da corrida.
- Diferença de tempo médio entre categorias: apenas **0,16 s**.

## 💡 Insights e recomendações

**1. Janela de pit-stop**
O risco de pane seca aparece só no fim da prova: o primeiro carro abaixo de 5% surge na volta 44.
➡️ Definir janela de abastecimento entre as **voltas 36 e 44**, com alerta na telemetria quando o carro ficar abaixo de 25%.

**2. Consistência vale mais que a média**
Dois pilotos com média de 75 s não são iguais: quem tem desvio padrão de 2 s é previsível; quem tem 10 s alterna voltas muito boas e muito ruins. Na base, só 18 pilotos têm desvio ≤ 2 s e 1.233 têm ≥ 10 s.
➡️ Usar o **desvio padrão individual** como critério de seleção e ranking de pilotos.

**3. Categorias já equilibradas**
Tempo médio e desvio padrão praticamente iguais entre as quatro categorias.
➡️ **Não aplicar** lastro ou restrição de potência por categoria agora; monitorar equipe a equipe.

## ⚠️ Limitações

- Cada piloto tem em média apenas ~5 voltas, o que torna o desvio padrão individual pouco robusto (foram considerados apenas pilotos com ≥ 5 voltas).
- Valores concentrados em 50,0 s (tempo mínimo) e 0,0% (combustível) indicam limites truncados na coleta.

## ▶️ Como executar

1. Abra o notebook em `notebooks/` no Google Colab.
2. Carregue os arquivos da pasta `dados/` (ou leia direto do GitHub pelo link *Raw*).
3. Execute todas as células em ordem.

## 👥 Equipe

Álvaro Corrêa · Marcos M1 · Roberta S3 · Adrielly
