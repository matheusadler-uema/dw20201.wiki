# Teste Wiki

## Iniciando projeto com Spring Initializr..
* Criação do projeto pelo Spring Initializr.
* Utiliza apenas a dependência Spring Web.

![Iniciando projeto](https://github.com/matheusadler-uema/dw20201/blob/matheus/img-wiki/WhatsApp%20Image%202020-10-08%20at%2011.02.56.jpeg?raw=true)

## Utilizando o Maven.
* Um projeto criado via Maven, terá seu arquivo pom.xml da seguinte forma:

![](https://github.com/matheusadler-uema/dw20201/blob/matheus/img-wiki/2.png?raw=true)

## Consumindo um serviço RESTful.
* Como exemplo, iremos consumir uma API que retorna frases aleatórias sobre o Spring Boot em documentos JSON.
* O retorno será algo como:

![](https://github.com/matheusadler-uema/dw20201/blob/matheus/img-wiki/10.jpeg?raw=true)

## Consumindo um serviço RESTful.
* Primeiramente, será criada a classe Quote dentro da pasta do projeto.
* Ela é composta por métodos getters e setters e um método para formatação da string em JSON.
* Por ora, será acusado um erro na variável value, pois a classe homônima ainda não foi criada.

![](https://github.com/matheusadler-uema/dw20201/blob/matheus/img-wiki/3.png?raw=true)

## Consumindo um serviço RESTful.
* A classe Quote contém ainda a propriedade @JsonIgnoreProperties, da biblioteca de processamento Jackson JSON.
* Ela diz que quaisquer propriedades não vinculadas a esta, serão ignoradas

![](https://github.com/matheusadler-uema/dw20201/blob/matheus/img-wiki/4.png?raw=true)

## Consumindo um serviço RESTful.
* Agora será criada a classe Value.
* Ela irá incorporará a própria citação interna.
* Utiliza a mesma anotação que a anterior, porém com outras informações: quote e id.

![](https://github.com/matheusadler-uema/dw20201/blob/matheus/img-wiki/5.png?raw=true)

## Consumindo um serviço RESTful.
* Na classe principal, que contém o método main( ), serão adicionados:

***
Um logger, para enviar a saída ao console.

***
A RestTemplate, um template fornecido pelo próprio Spring como exemplo, que usa a biblioteca Jackson JSON para processar a informação de entrada.

***
O CommandLineRunner, responsável por executar a Rest Template.

## Consumindo um serviço RESTful.
* Classe principal

![](https://github.com/matheusadler-uema/dw20201/blob/matheus/img-wiki/6.png?raw=true)

## Executando o projeto.
* Utilizando o Maven, foi utilizado o comando abaixo para build no arquivo JAR:
![](https://github.com/matheusadler-uema/dw20201/blob/matheus/img-wiki/7.png?raw=true)
* Em seguida, executou-se o arquivo JAR:

![](https://github.com/matheusadler-uema/dw20201/blob/matheus/img-wiki/8.png?raw=true)

## Executando o projeto
* Como esperado, o resultado é o JSON abaixo:

![](https://github.com/matheusadler-uema/dw20201/blob/matheus/img-wiki/9.png?raw=true)

