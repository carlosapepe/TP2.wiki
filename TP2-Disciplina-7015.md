Este documento apresenta as instruções do TP2 referente a disciplina de Gestão de Redes (INFO-7015) do Programa de Pós-Graduação em Informática da UPFR.

## Abaixo são descritos os passos se serem seguidos  para reprodução. 

O repositório está  dividido em três diretórios principais  conforme os exercício requisitados. Dentro de cada diretŕio datatagramp estão os scripts para execução. O unico arquivo alterado foi o controller.cc que é deiferente para cada um dos exercidos. 

O experimento deve ser instalado conforme a descrição contida na pagina: https://web.stanford.edu/class/cs344g/contest.html 

**habilitar:**
```
sudo sysctl -w net.ipv4.ip_forward=1
```
**Comando:** 
```
./autogen.sh  && ./configure && make
```
### Exercício A: Variação do tamanho da janela 

Foi utilizado um crescente de 5 em 5 no tamanho da janela de congestionamento **(CWND)**, assim, a simulação começou com o valor 5 e variou até 100. A escolha por essa abordagem foi com o intuito de compreender como essa variação da janela afeta o **(Throughput)** e o **(Delay)**. Assim, foram rodados diversos diversos teste com o intuito de alcançar uma melhor potência. Para se ter uma melhor resultados cada janela foi testada 5 vezes e retirada a média desses resultados. Com tudo, os testes realizados demonstram um melhor ganho quando o tamanho da janela varia de tamanho 10 até tamanho 25 onde foi atingida uma melhor potência. Como pode ser observado na tabela abaixo. 

Tabela 1: Taxa de transferência e Atraso vs Tamanho da janela 

| Tamanho da Janela  | Troughput (Mbits/s) | Delay (ms) | Potência  |
|:------------------:|---------------------|------------|-----------|
|          5         |         0,97        |     136    |    7,13   |
|         10         |         1,77        |     172    |   10,29   |
|         15         |         2,47        |     217    |   11,38   |
|        **20**         |         **3,09**       |     **269**    |   **11,49**  |
|         25         |         3,50        |     339    |   10,32   |
|         30         |         3,72        |     393    |    9,47   |
|         35         |         4,13        |     440    |    9,39   |
|         40         |         4,28        |     494    |    8,66   |
|         45         |         4,47        |     548    |    8,16   |
|         50         |         4,61        |     605    |    7,62   |
|         55         |         4,78        |     639    |    7,48   |
|         60         |         4,88        |     708    |    6,89   |
|         65         |         4,89        |     751    |    6,51   |
|         70         |         4,93        |     806    |    6,12   |
|         75         |         4,96        |     853    |    5,81   |
|         80         |         4,95        |     872    |    5,68   |
|         85         |         4,98        |     933    |    5,34   |
|         90         |         4,98        |     970    |    5,13   |
|         95         |         4,99        |    1009    |    4,95   |
|         100        |          5          |    1042    |    4,80   |

Para melhor representação dos resultados obtidos um gráfico foi plotado referente a relação Troughput (Mbits/s) x Delay (ms) que pode ser observado na Figura 1.

![CS244](https://github.com/carlosapepe/TP2/blob/master/Imagens/2.jpeg)

Figura 1: Troughput vs Delay de sinal com percentil de 95% 

A Figura 2 apresenta a relação de potência x Tamanho da janela. Pode-se observar que a melhor potência alcançada foi com a janela de tamanho 20. 

![](https://github.com/carlosapepe/TP2/blob/master/Imagens/1.jpeg)

Figura 2: Potência x Tamanho da janela

Depois de observar o melhor, foram feitas 10 execuções com o tamanho da janela com o valor 20, sendo o valor que  apresentou melhor resultado para potência. Observa-se que as repetições apresentaram pouca variação, mantendo-se bem próximos os resultados. Os resultado podem ser observados na tabela 2.

Tabela 2: Taxa de transferência e Atraso vs Janela tamanho 20 

| Execuções  | Troughput | Delay | Potencia  |
|:----------:|:---------:|:-----:|:---------:|
|      1     |    3,19   |  271  |   11,77   |
|      2     |    3,04   |  272  |   11,18   |
|      3     |    2,96   |  280  |   10,57   |
|      4     |    3,12   |  268  |   11,64   |
|      5     |    3,08   |  273  |   11,28   |
|      6     |    3,05   |  274  |   11,13   |
|      7     |    3,10   |  277  |   11,19   |
|      8     |    3,10   |  273  |   11,36   |
|      9     |    3,11   |  276  |   11,27   |
|     10     |    3,10   |  273  |   11,36   |

### Exercício B: Implementação simples do esquema AIMD

Para esse exercício foi implementado um esquema de AIMD (Additive-Increase Multiplicative-Decrease) de forma simples, que utiliza duas variáveis constantes: ALPHA e BETA. Elas trabalham para controlar o aumento da janela quando o RTT fica abaixo de um limite pré-estabelecido e diminui quando o RTT extrapola esse limite. Assim, o arquivo _controler.cc_ foi modificado, alterando diretamente o método _ack_received_, com o intuito de melhorar o RTT.  Desta forma, foram realizados testes com a variação do tamanho da janela, para se obter um melhor resultado. A tabela 3 apresenta os parâmetros utilizados na implementação do AIMD.


Tabela 3: Parâmetros de configuração do AIMD

|     Parâmetros     |                                               Objetivo                                              | Valores |
|:------------------:|:---------------------------------------------------------------------------------------------------:|---------|
|        ALPHA       |             O quanto a janela crescerá enquanto não for atingido o RTT pré-estabelecido             | 1,0    |
|        BETA        |                     O quanto a janela será reduzida quando o RTT atinge o limiar                    | 0,5     |
| Tamanho  da janela |                                          Variação da janela                                         | 1-10    |
|    Limite do RTT   | O quanto o janela de congestionamento pode ser aumentada e a partir de qual valor ela será reduzida | 100ms    |

Depois da escolhas do parâmetros,foram executados diversos testes com objetivo de encontrar a melhor potência com a implementação do AIM, para isso a janela foi variada entre os valores 1 até 10. Obtendo-se o melhor resultado com o tamanho 2 de janela.


Tabela 4: Valores obtidos com o AIMD

| Janela  | Troughput | Delay | Potência  |
|---------|-----------|-------|-----------|
| 1       | 2,81      | 105   | 26,76     |
| **2**       | **2,88**      | **102**  | **28,24**     |
| 3       | 2,74      | 100   | 27,40     |
| 4       | 2,67      | 103   | 25,92     |
| 5       | 2,90      | 105   | 27,62     |
| 6       | 2,80      | 107   | 26,17     |
| 7       | 2,84      | 104   | 27,31     |
| 8       | 2,77      | 111   | 24,95     |
| 9       | 2,80      |  103  | 27,18     |
| 10      | 2,63      | 105   | 25,05     |

Adicionalmente foram feitos testes variando o Valor de BETA para 0,75, e ALPHA 1,0, e a janela com o tamanho 2 com o objetivo de analisar o impacto da redução do tamanho da janela quando ocorre um congestionamento qual o comportamento do AIMD. Assim a tabela 5 apresenta o resultado dos testes realizados. Percebe-se uma pequena melhora na potência onde o melhor foi de 29,80.

Tabela 5: Repetição da janela de tamanho 2 com BETA = 0,75  e ALPHA = 1,0 

| Execuções  | Troughput | Delay | Potencia  |
|:----------:|:---------:|:-----:|:---------:|
|      1     |    2,76   |  105  |   26,29   |
|      2     |    2,95   |  105  |   28,10   |
|      3     |    2,86   |  109  |   26,24   |
|      4     |    2,74   |  105  |   26,10   |
|      5     |    2,9    |  100  |   29,00   |
|      6     |    2,79   |  106  |   26,32   |
|      **7**     |    **3,04**   |  **102**  |   **29,80**   |
|      8     |    2,75   |  105  |   26,19   |
|      9     |    2,83   |  102  |   27,75   |
|     10     |    2,84   |  104  |   27,31   |


Finalmente foram feitos testes variando o Valor de BETA para 0,75, e ALPHA 1,25 e a janela com tamanho 2. Com o objetivo de analisar o impacto da redução do tamanho da janela quando ocorre um congestionamento qual o comportamento do AIMD. Assim a tabela 6 apresenta o resultado dos testes realizados. Percebe-se uma pequena melhora na potência onde o melhor foi de 29,42.

Tabela 6: Repetição da janela de tamanho 2 com BETA = 0,75 e ALPHA = 1,25

| Execuções  | Troughput | Delay | Potencia  |
|:----------:|:---------:|:-----:|:---------:|
|      1     |    2,91   |  108  |   26,94   |
|      2     |    2,71   |  101  |   26,83   |
|      3     |    2,9    |  110  |   26,36   |
|      4     |    2,87   |  104  |   27,60   |
|      5     |    2,87   |  105  |   27,33   |
|      6     |    2,7    |  102  |   26,47   |
|      7     |    2,72   |  113  |   24,07   |
|      **8**     |    **3,03**   |  **103**  |   **29,42**   |
|      9     |    3,03   |  109  |   27,80   |

### Exercício C: Maximização da Potência 

Visando melhorar o desempenho do AIMD implementado no exercício anterior, foram pesquisados algorítimos de controle de congestionamento para maximar a potência. Entre os pesquisados [1] apresentou uma conceitos interessantes a serem aplicados buscando melhorias. Segundo os autores a diminuição do temporizador de espera já apresenta um ganho, bem como o recuo do RTT quando a fila de atraso excede o limite pre-estipulado. Assim, 
foi avaliado melhorias a partir da diminuição do temporizador de espera que reconhece o recebimento do pacote enviado. Os ganhos foram bastantes significativos quando  o temporizador foi ajustados entre valores de 80 a 60 ms, diferente do que 1 segundo que era usado anteriormente.  

Buscando maiores ganhos a utilização do cálculo do RTT com base no RTT mínimo auxilia a estimar o tempo mínimo de envio de um pacote correspondente a metade do RTT mínimo. Os cálculos são realizados sempre que um ACK é recebido. O aumento e diminuição da janela ocorre de forma mais lenta que outros mecanismo, o que vai se assemelha com o slow start usado pelo TPC. 

Com relação ao tamanho da janela, ela ficou restrita ao tamanho de intervalo 1,50, o que ajuda a evitar um congestionamento maior do canal onde os dados estão trafegando. Esse tamanho de janela impede que o congestionamento cresça exponencialmente, o que melhor o controle de congestionamento. 


O janela foi fixa no tamanho 1, limitando-se ao intervalo de 1,50. Depois de fazer vários testes, foi identificado que o limite superior 70, apresentou um melhor resultado na potência 40,66, como pode ser observado na tabela 7 abaixo:

Tabela 7: Potência x Tamanho da janela

| Execuções  | Troughput | Delay | Potencia  |
|:----------:|:---------:|:-----:|:---------:|
|      1     |    3,58   |  101  |   35,45   |
|      2     |    3,86   |   99  |   38,99   |
|      3     |    4,9    |  120  |   40,83   |
|      4     |    3,94   |  100  |   39,40   |
|      5     |    3,54   |   99  |   35,76   |
|      6     |    3,7    |   92  |   40,22   |
|      7     |    3,95   |   99  |   39,90   |
|      8     |    3,62   |   89  |   40,67   |
|      9     |     4     |  118  |   33,90   |
|     10     |    3,9    |  106  |   36,79   |
|     11     |    3,65   |   97  |   37,63   |
|     12     |    3,76   |   97  |   38,76   |
|     13     |    3,77   |  102  |   36,96   |
|     14     |    3,86   |  104  |   37,12   |
|     15     |    3,85   |  103  |   37,38   |
|     16     |    3,53   |   89  |   39,66   |
|     17     |    3,62   |   92  |   39,35   |
|     18     |    3,6    |   96  |   37,50   |
|     19     |    3,58   |   98  |   36,53   |
|     20     |    3,57   |   95  |   37,58   |
|     21     |    3,58   |   99  |   36,16   |


Depois de diversos testes sobre o mecanismo, o melhor valor obtido foi de 40,66, como pode ser conferido no link: http://cs344g.keithw.org/report/?gloriaadeux-1539197285-ahphahda. Ao final a busca por uma maior potência apresentou alguns adaptações, já que foi preciso adequar valores para o RTT minimo, além de buscar os melhores valores para DELTA e ALPHA, entretanto, foi possível alcançar resultados satisfatório com a implementação do mecanismo.  

### Exercício D: Escolha um nome legal
gloriaadeux (GD) 

## **Referencias:** 
Leith, D. J., Shorten, R. N., McCullagh, G., Heffner, J., Dunn, L., & Baker, F. (2007). Delay-based AIMD congestion control.