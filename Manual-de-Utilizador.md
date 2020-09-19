# G.D.R. VERDERENA: Website






## gdr-verderena.github.io 2020



# Manual de Utilizador


## Manual de Utilizador


Developed by:

João Gomes 

17 / 09 / 2020




# Indice

1. Introdução
2. Github
3. Utilização
4. Posts
5. Output


# Introdução

Este documento é escrito recorrendo á linguagem de marcação markdown, serve como relatório do Manual de Utilizador do projeto gdr-verderena.github.io (Website).


Neste documento serão descritos todos os passos para que o utilizador consiga utilizar o website e  postar Noticias.



# Github






GitHub é uma plataforma que fornece hospedagem para desenvolvimento de software e controle de versão usando Git. Ele oferece a funcionalidade de controle de versão distribuída e gerenciamento de código-fonte (SCM) do Git, além de seus próprios recursos. Ele fornece controle de acesso e vários recursos de colaboração, como rastreamento de bugs, solicitações de recursos, gerenciamento de tarefas e wikis para cada projeto. 

O GitHub oferece seus serviços básicos gratuitamente. Seus serviços profissionais e empresariais mais avançados são comerciais. 

Contas GitHub gratuitas são usadas para hospedar projetos de código aberto. 

Desde janeiro de 2019, o GitHub oferece repositórios privados ilimitados para todos os planos, incluindo contas gratuitas, mas permite apenas até três colaboradores por repositório gratuitamente. 

A partir de 15 de abril de 2020, o plano gratuito permite colaboradores ilimitados, mas restringe repositórios privados a 2.000 minutos de ações por mês. 

Em janeiro de 2020, o GitHub relatava ter mais de 40 milhões de usuários  e mais de 100 milhões de repositórios  (incluindo pelo menos 28 milhões de repositórios públicos),  tornando-o o maior host de código-fonte do mundo. 


## GitHub Pages

GitHub Pages é um serviço de hospedagem web estático oferecido pelo GitHub desde 2008 para usuários do GitHub para hospedar blogs de utilizadores, documentação de projetos,  ou até mesmo livros inteiros criados como uma página. 

Todo o conteúdo das páginas GitHub é armazenado no repositório Git, como arquivos servidos aos visitantes literalmente ou no formato Markdown. O GitHub é perfeitamente integrado ao site estático Jekyll, ao gerador de blog e aos canais de integração contínua do GitHub. Cada vez que a fonte de conteúdo é atualizada, Jekyll regenera o site e o serve automaticamente por meio da infraestrutura de páginas do GitHub.

Assim como o resto do GitHub, ele inclui níveis de serviço gratuitos e pagos, em vez de ser suportado por publicidade na web. 

Os sites gerados por meio deste serviço são hospedados como subdomínios do domínio github.io ou como domínios personalizados comprados por meio de um registrador de nomes de domínio de terceiros.

 Quando o domínio personalizado é definido em um repositório GitHub Pages, um certificado Let's Encrypt para ele é gerado automaticamente. Uma vez que o certificado foi gerado, o Enforce HTTPS pode ser configurado para o site do repositório para redirecionar de forma transparente todas as solicitações HTTP para HTTPS. 

[Ver Informações adicionais](https://docs.github.com/en/github/working-with-github-pages/about-github-pages)

# Utilização

 Visto que a estrutura do projeto é composta por 4 ficheiros distintos, para cada maquina temos de configurar o path ou o caminho da diretória desses ficheiros então a alteração a realizar deverá alterar o *Path* no ficheiro Projeto.Lisp


> ### -Ir a [https://github.com/GDR-Verderena/gdr-verderena.github.io](https://github.com/GDR-Verderena/gdr-verderena.github.io)



> ### -Para realizar **Login** clique no Canto Superior Direito da Janela

<img src="https://raw.githubusercontent.com/GDR-Verderena/GDR-DOCS/master/img/github01.PNG"  width="50%" />



> ### -Insira os seus dados

<img src="https://raw.githubusercontent.com/GDR-Verderena/GDR-DOCS/master/img/github002.PNG"  width="50%" />





# Posts


- A unica pasta que é editável é a pasta **_posts** onde se irá adicionar editar posts.

> ### Ir á pasta **_posts**


<img src="https://raw.githubusercontent.com/GDR-Verderena/GDR-DOCS/master/img/github02.PNG"  width="50%" />

-Como conseguimos observar está pasta agrupa todos os posts criados e tem todos a mesmo formato.

-Os postos serão filtrados a partir da sua data

-O formato do Ficheiro terá de seguir a mesma regra de sintax. Que será a seguinte:

```
ano-mês-dia-titulo.md
```

eg.

```
2020-09-05-titulo.md
```


<img src="https://raw.githubusercontent.com/GDR-Verderena/GDR-DOCS/master/img/github03.PNG"  width="50%" />

> ### Clique no botão "Add File" 
> ### E Posterioremente "Create New File"

<img src="https://raw.githubusercontent.com/GDR-Verderena/GDR-DOCS/master/img/github04.PNG"  width="50%" />

> ### Insira o nome do ficheiro com a sintax acima referida

> ### ano-mês-dia-titulo.md

> Atenção O nome do ficheiro terá de seguir a norma para que possa ser renderizador corretamente



<img src="https://raw.githubusercontent.com/GDR-Verderena/GDR-DOCS/master/img/github05.PNG"  width="50%" />

### Post Format

Para escrever um post existem atributos que queiramos inserir 

### Conteudo do Post:
 
- layout: post
- title: < titulo >
- date:  < data : ano-mes-dia>
- author:  < autor >
- description: < descrição do post >
- featured-image: < url da imagem de thumbnail >
- tags: < tags >





- Este conteúdos no topo da página sempre entre  os 3 hífens `---  <atributos> --- `


Exemplo:

```markdown
---
layout: post
title: "Responsive Web Design (RWD)"
date: 2020-09-07
author: João Gomes
description: It'll blow your mind.
featured-image: https://via.placeholder.com/2000?text=Visitem+gdr-verderena.github.io
tags: desporto atletismo futsal
 
---
```

Estes atributos são nomeadamente o autor, as tags a imagem de thumbnail passada como url... 

são fundamentais para a criação de um post esteticamente atraente.

e têm a sua sintax própria colocados como na disposição acima


> Atenção as tags existentes são neste momento 

-atletismo

-celebração

-coletividade 

-desporto

-futsal

-informação

-marcha




-Visto o projecto não ter uma base de dados, de modo a melhorar a performance e agilidade do website, as imagens de publicação aconselham-se a ser imagens provenientes de outras plataformas que a alojam (facebook, instagram ...) logo as imagens serám passadas pelo seu URL.


 eg. 


https://scontent.flis9-1.fna.fbcdn.net/v/t1.0-9/115777476_3524332650932706_978080268019378688_n.jpg?_nc_cat=104&_nc_sid=730e14&_nc_ohc=LYv0tBnfD74AX_Ofbwt&_nc_ht=scontent.flis9-1.fna&oh=65a72279b5e0ba3ceaf69bef82527c1b&oe=5F77B41A


> ###  Este Url foi retirado da pagina do facebook de Gdr Verderena
>  Basta que com o clique direito do rato selecionar: **Copiar Endereço da imagem** ou **Abrir Imagem num novo separador e copiar o Url** .


<img src="https://raw.githubusercontent.com/GDR-Verderena/GDR-DOCS/master/img/github06.PNG"  width="75%" />



[EXEMPLO DE ESCRITA DE UM POST](https://github.com/GDR-Verderena/gdr-verderena.github.io/wiki/Posts)

[Guia de MarkdownT](https://guides.github.com/features/mastering-markdown/)




> ###  Este Url foi retirado da pagina do facebook de Gdr Verderena
>  Basta que com o clique direito do rato selecionar: **Copiar Endereço da imagem** ou **Abrir Imagem num novo separador e copiar o Url** .

<img src="https://raw.githubusercontent.com/GDR-Verderena/GDR-DOCS/master/img/github07.PNG"  width="50%" />


> ###  Ao clicar em preview irá verificar como o documento irá ficar.



# Output

## Website

> ### - O conteúdo/Noticia irá ficar disponível entre 1 a 2 min. 

<img src="https://raw.githubusercontent.com/GDR-Verderena/GDR-DOCS/master/img/github08.PNG"  width="50%" />

> ### - O conteúdo/Noticia após ser renderizado. 
<img src="https://raw.githubusercontent.com/GDR-Verderena/GDR-DOCS/master/img/github09.PNG"  width="50%" />


# PWA - Progressive Web App


Uma web app distingue-se de uma aplicação nativa pelas suas capacidades de ser executada em várias plataformas, independentemente do sistema operativo, pois é executada na web através do browser. Isto dispensa a instalação de uma aplicação, estando acessível através do típico URL, o que poupará recursos e memória no dispositivo. Para além disso, alterações e atualizações numa web app são facilmente aplicadas e aprovadas para implementação junto do utilizador. A utilização do browser e de web apps é mais comum no computador, ao passo que as aplicações nativas estão enraizadas nos nossos smartphones.

As aplicações nativas destacam-se das web apps pela sua profundidade e qualidade na experiência de utilização. O facto de serem desenvolvidas propositadamente para um certo sistema operativo e para um certo espetro de dispositivos concede possibilidades mais interessantes. Ao serem instaladas no dispositivo permite que tenham acesso a sensores do dispositivo, notificações, execução offline e em segundo plano, performance tipicamente superior… Tudo com vista em proporcionar uma experiência de utilização superior face às web apps, mais fluida e natural. Ao não estarem disponíveis através de um URL, por norma estão centralizadas e agrupadas em lojas de aplicações, outra caraterística mais amigável para o utilizador.


## Instalação

### No Chrome

#### Android

1. Install a PWA
2. On your Android device, open Chrome Chrome.
3. Go to a website you want to install.
4. Tap Add to home screen.
5. Follow the onscreen instructions to install.

#### Desktop

1. On your computer, open Chrome.
2. Go to a website you want to install.
3. At the top right of the address bar, click Install Add .
4. Follow the onscreen instructions to install the PWA.


<img src="https://raw.githubusercontent.com/GDR-Verderena/GDR-DOCS/master/img/Screenshot_1.jpg"  width="25%" />


<img src="https://raw.githubusercontent.com/GDR-Verderena/GDR-DOCS/master/img/Screenshot_2.jpg"  width="25%" />


<img src="https://raw.githubusercontent.com/GDR-Verderena/GDR-DOCS/master/img/Screenshot_3.jpg"  width="25%" />


<img src="https://raw.githubusercontent.com/GDR-Verderena/GDR-DOCS/master/img/Screenshot_4.jpg"  width="25%" />


<img src="https://raw.githubusercontent.com/GDR-Verderena/GDR-DOCS/master/img/Screenshot_5.jpg"  width="25%" />


<img src="https://raw.githubusercontent.com/GDR-Verderena/GDR-DOCS/master/img/Screenshot_6.jpg"  width="25%" />


<img src="https://raw.githubusercontent.com/GDR-Verderena/GDR-DOCS/master/img/Screenshot_7.jpg"  width="25%" />


<img src="https://raw.githubusercontent.com/GDR-Verderena/GDR-DOCS/master/img/Screenshot_8.jpg"  width="25%" />


<img src="https://raw.githubusercontent.com/GDR-Verderena/GDR-DOCS/master/img/Screenshot_9.jpg"  width="25%" />









[Developer: João Gomes ](https://github.com/Joaosilgo)





