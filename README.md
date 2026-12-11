Fizemos um sistema em Python que visa construir um pipeline para validar uma base de dados extraída do Kaggle. O dataset envolve previsões de aluguéis estimados e aluguéis reais, utilizando várias features e o alvo (target). Para isso, usamos modelos de regressão, como Random Forest, HistGradientBoosting e Regressão Linear, com o objetivo de selecionar o melhor algoritmo para aplicar — e o vencedor foi o Random Forest. Depois, fizemos testes estatísticos para validar os resultados e geramos uma base curada em CSV para importar no dashboard que criamos, permitindo analisar essas métricas e os melhores resultados.
We built a Python system designed to create a pipeline for validating a dataset extracted from Kaggle. The dataset focuses on predicted versus actual rent prices using multiple features and a target variable. To achieve this, we trained regression models—including Random Forest, HistGradientBoosting, and Linear Regression—to select the best-performing algorithm, with Random Forest coming out on top. Afterward, we ran statistical tests for validation and exported a curated CSV file to import into our dashboard so we could analyze these metrics and top results.
Dataset: https://www.kaggle.com/datasets/iamsouravbanerjee/house-rent-prediction-dataset(Que é do Kaggle hub
Site: lookerstudio.google.com}
Link do drive: https://drive.google.com/file/d/1tz-cgq_LGf5k0HkoTDjTIsC9kYG4-zgT/view?usp=sharing
Link do dashboard: https://datastudio.google.com/reporting/25584ec8-8a52-4106-b949-ed995d901f37

Telas: <img width="1195" height="862" alt="image" src="https://github.com/user-attachments/assets/978ff1e5-ebe9-4db6-97d3-1beac6718986" />
<br/>
<img width="1861" height="824" alt="Captura de tela de 2026-12-11 01-22-01" src="https://github.com/user-attachments/assets/14c38865-56a5-4a0d-84d5-3790685cde3c" />
<img width="1920" height="1200" alt="Captura de tela de 2026-12-11 01-25-29" src="https://github.com/user-attachments/assets/a1e2f66c-23fa-426f-9338-da33a1b36fea" />
<img width="1562" height="859" alt="Captura de tela de 2026-12-11 05-36-56" src="https://github.com/user-attachments/assets/863990f2-eb43-41b1-898a-e9ada08b8fa3" />

DESCRIÇÃO DO TESTE:
Teste que compara três modelos de regressão supervisionada (RandomForest, HistGradientBoosting e RegressaoLinear) para ver qual tem melhor desempenho. A primeira tabela mostra a diferença do erro médio entre os modelos, o teste t, o p-value e o W e p-value de Wilcoxon com correção de Bonferroni; a segunda apresenta o diagnóstico dos resíduos de cada modelo. Conclusão, o Randon Florest teve o melhor desempenho. 





 Using Colab cache for faster access to the 'house-rent-prediction-dataset' dataset.
Formato: (4746, 12)
    Posted On  BHK   Rent  Size            Floor    Area Type  \
0  2022-05-18    2  10000  1100  Ground out of 2   Super Area   
1  2022-05-13    2  20000   800       1 out of 3   Super Area   
2  2022-05-16    2  17000  1000       1 out of 3   Super Area   
3  2022-07-04    2  10000   800       1 out of 2   Super Area   
4  2022-05-09    2   7500   850       1 out of 2  Carpet Area   

              Area Locality     City Furnishing Status  Tenant Preferred  \
0                    Bandel  Kolkata       Unfurnished  Bachelors/Family   
1  Phool Bagan, Kankurgachi  Kolkata    Semi-Furnished  Bachelors/Family   
2   Salt Lake City Sector 2  Kolkata    Semi-Furnished  Bachelors/Family   
3               Dumdum Park  Kolkata       Unfurnished  Bachelors/Family   
4             South Dum Dum  Kolkata       Unfurnished         Bachelors   

   Bathroom Point of Contact  
0         2    Contact Owner  
1         1    Contact Owner  
2         1    Contact Owner  
3         1    Contact Owner  
4         1    Contact Owner  
Valores ausentes por coluna (base bruta):
Posted On            0
BHK                  0
Rent                 0
Size                 0
Floor                0
Area Type            0
Area Locality        0
City                 0
Furnishing Status    0
Tenant Preferred     0
Bathroom             0
Point of Contact     0
dtype: int64

Correlação com Rent:
Rent            1.000000
Bathroom        0.441215
Size            0.413551
BHK             0.369718
total_floors    0.352213
floor_num       0.326200
posted_month    0.101925
Name: Rent, dtype: float64

Limite superior IQR para Rent: 67,500.00
Outliers removidos: 520 | Linhas finais para modelagem: 4210
Comparação de desempenho no conjunto de teste:
              Modelo         MAE        RMSE       R2
        RandomForest 4673.479124 6613.921553 0.765939
HistGradientBoosting 4798.684561 6881.093109 0.746648
     RegressaoLinear 5557.340933 7707.272564 0.682158
Melhor modelo selecionado para exportação: RandomForest
Arquivo gerado: dados_aluguel_curado_looker.csv | Linhas: 4210
=== Comparação Pareada de Erro Absoluto (alfa Bonferroni = 0.0167) ===
                                    Par  Dif_Erro_Medio (m1-m2)  t_stat  p_t (Bonf.)  W_wilcoxon  p_wilcoxon (Bonf.)
   RandomForest vs HistGradientBoosting                 -125.21 -1.6016 3.288860e-01    171062.0        1.000000e+00
        RandomForest vs RegressaoLinear                 -883.86 -6.8473 4.356469e-11    131463.0        2.187093e-10
HistGradientBoosting vs RegressaoLinear                 -758.66 -6.2597 1.842554e-09    128404.0        1.112398e-11

=== Diagnóstico de Resíduos (y_real - y_previsto) nos 3 Modelos ===
              Modelo  Vies_Medio  Shapiro_W    p_shapiro  Durbin_Watson
        RandomForest     -313.73     0.9539 1.409175e-15         2.0421
HistGradientBoosting     -122.77     0.9436 2.324387e-17         2.0617
     RegressaoLinear     -154.22     0.9562 3.794038e-15         2.0301



*Testes estatistico:*<br>
=== Comparação Pareada de Erro Absoluto (alfa Bonferroni = 0.0167) ===
                                    Par  Dif_Erro_Medio (m1-m2)  t_stat  p_t (Bonf.)  W_wilcoxon  p_wilcoxon (Bonf.)
   RandomForest vs HistGradientBoosting                 -125.21 -1.6016 3.288860e-01    171062.0        1.000000e+00
        RandomForest vs RegressaoLinear                 -883.86 -6.8473 4.356469e-11    131463.0        2.187093e-10
HistGradientBoosting vs RegressaoLinear                 -758.66 -6.2597 1.842554e-09    128404.0        1.112398e-11

=== Diagnóstico de Resíduos (y_real - y_previsto) nos 3 Modelos ===
              Modelo  Vies_Medio  Shapiro_W    p_shapiro  Durbin_Watson
        RandomForest     -313.73     0.9539 1.409175e-15         2.0421
HistGradientBoosting     -122.77     0.9436 2.324387e-17         2.0617
     RegressaoLinear     -154.22     0.9562 3.794038e-15         2.0301







