Este documento apresenta as instruções do TP2 referente a disciplina de Gestão de Redes (INFO-7015)

Abaixo são descritos os passos para reprodução. 

### Instruções

O repositório está  dividido em três diretórios principais conforme os exercício requisitados. Dentro de cada diretório datatagramp estão os scripts para execução. 

**habilitar:**
```
sudo sysctl -w net.ipv4.ip_forward=1
```
**Comando:** 
```
./autogen.sh  && ./configure && make
```


habilitar:







| Tamanho da Janela  | Troughput (Mbits/s) | Delay (ms) | Potência  |
|:------------------:|---------------------|------------|-----------|
|          5         |         0,97        |     136    |    7,13   |
|         10         |         1,77        |     172    |   10,29   |
|         15         |         2,47        |     217    |   11,38   |
|         20         |         3,09        |     269    |   11,49   |
|         25         |         3,5         |     339    |   10,32   |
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