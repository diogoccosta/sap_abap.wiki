**SAP HANA para Desenvolvedores ABAP**

# LICENÇA
<a rel="license" href="http://creativecommons.org/licenses/by-nc-sa/4.0/"><img alt="Licença Creative Commons" style="border-width:0" src="https://i.creativecommons.org/l/by-nc-sa/4.0/88x31.png" /></a><br />Este trabalho está licenciado com uma Licença <a rel="license" href="http://creativecommons.org/licenses/by-nc-sa/4.0/">Creative Commons - Atribuição-NãoComercial-CompartilhaIgual 4.0 Internacional</a>.

# 1. O QUE É SAP HANA?
HANA significa _High Performance Analytical Appliance_, e podemos traduzir de maneira livre para um Hardware Analítico de Alta Performance. O SAP HANA é uma plataforma de gestão de dados em tempo real. O que a SAP fez foi, utilizando tecnologia e hardware de alta performance, desenvolver um software e posteriormente uma plataforma capaz de executar processos transacionais e tratar dados analíticos independente da origem do dado.

O cenário anterior ao SAP HANA era um sistema OLTP (_Online Transaction Processing_) para processamento transacional dos sistemas – um ERP ou CRM, por exemplo, e um sistema OLAP (_Online Analytical Processing_) para processamento e tomada de decisões baseadas em informações analíticas – um BW conectado ao sistema OLTP.

Ele foi introduzido aos produtos SAP no final de 2011. Iniciou com uma solução side-by-side do SAP NetWeaver Business Warehouse. Em meados de 2014, com o novo release do SAP NetWeaver 7.4, a tecnologia ABAP e Java foram atualizadas para permitir o uso da tecnologia SAP HANA. Esta nova release permitiu que os produtos SAP baseados no SAP NetWeaver 7.4 pudessem ser usados e processados de maneira conjunta às novas possibilidades do processamento em memória do SAP HANA. Desta maneira, o SAP HANA foi introduzido a toda família de produtos SAP, o SAP Business Suite.

O SAP HANA não é apenas um banco de dados em memória, mas uma plataforma completa que compreende desde o armazenamento e replicação de dados, funções de análise de dados, busca de textos, análise preditiva e uma plataforma para desenvolvimento de soluções que permite o desenvolvimento de lógica de negócios na camada de banco de dados, como iremos demonstrar neste treinamento. 

# 2. TECNOLOGIA EM MEMÓRIA
No passado, a visão dos fabricantes de software era que com o avanço na velocidade de processamento da CPU os softwares seriam capazes de processar mais rapidamente os programas, melhorando cada vez mais a sua performance com o passar do tempo sem ajustes nos códigos. Mas a velocidade da CPU estagnou. Ao invés de aumentar a velocidade, os fabricantes de hardware começaram a aumentar a quantidade de núcleo por CPU.

Com esta nova realidade, a visão dos fabricantes de software teve que mudar e o desafio agora era revisar seus códigos e garantir que o aumento na velocidade de processamento viria com a melhoria e implementação de novos métodos de programação e algoritmos, como o processamento em paralelo.

Com a gigante diferença entre o acesso mecânico do dado num HD (hard disk) para o dado na memória (considerando memória principal, RAM e cache), vieram as inovações de software para poder utilizar toda esta capacidade colocando os dados na memória principal, comprimindo e particionando os dados no novo modelo do SAP HANA.

Todo banco de dados relacional possui um padrão para o armazenamento dos dados. Existem duas maneiras de armazenar este dado, uma maneira linear e colunar. 

## 2.1 Armazenamento em linhas
Os registros da tabela são armazenados linearmente, um após o outro. Leva-se em consideração a sequencia das colunas das tabelas. Ou seja, são gravadas todas as colunas do registro 1, depois todas as colunas do registro 2 e assim por diante:

 
> Figura 1 - Tabelas Lineares X Colunares
> (criar figura)

A vantagem das tabelas lineares, mais utilizadas em sistemas OLTP, é a sua performance na escrita do registro.

## 2.2 Armazenamento em colunas
Os registros da tabela também são armazenados de maneira linear, um após o outro. A diferença é que a sequência dos registros gravados se leva em consideração as colunas. Ou seja, são gravados todos os registros da coluna A, depois todos os registros da coluna B e assim por diante:
 
> Figura 2 - Tabelas Colunares X Lineares
> (criar figura)

A vantagem das tabelas colunares, mais utilizadas em sistemas OLAP, é a sua performance na leitura de registro. 

# 3 COMPONENTES DO SAP HANA
O SAP HANA possui diversos componentes, como podemos ver na figura abaixo:
 
> Figura 3 - Componentes SAP HANA
> (criar figura)

* **Componentes Centrais:** Banco de Dados HANA, SAP HANA Studio, SAP HANA Client, SAP HANA Application Function Libraries;
* **Replicação de Dados:** SAP LT Replication, SAP HANA Direct Extractor Connection, SAP BusinessObjects Data Services;
* **Preparação de Dados:** SAP HANA Client Package for MS Excel, SAP HANA User Interface for Information Access, SAP HANA Information Composer;
* **Componentes do Lifecycle Management:** SAP Host Agent, Software Update Manager for SAP HANA, SAP Solution Manager Diagnostics Agent.

## 3.1 Banco de Dados SAP HANA
É um banco de dados relacional em memória, desenvolvido e suportado pela SAP, que possui todas as funções básicas de um banco de dados relacional de mercado, como:
* Backup e Recuperação;
* SQL standard;
* ACID (Atomicidade, Consistência, Isolamento e Durabilidade);
* Tabelas lineares, colunares e baseadas em objetos.

Mas também possui suas características próprias para aprimoramento do uso em memória, processamento paralelo do hardware e combinação de OLAP e OLTP numa mesma plataforma, como:
* SQL Script, sua linguagem proprietária de desenvolvimento;
* Bibliotecas de funções próprias;
* Bibliotecas para análise preditiva.

## 3.2 IDE para Desenvolvimento
Podemos desenvolver soluções no SAP HANA utilizando três IDEs:
* SAP HANA Studio, uma versão enxuta do Eclipse apenas para o SAP HANA;
* Eclipse Oxygen (atualmente), framework com as ferramentas SAP necessárias;
* SAP HANA IDE web-based, versão browser da IDE de desenvolvimento para SAP HANA.

Para saber mais sobre as versões disponíveis, acesse: https://tools.hana.ondemand.com e verifique as últimas versões do Eclipse que suportam desenvolvimento ABAP, HANA UI5 e etc, bem como as URL’s para instalação do software necessário no Eclipse.

![Figura 4. Ferramentas de Desenvolvimento SAP para HANA](https://github.com/diogoccosta/sap_abap/blob/master/pictures/Figura%204.%20Ferramentas%20de%20Desenvolvimento%20SAP%20para%20HANA.png)
> Figura 4. Ferramentas de Desenvolvimento SAP para HANA
> (criar figura)

A administração do sistema SAP HANA não é o objetivo deste material, portanto vamos descrever de maneira macro o que pode ser feito no SAP HANA Studio para administração do sistema:
* Iniciar e parar serviços do banco de dados;
* Monitoramento do sistema;
* Alteração da configuração do sistema;
* Gerenciar usuários e permissões;
* Configuração do log de auditoria do sistema.


## 3.3 SAP HANA Client
O SAP HANA Client são as diversas maneiras de conexão ao banco de dados SAP HANA via rede. Podemos conectar ao banco de dados das seguintes maneiras:
* ODBC (Open Database Connection) e JDBC (Java Database Connection), utilizando o SAP HANA Studio, Eclipse e servidores AS JAVA SAP;
* ODBO (OLE Database for OLAP), como alguns clients de BI;
* SQLDBC (SQL Database Connectivity), para uso dos servidores AS ABAP SAP ao sistema SAP HANA.
 
> Figura 5 - SAP HANA Client
> (criar figura)

## 3.4 Bibliotecas de Função SAP HANA
São as bibliotecas que podem aumentar a capacidade de funcionalidades do sistema SAP HANA. Existem dois tipos de bibliotecas desenvolvidas e liberadas pela SAP:
* BFL (Business Function Library), que possui as funções de negócio;
* PAL (Predictive Analysis Library), que possui as funções de mineração de dados (_data mining_) e análise preditiva)


## 3.5 Replicação de Dados
Dependendo da instalação e cenário necessário para implementação do SAP HANA, é necessário replicar os dados do sistema origem ao sistema SAP HANA. Para isto, são utilizadas diferentes ferramentas:
* **SAP Landscape Transformation Replication Server** (SAP LT ou SLT), ferramenta baseada em gatilhos (_triggers_) criados no banco de dados origem e tem um tempo de processamento muito próximo ao tempo real do dado;
* **SAP Data Services**, baseada em ETL (Extraction, Transformation and Load) que possui ferramenta gráfica para modelagem e o tempo de processamento depende da configuração dos jobs a serem executados;
* **Direct Extractor Connection** (DXC), ferramenta também baseada em ETL direto, sem um middleware entre a origem e o destino do dado e o tempo de processamento também depende da configuração dos jobs.

 
> Figura 6 - SAP HANA Replicação
> (criar figura)


## 3.6 Acesso Direto ao SAP HANA
A SAP também disponibiliza ferramentas para acesso e análise dos modelos de dados diretamente no banco de dados do SAP HANA, sem a necessidade de desenvolvimento de relatórios a medida. São elas:
* **SAP HANA Client** for MS Excel, um pacote específico para acesso via MS Excel ao modelo de dados HANA;
* **SAP HANA UI** for Information Access, 
* **SAP HANA Information Composer**, uma alternativa para criação de visões analíticas baseada no browser.


## 3.7 Componentes Lifecycle Management
O HALM, ou _HANA Application Lifecycle Management_, é o conjunto de componentes que fazem a gestão do ciclo de vida da solução SAP HANA desde a instalação, manutenção periódica, transporte de mudanças, atualização de componentes e monitoramento diário.
* **On-site Configuration Tool**, é a ferramenta para modificações nas instalações do SAP HANA como adicionar um novo hardware, adicionar uma nova biblioteca de funções, configurar a conexão com o SAP Solution Manager e etc;
* **SAP Host Agent**, cara servidor SAP HANA roda um Host Agent próprio, possibilitando o monitoramento dos servidores individualmente
* **Software Update Manager**, é o software responsável por fazer o download e instalação diretamente do SAP Service MarketPlace;
* **Diagnostics Agent**, possibilita ao SAP Solution Manager informações detalhadas do SAP HANA para execução dos processos de monitoramento periódicos como Root Cause Analysis e EarlyWath Alert.

 
# 4 AMBIENTE DE DESENVOLVIMENTO
Como já comentamos, existem três tipos de IDEs para o desenvolvimento e administração do SAP HANA. Ao longo deste treinamento, iremos demonstrar o uso através do Eclipse com as ferramentas SAP HANA.
O Eclipse é um framework de desenvolvimento de código aberto e que permite o desenvolvimento de soluções para diversos softwares. A SAP, atualmente, trabalha em com o SDK do Eclipse para disponibilizar ferramentas de desenvolvimento adicionais para o uso de sua plataforma, como:
* ABAP Development Tools for SAP NetWeaver;
* Modeling Tools for SAP BW/4HANA and SAP BW powered by SAP HANA;
* SAP HANA Tools
* SAP Mobile Platform Tools
* UI Development Toolkit for HTML5

## 4.1 Instalação
Para a instalação, você deve acessar a página do SAP HANA contendo as versões disponíveis do Eclipse e a URL dos softwares da SAP para instalação: https://tools.hana.ondemand.com.

Lembre-se de verificar a instalação compatibilidade do seu sistema operacional e do Java instalado.

## 4.2 Ferramentas de Desenvolvimento
Após a instalação do Eclipse, você deve instalar as ferramentas de desenvolvimento necessárias:
* ABAP Development Tools for SAP NetWeaver
* SAP HANA Tools

Com estas duas ferramentas já será possível modelar no banco de dados HANA e acessar o ambiente ABAP para desenvolvimento.

## 4.3 Conhecendo o Eclipse
O Eclipse inicia com o carregamento de todas as bibliotecas necessárias. Após este carregamento, será mostrada a tela de boas vindas com a perspectiva inicial, geralmente a perspectiva que foi feito o download da versão do Eclipse.
 
> Figura 7 - Eclipse
> (colocar tela do eclipse)

Acima vemos a tela principal do Eclipse e seus componentes:
1. Navegador, aonde iremos criar os projetos, adicionar e configurar as entradas de sistemas, navegar entre os conteúdos de cada sistema e projetos;
2. Lista de Utilização, Esboço e Encadeamento de Objetos, etc, dependendo da perspectiva esta visão terá uma utilidade, para a visão de modelagem do HANA terá uma lista de utilização deste objeto em outros, por exemplo;
3. Editor Principal, é a visão principal aonde iremos criar e editar os objetos;
4. Barra de Menus, contendo os principais menus com as funcionalidades do Eclipse;
5. Barra de Ferramentas, atalho para as ferramentas mais utilizadas dependendo da perspectiva.

## 4.4 Conectando no Banco de Dados SAP HANA
Para trabalhar com o SAP HANA devemos criar uma conexão ao banco de dados diretamente. O acesso ao banco de dados SAP HANA deve ser feito através de um usuário e senhas distintos do acesso ao sistema SAP conectado ao SAP HANA. Estes dados são fornecidos separadamente e os controles de acesso podem variar.

Iremos abrir a perspectiva SAP HANA Developer clicando no menu: ```Window``` -> ```Perspective``` -> ```Open Perspective``` -> ```Other```. Você deverá selecionar a perspectiva SAP HANA Developer na caixa popup que aparecer e clicar em OK:
 

Com a perspectiva SAP HANA Developer aberta, iremos selecionar a aba Systems e clicar no ícone Add System:
 
> Figura 8 - SAP HANA Developer - Adicionando Sistema
> (criar figura)

Em seguida iremos preencher os dados de acesso ao banco de dados SAP HANA:
* Host Name, deve ser o IP ou nome do servidor do banco de dados HANA;
* Instance Number, deve ser o número da instancia;
* Mode, em geral deixamos marcado Single Instance;
* Description, pode ser detalhado um nome à conexão que está sendo criada para melhor organização dos sistemas.

Após o preenchimento, você deve clicar em “Next“ e seguir para o fornecimento do usuário e senha de acesso ao sistema:
* User Name, nome do usuário fornecido pela equipe de segurança ou acesso,
* Password, senha padrão inicial fornecida pela equipe de segurança ou acesso. A mudança é solicitada quando é feita a primeira conexão com sucesso ao sistema.
* Store user name and password in secure storage, é a opção para gravar os dados de acesso nos arquivos de configuração do Eclipse.

Pronto! Se tudo estiver correto você estará conectado ao banco de dados SAP HANA e deverá aparecer um ícone na aba de sistemas contendo um servidor com o status atual (verde, amarelo, vermelho ou cinza), o nome do usuário entre parênteses e a descrição do sistema dada no momento da criação do acesso.

## 4.5 Organização da Visão de Navegação
Dentro da visão de navegação é demonstrara uma árvore para navegação entre os componentes do sistema SAP HANA. Cada nó possui uma funcionalidade e abrange certos tipos de objetos, como:
 
> Figura 9 - Eclipse Visão de Navegação
>  (colocar figura)

* **Catalog**, demonstra os objetos do banco de dados como as tabelas, visões, procedures e etc.
* **Content**, demonstra os pacotes do repositório do banco de dados, utilizado para organização dos desenvolvimentos;
* **Provisioning**, dependendo do sistema conectado, este nó demonstra as origens de dados para as replicações existentes no sistema;
* **Security**, este nó demonstra a gestão de segurança com as ferramentas de criação de usuários e perfis de acesso.

### 4.5.1 Catálogo
O catálogo no sistema SAP HANA demonstra a estrutura de objetos do banco de dados separado por schemas. Um schema de banco de dados agrupa diversos objetos do banco de dados proporcionando uma divisão lógica entre eles.

A comunicação entre o sistema de aplicação SAP NetWeaver e o sistema de banco de dados SAP HANA é geralmente feito através de um único usuário, que possui seu schema no banco de dados. O sistema SAP HANA também possui um usuário e schemas próprios para uso interno, é o SYS com os schemas iniciam com _SYS.

Dentro dos schemas iremos encontrar diversos objetos do banco de dados, vamos listar abaixo os objetos e suas funcionalidades ou descrição:
* **Columm View**, são as visões do SAP HANA baseadas em tabelas colunares;
* **Function**, função que pode efetuar cálculos e integradas diretamente em um SELECT;
* **Index**, facilita a indexação e ordenação dos registros;
* **Procedure**, algoritmos a serem executados no SAP HANA que podem ser reutilizados;
* **Sequence**, similar ao range de numeração, permite a criação de sequências de numerações únicas;
* **Synonym**, é um apelido para tabelas, visões, procedures e sequencias do banco de dados;
* **Table**, é um conjunto de dados dispostos em colunas e linhas;
* **Trigger**, é um gatilho que, associado a um determinado evento, executa funções e algoritmos;
* **View**, é o resultado de uma busca dos dados com o objetivo de visualização.

Em geral a utilização do nó Catálogo será restrito a visualização e demonstração de dados existentes. Continuaremos a criar as tabelas dos bancos de dados SAP HANA através do Dicionário de Dados no SAP NetWeaver, garantindo a integridade e estabilidade da solução. Em alguns casos, as tabelas poderão ser criadas através de ferramentas de replicação.
	
Se abrirmos o schema ABAP dentro do nó Catálogo poderemos buscar os diferentes objetos listados acima por sua categoria em cada pasta utilizando o Filtro ou buscando diretamente clicando com o botão direito do mouse no catálogo e escolhendo Find Table. Aparecerá uma lista contendo o resultado da busca.

Para exibir a definição do objeto clicamos em cima do objeto com o botão direito, depois Open Definition. Será exibida uma tela descrevendo o nome do objeto, o schema a que ele pertence e o tipo. Também são exibidas suas colunas ou modelo gráfico da sua representação, dependendo do objeto.

Existem três maneiras de exibir os dados de um objeto:
* **SQL Console**, clicando com o botão direito do mouse sobre o sistema, ou o catálogo, ou o nó do catálogo e selecionando Open SQL Console. Será exibido um console para inserir um comando SQL e execução;
* **Open Content**, clicando com o botão direito do mouse sobre o objeto e selecionando Open Content. Exibirá o resultado de uma seleção de dados de até 1.000 registros encontrados e a tela de resultado da seleção logo abaixo.
* **Open Data Preview**, clicando com o botão direito sobre o objeto e selecionando Open Data Preview. Exibirá uma tela contendo três abas: Raw Data, Distinct value e Analysis. Esta exibição é excelente para verificar uma quantidade maior de registros, efetuar filtros e aplicar algumas funções analíticas na visualização.

### 4.5.2 Conteúdo
A aba Conteúdo organiza de maneira hierárquica os objetos do banco de dados SAP HANA em Pacotes. Cada objeto pode pertencer apenas a um Pacote SAP HANA.

Os objetos standard SAP estão contidos no Pacote principal sap. O seu pacote deve ser criado paralelo ao pacote sap e deve refletir de maneira clara a organização hierárquica da organização dos objetos, seja por módulo, produto, solução, equipe e etc.. Podemos organizar diversos Pacotes de desenvolvimento em Delivery Unit.

As Delivery Unit formam um grupo uniforme que garante a estabilidade para a replicação dos ajustes entre os ambientes SAP HANA do landscape. O conceito e utilização será descrito posteriormente.

Dentro dos pacotes podemos criar uma série de objetos de desenvolvimento:
* **Package**, a organização primária dos objetos de desenvolvimento;
* **Attribute View**, utilizada para selecionar uma parte específica de dados ou colunas de tabelas do banco de dados utilizando junções, ou joins;
* **Analytic View**, utilizada para modelar visões específicas de análise multidimensional;
* **Calculation View**, são utilizadas quando não é possível utilizar apenas visões de atributos ou analíticas, pode ser gerada utilizando a linguagem SQLScript também;
* **Analytic Privilege**, restringe o acesso ao registro;
* **Procedure**, são utilizadas para encapsular algoritmos com a função de reutilização;
* **Decision Table**, utilizadas para desenvolvimento de regras de negócios no banco de dados.

Neste documento iremos descrever no detalhe as Attribute, Analytic e Calculation Views.

Igualmente a um objeto de desenvolvimento ABAP, os objetos SAP HANA possuem status como ativo e inativo. Quando criamos inicialmente um objeto ele fica com o status de inativo. Podemos validar o objeto antes de ativá-lo diretamente, como fazemos em objetos ABAP no SAP NetWeaver. A validação demonstra um log com o processo feito, assim como a ativação que é feita via processamento de job.

A validação é feita com o botão Save and Validate e a ativação é feita com o botão Save and Activate , que também possibilita salvar e ativar todos os objetos inativos do usuário atual.

Quando um objeto criado no nó Conteúdo é ativado com sucesso, é criado um ou mais objetos de banco de dados no schema standard ```_SYS_BIC``` no nó Catálogo. Os objetos descritos no nó Conteúdo são objetos de desenho, ou design time objects, e os objetos descritos no nó Catálogo são objetos de execução ou runtime objects.
No caso de uma visão de atributo (verificar exemplo de attribute view) uma visão de coluna e um sinônimo serão gerados no schema ```_SYS_BIC```. A visão de coluna (columm view) é o objeto da visão de atributo (attribute view) criada no SAP HANA e o sinônimo (synonym) é um apelido para o objeto criado. Existe também o sinônimo public (public synonym) que permite acessar este objeto através de todo o sistema sem a necessidade de indicar o seu schema do banco de dados.
 
> Figura 10 - Sinônimos
> (colocar tela dos sinônimos)

Os objetos de banco de dados do SAP HANA também possuem um controle de versionamento. É possível verificar através do botão History  . Você consegue verificar as versões ativas geradas do objeto, mas não consegue verificar as mudanças efetuadas entre as ativações.

Se o seu objeto não estiver ativo ainda, é possível alternar a visão inativa e ativa dele com o botão Switch Version  . Como no SAP NetWeaver, podemos também voltar versões anteriores ativas através desta funcionalidade.

### 4.5.3 Provisionamento
É responsável por descrever os provisionamentos de dados criados através das ferramentas de replicação de dados. Não é objetivo deste treinamento e não será abordado.

### 4.5.4 Segurança
Possui as ferramentas de segurança do banco de dados SAP HANA. Em geral, é utilizada pela equipe que administra os acessos e monitora o ambiente SAP HANA.

Para nós, é possível verificar as permissões dadas pelos administradores ao nosso usuário.
 
> Figura 11 - Usuário e acessos
> (colar figura do usuário)

 
# 5 DESENVOLVIMENTO SAP HANA
O SAP HANA permite efetuar cálculos diretamente sobre os dados na memória principal sem a necessidade de transformação prévia. Os desenvolvimentos destes cálculos, em sua maioria, podem ser feitos de maneira gráfica, sem a necessidade da digitação de uma linha de código SQLScript, como iremos verificar posteriormente. A partir do release ABAP 7.4 estas visões podem ser exportadas ao Dicionário de Dados do SAP NetWeaver também e acessadas diretamente pela aplicação via programação ABAP.

Todo sistema de banco de dados relacional permite a criação de visões. O SAP HANA possui a Visão Colunar, ou Columm View, que permite a utilização dos motores específicos do sistema como geolocalização, análise preditiva e etc.. Um pré-requisito para a criação de visões colunares é a utilização de tabelas colunares.

Dentro das visões podemos executar operações de cálculos como sumarização ou verificação da existência de dados. Mas existe um limite para o uso destes cálculos se utilizarmos o Open SQL na aplicação SAP NetWeaver. Algumas operações de cálculos e validações mais complexas como unidades de medida e valores financeiros, operações matemáticas e conversões fazem parte das atividades diárias que executamos quando desenvolvemos em ABAP na camada de aplicação.

O SAP HANA permite revisitarmos o paradigma Code Pushdown, ou simplesmente code-to-data.

## 5.1 Code Pushdown
Agora que possuímos uma ferramenta capaz de executar processamentos e cálculos diretamente na memória, evitando gargalos de processos mecânicos de hardware e HD’s, devemos revisitar o paradigma Code Pushdown e fazer o uso da ferramenta aumentando a capacidade de desenvolvimento na camada do banco de dados SAP HANA.

Quando desenvolvemos em ABAP utilizamos o conceito data-to-code. Trazemos os dados necessários do banco de dados à camada de aplicação do sistema e efetuamos os cálculos matemáticos, conversões, transformações e etc. para exibição na camada de apresentação posteriormente.
 
> Figura 12 - Data-to-Code X Code-to-Data
> (colar figura data-to-code e code-to-data)

O grande desafio agora é utilizar o SAP HANA e suas funcionalidades para inserir nas lógicas de processamento, visões, atributos e cálculos o máximo de complexidade e algoritmos de cálculos.

## 5.2 Modelagem de Visões
Como já demonstrado anteriormente, no nó ```Conteúdo``` temos os objetos de desenho do banco de dados SAP HANA. Agora iremos verificar no detalhe suas características e principais utilizações.

### 5.2.1 Visões de Atributos
As Visões de Atributos, ou Attribute Views, são utilizadas principalmente para criar uma visão com colunas delimitadas baseadas em relacionamentos de tabelas do banco de dados SAP HANA já existentes.

Estes relacionamentos são feitos através de joins entre as tabelas. Abaixo descrevemos a utilização de cada um:
* **Inner Join**, neste caso apenas os dados contidos na intersecção das tabelas relacionadas serão retornados, respeitando a cláusula WHERE como seleção dos dados da tabela primária e também a cláusula ON do encontro entre a tabela primária e secundária;
* **Left Outer Join**, neste caso serão retornados os dados contidos na tabela primária, respeitando a cláusula WHERE, adicionando também as colunas com os valores resultantes do encontro entre a tabela primária e secundária, de acordo à clausula ON do Join;
* **Right Outer Join**, caso inverso ao Left Outer Join, serão retornados os dados contidos na tabela secundária, respeitando a cláusula WHERE adicionando também as colunas com os valores resultantes do encontro entre a tabela secundária e a tabela primária, de acordo à cláusula ON.

Existem ainda dois tipos de joins disponíveis para utilização na plataforma SAP HANA:
* **Text Joins**, usado para leitura de textos dependendo do idioma de entrada. Neste caso, uma coluna indicando o idioma deve ser usada;
* **Referencial Joins**, uma maneira diferente de efetuar um Inner Join. _(verificar texto)_

Ao modela a visões de atributos devemos considerar os seguintes conceitos na aplicação:
* **Attributes**, são as colunas que devem ser expostas como saída para a visão;
* **Key Attributes**, especificam uma chave única de entrada para a coluna, são extremamente importantes para as visões com a categoria Dimensão e Visões Analíticas;
* **Filters**, definem os filtros aplicados às colunas, como a cláusula WHERE dos SELECTs;
* **Hierarquies**, são definições da hierarquia no relacionamento dos atributos.

**Criando uma Visão de Atributos**
Para criar uma visão de atributos devemos clicar com o botão direito no pacote e selecionar ```New``` -> ```Attribute View``` pela perspectiva HANA Modeler.

Na caixa de diálogo seguinte devemos preencher o nome da visão, como padrão iremos utilizar ‘AT_’ para o prefixo do nome e identificação rápida do tipo de objeto, e uma breve descrição da sua funcionalidade ou título. Também selecionaremos o subtipo da visão de atributos, que iremos detalhar mais a frente.

Ao finalizar o preenchimento e clicar em Finish, será aberta a visão de atributo com 2 caixa principais: Semantics e Data Foundation.
 
> Figura 13 - Visão de Atributo
> (colocar figura geral de uma attribute view)

A caixa Semantics indica a saída principal do objeto correspondente com as suas colunas de saída, campos chaves, labels, se a visão será por client específico ou cross client e suas hierarquias. Toda visão deve ter pelo menos um campo chave na saída.

A caixa Data Foundation é aonde são inseridas as tabelas e realizados os joins com suas correspondências indicando a sua cardinalidade e tipo de join (inner, left outer e right outer).
 
> Figura 14 - Tipos de Joins e Cardinalidade
> (colocar figura joins)


**Filtros**
Um filtro pode ser adicionado às tabelas necessárias com a caixa Data Foundation selecionada, na janela de Detalhes e clicando com o botão direito em cima do campo que será aplicado o filtro e selecionando Apply Filter. Será aberta uma caixa de diálogo aonde deve-se preencher o operador e o valor a ser aplicado no filtro. Similar a cláusula WHERE quando criamos uma seleção de dados no Open SQL do SAP NetWeaver.
 
> Figura 15 - Filtros
> (colocar figura da criação de filtro)

**Colunas Calculadas**
Como parte integrante das funcionalidades do SAP HANA, dentro das visões de atributos podemos além de efetuar os joins entre tabelas do banco de dados, gerando um objeto único e reutilizável dentro da nossa plataforma de solução, também podemos criar colunas com cálculos matemáticos, medidas e trabalhar com textos.

A criação de uma coluna calculada é feita na caixa Data Foundation na janela de saída clicando no botão ```New``` -> ```Calculated Columm```. Será aberta uma janela com os detalhes da criação da coluna calculada aonde deve-se iniciar preenchendo o nome da nova coluna, para facilitar a visualização da mesma dentro das saídas de colunas utilizaremos o prefixo ‘CC_’ e a descrição breve no campo Label.

Logo abaixo teremos o tipo de dado que será criado e o tamanho, Data Type e Length respectivamente. Caso seja um campo tipo Decimal também será habilitada a informação Scale para indicar quantas casas decimais o campo irá utilizar.

Dentro da caixa Expression Editor teremos a nossa expressão de cálculo que pode ser digitada inteiramente ou criada a partir dos atalhos descritos nas caixas mais abaixo:
* **Elements**, indica quais os elementos desta Data Foundation podem ser utilizados na expressão, como as colunas atuais de saída e outras colunas calculadas;
* **Operators**, são os principais operadores como adição, subtração, validação de conteúdo e etc;
* **Functions**, são as funções disponíveis no SAP HANA para efetuar os cálculos, sejam matemáticos, de expressões de textos, espaciais como geolocalização, rotas e etc.
 
> Figura 16 - Colunas Calculadas
> (colocar figura da criação de colunas calculadas)

**Time**
Para casos específicos de visões de atributos baseadas em data e hora, podemos utilizar o subtipo Time a partir da primeira caixa aberta quando criamos a visão.

Este subtipo de visão de atributo permite criar de maneira específica uma visão que poderá tratar de maneira mais fácil as conversões de data e hora do sistema SAP HANA. Para isto é necessário criar um novo registro de tempo, clicando na visão inicial da perspectiva HANA Modeler, janela Quick View e selecionar Generate Time Data.
 
> Figura 17 - Time Data
> (colocar figura Generate Time Data)

Na caixa de diálogo aberta selecionaremos o sistema que iremos criar o objeto, se tiver mais de um criado na sua janela de Sistemas, e posteriormente escolheremos o tipo de calendário:
* **Gregorian,** calendário padrão mundial para indicar alguma data ou período específico como fechamento de vendas e etc;
* **Fiscal**, calendário fiscal para fechamento da empresa.

Após a definição do tipo de calendário, podemos indicar a granularidade do dado desde o Ano até o Segundo. Após a definição da granularidade a janela exibe ou inibe campos a mais para definição do intervalo necessário de ano, meses, dias da semana e etc.

As entradas criadas utilizando o tipo Fiscal serão criadas na tabela M_FISCAL_CALENDAR dentro do schema _SYS_BI e as entradas utilizando o tipo Gregorian, dependendo da criação, nas tabelas M_TIME_DIMENSION, M_TIME_DIMENSION_YEAR, M_TIME_DIMENSION_MONTH e M_TIME_DIMENTION_WEEK.

### 5.2.2 Visões Analíticas
As Visões Analíticas, ou Analytic Views, são visões específicas do SAP HANA com a finalidade de cálculo e análise de informações chaves. Geralmente ela é comparada a modelagem dimensional clássica, o Esquema Estrela, aonde colocamos a tabela fato ao centro e as dimensões ao redor, formando uma estrela como o nome já descreve.

 
* Figura 18 - Modelo Estrela
* (colocar figura modelo estrela)

Afim de melhorar o entendimento sobre as visões analíticas, vamos entender o conceito das tabelas e o seu funcionamento:
* **Tabelas Fato**, é a tabela aonde serão armazenados os valores no menor grau de granularidade possível das medidas. Por exemplo, uma tabela contendo as ordens de vendas e seus valores e quantidades totais (medidas);
* **Tabelas Dimensão**, é a tabela aonde estão o detalhamento dos atributos chaves da tabela fato. Por exemplo, o nome do cliente da ordem de venda, região de vendas, UF’s relacionadas as ordens de vendas e etc.

O desenvolvimento de visões analíticas é feito como base da necessidade de uso de informações de dados mestres com informações de medidas ou cálculos que podem ser medidos a menor granularidade possível, de acordo aos dados mestres. Esta relação, como definimos anteriormente, é das tabelas fato com as dimensões.
Entretanto, para uma visão analítica ser totalmente gerada e validade, é necessário pelo menos um campo de medida dentro do modelo de dados.

**Criando uma Visão Analítica**
Para criar uma visão analítica, devemos clicar com o botão direito no pacote e selecionar ```New``` -> ```Analitic View``` pela perspectiva HANA Modeler.

Na caixa de diálogo seguinte devemos preencher o nome da visão, como padrão iremos utilizar ‘AN_’ para o prefixo do nome e identificação rápida do tipo de objeto, e uma breve descrição da sua funcionalidade ou título. Também selecionaremos o subtipo da visão analítica.

Ao finalizar o preenchimento e clicar em Finish, será aberta a visão de atributo com 3 caixa principais: Semantics, Star Join e Data Foundation.

 
> Figura 19 - Visão Analítica
> (colocar figura visão analítica)

A caixa Semantics indica a saída principal do objeto correspondente com as suas colunas de saída, campos chaves, labels, se a visão será por client específico ou cross client e suas hierarquias. Toda visão deve ter pelo menos um campo chave na saída.

A caixa Star Join é aonde são definidas as dimensões das visões de atributos ou de entrada pela caixa Data Foundation, delimitando e calculando colunas e medidas necessárias.

A caixa Data Foundation é aonde são inseridas as tabelas fato base para a visão analítica e faz parte da entrada da caixa Star Join.

A composição das tabelas nas caixas Data Foundation e Star Join resultam no modelo de dados para analise da informação a ser selecionada na visão analítica.
 
> Figura 20 - Visão Analítica - Modelo Join
> (colocar figura visão analítica)

As medidas são os campos de valor ou quantidade que fazem parte da caixa Star Join e podem ser adicionados através da caixa Data Foundation, da tabela fato, ou criada através de colunas calculadas definidas na caixa Star Join.

**Colunas Calculadas**
A criação das colunas é basicamente o mesmo processo das colunas já descritas para as visões de atributos, mas é feita na caixa Star Join na janela de saída clicando no botão ```New``` -> ```Calculated Columm```. Será aberta uma janela com os detalhes da criação da coluna calculada aonde deve-se iniciar preenchendo o nome da nova coluna, para facilitar a visualização da mesma dentro das saídas de colunas utilizaremos o prefixo ‘CC_’ e a descrição breve no campo Label.

Logo abaixo teremos o tipo de dado que será criado e o tamanho, Data Type e Length respectivamente. Caso seja um campo tipo Decimal também será habilitada a informação Scale para indicar quantas casas decimais o campo irá utilizar.

No caso das visões analíticas, as colunas calculadas são medidas de valores como montante ou unidades e deve-se selecionar o ```Columm Type``` -> ```Measure``` na caixa de diálogo.

Dentro da caixa Expression Editor teremos a nossa expressão de cálculo que pode ser digitada inteiramente ou criada a partir dos atalhos descritos nas caixas mais abaixo:
* **Elements**, indica quais os elementos desta Data Foundation podem ser utilizados na expressão, como as colunas atuais de saída e outras colunas calculadas;
* **Operators**, são os principais operadores como adição, subtração, validação de conteúdo e etc;
* **Functions**, são as funções disponíveis no SAP HANA para efetuar os cálculos, sejam matemáticos, de expressões de textos, espaciais como geolocalização, rotas e etc.
 
> Figura 21 – Visões Analíticas - Colunas Calculadas
> (colocar figura da criação de colunas calculadas para visões analiticas)

**Conversão de Moeda e Unidade**
Outra funcionalidade das Visões Analíticas são as conversões de valores monetários e unidades de medida. Esta funcionalidade pode ser aplicada para ser efetuada diretamente em uma coluna da sua visão ou criando uma coluna calculada baseada na conversão da sua coluna atual. Portanto, podemos ter a saída diretamente na sua visão com o valor já convertido ou manter o valor original e uma coluna adicional para mostrar o valor convertido.

Para criar um campo de conversão baseado numa coluna calculada, devemos criar esta coluna clicando no botão ```New``` -> ```Calculated Columm```. Será aberta uma janela com os detalhes da criação da coluna calculada aonde deve-se iniciar preenchendo o nome da nova coluna, para facilitar a visualização da mesma dentro das saídas de colunas utilizaremos o nome do campo a ser convertido acrescido do sufixo ‘_<moeda ou unidade>’.

No campo Columm Type selecionar Measure, para indicar que será uma medida de cálculo. O campo Calculate Before Agregation deve estar desmarcado sempre que a data para o cálculo da conversão e a moeda de saída estiverem informadas de forma manual. Se os valores forem Input Parameters, este campo deve estar marcado.

Em seguida temos que colocar o campo de entrada do valor na aba já aberta Expression:
 
> Figura 22 - Visões Analíticas - Conversão de Moeda

Se precisar efetuar algum cálculo prévio, deve ser feito neste editor. Após definir a entrada, clicar no botão Semantics e definir a regra de conversão.

Abrirá uma seleção do Semantic type:
* **Amount with Currency Code**: aonde iremos detalhar a redução de casas decimais ou conversão de moeda do campo. Os campos necessários são muito simulares à aba Currency/Quantity Fields, quando indicamos a origem da referência aos campos de valor e quantidade.
* **Quantity with Unit of Measure**: aonde iremos detalhar a conversão da unidade de medida, também muito simulares à aba Currency/Quantity Fields como comentado acima.

> Figura 23 - Visões Analíticas - Tipos de Conversão

O ideal é utilizar campos de entrada, ou os Input Parameters, para definir as datas de conversão e moeda de saída. Mas definindo manualmente conforme descrito anteriormente você obterá o resultado da conversão sem nenhum problema:

> Figura 24 - Visões Analíticas - Detalhe da Conversão

### 5.2.3 Visões de Cálculo
As Visões de Cálculo, ou Calculation Views, são utilizadas quando as visões de atributos e analíticas não conseguem atingir a necessidade da solução. Caso tenhamos uma necessidade de efetuar cálculos baseados em muitos Joins de tabelas, utilizando várias visões de atributos como entrada, por exemplo. A Visão de Cálculo possui todas as funcionalidades das outras visões no mesmo objeto de banco de dados organizada por nós.

É possível criar os seguintes objetos dentro das visões de cálculo:
* **Join**: da mesma maneira que criamos nas visões de atributos e com as mesmas variedades de Joins;
* **Projection**: uma lista de campos de uma tabela ou visão, aonde podemos incluir ou esconder os campos para utilização na visão;
* **Aggregation**: para executar o cálculo de algum campo ou conversão de unidade de valor ou medida;
* **Union**: criar uma união entre outros nós gerando uma saída única.

Para manter um ambiente de desenvolvimento organizado, utilizamos as visões de atributos para definir as principais necessidades de Joins da solução e as visões de cálculo de forma a complementar a informação. Também criamos visões de cálculos particionadas quando os cálculos gerados podem ser reutilizados em outros processos.

**Criando uma Visão de Cálculo**
Para criar uma visão de cálculo, devemos clicar com o botão direito no pacote e selecionar ```New``` -> ```Calculation View``` pela perspectiva HANA Modeler.

Na caixa de diálogo seguinte devemos preencher o nome da visão, como padrão iremos utilizar ‘CA_’ para o prefixo do nome e identificação rápida do tipo de objeto, e uma breve descrição da sua funcionalidade ou título. Também selecionamos a categoria em Data Category:
* **Cube**: desta maneira a visão deverá ter pelo menos um campo indicando uma medida, como as visões analíticas. O nó padrão será uma Aggregation, se não marcada a opção Star Join. Se for marcada, o nó padrão será um Star Join;
* **Dimension**: desta maneira a visão não terá a necessidade de ter campos indicando medidas e poderá ser utilizado como Dimensão em Visões Analíticas ou Visões de Cálculo do tipo Cubo. O nó padrão será uma Projection;
* **Branco**: desta maneira a visão poderá ter um campo indicado medidas, mas não obrigatório. O nó padrão será uma Projection.

Ao finalizar o preenchimento e clicar em Finish, será aberta a visão de cálculo com 2 caixa principais: Semantics e Aggregation ou Projection, dependendo do tipo selecionado.

 
> Figura 25 - Visões de Cálculo
>  (colocar figura visão de cálculo)

A caixa Semantics indica a saída principal do objeto correspondente com as suas colunas de saída, campos chaves, labels, se a visão será por client específico ou cross client e suas hierarquias. Toda visão deve ter pelo menos um campo chave na saída.

A caixa Aggregation ou Projection são as primeiras caixas a serem disponibilizadas, conforme necessidade da solução. A modelagem da visão de cálculo começa com a inclusão dos tipos de nós necessários:

A partir da inclusão das caixas, realização das conexões, Joins e cálculos, deve-se marcar os campos para saída deste nó. Estes campos marcados como saída serão os campos de entrada para o próximo nó a ser conectado ou criado.

 
> Figura 26 - Visões de Cálculo - Incluindo Joins

**SQL Script**
Também podemos criar Visões de Cálculo via SQL Script, mas o intuito deste treinamento não é aprofundar em SQL Script. Desta maneira, apenas iremos demonstrar como criar uma visão utilizando o SQL Script.
Para criar uma visão de cálculo usando SQL Script iremos iniciar da mesma maneira. Devemos clicar com o botão direito no pacote e selecionar New  Calculation View pela perspectiva HANA Modeler.

Na caixa de diálogo seguinte devemos preencher o nome da visão, como padrão iremos utilizar ‘CA_’ para o prefixo do nome e identificação rápida do tipo de objeto, e uma breve descrição da sua funcionalidade ou título. Também selecionamos a categoria em Data Category e selecionamos o tipo SQL Script em Type. 
 
> Figura 27 - Visões de Cálculo - SQL Script

Ao finalizar o preenchimento e clicar em Finish, será aberta a visão de cálculo com 2 caixa principais: Semantics e Script_View.

 
> Figura 28 - Visões de Cálculo - Criando via SQL Script

Dentro da visão Details, temos o código SQL Script a ser desenvolvido com as marcações de Início e Fim (Begin e End). A variável padrão var_out é aonde o resultado do SQL Script será enviado. Devemos desenvolver o script com o resultado para esta variável.

 
Devemos agora indicar quais serão as colunas de saída da nossa visão. Dentro da visão Output iremos clicar no botão New    Create Columms e adicionaremos as colunas necessárias. Podemos criar as colunas de saída baseado as próprias tabelas que estamos desenvolvendo o SQL Script ou criando manualmente.
 
> Figura 29 - Visões de Cálculo - Criando via SQL Script

### 5.2.4 Visões CDS
As Visões CDS, ou Core Data Services, são modelos de bancos de dados que possibilitam um ganho maior no desenvolvimento de necessidades complexas para utilização do conceito Code Push-Down. Elas foram disponibilizadas ao ambiente SAP Netweaver a partir da versão 7.4 SP05 e na plataforma SAP HANA SPS6.

Com a modelagem de objetos de Visão CDS, podemos aumentar a capacidade e complexidade do desenvolvimento na camada de banco de dados. Como a Visão CDS é suportada tanto pela plataforam SAP HANA como pelo SAP Netweaver, podemos consumir estas visões no desenvolvimento ABAP sem problemas, utilizando novas expressões no Open SQL.

Ao contrário do que estamos acostumados no Dicionário de Dados do SAP Netweaver, aonde desenvolvemos modelos de dados no banco de dados sem utilizar os comandos de criação e controle da linguagem SQL, para o desenvolvimento de Visões CDS, seja para consumo no ABAP ou HANA, devemos ter estes conceitos bem definidos e alinhados. O Dicionário de Dados do SAP Netweaver abstrai esta necessidade, criando uma interface gráfica aonde podemos criar visões, tabelas e outros elementos sem esta necessidade específica.

A linguagem SQL possui conjuntos de codificação específico para cada tipo de processo a ser realizado. Neles estão incluídos a definição, manipulação e o controle dos dados além dos conjuntos específicos para manipulação (inserir, excluir e alterar) e transação (commit e rollback).

**DDL – Data Definition Language**
O DDL é responsável pela definição dos objetos do banco de dados, como a criação, alteração e exclusão. Em geral são utilizados os comandos:
* **CREATE**: para criação do objeto;
* **DROP**: para exclusão do objeto;
* **ALTER**: para alteração do objeto.

Podemos criar uma tabela no terminal do banco de dados utilizando o comando CREATE TABLE...

**DQL – Data Query Language**
O DQL é mais conhecido, ele é responsável pelas consultas realizadas no banco de dados através do comando SELECT. O comando possibilita a utilização combinada com cláusulas (FROM, WHERE, GROUP BY, etc), operadores lógicos (AND, OR ou NOT), relacionais (>, <, =, <>, LIKE, etc) e funções de agregação (COUNT, SUM, AVG, etc).

**DCL – Data Control Language**
O DCL faz o controle da autorização dos objetos. Nele são definidas, por objeto do banco de dados, quem terá acesso ou não e qual tipo de acesso. Em geral são utilizados os comandos:
* **GRANT**: permitindo o usuário a ter acesso ao objeto;
* **REVOKE**: retirando o acesso permitido anteriormente ao objeto.

**Como criar uma Visão CDS**
Para criar uma Visão CDS, devemos estar na perspectiva ABAP do Eclipse, clicar com o botão direito dentro do pacote que vamos desenvolver ```New``` -> ```Other ABAP Respository Object``` (ou no Menu ```File``` -> ```New``` -> ```Other ABAP Respository Object```), escolher na lista de pastas ABAP, ```Core Data Services``` e depois Data Definition.

Na caixa de diálogo seguinte devemos preencher o nome da pacote, o nome do objeto, como padrão iremos utilizar ‘ZDS_’ para o prefixo do nome e identificação rápida do tipo de objeto, e uma breve descrição da sua funcionalidade ou título e devemos clicar em Next.

Em seguida escolheremos as request a ser associada este novo objeto, como num processo normal dentro SAP Netweaver, e iremos clicar em Next.

Será aberta outra janela com os Templates para selecionarmos e iniciar a criação da Visão CDS. É possível criar sem utilizar nenhum template, mas a utilização de templates, assim como em qualquer outro objeto de desenvolvimento, é um ótimo inicio para aprendizado e aumenta a utilização do nosso tempo.

Ao finalizar o preenchimento e clicar em Finish, será aberta a visão de edição do objeto com o template escolhido.
 

**Anotações**
As Anotações, ou Annotations, são as propriedades das Visões CDS que podem indicar desde informações básicas como descrição até informações como controle do buffer, mandante de acesso e autorização para o objeto. Elas iniciam com @ e as mais comuns são:
* **AbapCatalog.sqlViewName**: o nome no dicionário de dados do SAP Netweaver da Visão CDS criada. Segue mesma restrição dos objetos tabela e visão no SAP Netweaver com máximo de 16 caracteres;
* **EndUserText.label**: é a descrição do objeto, já preenchido via janela no momento da criação;
* **ClientHandling.type**: para indicar se os dados são dependentes do mandante ativo. Aceita os valores #CLIENT_DEPENDENT, #CLIENT_INDEPENDENT e #INHERITED.

O acesso às Visões e objetos CDS podem ser feitos utilizando perfis ou roles específicos criados como objetos CDS ou utilizando o padrão SAP de acesso e autorização (PFCG). É recomendável utilizar o processo de autorização padrão SAP. Para isto, existe uma Anotação específica:
* **AccessControl.authorizationCheck**: indica se é necessário ter autorização para executar a Visão CDS. 

Esta Anotação aceita os seguintes valores:
* **#CHECK**: quando executa a query ou select na Visão CDS uma validação é feita baseada em Roles CDS criadas;
* **#NOT_REQUIRED**: nenhuma validação é feita;
* **#NOT_ALLOWED**: não será permitida nenhuma validação de autorização.

**Anotações Semânticas**
Existe também as Anotações Semânticas, ou Semantic Annotations, para informações específicas de quantidades de valores de um elemento:
* **Semantics.amount.currencyCode**: definição do campo de valor, baseado numa chave de valor;
* **Semantics.currencyCode**: definição do campo chave de valor;
* **Semantics.quantity.unitOfMeasure**: definição do campo de quantidade, baseado numa chave de unidade de medida
* **Semantics.unitOfMeasure**: definição do campo unidade de medida.

**Operações Aritméticas**
As Visões CDS também aceitam cálculos aritméticos embutidos em seu código. Para isto, utilizamos os operadores aritméticos:
* **+ adição**
* **- subtração**
* *** multiplicação**
* **/ divisão**

>  (colar figura de operação aritmética)

**Agregações**
Também podemos inserir expressões de Agregações dentro das Visões CDS. Para isto, utilizamos as funções:
* **MAX**: maior valor;
* **MIN**: menor valor;
* **AVG**: média de valores;
* **SUM**: somatória dos valores;
* **COUNT**: número de registros encontrados dependendo da cláusula DISTINCT ou apenas o número de registros total da seleção.

> (colar figura de agregação)

**Expressão CASE**
A expressão CASE dentro da Visão CDS pode ajudar em casos aonde podemos preencher automaticamente algum campo de cálculo ou texto contendo um valor específico.

> (colar figura de CASE)

**Expressão CAST**
A expressão CAST faz a conversão de um campo, ou de uma operação aritmética, num tipo específico de campo. Deve-se observar as regras de conversão de cada tipo de dado para o tipo destino

> (colar figura de CAST)

**Funções Internas**
Algumas funções foram disponibilizadas internamente no banco de dados SAP HANA que podem ser usadas pelas Visões CDS. Elas estão dividas em:

* **Funções SQL**: são funções numéricas, string, byte e coalesce;
* **Funções Especiais**: são funções especificamente desenvolvidas pela SAP para funções nativas do SAP HANA como conversão de tipos de dados, unidades de medidas, valores, data, hora e time zone.

Para ver mais sobre Anotações, Agregações, Expressões e as Funções Internas  das Visões CDS você pode consultar a documentação ABAP para a versão NW atual na URL: https://help.sap.com/viewer/p/ABAP.
 
# 6 DESENVOLVIMENTO ABAP COM SAP HANA
O desenvolvimento ABAP com a plataforma SAP HANA também teve modificações. Foram adicionados novos tipos de objetos de Dicionário de Dados no SAP Netweaver, novas anotações no Open SQL, classes para acesso direto aos objetos na plataforma SAP HANA, novo tipo de ALV integrado à plataforma SAP HANA e muito mais.

Neste sentido, devemos compreender todos os tipos de acessos para desenvolvimento ABAP necessários com a plataforma SAP HANA. Cada tipo de acesso ou a combinação de vários deve ser resultado da análise para atendimento específico de cada necessidade. Também deve-se ter em conta quais são os padrões de desenvolvimento de cada cliente.

## 6.1 Visões Externas
A partir da versão SAP Netweaver 7.4 as Visões Externas, ou External Views, são mais um tipo de visão disponível no Dicionário de Dados. Utilizamos as Visões Externas para expor uma visão criada no SAP HANA ao Dicionário de Dados do SAP Netweaver e permitir o seu acesso via Open SQL. A criação de Visões Externas é feita apenas utilizando o Eclipse com a perspectiva ABAP. Ela não pode ser alterada ou criada via acesso SAPGui ao Dicionário de Dados.

**Criando uma Visão Externa**
Para criar uma Visão Externa, devemos estar na perspectiva ABAP do Eclipse, clicar com o botão direito dentro do pacote que vamos desenvolver ```New``` -> ```Other ABAP Repository Object``` (ou no Menu ```File``` -> ```New``` -> ```Other ABAP Respository Object```), escolher na lista de pastas ```Dictionary``` e depois ```Dictionary View```.

Na caixa de diálogo seguinte devemos preencher o nome da Visão externa, como padrão iremos utilizar ‘ZEX_’ para o prefixo do nome e identificação rápida do tipo de objeto. Depois iremos selecionar a opção External View e então voltar para colocar uma breve descrição da sua funcionalidade ou título e devemos clicar em Browse do campo HANA View para selecionar a nossa visão.
 
Após selecionar a visão na caixa de busca, clicamos em OK para transferir o nome com o caminho para o campo HANA View.

A descrição da Visão Externa pode ser utilizada para indicar qual visão do SAP HANA ela é baseada, indicando todo o caminho do pacote. Desta maneira, conseguimos ter uma rápida referência caso seja necessário alterar a visão do SAP HANA ou verificar alguma alteração feita.

Ao finalizar o preenchimento e clicar em Finish, será aberta a visão de edição do objeto de dicionário de dados.

Toda alteração feita na visão do SAP HANA só é refletida na Visão Externa quando fazemos a sincronização das camadas de Dicionário de Dados do SAP NW e o SAP HANA. Para isto, utilizamos o botão Synchronize.

Após a sincronização, devemos ativar o objeto clicando no botão ```Activate```.

Desta maneira, podemos verificar o conteúdo da visão diretamente no dicionário de dados, via transação SE11, e também utilizar no programa ABAP via Open SQL.

## 6.2 Utilizando Open SQL
O Open SQL é um conjunto de instruções em ABAP que executam operações no banco de dados conectado ao sistema SAP. Desta maneira, podemos abstrair o tipo de banco de dados instalado e toda o conjunto de instruções específicos de cada banco de dados utilizando sempre o mesmo padrão de instruções disponíveis na versão SAP Netweaver.

Com a disponibilização de novos objetos de bancos de dados e a possibilidade real de uso da camada de banco de dados para desenvolver rotinas de negócios mais complexas, o Open SQL também foi atualizado. Agora podemos executar instruções mais complexas e consumir os objetos criados na plataforma SAP HANA.

**Consumindo uma Visão Externa**
Podemos consumir as visões externas diretamente via Open SQL, possibilitando o reuso das visões em diversos programas, como os objetos de dicionário de dados do SAP Netweaver.

```abap
REPORT zhana_opensql.

DATA: it_sorder TYPE STANDARD TABLE OF zex_salesoder,
      wa_sorder LIKE LINE OF it_sorder.


SELECT * FROM zex_salesoder INTO TABLE it_sorder.
```

Podemos utilizar as cláusulas disponíveis no Open SQL como WHERE, GROUP BY e etc.

Quando temos uma visão do SAP HANA com parâmetros de importação, devemos ter 

Consumindo uma Visão CDS
Também podemos consumir as visões CDS diretamente via Open SQL.

```abap
REPORT zhana_cdsview.

DATA: it_sorder TYPE STANDARD TABLE OF zds_salesorder,
      wa_sorder LIKE LINE OF it_sorder.

SELECT * FROM zds_salesorder INTO TABLE @it_sorder.
```

Ao utilizar uma visão CDS no Open SQL, devemos indicar a tabela interna, e também os campos de entrada ou da cláusula WHERE, com o @ antes.

## 6.3 Utilizando SQL Nativo
Podemos utilizar o SQL Nativo para consumir os dados das visões da plataforma SAP HANA. Este consumo exige o uso de classes standard específicas. Mesmo assim, temos que escrever a instrução SQL permitindo a criação da instrução pela classe.

Esta ferramenta é chamada de ABAP Database Connectivity, ou apenas ADBC. Ela permite esta interface baseada em orientação a objetos no ABAP.

As classes standard para utilização do SQL Nativo via ADBC são:
* **CL_SQL_STATEMENT**: executa a instrução;
* **CL_SQL_PREPARED_STATEMENT**: subclasse da CL_SQL_STATEMENT possibilita o uso de parâmetros de entrada e melhor gestão da cláusula WHERE;
* **CL_SQL_CONNECTION**: faz a gestão da conexão com o bando de dados.

```abap
REPORT zhana_nativesql.

TYPES: BEGIN OF ty_sorder,
         vbeln TYPE vbeln,
         kunnr TYPE kunnr,
         name1 TYPE name1,
         matnr TYPE matnr,
         maktx TYPE maktx,
         posnr TYPE posnr,
         erdat TYPE erdat,
         netpr TYPE netpr,
       END OF ty_sorder.

DATA: it_sorder TYPE STANDARD TABLE OF ty_sorder,
      wa_sorder LIKE LINE OF it_sorder.

CONSTANTS: ca_schema   TYPE string
           VALUE '_SYS_BIC',
           ca_viewname TYPE string
           VALUE 'sys.z.education/CA_SALES_ORDER'.

DATA(lw_statement) =
     |SELECT vbeln, kunnr, name1, matnr, maktx, posnr, erdat, netpr | &&
     |FROM "{ ca_schema }"."{ ca_viewname }" | &&
     |WHERE erdat <= '{ sy-datum }'|.

TRY.
    DATA(lo_sql) = NEW cl_sql_statement( ).
    DATA(lo_result) = lo_sql->execute_query( lw_statement ).

    lo_result->set_param_table( REF #( it_sorder ) ).
    lo_result->next_package( ).
    lo_result->close( ).

  CATCH cx_sql_exception INTO DATA(lo_error).
    MESSAGE e398(00) WITH 'SQL Exception...'.
ENDTRY.
```

Utilizar o SQL Nativo via classe é uma alternativa que pode gerar uma manutenção futura grande. Deve ser utilizado conforme a necessidade específica da solução a ser desenvolvida, mas o ideal é utilizar o Open SQL para o consumo das visões do SAP HANA.

Para mais informações sobre o uso do SQL Nativo com o ADBC, você pode consultar o programa ABAP ADBC_DEMO.

## 6.4 ALV Integrado ao SAP HANA DB
O ALV IDA, acrônico de ABAP List Viewer with Integrated Database Access, é uma versão especial das classes ALV otimizadas para uso com o SAP HANA. É a maneira de disponibilizar os dados das visões do SAP HANA de maneira simular, mas otimizada, das classes ALV que já temos familiaridade.

As vantagens do ALV IDA são:
* Disponível para visões do SAP HANA, visões externas e visões CDS;
* Ele seleciona apenas os dados que serão exibidos em tela, desta maneira, apenas uma parte menor de todo o resultado da visão é enviado da camada de banco de dados para a camada de aplicação;
* Todos os cálculos, incluindo agregações, agrupamentos ou colunas calculadas, são executados na camada de banco de dados.

O ALV clássico necessita que todos dados sejam carregados para a tabela interna que o ALV para somente depois exibir. Após o carregamento, todo o processamento como soma, filtros e etc são efetuados na camada de aplicação.

Para exibir os dados no ALV IDA devemos utilizar a classe ```CL_SALV_GUI_TABLE_IDA```. Caso seja necessário complementar com parâmetros de seleção, utilizamos a classe ```CL_SALV_RANGE_TAB_COLLECTOR```.

```abap
REPORT zhana_alvida.

DATA: it_sorder TYPE STANDARD TABLE OF zex_salesoder,
      lw_sorder LIKE LINE OF it_sorder,
      it_ranges TYPE if_salv_service_types=>yt_named_ranges.

DATA: lo_cont   TYPE REF TO cl_gui_custom_container,
      lo_alvida TYPE REF TO if_salv_gui_table_ida,
      lo_range  TYPE REF TO cl_salv_range_tab_collector.

SELECT-OPTIONS: s_vbeln FOR lw_sorder-vbeln,
                s_erdat FOR lw_sorder-erdat.

lo_range  = NEW #( ).
lo_range->add_ranges_for_name( iv_name   = 'VBELN'
                               it_ranges = s_vbeln[] ).
lo_range->add_ranges_for_name( iv_name   = 'ERDAT'
                               it_ranges = s_erdat[] ).
lo_range->get_collected_ranges( IMPORTING et_named_ranges = it_ranges ).


lo_cont   = NEW #( repid          = sy-repid
                   dynnr          = '0100'
                   container_name = 'ALV_AREA' ).

lo_alvida = cl_salv_gui_table_ida=>create( io_gui_container = lo_cont
                                           iv_table_name    = 'ZEX_SALESODER' ).

lo_alvida->set_select_options( it_ranges = it_ranges ).
```

Para mais informações sobre o uso do ALV IDA você pode consultar o pacote SALV_IDA_TEST.

## 6.5 Busca de Texto
A busca de texto em objetos do banco de dados é uma tarefa complicada. Dependemos o tipo das normas culturais para escrever abreviações, nomes e também diferenças entre letras maiúsculas e minúsculas. O operador LIKE até nos ajuda em alguns casos, mas não soluciona o problema

Para isto devemos considerar uma busca mais aprofundada e com maior aproximação do resultado possível. O SAP HANA disponibiliza uma maneira de executar uma Busca Difusa, também conhecida como Fuzzy Search, ou Linguística.

O uso da Busca Difusa no SAP HANA também depende de performance e para isto devemos ter índices dos campos textos que serão buscados. Neste caso, a tabela deve ser do tipo colunar e o campo do tipo NVARCHAR.

Os índices de textos estão disponíveis a partir da versão SAP Netweaver 7.4 SP03.

**Criando um Índice de Texto**
Para criar um Índice de Texto devemos entrar na transação SE11, (terminar texto)

## 6.6 Expressões no ABAP
...

### 6.6.1 Declarações Inline
...

### 6.6.2 String
...

### 6.6.3 Constructor
...

# 7 GERENCIAMENTO DE TRANSPORTES
...

## 7.1 Auto Documentação
...

## 7.2 Transporte na camada ABAP
...

## 7.3 Transporte na camada SAP HANA
...

## 7.4 Transporte conjunto ABAP e SAP HANA
...