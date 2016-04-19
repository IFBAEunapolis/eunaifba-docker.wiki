# Dockerfile

Dockerfile é um arquivo que contém um conjunto de instruções necessárias para se criar uma imagem Docker, ou seja, com posse do Dockerfile de uma determinada imagem, basta modificar o que deseja e recriar a imagem "do zero".

Isso pode demorar um pouco mais, mas essa imagem será muito mais "enxuta" e você terá controle total do seu estado, o que seria bem mais difícil no modelo de efetuar Commit de um container.

Caso não tenha o Dockerfile, você pode usar uma imagem à sua escolha como base e então criar a sua imagem como uma camada acima. 

# Sintaxes básicas


  *  **FROM:** Informa a partir de qual imagem será gerada a nova imagem, lembrando que em poucos casos (Veremos em posts futuros), uma imagem será gerada se um imagem base;
  *  **MAINTAINER:** Campo opcional, que informa o nome do mantenedor da nova imagem;
  *  **RUN:** Especifica que o argumento seguinte será executado, ou seja, realiza a execução de um comando;
  *  **CMD:** Define um comando a ser executado quando um container baseado nessa imagem for iniciado, esse parâmetro pode ser sobrescrito caso o container seja iniciado utilizando alguma informação de comando, como: docker run -d imagem comando, neste caso o CMD da imagem será sobrescrito pelo comando informado;
  * **LABEL:** Adiciona metadados a uma imagem, informações adicionais que servirão para identificar versão, tipo de licença, ou host, lembrando que a cada nova instrução LABEL é criada uma nova layer, o Docker recomenda que você não use muitas LABEL. É possível realizar filtragens posteriormente utilizando essas LABEL.
  *   **EXPOSE:** Expõem uma ou mais portas, isso quer dizer que o container quando iniciado poderá ser acessível através dessas portas;
  *  **ENV:** Instrução que cria e atribui um valor para uma variável dentro da imagem, isso é útil para realizar a instalação de alguma aplicação ou configurar um ambiente inteiro.
  * **ADD:** Adiciona arquivos locais  ou que estejam em uma url, para dentro da imagem.
  *  **COPY:** Copia arquivos ou diretórios locais para dentro da imagem.
  *  **ENTRYPOINT:** Informa qual comando será executado quando um container for iniciado utilizando esta imagem, diferentemente do CMD, o ENTRYPOINT não é sobrescrito, isso quer dizer que este comando será sempre executado.
  *  **VOLUME:** Mapeia um diretório do host para ser acessível pelo container;
  * **USER:** Define com qual usuário serão executadas as instruções durante a geração da imagem;
  *   **WORKDIR:** Define qual será o diretório de trabalho (lugar onde serão copiados os arquivos, e criadas novas pastas);
  *   **ONBUILD:** Define algumas instruções que podem ser realizadas quando alguma determinada ação for executada, é basicamente como uma trigger.


### Exemplo: Criação do Dockerfile para criação da imagen do netbeans.

* FROM ifbaeunapolis/wildfly  `Aqui usamos como base outra imagen que criamos`

* MAINTAINER Huggo Oliveira "huggo.oliveira1@gmail.com"  `Autor da imagen.`
* USER root `O usuario que usamos na máquina.`

* RUN apt-get update && apt-get install -q -y axel unzip xorg git firefox  `Comandos para dar o update no sistema e installar o axell, unzip, xorg, git, e firefox na imagens do netbeans.`

* RUN axel http://download.netbeans.org/netbeans/8.1/final/zip/moduleclusters/netbeans-8.1-201510222201-all-in-one.zip `Comando para baixar o .zip do netbeans.`
* RUN unzip netbeans-8.1-201510222201-all-in-one.zip  `Comando extrair o netbeans.`

* CMD /opt/jboss/netbeans/bin/netbeans `Comando que abre o container, passando o diretorio do aquivo executavel do netbeans.`

