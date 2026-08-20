# 📊 Desempenho Acadêmico: Como Hábitos Diários Impactam as Notas
 
Análise exploratória de dados sobre a relação entre hábitos de estudo, sono, uso de redes sociais e saúde mental com o desempenho de **1.000 estudantes** em provas.
 
**Stack:** Python · Pandas · DuckDB (SQL) · Seaborn / Matplotlib
 
---
 
## 🔍 Insights
 
### Horas de estudo é o fator que mais explica a nota
 
Correlação de **0,83** com `exam_score` — se mostra a variável mais relevante do dataset.
 
![Correlação entre hábitos e notas](project-images/01-correlacao-heatmap.png)
 
Quem estuda **mais de 5h/dia** tira em média **90,8 pontos**, contra **45,6 pontos** de quem estuda **menos de 2h/dia** — praticamente o dobro. Esse número foi validado com uma query SQL via DuckDB, chegando nesse resultado.
 
![Estudo vs nota](project-images/02-media-por-hora-estudo.png)
 
### 2. Redes sociais: a maioria dos alunos usa entre 2h e 4h por dia
 
![Distribuição de tempo em redes sociais](project-images/03-dist-redes-sociais.png)
 
E esse tempo tem, sim, relação com a nota: o grupo que mais usa redes sociais apresenta médias visivelmente mais baixas (correlação de **-0,17**, assim como o Netflix).
 
![Notas por tempo de redes sociais](project-images/04-notas-por-redes-sociais.png)
 
### 3. Hábitos saudáveis também pesam
 
Saúde mental (correlação de **0,32**) e frequência de exercício físico (**0,16**) apresentam relação positiva com a nota — mais fraca que estudo, mas consistente.
 
![Exercício físico vs nota](project-images/05-exercise-frequency.png)
![Saúde mental vs nota](project-images/06-mental-health-rating.png)
![Qualidade da alimentação vs nota](project-images/07-diet-quality.png)
 
## 📌 Resumo
 
| Fator | Correlação com a nota | Direção |
|---|---|---|
| Horas de estudo | 0,83 | ⬆️ forte |
| Saúde mental | 0,32 | ⬆️ moderada |
| Exercício físico | 0,16 | ⬆️ fraca |
| Sono | 0,12 | ⬆️ fraca |
| Frequência nas aulas | 0,09 | ⬆️ fraca |
| Netflix | -0,17 | ⬇️ fraca |
| Redes sociais | -0,17 | ⬇️ fraca |
 
## 🚀 Como rodar
 
```bash
git clone https://github.com/grazysmelo/desempenho_academico.git
cd desempenho_academico
pip install pandas seaborn matplotlib duckdb notebook
jupyter notebook notebook.ipynb
```
 
## 👩‍💻
 
**Graziele Melo** —  [LinkedIn](https://linkedin.com/in/graziele-melo) | [GitHub](https://github.com/grazysmelo)
 