~~monitor-motores-python~~

*Create monitor-motores-python repository*

# Monitoramento de Motores Industriais

``Este sistema está na versão 1.0.0``

---

## Código

* Primeiramente o sistema mostra a data do monitoramento

* Em seguida, ele define os seguintes valores como limites para:

1. Temperatura_max: 80.0,
1. Corrente_max: 18.5,
1. Vibracao_maxima: 4.5,
1. Rpm_min: 1400,
1. Rpm_max: 1800,

* Depois disso ele define quais são as leituras feitas nos motores definindo valores atribuindo esses valores a uma tabela com os seguintes atributos:

id | setor | temperatura | corrente | vibracao | rpm | potencia_kw

---

### Condições

_*Importante:*_ Se algum desses campos não for preenchido ele retorna 'falso

* Se o campo temperatura, corrente, vibração ou rpm for menor do que 0 ele retornará 'False';
Caso o contrário, ele retornará 'True';

**Em seguida ele irá retornar as leituras válidas**

---

### Alertas

> A próxima coisa que o programa faz é identificar e retornar alertas nas condições dos motores, então se algum campo estiver acima ou abaixo dos limites que foram definidos no início do programa, o programa adicionará um alerta

---

### Status

* Em seguida o programa definirá o status dos motores

* O status segue essa tabela de status:

Mais de um alerta | Um alerta | Nenhum Alerta
:--- | :---: | ---: 
Crítico | Atenção | Normal

---

### Retorno

* Nessa parte ele irá retornar o status e a quantidade de alertas.

---

### Estatísticas

* Na etapa de estatísticas ele irá calcular as seguintes estatísticas:

1. temp_media
1. corrente_media
1. potencia_total
1. maior_temp

### Return

* Nessa parte o programa retorna as estatísticas que foram calculadas na estapa de estatísticas, ou seja, os valores de:

1. total_motores
1. temperatura_media
1. corrente_media
1. potencia_total_kw
1. motor_mais_quente

## Exibição Final

No final ele irá exibir:

1. Resumo
1. Temp. media
1. Corr. media
1. Potencia total
1. Maior temp

Este arquivo foi produzido por @ViniciusRobertoLewin

