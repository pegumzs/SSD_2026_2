# MVP — Sistema de Apoio à Decisão para Triagem de Estresse Estudantil

**Aluno:** Pedro Augusto Augusto de Menezes Filho - Matrícula 180114425
**Disciplina:** Machine Learning & Deep Learning  
**Professor:** Prof. Dr. André Luiz Marques Serrano  
**Universidade de Brasília — UnB**  

---

## 1. Resumo Executivo

Este projeto apresenta um Sistema de Apoio à Decisão (SAD) voltado para a triagem e priorização de atendimento psicossocial de estudantes universitários. Utilizando a metodologia CRISP-DM, o trabalho integra a estatística multivariada clássica (baseada em Hair Jr.) com modelos de machine learning simplificados. 

O modelo preditivo final (Random Forest) alcançou um **AUC de 0.9824**. Na etapa prescritiva, ao aplicar uma matriz de custos assimétrica (onde ignorar um aluno em risco custa 30 vezes mais do que uma triagem desnecessária), o sistema calibrou um limiar ótimo de **0.02**, gerando uma **economia projetada de 92,1%** frente à política de adoção do limiar padrão de 0.50.

---

## 2. Descrição do Problema

O adoecimento mental no ambiente universitário é um desafio de gestão institucional. Os serviços de apoio psicossocial operam com capacidade fixa (vagas limitadas por semana) para uma população de milhares de estudantes. 

A pergunta de negócio não é puramente clínica ("quem está estressado?"), mas sim operacional: **"a quem oferecer as vagas desta semana?"**. O modelo apoia essa decisão estimando a probabilidade de um estudante estar em estresse severo, ordenando a fila de prioridade para a intervenção proativa. 

**Assimetria de Custos:**
Errar tem pesos diferentes. Um **falso negativo** (aluno em risco que não é atendido) pode levar à evasão, custando o investimento educacional já realizado. Um **falso positivo** (aluno chamado sem necessidade) custa apenas a hora do profissional de triagem. Essa assimetria fundamenta a etapa prescritiva do trabalho.

---

## 3. Sobre o Dataset

Os dados derivam do *Student Stress Monitoring Datasets*, disponibilizado publicamente no Kaggle. 
O dataset original contém 21 colunas. O alvo da nossa predição é a variável `stress_level`, que foi binarizada para isolar os alunos em **Estresse Severo (nível 2)**, público prioritário do sistema (representando cerca de 33,5% da base).

O carregamento é feito diretamente via URL pública pelo pacote `kagglehub`, garantindo a reprodutibilidade sem necessidade de uploads manuais ou chaves de API.

---

## 4. Hipóteses e Premissas

### Hipóteses Iniciais
* **H1:** A base de dados requer limpeza além da simples remoção de nulos (investigação de *target leakage*).
* **H2:** Os indicadores se agrupam em fatores latentes que podem ser extraídos e interpretados (verificado via KMO e Bartlett).
* **H3:** Escores fatoriais podem reduzir a dimensionalidade retendo alta explicabilidade.

### Premissas de Custo (Etapa Prescritiva)
* **Custo do Falso Positivo (C_FP):** R$ 250,00 (estimativa de uma sessão de triagem desperdiçada).
* **Custo do Falso Negativo (C_FN):** R$ 7.500,00 (estimativa do custo institucional da evasão escolar).
* **Razão C_FN / C_FP:** 30:1.

---

## 5. Metodologia

O desenvolvimento seguiu o framework **CRISP-DM** (Cross-Industry Standard Process for Data Mining) englobando as etapas da Escada de Analytics do Gartner:

| Etapa | Abordagem | Pergunta Respondida |
|---|---|---|
| **Preparação** | Limpeza focada no dicionário de dados e vazamento de variáveis. | Os dados são confiáveis? |
| **Descritiva** | Univariada, Bivariada e Multivariada (Hair). KMO, Bartlett, PCA, K-Means. | O que aconteceu? |
| **Preditiva** | ML Simplificado: Regressão Logística, LDA, Decision Tree, Random Forest. | O que vai acontecer? |
| **Prescritiva** | Matriz de Custo, Limiar Ótimo e Simulação de Cenários. | O que devemos fazer? |

**A Ponte Multivariada-Machine Learning:** Modelos como Regressão Logística e Análise Discriminante (Fisher) representam a estatística multivariada clássica, mas são operacionalizados aqui via pacote `scikit-learn`, demonstrando que "machine learning simplificado" e estatística clássica são o mesmo objeto matemático sob vocabulários diferentes.

---

## 6. Etapa 1 e 2: Preparação e Limpeza

A base não possuía valores nulos, porém, a auditoria profunda de dicionário de dados revelou um grave vazamento de alvo (*target leakage*) na variável `blood_pressure`. Ela definia o rótulo com 100% de certeza em mais de 50% da amostra, sem lógica fisiológica.
* **Ação:** A variável foi removida preventivamente para garantir que o modelo aprenda padrões comportamentais reais, e não atalhos artificiais da construção da base. Restaram 19 preditores válidos.

---

## 7. Etapa 3: Análise Descritiva Multivariada

Nesta etapa tratamos as variáveis simultaneamente (N dimensões), seguindo o método de Hair:
* **Padronização:** Executada com `StandardScaler` devido à amplitude desproporcional das variáveis.
* **Teste de Esfericidade de Bartlett:** Rejeitou a matriz identidade (p-valor = 0.000), confirmando estrutura para fatoração.
* **KMO (Kaiser-Meyer-Olkin):** Índice global de **0.983** (Classificação: Excelente).
* **PCA e Fatoração:** O critério de Kaiser (autovalor > 1) indicou a extração de **2 fatores latentes**.
* **Agrupamento (K-Means):** Utilizando os escores fatoriais ortogonais, os estudantes foram divididos em **4 clusters** de risco para subsidiar a criação de filas de atendimento diferenciadas.

---

## 8. Etapa 4: Análise Preditiva

Quatro modelos foram submetidos à validação cruzada estratificada (5-folds). O particionamento dos dados seguiu o padrão 60/20/20 (Treino, Validação, Teste). Para evitar vazamento temporal, as técnicas de padronização foram envelopadas em um `Pipeline` e ajustadas apenas no conjunto de treino.

* **Resultados na Validação (AUC):**
  * Random Forest: 0.9928
  * Regressão Logística: 0.9849
  * Análise Discriminante: 0.9735
  * Árvore de Decisão: 0.9615

**Avaliação Final:** O modelo *Random Forest* foi selecionado e aplicado ao conjunto de teste (utilizado estritamente uma única vez), alcançando um **AUC final de 0.9824**.

---

## 9. Etapa 5: Análise Prescritiva

A prescrição rompe com o limite estatístico de 0.50 e adota uma **matriz de custo assimétrica** baseada na realidade da operação (onde o Falso Negativo custa muito mais que o Falso Positivo).

* Varremos as probabilidades da base de validação aplicando os custos R$ 250 (FP) e R$ 7.500 (FN).
* **Limiar Ótimo Encontrado:** 0.02.
* **Impacto no Teste:** 
  * Custo total usando limiar 0.50: R$ 97.750,00.
  * Custo total usando Limiar Ótimo (0.02): R$ 7.750,00.
  * **Economia Gerada:** 92,1% de redução do prejuízo financeiro e acadêmico da instituição.

---

## 10. Conclusões

O trabalho validou com êxito a aplicação do pipeline CRISP-DM. As hipóteses estruturais foram testadas, confirmando que a redução da dimensionalidade revelou agrupamentos úteis de alunos em risco. A principal entrega de valor ocorreu na fase prescritiva: otimizar o ponto de corte do algoritmo com base no custo de negócio entregou um sistema pronto para o uso operacional de triagem prioritária.

---

## 11. Limitações

1. **Geração dos Dados:** A fortíssima coesão estrutural das variáveis (KMO > 0.98) e o vazamento de informações sugerem que a base possa ser parcialmente sintética ou excessivamente suavizada. Métricas na casa de 0.98 não são comuns em questionários psicológicos puros no mundo real.
2. **Premissas não auditadas:** Os valores de R$ 250 e R$ 7.500 são estimativas plausíveis para o contexto, porém não foram validados financeiramente por uma reitoria ou órgão institucional real.
3. **Generalização:** O modelo não foi validado com dados *out-of-time* (de outros semestres) ou de contexto socioeconômico de outras universidades, essenciais antes de uma implantação em larga escala.

---

## 12. Como Executar

1. Abra o arquivo `MVP_ML_DL_Pedro_Augusto.ipynb` no Google Colab.
2. O código não exige uploads manuais. A base é baixada automaticamente pelo pacote `kagglehub`.
3. Vá na barra superior e clique em: **Ambiente de Execução > Executar tudo**.
4. O tempo total estimado de execução (incluindo treino, validação cruzada e renderização de todos os gráficos) é inferior a 1 minuto.

---

## 13. Referências

* HAIR Jr., J. F.; BLACK, W. C.; BABIN, B. J.; ANDERSON, R. E. **Análise Multivariada de Dados**. 6. ed. Porto Alegre: Bookman.
* FISHER, R. A. The use of multiple measurements in taxonomic problems. **Annals of Eugenics**, 1936.
* WIRTH, R.; HIPP, J. CRISP-DM: Towards a standard process model for data mining, 2000.
* Dataset: *Student Stress Monitoring Datasets*, hospedado no Kaggle.
* SERRANO, A. L. M. Repositórios de disciplina no GitHub (`andrelmsunb` e `AndreLuizSerrano`).
