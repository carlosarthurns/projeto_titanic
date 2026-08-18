# 🚢 Titanic - Machine Learning

Projeto de classificação binária para prever a sobrevivência de passageiros do Titanic, desenvolvido como primeiro projeto completo de Machine Learning.

---

## Sobre o Projeto

O objetivo é prever se um passageiro sobreviveu ou não ao naufrágio do Titanic, com base em características como idade, sexo, classe e tarifa paga. O dataset utilizado é o da competição [Titanic - Machine Learning from Disaster](https://www.kaggle.com/competitions/titanic) do Kaggle.

---

## Etapas do Projeto

 - Análise Exploratória de Dados (EDA)
 - Limpeza e Tratamento de Dados
 - Feature Engineering
 - Pré-processamento
 - Modelagem
   
Foram testados três modelos de classificação:

| Modelo | Acurácia (validação) |
|---|---|
| Regressão Logística | ~82% |
| Random Forest | ~82% |
| XGBoost | **~85%** ✅ |

O melhor resultado foi obtido com **XGBoost**.

---

## Tecnologias Utilizadas

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

## Principais Insights da EDA

- **Sexo** foi a feature mais determinante: mulheres sobreviveram muito mais que homens
- **Classe** teve forte impacto: passageiros de 1ª classe tiveram taxa de sobrevivência muito maior
- **Ter cabine registrada** (`HasCabin`) apresentou correlação positiva com sobrevivência (+0.31)
- **Fare** e **Pclass** têm alta correlação entre si (-0.66), indicando multicolinearidade
- O dataset é desbalanceado: ~62% não sobreviveram e ~38% sobreviveram
