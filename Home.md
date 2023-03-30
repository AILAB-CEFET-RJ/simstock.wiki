# SIMSTOCK

## About:
Este projeto, visa complementar e adaptar um gente artificial que seja capaz de realizar operações financeiras de ações de empresas em uma das bolsas de valores dos Estados Unidos. Consideramos um tipo particular de operação financeira, a saber, day trade. Para treinamento do agente, usamos técnicas de Aprendizado por Reforço. 
Atualmente o projeto só conta com um script que faz a previsão e gera um arquivo CSV com os resultados obtidos. Iremos desenvolver uma interface e back-end com o intuito de poder facilitar e demonstrar para o usuário o funcionamento e além disso permitir que pessoas sem tanto conhecimento a respeito do assunto, possam aprender e comparar suas escolhas com a do agente.
Implementaremos o salvamento das informações a partir de um banco de dados para facilitar a escrita e leitura desses dados.

## Primeiro protótipo da Tela do Simstock
![image](https://user-images.githubusercontent.com/55825561/228894615-67e654ce-911c-43aa-a468-636c2ad65da0.png)
[(clique para visualizar no Figma)](https://www.figma.com/file/jsTUPXoZedJeEWmexZhZE1/Untitled?node-id=0%3A1&t=wQWoudz9xQOCChJu-1)



## Front-end:
Para o desenvolvimento do front-end, iremos utilizar AngularJS para desenvolver as seguintes funcionalidades:
1. Funcionalidade para o usuário comprar as ações.
2. Gráfico com as previsões dos valores.
3. Funcionalidade para o usuário vender as ações.
4. Funcionalidade para o usuário holdar suas ações.
OBS: Tudo isso será realizado em um ambiente de simulação e não afetará nenhum recurso financeiro externo.

## Back-end:
Para o desenvolvimento do backend, utilizaremos Python. A escolha dessa linguagem se da por conata de bibliotecas que irão facilitar no desenvolvimento dos dados e gráficos. Desenvolveremos as seguintes funcionalidades:
1. Requisições para chamar o script do agente realizar as previsões.
2. Armazenamento das informações no banco de dados.
3. Requisições para processar os resultados do agente.
4. Coletar valores das ações em "tempo real".

# Uso e execução do agente:

# Referências:
