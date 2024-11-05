*** Link para download da apresentação em PowerPoint: https://docs.google.com/presentation/d/1xIvBBHc-H21_odB_ILPXoRcTianSPM-U/edit?usp=sharing&ouid=106248243171328092759&rtpof=true&sd=true ***


# Classificação Use Case

## Módulo Cadastro e Login
| Caso de Uso                   | Descrição                                                                                            | Peso  |Complexidade|Peso Atores|Horas Estimadas|
|----------------------------|---------------------------------------------------------------------------------------------------------|--------|-------------|----------|----------|
| UC - 01 Realizar Cadastro  | Permitir que um novo usuário crie uma conta no sistema fornecendo as informações necessária.            |   3    |3|6|54|
| UC – 02 Realizar Login     | Permitir que um usuário acesse sua conta no sistema inserindo seus dados de login.                      |   2    |3|3|18|
| UC – 03 Recuperar Senha    | Permitir que um usuário recupere a senha previamente cadastrada.                                        |   3    |5|3|45|
| UC – 04 Alterar Cadastro   | Permitir que o usuário altere as informações relacionadas ao seu login, como nome, senha, endereço etc. |   2    |6|3|36|


## Módulo Ordem de Venda
| Caso de Uso                   | Descrição                                                                                            | Peso  |Complexidade|Peso Atores|Horas Estimadas|
|----------------------------|---------------------------------------------------------------------------------------------------------|--------|-------------|----------|----------|
| UC – 11 Realizar OV          | Solicitação para realizar ordem de venda.                                                            |   4    |8|3|96|
| UC – 13 Modificar OV         | Solicitação para modificar uma ordem de venda pendente.                                              |   4    |8|3|96|
| UC – 14 Cancelar OV          | Solicitação para cancelar uma ordem de venda pendente.                                               |   3    |8|3|72|
| UC – 12 Consultar Status OV  | Consultar o andamento do processo de uma ou mais ordens de venda.                                    |   2    |5|3|30|
| UC – 15 Configurar Gatilho OV| Configurar Gatilho para Ordem de OV.                                                                 |   1    |8|3|24|
| UC – 18 Visualizar OV da Ação| Consultar as ordens de venda de uma ação.                                                            |   2    |5|3|30|
| UC – 23 Realizar Negócio Rápido OV | Processo acelerado de realizar uma ordem de venda.                                             |   2    |7|3|42|  

## Módulo Ordem de Compra
| Caso de Uso                   | Descrição                                                                                            | Peso  |Complexidade|Peso Atores|Horas Estimadas|
|----------------------------|---------------------------------------------------------------------------------------------------------|--------|-------------|----------|----------|
| UC – 06 Realizar OC          | Solicitação para realizar ordem de compra.                                                           |   4    |8|3|96|
| UC – 07 Modificar OC         | Solicitação para modificar uma ordem de compra pendente.                                             |   4    |8|3|96|
| UC – 08 Cancelar OC          | Solicitação para cancelar uma ordem de compra pendente.                                              |   3    |8|3|72|
| UC – 09 Consultar Status OC  | Consultar o andamento do processo de uma ou mais ordens de compra.                                   |   2    |5|3|30|
| UC – 10 Configurar Gatilho OC| Configurar Gatilho para Ordem de OC.                                                                 |   1    |8|3|24|
| UC – 19 Visualizar OC da Ação| Consultar as ordens de compra de uma ação.                                                           |   2    |5|3|30|
| UC – 22 Realizar Negócio Rápido OC| Processo acelerado de realizar uma ordem de compra.                                             |   2    |7|3|42|



## Módulo Carteira
| Caso de Uso                   | Descrição                                                                                            | Peso  |Complexidade|Peso Atores|Horas Estimadas|
|----------------------------|---------------------------------------------------------------------------------------------------------|--------|-------------|----------|----------|
| UC – 16 Visualizar Carteira de Ações  | Solicitação para visualizar a carteira de ações do usuário. |    1   |4|3|12|
| UC – 20 Visualizar Cotação das Ações em Carteira| Consultar as cotações de uma ação na carteira.    |    2   |6|3|36|
| UC – 21 Personalizar Visualização Cotação das Ações em Carteira| Personalizar a consulta das cotações de uma ação na carteira. |    2   |3|3|18|


## Módulos  Auxiliares 
| Caso de Uso                   | Descrição                                                                                            | Peso  |Complexidade|Peso Atores|Horas Estimadas|
|----------------------------|---------------------------------------------------------------------------------------------------------|--------|-------------|----------|----------|
| UC – 05 Visualizar Sugestão de Negócio | Mostra sugestões de negócio para o usuário com base em seu perfil de investimento. |   2    |7|3|42|
| UC – 17 Agrupar Ações                  | Solicitação para agrupar as ações do usuário.                                      |   1    |2|3|6|
| UC – 24 Visualizar Data/Hora do Último Login| Consultar a data e/ou horário do último login realizado.                      |   2    |2|3|12|
| UC – 25 Acessar Guia do Iniciante      | Acessar e visualizar o Guia do Iniciante, que oferece uma introdução ao funcionamento do homebroker e aos conceitos básicos do mercado financeiro.                                                                                      |   1    |2|3|6|
| UC – 26 Visualizar Gráfico Intraday    | Consulta o gráfico Intraday de uma ação.                                           |   2    |6|3|36|
| UC – 27 Consultar Histórico de Ordens  | Consultar o histórico de ordens realizadas pelo usuário.                           |   2    |5|3|30|
| UC – 28 Simular Negócio                | Simular a realização de uma ordem de compra e/ou ordem de venda.                   |   2    |7|3|42|
| UC – 29 Visualizar Extrato da Ação     | Consultar o extrato detalhado de uma ação específica na carteira do usuário.       |   2    |4|3|24|
| UC – 30 Configurar Alerta de Cotação   | Configurar alertas que notificam o usuário quando a cotação de uma ação atinge um valor específico ou varia em uma porcentagem definida.                                                                                                     |   2    |4|3|24|
|**Horas Totais de Todos os 30 Casos de Uso**|                                                                               |      |||**1.221**|


## Valores de Referencia
| Classificação                   | Descrição                                                                                            | Peso  |Quantidade de Passos|
|----------------------------|---------------------------------------------------------------------------------------------------------|--------|-------------|
| Fácil             | Implementação simples que requer apenas uma classe. Geralmente, não apresenta complexidade.      | 1      | 1-4 passos   |
| Médio             | Implementação com dificuldade moderada, necessitando de duas classes. Envolve interações básicas. | 2      | 5-8 passos   |
| Difícil           | Implementação complexa que envolve três classes. Pode incluir lógica mais elaborada e interações. | 3      | 9-12 passos  |
| Crítico           | Implementação altamente complexa, exigindo quatro ou mais classes. Envolve múltiplas interações e lógica complexa. | 4      | 13 ou mais passos |






# Classificação Atores
| Ator | Descrição | Peso |
|---------|---------------------|--------|
| Usuário | Principal ator da aplicação, interagindo com o aplicativo| 3 |
| Banco | Processa requisições de ordem de compra e ordem venda, e realiza a aprovação do cadastro do usuário | 2 |
## Valores de Referencia
| Categoria | Descrição                                                                                      | Peso |
|-------------------|--------------------------------------------------------------------------------------------------|--------|
| Simples             | O ator representa outro sistema com uma interface de programação já definida   | 1      | 
| Médio             | O ator representa um outro sistema interagindo através de um protocolo | 2      | 
| Complexo           | O ator é uma pessoa interagindo através de uma interface gráfica | 3      | 






# Fatores Técnicos
## Valores de Referencia
| Fator Técnico | Descrição                                   | Peso | Complexidade Percebida | Fator Calculado (Peso * Complexidade Percebida) |
|---------------|--------------------------------------------|------|------------------------|--------------------------------------------------|
| T1            | Sistema Distribuído                        | 2    | 1                      | 2                                                |
| T2            | Desempenho                                 | 2    | 3                      | 6                                                |
| T3            | Eficiência do Usuário Final                | 3    | 3                      | 9                                                |
| T4            | Processamento Interno Complexo             | 1    | 1                      | 1                                                |
| T5            | Reusabilidade                              | 3    | 2                      | 6                                                |
| T6            | Fácil de Instalar                          | 3  | 1                      | 3                                                |
| T7            | Fácil de Usar                              | 3  | 2                      | 6                                              |
| T8            | Portabilidade                              | 3    | 3                      | 9                                                |
| T9            | Fácil de Modificar                         | 2    | 1                      | 2                                                |
| T10           | Concorrência                               | 1    | 1                      | 1                                                |
| T11           | Recursos Especiais de Segurança           | 3    | 3                      | 9                                                |
| T12           | Acesso Direto para Terceiros              | 3    | 2                      | 6                                                |
| T13           | Requer Treinamento Especial para Usuários | 1    | 1                      | 1                                                |
| **Total Técnico** |                                         |      |                        | **61**                                         |







# Fatores de Ambiente
## Valores de Referencia
| Fator Ambiental | Descrição                        | Peso |
|-----------------|----------------------------------|------|
| E1              | Familiaridade com UML           | 3  |
| E2              | Trabalhadores em Meio-Período   | 1   |
| E3              | Capacidade do Analista          | 3  |
| E4              | Experiência com Aplicação       | 3  |
| E5              | Experiência com Orientação a Objetos | 3 |
| E6              | Motivação                       | 2    |
| E7              | Linguagem de Programação Difícil | 2  |
| E8              | Requisitos Estáveis             | 2    |
