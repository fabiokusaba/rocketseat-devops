# DevOps - Rocketseat

## 1. O que é um container?
- Ambiente isolado
- Compartilha um host
- Contém todos os elementos necessários para rodar uma aplicação
- LXC: uma forma nativa do Linux de rodar containeres

## 2. E as máquinas virtuais?
- Tudo roda na mesma máquina
- Possui seu próprio SO (Sistema Operacional)

## 3. Docker
- Surgiu há cerca de 15 anos
- Interface para lidar com containeres
- Utiliza o kernel do Linux
- Baseado em imagem
- Facilita o ciclo de entrega
- É leve e portátil

## 4. Isolamento

### 4.1 Como funciona?
- CGroups: funcionalidade que possibilita o controle e a limitação de recursos de um processo
- Namespace: isolamento de recursos (sistema de arquivos, processos e redes)
- Unshare: basicamente visa criar um novo namespace para um processo já existente possibilitando
a execução de processos em um abiente isolado sem a necessidade de uma interface de container

## 5. Open Container Initiative (OCI)

### 5.1 O que é a OCI?
- Estrutura de governança
- Visa facilitar a interoperabilidade
- Garante padrões mantendo a flexibilidade
- Runtime, Imagem, Distro

### 5.2 Objetivos
- Promover containeres agnósticos
- Portabilidade

## 6. Conceitos
- Qual a diferença entre containeres e imagens? Uma imagem é um modelo imutável somente de leitura que
define o que de fato um container será executado, basicamente o build da aplicação. Um container nada mais
é do que uma instância de tempo de execução de uma imagem Docker.
- Dockerfile: manifesto declarativo que vai fornecer informações de como que o container será executado

## 7. Dockerfile & comandos essenciais
- FROM: imagem base (Docker Hub) - ao escolher uma imagem é importante se atentar ao seu tamanho, procure
imagens "slim", ou seja, imagens leves e atente-se as vulnerabilidades
- WORKDIR: diretório em que quero trabalhar dentro da imagem base, por exemplo: "/usr/src/app"
- COPY: basicamente vamos estar copiando um arquivo da nossa interface para dentro do container
- RUN: instrução para rodar um comando, por exemplo: instalar as dependências da nossa aplicação
- COPY: podemos novamente usar esse comando para copiar a nossa aplicação para dentro do container
- RUN: qualquer comando que queremos rodar dentro do container usamos a instrução RUN, por exemplo: fazer o
build da aplicação
- EXPOSE: como boa prática precisamos expor uma porta, por exemplo: 3000, 8080, etc.
- CMD: uma das formas da gente subir a aplicação é através da instrução CMD onde passamos o nosso executável
- "docker build -t <nome_imagem>:<tag> ." : comando para criarmos a nossa imagem, o ponto (".") é utilizado para referenciar o Dockerfile e logo após o nome da imagem como boa prática atribuímos uma tag a ela
- "docker image ls": comando para visualizar as imagens
- "docker image history <nome_imagem>": comando para visualizar o histórico da imagem que foi gerada
- "docker run --rm -p 3000:3000 -d <nome_imagem>": comando para criarmos o container. A instrução "--rm" quer 
dizer que um container tem um ciclo de vida e sua ideia é que ao final do ciclo de vida ele seja deletado 
trazendo a ideia de efemeridade que um container tem. O "-p" estamos mapeando uma porta da nossa interface que
vai apontar para uma porta que está rodando o processo do container. O "-d" permite não ficar preso na execução
do container. Para nomearmos o nosso container podemos passar a flag "--name"
- "docker ps": comando para visualizarmos os containeres
- "docker stop <id_container>": paramos a execução do container
- "docker start <id_container>": inicialiar um container, porém quando passamos a flag "--rm" e paramos o
container ele deleta tudo daquele container e precisamos novamente o comando "docker run" para subi-lo
- "docker logs <id_container>": exibe o histórico de logs do nosso container

### 7.1 .dockerignore
- Utilizado quando queremos ignorar arquivos/pastas para a nossa build da imagem, desta forma copiamos somente
o que for necessário ao build da imagem da aplicação

## 8. Redes e volumes
- Quando falamos de redes/network dentro do docker estamos falando de uma abstração que visa facilitar toda a 
parte comunicativa do container
- Todo container tem uma rede, caso você não especifique uma rede ao rodar o comando "docker run" ele será
associado ao bridge. O bridge é basicamente um driver, uma rede padrão para qualquer container e ela vai
fornecer uma interface que vai fazer o bridge com o docker zero do host, basicamente você vai ter um endereço
já associado ao container e também você vai conseguir fazer comunicação TCP/IP por default
- Como boa prática é interessante que você tenha as suas próprias redes por projeto, ou seja, agrupamento de
aplicação escopados dentro da própria rede, por exemplo: em um projeto Nestjs usamos um banco de dados X e em
outro microsserviço usamos um banco de dados Y
- O none vai isolar o nosso container, então caso você tenha um caso de uso de um container que não vai ter
comunicação externa, por uma questão de segurança por exemplo, você pode associar uma rede none para esse
container e dentro do container a única interface de rede disponível vai ser a própria localhost e qualquer
coisa além disso o container não vai enxergar
- O host tem como objetivo entregar todas as interfaces existentes
- "docker network create <nome_rede>": comando para criar uma nova rede, por default vai ser bridge
- "docker network ls": comando para listar as redes

### 8.1 Redes & comandos essenciais
- "docker network connect <id_rede> <id_container>": comando para conectar um container a uma rede
- "docker network inspect <id_rede>": comando para exibir maiores detalhes da rede
- "docker run --network=<nome_rede> -p 3000:3000 -d <nome_imagem>": ao usarmos a flag "--network" dentro do
nosso comando "docker run" já vamos estar inicializando um container com uma rede já associada a ele, para
tanto essa rede precisa existir. Um detalhe importante é que quando crio um container já associado a uma rede
ele fica associado somente aquela rede, então a bridge não vai aparecer ali

### 8.2 Volumes
- Quando trabalhamos com container a nossa imagem é efêmera, ou seja, isso quer dizer que acessando o nosso
container tudo o que a gente fizer ali dentro, quando você fazer o rebuild do container, esse arquivo não
existe mais. Uma vez que o container deixou de existir o que você criou ali que não faz parte, de fato, do 
seu projeto, da sua build, deixará de existir e aí que entra o volume
- "docker exec -it <id_container> bash": comando que permite entrarmos no modo interativo do nosso container
- "docker run -v <nome_volume>:<caminho_volume> --network <nome_rede> -p 3001:3000 -d <nome_imagem>": comando
para inicializar um container já definindo o seu volume
- "docker volume inspect <nome_volume>": comando para visualizar o volume

## 9. Otimizando containeres

### 9.1 Alpine
- Uma imagem com a tag "alpine" basicamente é uma versão baseada em uma distro Linux muito enxuta servindo
apenas para conseguir rodar a nossa aplicação com o mínimo possível
- O alpine é uma distro Linux super enxuta ideal para executar containeres justamente por ser orientada a 
execução propriamente falando
- "docker exec -it <id_container> sh": um ponto de atenção é que quando estamos rodando com o alpine ele não
possui bash, portanto precisamos usar o "sh" para termos acesso ao container

### 9.2 Múltiplos estágios
- Basicamente o seu maior objetivo é ter múltiplas fases de build onde podemos ter build, teste, desenvolvimento, produção, e assim por diante 
- Em nosso primeiro estágio de build podemos colocar um apelido através do "AS build" onde o "AS" seria um 
alias/apelido 
- Como estamos falando de múltiplos estágios a gente pode ter vários "FROM". Um outro princípio do multi 
stage build é que o estágio seguinte vai sempre conseguir reaproveitar o que já foi feito.
- No estágio seguinte o "COPY" que temos aqui é bem específico porque estamos copiando de um estágio para 
outro estágio e para tanto podemos passar a flag "--from=<apelido> <ponto_trabalho> <arquivo_execucao>"

## 10. Orquestração de containeres

### 10.1 Múltiplos containeres
- Quando estamos trabalhando com mais de um container, por exemplo: um container da aplicação e outro do banco de dados, para que o nosso container da aplicação consiga conectar-se ao banco de dados é necessário
que ambos estejam na mesma network, caso contrário um container não vai conseguir enxergar o outro
- "docker logs <id_container>": comando útil para verificarmos se o container subiu corretamente ou tivemos 
algum erro durante o percurso


### 10.2 Declarando múltiplos containeres com docker-compose.yaml 
- Surgiu para resolver o problema de rodar vários containeres localmente
- É uma ferramente que se limita apenas ao ambiente local, então não vamos falar de docker-compose em 
ambientes produtivos
- "docker-compose up -d": comando para subir o container e utilizamos a flag "-d" para que o nosso terminal 
não fique travado na sua execução
- "docker-compose logs": comando para trazer os logs dos nossos containeres
- "docker-compose build": comando que faz apenas o build
- "docker-compose up --build -d": comando que faz o build e sobe o container
- "docker-compose down": comando para parar os containeres e remover a rede
