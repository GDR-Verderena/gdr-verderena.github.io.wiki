#### Relátorio Tecnico


# Sumário Executivo

Foi proposto por G.D.R Verderena, um projeto que visa a modelar um Website Estático (Jekyll) para a publicação e gestão de conteúdos/noticias sobre o Grupo Desportivo, Recreativo e Cultural.

Neste documento, fazemos a especificação dos várias funcionalidades e aspectos referentes a todo o desenvolvimento do Projecto. Começamos por situar o leitor deste relatório através da exposição do projeto que nos foi proposto desenvolver e o respetivo contexto em que está inserido.
 
Fazemos uma análise e descrição dos requisitos a serem suportados pelo sistema bem como a modelação dos requisitos funcionais.


# Especificação dos requisitos do sistema

## Requisitos Não Funcionais

> _*Requisitos não funcionais são os requisitos relacionados ao uso da aplicação em termos de desempenho, usabilidade, confiabilidade, segurança, disponibilidade, manutenção e tecnologias envolvidas_


| ID  	| Descrição                                                               	| Classificação 	|
|-----	|-------------------------------------------------------------------------	|---------------	|
| RF1 	| O Sistema deverá ser constituído numa componente Web.                   	| AMBIENTAL     	|
| RF2 	| O Sistema deverá ser compatível aos principais Web Browsers.            	| QUALIDADE     	|
| RF3 	| O Sistema deverá ser Responsive aos principais Devices Existentes       	| QUALIDADE     	|
| RF4 	| O Sistema deverá ser implementado com uma perspetiva Estática Front-end 	| AMBIENTAL     	|


## Requisitos Funcionais

> _*Requisito funcional define uma função de um sistema de software ou seu componente. O requisito funcional representa o que o software faz, em termos de tarefas e serviços._

###  Identificação dos módulos do sistema


| MODULO 	| NOME                                	|
|--------	|-------------------------------------	|
| M1     	| Posts (Noticias)                    	|
| M2     	| Partilha (Share Noticias / Website) 	|
| M3     	| Comunicação (Contact)               	|

### Identificação e classificação dos requisitos funcionais


| MODULO 	| ID  	| DESCRIÇÃO                                                                                                                                                                	| PRIORIDADE  	|
|--------	|-----	|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------	|-------------	|
| M1     	| RF1 	| O sistema deverá permitir adicionar uma imagem de thumbnail na noticia em questão.                                                                                       	| Must have   	|
| M1     	| RF2 	| O sistema deverá permitir adicionar tags do post/noticia afim de poder haver uma organização e filtragem dos mesmos                                                      	| Must have   	|
| M1     	| RF3 	| O sistema deverá permitir identificar o autor, data , titlo, descrição, imagem, categoria  tags, bem como um pequene excerto da noticia com 157 Caracteres como preview  	| Must have   	|
| M2     	| RF4 	| O sistema deverá permitir que o utilizador possa partilhar em inumeras redes sociais as noticias.                                                                        	| Must have   	|
| M2     	| RF5 	| O sistema terá SEO tools como  META TAGS para que a partilha e a procura tenham uma maior performance e visibilidade pelos navegadores web e redes sociais               	| Must have   	|
| M3     	| RF6 	| O sistema deverá permitir a comunicação via email a partir do formulário de contactos                                                                                    	| Must have   	|
| M3     	| RF7 	| O sistema deverá ter um formulário para que os utilizador possam subscrever                                                                                              	| Should have 	|
| M3     	| RF8 	| O sistema deverá enviar notificação aos utilizadores sobre novas noticias                                                                                                	| Won't have  	|



# Proposta das tecnologias a utilizar

Para a implementação do sistema propomos uma implementação estática

Para implementação pode ser feito uso das tecnologias web que usem Frontend (Boostrap 4), poderia dar-se uso, de Javascript, nomeadamente, (vanilla ), para tratar da apresentação da página ao utilizador com a capacidade de fazer, chamadas à API, assincronamente.




## Características do Projeto:

- O projecto servirá como plataforma de Noticias e eventos para a associação 

- As notícias/conteúdos serão identificados se o utilizador quiser através de "tags" 

- As tags acompanham a funcionalidade de filtrar os conteúdos e notícias 

- Devido a framework jekkyl teremos de ter as páginas de tags _á priori_, neste momento existem as tags: desporto, atletismo, futebol, Futsal, informação, celebração 

- O conteúdos/notícias podem ser partilhados através de redes sociais

- A API que é utilizada será Navigator.share(), que neste momento apenas tem uma limitada compatibilidade de browsers
[Navigator Share](https://developer.mozilla.org/en-US/docs/Web/API/Navigator/share)

- Visto o projecto não ter uma base de dados, de modo a melhorar a performance e agilidade do website, as imagens de publicação aconselham-se a ser imagens provenientes de outras plataformas que a alojam (facebook, instagram ...) logo as imagens serám passadas pelo seu URL.

 eg. 

https://scontent.flis9-1.fna.fbcdn.net/v/t1.0-9/115777476_3524332650932706_978080268019378688_n.jpg?_nc_cat=104&_nc_sid=730e14&_nc_ohc=LYv0tBnfD74AX_Ofbwt&_nc_ht=scontent.flis9-1.fna&oh=65a72279b5e0ba3ceaf69bef82527c1b&oe=5F77B41A

```markdown

![titulo](https://scontent.flis9-1.fna.fbcdn.net/v/t1.0-9/115777476_3524332650932706_978080268019378688_n.jpg?_nc_cat=104&_nc_sid=730e14&_nc_ohc=LYv0tBnfD74AX_Ofbwt&_nc_ht=scontent.flis9-1.fna&oh=65a72279b5e0ba3ceaf69bef82527c1b&oe=5F77B41A)


```



### Post Formato

O formato do Ficheiro terá de seguir a mesma regra de sintax. Que será a seguinte:

```
ano-mês-dia-titulo.md
```

eg.

```
2020-09-05-titulo.md
```

### Conteudo do Post:
 
layout
title
date
author
description
featured-image
categories
tags

Exemplo:

```markdown
---
layout: post
title: "Responsive Web Design (RWD)"
date: 2020-09-07
author: João Gomes
description: It'll blow your mind.
featured-image: https://via.placeholder.com/2000?text=Visitem+gdr-verderena.github.io
categories: Informação
tags: desporto atletismo futsal
 
---
```

[EXEMPLO DE ESCRITA DE UM POST](https://github.com/GDR-Verderena/gdr-verderena.github.io/wiki/Posts)

# Responsive para vários dispositivos

- O website utiliza uma framework de front-end bastante competente Bootstrap 4 carregada através de CDN

- Utiliza também uma Vibrate API quando chamada a função para partilha para tornar a experiência do utilizador mais imersa
[Vibrate API](https://developer.mozilla.org/en-US/docs/Web/API/Vibration_API)

# FormSubmit 

De maneira a reduzir custo e visto o website ser maioritariamente estático a solução encontrada para contacto via email foi utilizar a submissão de Formulário que será utilizada na secção de contactos e Subscribe [FormSubmit](https://formsubmit.co/)

Para a criação de uma lista de emails será questionado o cliente "gdr" se estes querem configurar a sua conta de email (Google) de maneira a terem um grupo para os contactos que pretendam subscrever. 

Deste modo o custo será diminuído pela não utilização de um servidor SMTP, Mas Devido a isso ,o site não irá ter a funcionalidade de automatização de enviou de emails quando um post é submetido. 






# Glossário

___


Este é um documento sobre os levantamentos de requisitos levantados e  discutidos : 


Para aceitar este documento , assine aqui e devolva: _____________________________________________________________________




