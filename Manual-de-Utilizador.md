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

Ir a [https://github.com/GDR-Verderena/gdr-verderena.github.io](https://github.com/GDR-Verderena/gdr-verderena.github.io)

Realizar Login Na página no Canto Superior Direito

**![github](https://raw.githubusercontent.com/GDR-Verderena/GDR-DOCS/master/img/github01.PNG?token=AEBUSUN2W3F77NQ3PQJYGIS7MLA7E)**
 
![github](https://raw.githubusercontent.com/GDR-Verderena/GDR-DOCS/master/img/github002.PNG?token=AEBUSUKHWYIJYUWHY2Y3L2K7MLBCW)
![github](https://raw.githubusercontent.com/GDR-Verderena/GDR-DOCS/master/img/github02.PNG?token=AEBUSUN2W3F77NQ3PQJYGIS7MLA7E) 
![github](https://raw.githubusercontent.com/GDR-Verderena/GDR-DOCS/master/img/github03.PNG?token=AEBUSUN2W3F77NQ3PQJYGIS7MLA7E) 
![github](https://raw.githubusercontent.com/GDR-Verderena/GDR-DOCS/master/img/github04.PNG?token=AEBUSUN2W3F77NQ3PQJYGIS7MLA7E) 
![github](https://raw.githubusercontent.com/GDR-Verderena/GDR-DOCS/master/img/github05.PNG?token=AEBUSUN2W3F77NQ3PQJYGIS7MLA7E) 
![github](https://raw.githubusercontent.com/GDR-Verderena/GDR-DOCS/master/img/github06.PNG?token=AEBUSUN2W3F77NQ3PQJYGIS7MLA7E) 
![github](https://raw.githubusercontent.com/GDR-Verderena/GDR-DOCS/master/img/github07.PNG?token=AEBUSUN2W3F77NQ3PQJYGIS7MLA7E) 
![github](https://raw.githubusercontent.com/GDR-Verderena/GDR-DOCS/master/img/github08.PNG?token=AEBUSUN2W3F77NQ3PQJYGIS7MLA7E) 
![github](https://raw.githubusercontent.com/GDR-Verderena/GDR-DOCS/master/img/github09.PNG?token=AEBUSUN2W3F77NQ3PQJYGIS7MLA7E) 

```Lisp
(defun diretoria-atual ()
"Define o caminho até ficheiros do projeto do root"
  (let ((path "C:\\Path Of Folder\\"))
    path
  )
)

(defun ficheiro-solucao ()
(let ((ficheiro-path  "C:\\Path Of Folder\\solucao.dat"))
    ficheiro-path
  )
)

```

Após a configuração do path temos entao de abrir o Lisp Works, de seguida abrir o ficheiro Projeto.Lisp e Compilar o mesmo.

![awkward effect](img/LispWork_Gif.gif?sanitize=true "Gif")


# Interface da Aplicação

Com a instalação e a configuração dos ficheiros Podemos assim correr a aplicação:

- [x] Instalação
- [x] Configuração
- [ ] xecutar


Devido a consola não ser *Responsive* aconselha-se á maximização da janela do listener para ter uma melhor experiência de vizualização
# Home Menu

o menu principal mostra as opções do jogo, para qual o utilizador pode 
escolher uma das três opções para jogar e a opção quatro serve para sair 
do programa
```
      
      ______________________________________________________
      §                  JOGO DO CAVALO                      §
      §                  •(Knight Game) •                    §
      §                                                      §
      §                                                      §
      §                                                      §
      §                 1-Solve a Game                       §
      §                 2-Game Rules                         §
      §                 3-Show Boards                        §
      §                 4-Quit                               §
      §                                                      §
      §______________________________________________________§

      Option ->
```
# Solve a Game 
A opção solve a game ou resolver o jogo permite mostrar o menu dos problemas de A a F,
em que o utilizador deve escolher a opção 1 e carregar na tecla enter.

O novo menu mostra 6 opções dos problemas, na qual o utilizador pode escolher uma das 6 opções e sendo a setima (7) opção permite a saida do programa principal.

```
       ______________________________________________________
      §                CHOOSE THE BOARD                      §
      §                                                      §
      §                 1-Problem A                          §
      §                 2-Problem B                          §
      §                 3-Problem C                          §
      §                 4-Problem D                          §
      §                 5-Problem E                          §
      §                 6-Problem F                          §
      §                 7-Home Menu                          §
      §                                                      §
      §______________________________________________________§

      Option ->
```
## Solve Board

### Choose The Problem 
As opções problema A) à F), o utilizador pode escolher um dos problemas para que possa
obter uma solução e atingir o objetivo.
```
 ______________________________________________________
§                CHOOSE THE BOARD                      §
§                                                      §
§                 1-Problem A                          §
§                 2-Problem B                          §
§                 3-Problem C                          §
§                 4-Problem D                          §
§                 5-Problem E                          §
§                 6-Problem F                          §
§                 7-Home Menu                          §
§                                                      §
§______________________________________________________§

Option -> 
```
Neste Menu o utilizador pode escolher correr logo o Algoritmo ou colocar manualmente o cavalo em Jogo e Proceder á Procura da Solução.
```
______________________________________________________
§                                                      §
§                    • GAME MODES •                    §
§                                                      §
§                                                      §
§                 1-GO TO ALGORITHM                    §
§                 2-CONFIGURE BOARD                    §
§                                                      §
§                 0-Home Menu                          §
§                                                      §
§______________________________________________________§ 

Option ->
```
### Choose The Search Algorithm 
 Este menu permite escolher um dos algoritmos BFS,DFS e A*  implementados para obter o resultado de um problema proposto
```
          ______________________________________________________
          §                                                      §
          §                  CHOOSE ALGORITHM                    §
          §                (search algorithm)                    §
          §                                                      §
          §                 1-Algorithm BFS                      §
          §                 2-Algorithm DFS                      §
          §                 3-Algorithm A*                       §
          §                 4-Algorithm SMA*                     §
          §                 0-Home Menu                          §
          §                                                      §
          §______________________________________________________§

Option -> 
```
- ### BFS (Breadth First Search)

BFS ou opção 1, ao escolher este algoritmo o sistema irá resolver o problema escolhido.



- ### DFS (Depth First Search)

DFS ou opção 2: se utilizador optar por escolher o algoritmo DFS, terá de inserir em primeiro
o valor da profundidade para obter a solucão do problema escolhido.


- ### A* 

A* ou opção 3 do menu algoritmos, o utiliador pode escolher a opção 3 , onde o problema é resolvido atraves de heuritica, baseando nas formulas fornecidas pelo enunciado.
o menu heuristica permite que o utilizador escolha uma das duas opções a seguir.

```
 ______________________________________________________
§                          H                           §
§                     (HEURISTIC)                      §
§                                                      §
§                 1-Base (h(x)=o(x)/m(x))              §
§                 2-Base                               §    
§                 0-Home Menu                          §
§                                                      §
§______________________________________________________§

Heuristic -›
```
Os resultados obtidos ao escolher o algoritmo A*, com a base da opção 1

O algoritmo A* com a base da opção 1 mostra os resultados na secção A* output, em que as estatisticas correspondem aos seguintes valores:
G (Profundidade): 2, H (Heuristica): 1.568, tamanho da solução: 6,
Nós gerados: 8, Nós expandidos: 6, Penetração: 0.25, Pointos: 49
Objetivos: 70, Fator de ramificação: 1.085

- ### Outros resultados

# Game Rules 
o menu game rules mostra a descrição do jogo e suas regras
para que o utilizador possa compreender sobre o jogo antes de o iniciar.
```
___________________________   GAME RULES   ____________________________
                            (Knight Game)                  
     1- Esta versão do jogo consiste num tabuleiro 
        com 10 linhas e 10 colunas (10X10)
     2- Em que cada casa possui uma pontuação com valor entre 00 e 99 
        (Aleatório),sem repetição nas celulas do tabuleiro.
     3- O objectivo do jogo é acumular mais pontos que o adversário,
         usando um cavalo de xadrez.
        Cada jogador tem um cavalo da sua cor (branco ou preto).
     4- Todas as jogadas seguintes são efectuadas através de um movimento de cavalo
        (usando as regras tradicionais do Xadrez para o cavalo).
        Um cavalo não pode saltar para uma casa vazia (sem número)
        e também não pode fazê-lo para uma casa que esteja ameaçada pelo cavalo adversário.  
     5- O jogo termina quando não for possível movimentar 
        qualquer um dos cavalos no tabuleiro,
        sendo o vencedor o jogador que ganhou mais pontos.
________________________________________________________________________
```
# Show Boards
Nesta opção o utilizador pode visualizar a lista dos problemas, em que cada um dos problemas pode ser resolvido. 
- ### List of Boards

```
 ______________________________________________________
§              • CHOOSE THE BOARD •
§                                                      §
§                 1-Problem A                          §
§                 2-Problem B                          §
§                 3-Problem C                          §
§                 4-Problem D                          §
§                 5-Problem E                          §
§                 6-Problem F                          §
§                 7-Home Menu                          §
§                                                      §
§______________________________________________________§

Option ->

```


# QUIT 
O menu que permite ao utilizador sair do programa, sem ter a necessidade de realizar o jogo até  o fim ou atingir um dado objetivo.

O utilizador pode efectuar a paragem do jogo, usando a opção 4 do menu principal do jogo do cavalo como mostra abaixo.



# Output

## CONSOLE OUTPUT
O output de console é o resultado obtido atraves do tabuleiro criado e dos algoritmos BFS, DFS, A* 


## FILE OUTPUT
 O output do ficheiro é o resultado obtido através dos algoritmos implementados
  e são visualizdos no output console e no ficheiro de solução.dat,
  exemplo dos resultados obtidos no ficheiro solução segundo o diretoria: 

```
"C:\\Users\\andre.gastao\\Documents\\IA1920\\Projecto\\Projecto_2019_2020_IA_PreFinal\\Projecto_2019_2020_IA\\Projecto\\solucao.dat"

```
```
______________STATS______________ 

 _______  16:02:00 of Saturday, 12/21/2019 (GMT+0)  _______ 


 Final State: 

((NIL NIL T NIL NIL NIL NIL NIL NIL NIL)
 (NIL NIL NIL NIL NIL NIL NIL NIL NIL NIL)
 (NIL NIL NIL NIL NIL NIL NIL NIL NIL NIL)
 (NIL NIL NIL NIL NIL NIL NIL NIL NIL NIL)
 (NIL NIL NIL 22 NIL NIL NIL NIL NIL NIL)
 (NIL NIL NIL NIL NIL NIL NIL NIL NIL NIL)
 (NIL NIL NIL NIL NIL NIL NIL NIL NIL NIL)
 (NIL NIL NIL NIL NIL NIL NIL NIL NIL NIL)
 (NIL NIL NIL NIL NIL NIL NIL NIL NIL NIL)
 (NIL NIL NIL NIL NIL NIL NIL NIL NIL NIL))
 ___________________________________

          Algorithm: BFS 
          G (Depth): 2 
          H (Heuristic): 0
          Solution Length: 6
          Generated Nodes: 12
          Expanded Nodes: 7
          Penetration: 0.16666667
          Points: 49
          Objective: 70
          Average branching factor: 1.198952
          OBJECTIVE NOT REACHED  
```