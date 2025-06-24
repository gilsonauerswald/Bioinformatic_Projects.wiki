# **Arquitetando um Servidor Galaxy Local: Um Guia Abrangente para Instalação, Gerenciamento e Sincronização para Pesquisa Ômica**

## **Seção 1: Requisitos Fundamentais para uma Instância Galaxy Local**

Esta seção estabelece as bases necessárias para uma implantação bem-sucedida do Galaxy, abordando a questão principal do usuário sobre a compatibilidade do sistema e detalhando os pré-requisitos de hardware e software que são críticos para a estabilidade e o desempenho.

### **1.1. Sistemas Operacionais e Distribuições Suportadas**

A plataforma Galaxy, sendo uma aplicação centralmente escrita em Python, exibe uma notável flexibilidade em relação à distribuição Linux subjacente, desde que seus pré-requisitos de software sejam atendidos.1 A documentação oficial e as discussões da comunidade demonstram consistentemente instalações bem-sucedidas em uma variedade de sistemas operacionais. As distribuições mais frequentemente mencionadas e utilizadas em tutoriais e implantações de produção incluem

**Ubuntu** (especificamente versões LTS como 18.04, 20.04 e 22.04) 3,

**Debian** 3, e sistemas baseados em RedHat como

**CentOS** e **Scientific Linux**.6 A escolha entre essas distribuições geralmente se resume à familiaridade do administrador de sistemas e aos padrões institucionais, em vez de uma exigência estrita da plataforma Galaxy.

Para usuários do sistema operacional Windows, a instalação nativa direta não é uma via suportada. O método oficial e recomendado é a utilização do **Windows Subsystem for Linux (WSL)** em um sistema Windows 10 ou 11 de 64 bits. Após a instalação do WSL e de uma distribuição Linux de sua escolha (por exemplo, Ubuntu 18.04 LTS), o procedimento de instalação padrão do Linux pode ser seguido sem modificações.11 Métodos mais antigos e complexos que envolviam MinGW/MSYS ou Cygwin são mencionados na documentação, mas são considerados legados, menos confiáveis e não são recomendados para novas instalações.11

A portabilidade do Galaxy entre diferentes distribuições Linux é em grande parte devida ao seu uso de ambientes virtuais Python. O script de inicialização do Galaxy gerencia suas próprias dependências de pacotes dentro de um ambiente isolado, minimizando conflitos com os pacotes do sistema. Portanto, qualquer distribuição Linux moderna capaz de fornecer as dependências de base corretas será adequada para hospedar uma instância do Galaxy.

### **1.2. Pré-requisitos Essenciais de Software**

A instalação bem-sucedida do Galaxy depende de um conjunto específico de componentes de software no servidor hospedeiro.

* **Python:** Este é o requisito mais crítico. A plataforma Galaxy exige **Python 3.9 ou superior** para funcionar corretamente.1 Durante a primeira execução, o script de inicialização  
  run.sh cria automaticamente um ambiente virtual Python (localizado no diretório .venv dentro da raiz do Galaxy) para instalar e gerenciar todas as dependências de pacotes Python da aplicação. Este mecanismo garante o isolamento completo das bibliotecas do Galaxy em relação ao ambiente Python do sistema, prevenindo conflitos e garantindo a reprodutibilidade.2  
* **Git:** O método canônico e oficialmente suportado para obter, manter e atualizar o código-fonte do Galaxy é através do sistema de controle de versão git. É, portanto, um requisito obrigatório para o gerenciamento do ciclo de vida da aplicação.2  
* **Ferramentas de Compilação:** Um compilador C (como gcc) e o utilitário make são indispensáveis. Eles são necessários para compilar certas dependências de ferramentas bioinformáticas que não são gerenciadas diretamente pelo Conda ou que requerem compilação a partir do código-fonte.3 Em sistemas baseados em Debian/Ubuntu, esses componentes são convenientemente instalados através do metapacote  
  build-essential.3  
* **Mercurial (hg):** Embora o git seja usado para o código principal do Galaxy, o sistema de controle de versão Mercurial é uma dependência necessária para interagir com o Galaxy Tool Shed e instalar ferramentas a partir dele.15  
* **Dependências Node.js (npm, yarn):** A interface de usuário do Galaxy (o cliente web) é uma aplicação JavaScript moderna que requer npm e yarn para sua compilação. Tutoriais de instalação em Ubuntu demonstram a instalação desses pacotes via apt.5 Em situações onde a compilação do cliente não é necessária ou causa problemas, é possível iniciar o servidor contornando este passo com a variável de ambiente  
  GALAXY\_CLIENT\_SKIP\_BUILD=1.11

### **1.3. Dimensionando sua Infraestrutura: Arquitetura de Hardware e Armazenamento**

O dimensionamento correto da infraestrutura é um fator crítico para o sucesso de uma instância local do Galaxy, sendo altamente dependente do número de usuários simultâneos, dos tipos de análises executadas e das políticas de retenção de dados.16 Entre todos os recursos, o

**armazenamento** é consistentemente identificado como a preocupação mais significativa e o ponto mais provável de estrangulamento.16

Uma análise de Sequenciamento de Nova Geração (NGS) "média" em 2018 já consumia cerca de 66 GB. Extrapolando, 10 usuários, cada um com 10 históricos de análise, poderiam facilmente exceder 6 TB de armazenamento.16 Isso sublinha a necessidade de um planejamento de armazenamento robusto e escalável desde o início.

Para ambientes de produção, a prática recomendada é separar fisicamente ou logicamente o servidor que executa a aplicação web do Galaxy dos recursos de computação (cluster) onde as tarefas (jobs) são de fato executadas.16 As diretrizes de hardware abaixo referem-se ao servidor da aplicação Galaxy, assumindo que as tarefas computacionalmente intensivas são descarregadas para nós de computação separados.

**Tabela 1: Diretrizes de Dimensionamento de Hardware para o Servidor da Aplicação Galaxy**

| Usuários Concorrentes | Estimativa de Recursos (Servidor da Aplicação) |
| :---- | :---- |
| 1 \- 5 | 1 núcleo de CPU, 1 GB de RAM, 10 TB de armazenamento |
| 5 \- 20 | 2 núcleos de CPU, 2 GB de RAM, 40 TB de armazenamento |
| 20 \- 40 | 8 núcleos de CPU, 8 GB de RAM, 200 TB de armazenamento |
| 40+ | Múltiplos hosts, 16 GB de RAM/host, 500 TB+ de armazenamento, host de banco de dados dedicado |

Fonte: 16

Os requisitos para os **nós de computação** são ditados pelas ferramentas que serão utilizadas. Embora muitas ferramentas comuns de bioinformática utilizem um único núcleo, elas podem ser extremamente intensivas em memória. Como ponto de referência, o servidor público usegalaxy.org aloca entre 8 GB e 16 GB de RAM por núcleo de CPU para suas tarefas.16 Além disso, ferramentas mais avançadas, especialmente no campo de aprendizado de máquina e predição de estrutura de proteínas, podem exigir acesso a Unidades de Processamento Gráfico (GPGPUs), tanto NVIDIA quanto AMD.18

A **arquitetura de armazenamento** é fundamental. Antes de iniciar a implantação, é crucial definir onde a aplicação Galaxy, seu banco de dados e, mais importante, os dados dos usuários serão armazenados. É imperativo que todos esses componentes de armazenamento sejam acessíveis de forma performática tanto pelo servidor da aplicação quanto por todos os nós de computação.16 Para qualquer configuração multiusuário, o uso de um servidor de banco de dados robusto como o PostgreSQL não é opcional, mas sim um requisito mandatório para a estabilidade e o desempenho.2 A falha em planejar adequadamente a separação de componentes e o crescimento exponencial do armazenamento resultará em um sistema não performático e rapidamente sobrecarregado.

## **Seção 2: Instalação Central e Configuração de Produção**

Esta seção fornece um guia detalhado e passo a passo para instalar o Galaxy e, mais importante, para transicioná-lo de uma simples inicialização de desenvolvimento para um serviço robusto e seguro, pronto para produção.

### **2.1. O Método de Instalação Canônico: Implantação Baseada em Git**

O método principal e oficialmente recomendado para instalar e manter o Galaxy é clonar o repositório de código-fonte do GitHub.1 Essa abordagem oferece controle total sobre a versão da aplicação e facilita as atualizações.

* **Passo 1: Criar um Usuário Não-Root.** Por razões de segurança e para um gerenciamento de permissões adequado, todas as operações em um ambiente de produção devem ser realizadas por um usuário dedicado e sem privilégios de root (por exemplo, um usuário chamado galaxy).6  
* **Passo 2: Clonar o Repositório.** Utilize o comando git clone. É crucial fazer uma escolha informada neste ponto: para um servidor de produção, deve-se sempre clonar um *release branch* estável (por exemplo, release\_25.0), enquanto o branch dev é destinado ao desenvolvimento de novas funcionalidades.12  
  Bash  
  \# Exemplo para uma nova instância de produção (versão de exemplo)  
  $ git clone \-b release\_25.0 https://github.com/galaxyproject/galaxy.git

  1  
* **Passo 3: Inicialização.** Navegue para o diretório galaxy recém-criado e execute o script sh run.sh.1 A primeira execução é um processo demorado, pois o Galaxy realizará várias tarefas de configuração automática:  
  * Criação do ambiente virtual Python (.venv).13  
  * Instalação de todas as dependências Python necessárias (conhecidas como "wheels").13  
  * Criação e inicialização de um banco de dados SQLite padrão.14  
  * Início do servidor web, que por padrão escuta em http://localhost:8080.12

Este estado inicial, embora funcional, é adequado apenas para desenvolvimento local e testes individuais. Ele não é robusto, seguro ou escalável o suficiente para um ambiente de produção multiusuário.6

### **2.2. Da Bancada ao Ambiente de Produção: Passos Essenciais de Fortalecimento**

A transição de um ambiente de desenvolvimento para um de produção exige o abandono das configurações padrão para o banco de dados, o servidor web e a execução de tarefas.6

* **Arquivo de Configuração:** O coração dessa transição é o arquivo galaxy.yml. Crie-o copiando o arquivo de exemplo fornecido: cp config/galaxy.yml.sample config/galaxy.yml.2 Todas as configurações subsequentes para a produção serão feitas neste arquivo. É importante notar que documentações mais antigas podem se referir a um arquivo  
  galaxy.ini; este é um formato legado e não deve ser usado para novas instalações.2  
* **Desativar Configurações de Depuração:** Dentro do galaxy.yml, é imperativo desativar as opções de depuração para um servidor de produção. Configurações como debug: true degradam o desempenho, podem vazar informações sensíveis e apresentam riscos de segurança. Certifique-se de que debug esteja definido como false.6  
* **Tornar-se Administrador:** Para gerenciar a instância através da interface de usuário (instalar ferramentas, gerenciar usuários, etc.), um usuário deve ser designado como administrador. Primeiro, registre uma conta de usuário normal através da interface web. Em seguida, adicione o e-mail desse usuário à lista admin\_users no arquivo config/galaxy.yml. Uma reinicialização do servidor é necessária para que essa alteração entre em vigor.2

### **2.3. Configuração do Banco de Dados: Implementando o PostgreSQL**

O banco de dados SQLite padrão é um grande gargalo de desempenho em um ambiente com múltiplos usuários e **deve ser substituído** em qualquer implantação de produção.6 O PostgreSQL é o backend de banco de dados recomendado, mais testado e comumente usado pela comunidade Galaxy.6

* **Passo 1: Instalar o PostgreSQL.** Utilize o gerenciador de pacotes do seu sistema operacional (por exemplo, sudo apt-get install postgresql em sistemas Debian/Ubuntu ou sudo yum install postgresql-server em sistemas baseados em RedHat).6  
* **Passo 2: Criar Usuário e Banco de Dados.** É uma prática recomendada criar um usuário e um banco de dados dedicados exclusivamente para o Galaxy.6 Se a conexão for feita através de um socket Unix local (o caso padrão quando o Galaxy e o banco de dados estão na mesma máquina), o nome de usuário do banco de dados deve, idealmente, ser o mesmo que o nome de usuário do sistema que executa o processo Galaxy (por exemplo,  
  galaxy).6  
  Bash  
  \# Comandos de exemplo em um sistema baseado em Debian  
  $ sudo \-u postgres createuser galaxy  
  $ sudo \-u postgres createdb \-O galaxy galaxy

  20  
* **Passo 3: Configurar o Galaxy.** No arquivo config/galaxy.yml, defina a string de conexão database\_connection para apontar para o seu novo banco de dados PostgreSQL. O Galaxy gerenciará a criação do esquema do banco de dados automaticamente na próxima inicialização.6  
  YAML  
  \# Em config/galaxy.yml  
  galaxy:  
    database\_connection: "postgresql://galaxy@localhost/galaxy"

  Vários exemplos dessa string de conexão podem ser encontrados na documentação.6  
* **PostgreSQL com Ansible:** Para implantações automatizadas, o Projeto Galaxy mantém roles Ansible específicos: galaxyproject.postgresql para instalar o servidor e galaxyproject.postgresql\_objects para gerenciar usuários e bancos de dados.22 A coleção  
  community.postgresql também é uma alternativa robusta para o gerenciamento de objetos.24

### **2.4. Configuração do Servidor Web: Usando NGINX como Proxy Reverso**

Para obter desempenho, segurança e escalabilidade, uma instância de produção do Galaxy deve ser executada por trás de um servidor web de proxy reverso, como o NGINX ou o Apache.6 O NGINX é uma escolha comum, poderosa e bem documentada na comunidade Galaxy.

A lógica por trás do uso de um proxy reverso é que servidores como o NGINX são extremamente eficientes em tarefas de rede, como servir arquivos estáticos (CSS, JavaScript, imagens), terminar conexões SSL/TLS e gerenciar uploads e downloads de arquivos grandes. Descarregar essas tarefas do processo da aplicação Galaxy, que é baseado em Python, libera recursos e melhora significativamente a responsividade e a capacidade geral do sistema.25

* **Passos Chave da Configuração do NGINX:**  
  1. **Instalação:** Instale o NGINX. O Projeto Galaxy mantém seus próprios pacotes NGINX através de um PPA para Ubuntu (ppa:galaxyproject/nginx) e um repositório YUM para CentOS. O uso desses pacotes é recomendado, pois eles podem incluir módulos pré-compilados necessários, como o suporte a upload.9  
  2. **Protocolo do Servidor de Aplicação:** Para um melhor desempenho, o Galaxy deve ser configurado para escutar em um socket Unix em vez de uma porta HTTP. Em versões modernas do Galaxy, isso é feito no arquivo galaxy.yml, na seção gunicorn, definindo bind: 'unix:/caminho/para/seu/galaxy/gunicorn.sock'.26 Versões mais antigas usavam uWSGI, que era configurado de forma semelhante.25 É crucial notar essa evolução na arquitetura; tutoriais mais antigos que se referem ao uWSGI podem levar a configurações incorretas em uma instância moderna. O servidor de aplicação padrão mudou do uWSGI para o Gunicorn a partir do release 22.01.26  
  3. **Bloco server do NGINX:** Crie um bloco server na sua configuração do NGINX para atuar como proxy para o socket da aplicação Galaxy. Isso envolve:  
     * Configurar SSL/TLS, o que é altamente recomendado para qualquer serviço de produção.  
     * Configurar um bloco location / com a diretiva proxy\_pass http://unix:/caminho/para/seu/galaxy/gunicorn.sock; para encaminhar as requisições dinâmicas.26  
     * Definir cabeçalhos de proxy apropriados (X-Forwarded-For, X-Forwarded-Proto, etc.) para que o Galaxy tenha conhecimento do cliente original.  
     * Criar blocos location específicos para /static/ e /\_x\_accel\_redirect/. Isso permite que o NGINX sirva o conteúdo estático e os conjuntos de dados protegidos dos usuários diretamente do sistema de arquivos, o que é crucial para o desempenho de downloads e para o funcionamento de visualizadores de genoma como o JBrowse.25  
     * Definir a diretiva client\_max\_body\_size para um valor grande (por exemplo, 10G) para permitir o upload de arquivos de análise grandes.25

A transição de uma instalação de desenvolvimento para uma de produção é um processo multifacetado. Negligenciar qualquer um desses componentes — a configuração da aplicação, o banco de dados ou o servidor web — resultará em um sistema inseguro, não performático ou ambos. Portanto, a migração para PostgreSQL e NGINX deve ser vista não como passos "avançados" opcionais, mas como **requisitos mandatórios para um ambiente de produção**.

## **Seção 3: Mecanismos de Atualização e Gerenciamento de Repositórios**

Esta seção aborda diretamente a questão central do usuário sobre repositórios e atualizações, esclarecendo os papéis distintos do Git e dos gerenciadores de pacotes de sistema no ecossistema Galaxy.

### **3.1. Sincronizando a Plataforma Principal via Git**

O método primário, e o único oficialmente suportado para atualizar o código da aplicação Galaxy, é através do git.12 Esta abordagem fornece um controle de versão preciso e granular, permitindo que os administradores fixem suas instâncias em releases específicos ou acompanhem o desenvolvimento.

* **Verificando Atualizações:** Para verificar se há novas atualizações disponíveis em seu branch estável, utilize uma combinação de git fetch para buscar as mudanças remotas e git log para compará-las com sua cópia local.  
  Bash  
  $ git fetch origin  
  $ git log..origin/release\_25.0  \# Substitua pelo seu release branch

  Se este comando produzir uma lista de commits, significa que há atualizações disponíveis.12  
* **Aplicando Atualizações:** O procedimento padrão para aplicar as atualizações é usar git pull com a opção \--ff-only para garantir um avanço rápido (fast-forward), o que evita a criação de commits de merge indesejados no histórico local.  
  Bash  
  $ git pull \--ff-only origin release\_25.0

  12  
* **Lidando com Migrações de Banco de Dados:** Releases maiores do Galaxy podem introduzir mudanças na estrutura (esquema) do banco de dados. As notas de lançamento do release sempre indicarão se tal migração é necessária. Se, após uma atualização, o Galaxy não iniciar e apresentar um erro de versão do banco de dados, um script de migração deve ser executado. **É absolutamente crítico fazer um backup completo do seu banco de dados PostgreSQL antes de executar este passo.** O comando para aplicar a migração é sh manage\_db.sh upgrade.1  
* **Procedimento de Atualização Seguro:** Para minimizar o tempo de inatividade em um servidor de produção, um procedimento de atualização em etapas é recomendado. Isso envolve clonar a instância de produção e o banco de dados, realizar a atualização e os testes na cópia clonada e, somente após a validação, direcionar o tráfego para a nova instância atualizada.27 Discussões da comunidade indicam que, embora atualizações graduais (por exemplo, 19.09 \-\> 20.01 \-\> 20.05) sejam a abordagem mais segura, saltos diretos entre versões são por vezes possíveis, mas carregam um risco maior.27  
* **Atualizações da Versão do Python:** Atualizações importantes do Galaxy também podem vir acompanhadas de um aumento na versão mínima exigida do Python. Este processo deve ser tratado com cuidado, geralmente envolvendo a remoção do diretório .venv antigo para permitir que o Galaxy o recrie com a nova versão do Python na próxima inicialização.27

### **3.2. O Papel dos Repositórios APT e YUM**

Este é um ponto de esclarecimento fundamental. O Projeto Galaxy **mantém** repositórios de pacotes para sistemas baseados em APT (Debian/Ubuntu) e YUM/DNF (CentOS/RedHat).28 No entanto, um equívoco comum é assumir que esses repositórios são para a aplicação principal do Galaxy. Eles

**não são**.

* **Propósito:** Esses repositórios de pacotes fornecem binários pré-compilados e com dependências gerenciadas para os **serviços auxiliares** que são necessários para executar um servidor Galaxy em produção. A responsabilidade desses repositórios é gerenciar o ambiente no qual o Galaxy opera, não o Galaxy em si. Isso inclui:  
  * **NGINX:** O PPA ppa:galaxyproject/nginx para Ubuntu e o repositório YUM correspondente fornecem uma versão do NGINX que pode incluir módulos específicos necessários.9  
  * **ProFTPd:** Para habilitar uploads de arquivos via FTP.28  
  * **CVMFS:** O cliente para o sistema de arquivos de dados de referência.28  
  * **SLURM/DRMAA:** Componentes para a integração com clusters de computação de alto desempenho.28  
* **Gerenciamento:** A maneira recomendada de configurar e gerenciar esses repositórios em uma máquina de destino é através do role Ansible galaxyproject.repos. Este role abstrai as diferenças entre os sistemas de pacotes, configurando automaticamente as fontes corretas para APT ou DNF/YUM.28  
* **A Lógica da Separação:** Essa arquitetura de "separação de interesses" é uma escolha de design deliberada e sofisticada do Projeto Galaxy. Ela desacopla o ciclo de vida da aplicação Galaxy do ciclo de vida dos serviços do sistema operacional subjacente. Isso oferece o melhor de dois mundos: os administradores obtêm a estabilidade e a facilidade de gerenciamento de pacotes testados e mantidos pelo projeto para o ambiente complexo (NGINX, CVMFS, etc.), ao mesmo tempo em que mantêm a flexibilidade e o controle granular do Git para a aplicação Galaxy. Isso permite que eles atualizem o Galaxy com frequência, fixem-no em um release específico ou até mesmo testem um branch de desenvolvimento, tudo sem afetar a estabilidade dos serviços do sistema subjacente.

## **Seção 4: Implantação e Gerenciamento Automatizados com Ansible**

Embora uma instalação manual seja instrutiva, qualquer implantação de produção séria deve ser automatizada para garantir reprodutibilidade, consistência e manutenibilidade. O Ansible é a ferramenta de gerenciamento de configuração oficialmente endossada e amplamente suportada pelo Projeto Galaxy para este fim.

### **4.1. O Ecossistema de Automação do Galaxy: Roles Ansible Chave**

O Projeto Galaxy mantém um conjunto abrangente de roles Ansible de alta qualidade, publicados no hub Ansible Galaxy. Esses roles codificam as melhores práticas para a implantação de uma pilha de produção completa, desde o sistema operacional base até a aplicação final.28 O uso de uma ferramenta de gerenciamento de configuração como o Ansible não é apenas uma conveniência, mas uma prática recomendada para a implantação de sistemas complexos.16

A automação com Ansible é a evolução natural e a solução profissional para construir um servidor Galaxy que seja verdadeiramente gerenciável, reprodutível e atualizável a longo prazo. A instalação manual descrita na Seção 2 serve como um exercício de aprendizado essencial para entender os componentes, mas esta seção apresenta a abordagem superior para a prática.

**Tabela 2: Roles Ansible Chave do Projeto Galaxy**

| Nome do Role (galaxyproject.rolename) | Função / Propósito |
| :---- | :---- |
| galaxy | Instala e gerencia o servidor da aplicação Galaxy principal. |
| galaxy-tools | Automatiza a instalação de ferramentas do Tool Shed em uma instância Galaxy. |
| repos | Habilita e configura os repositórios APT/YUM mantidos pelo Projeto Galaxy. |
| postgresql | Instala e gerencia um servidor de banco de dados PostgreSQL. |
| nginx | Instala e gerencia um servidor web/proxy reverso NGINX. |
| cvmfs | Instala e gerencia uma implantação do CernVM File System (cliente ou servidor). |
| slurm | Instala e gerencia o Slurm Workload Manager para integração com cluster. |
| proftpd | Instala e gerencia um servidor ProFTPD para uploads via FTP. |

Fonte: 28

### **4.2. Uma Instalação Orientada por Playbook**

Esta seção descreve um exemplo prático de como usar um playbook Ansible para implantar o Galaxy. Isso representa a culminação das seções anteriores, mas de forma totalmente automatizada.

* **Pré-requisitos:** O Ansible deve ser instalado em uma máquina de controle (pode ser o laptop do administrador). O servidor de destino precisa de acesso SSH e uma instalação base do Python.  
* **Estrutura de um Playbook Galaxy:**  
  1. **Arquivo de Inventário (hosts):** Define os servidores de destino e os agrupa logicamente (por exemplo, \[galaxyservers\]). É aqui que as informações de conexão, como o endereço IP e o usuário, são especificadas.31  
  2. **Arquivo de Requisitos (requirements.yml):** Lista os roles Ansible que precisam ser baixados do Ansible Galaxy. Isso garante que todas as dependências de automação sejam declaradas e versionadas.32  
  3. **Arquivos de Variáveis (group\_vars/):** Este é o local central para toda a configuração. Em vez de editar manualmente o galaxy.yml no servidor, as configurações são definidas como variáveis em um arquivo YAML (por exemplo, group\_vars/galaxyservers.yml). O role galaxyproject.galaxy então usa um template para gerar o arquivo galaxy.yml final no servidor com base nessas variáveis.34 Isso separa a configuração da lógica de automação.  
  4. **Playbook Principal (galaxy.yml):** O arquivo de nível superior que orquestra todo o processo. Ele especifica quais grupos de hosts do inventário devem ser alvo e quais roles devem ser aplicados a eles.31  
* **Fluxo de Trabalho de Exemplo:**  
  1. Crie a estrutura de diretórios e os arquivos de base (hosts, requirements.yml, galaxy.yml, group\_vars/galaxyservers.yml).  
  2. Preencha o requirements.yml com os roles da Tabela 2\.  
  3. Execute ansible-galaxy install \-r requirements.yml para baixar os roles necessários.32  
  4. Preencha o group\_vars/galaxyservers.yml com as configurações chave da sua instância. Isso inclui variáveis críticas como galaxy\_commit\_id (para especificar o release exato do Galaxy a ser implantado), configurações de conexão com o banco de dados, o e-mail do usuário administrador, e configurações do NGINX e PostgreSQL.35  
  5. Execute o playbook com o comando: ansible-playbook \-i hosts galaxy.yml.31

O repositório usegalaxy-playbook no GitHub serve como um exemplo completo e do mundo real, demonstrando como o principal servidor público do Galaxy é configurado e gerenciado usando exatamente essa abordagem com Ansible.28 Analisá-lo é uma excelente maneira de aprender com as práticas de implantação da equipe principal do Galaxy.

## **Seção 5: Gerenciando o Ecossistema de Análise: Ferramentas e Dados de Referência**

Um servidor Galaxy é definido por seu ecossistema de ferramentas analíticas e pelos vastos conjuntos de dados de referência dos quais elas dependem. Esta seção aborda as melhores práticas para gerenciar esse ecossistema de forma escalável e sustentável.

### **5.1. O Galaxy ToolShed: Estendendo as Capacidades Analíticas**

O ToolShed funciona como a "app store" do Projeto Galaxy, um repositório centralizado para compartilhar e instalar ferramentas, fluxos de trabalho, tipos de dados personalizados e gerenciadores de dados.15

A instalação de ferramentas é tipicamente realizada por um administrador através da interface de usuário, no menu Admin \-\> Install new tools.15 O Galaxy vem pré-configurado para se conectar ao Main Tool Shed (

toolshed.g2.bx.psu.edu), mas sheds adicionais (públicos ou privados) podem ser configurados no arquivo config/tool\_sheds\_conf.xml.15

Um aspecto crucial da instalação de ferramentas é o gerenciamento de suas dependências (os programas de linha de comando subjacentes). A abordagem moderna e altamente recomendada é que essas dependências sejam resolvidas automaticamente pelo **Conda**, com o qual o Galaxy possui uma integração profunda e robusta.15

### **5.2. Instalação Automatizada de Ferramentas com Ansible e Ephemeris**

Instalar centenas de ferramentas bioinformáticas manualmente através da interface de usuário é impraticável e propenso a erros. A solução de nível de produção é a instalação automatizada.15

O role Ansible galaxyproject.galaxy-tools foi projetado especificamente para essa finalidade.39 Ele utiliza uma biblioteca Python chamada

ephemeris para interagir programaticamente com a API do Galaxy e instalar listas de ferramentas de forma automatizada.39

* **O Arquivo tool\_list.yml:** Este arquivo YAML é o coração da instalação automatizada de ferramentas. Ele define a lista de todas as ferramentas que devem ser instaladas na instância Galaxy.  
  * **Chaves Obrigatórias:** Cada entrada de ferramenta deve ter as chaves name (o nome do repositório no ToolShed) e owner (o proprietário do repositório).40  
  * **Destino no Painel de Ferramentas:** A chave tool\_panel\_section\_id ou tool\_panel\_section\_label é usada para especificar em qual seção do painel de ferramentas da interface do usuário a ferramenta deve aparecer.40  
  * **Chaves Opcionais:** Chaves adicionais permitem um controle mais fino, como tool\_shed\_url (para usar um Tool Shed diferente do principal), revisions (para fixar versões específicas da ferramenta, garantindo reprodutibilidade) e flags para controlar a instalação de dependências.41  
* **Integração com o Playbook:** O role galaxy-tools é incluído em um playbook Ansible. Para funcionar, ele requer a URL da instância Galaxy e uma chave de API de um usuário administrador.39 Um playbook de exemplo pronto para uso está disponível no repositório  
  afgane/galaxy-tools-playbook, que serve como um excelente ponto de partida.42

### **5.3. Domando o Big Data: CVMFS para Genomas de Referência**

Gerenciar terabytes de dados de referência, como genomas e seus respectivos índices para alinhadores, é um dos maiores desafios operacionais de uma instância Galaxy.43 O processo manual de baixar genomas e indexá-los para cada ferramenta é demorado, consome muitos recursos e é propenso a erros.44

O **CernVM-File System (CVMFS)** é a solução definitiva e a melhor prática para este problema.43 CVMFS é um sistema de arquivos de rede somente leitura, baseado em HTTP e com cache agressivo, projetado para distribuir grandes conjuntos de dados de forma eficiente e global.43

O conjunto de dados de referência do usegalaxy.org, com mais de 4 TB, está disponível publicamente através de um repositório CVMFS (data.galaxyproject.org), com réplicas espelhadas em todo o mundo, incluindo EUA, Europa e Austrália.43

* **Configuração do CVMFS:**  
  1. **Instalar o Cliente CVMFS:** A maneira mais fácil de instalar e configurar o cliente CVMFS é usando o role Ansible galaxyproject.cvmfs.28 Alternativamente, scripts de configuração manual estão disponíveis.46 O cliente CVMFS deve ser instalado tanto no servidor da aplicação Galaxy quanto em todos os nós de computação do cluster que executarão as tarefas.43  
  2. **Configurar o Galaxy:** Este é o passo mais impactante. No arquivo galaxy.yml, a diretiva tool\_data\_table\_config\_path deve ser configurada para apontar para os arquivos tool\_data\_table\_conf.xml localizados dentro da montagem CVMFS. Esta única alteração faz com que todos os dados de referência mantidos pela comunidade Galaxy fiquem instantaneamente disponíveis para a sua instância.43  
     YAML  
     \# Exemplo para group\_vars/galaxyservers.yml no Ansible  
     galaxy\_config:  
       galaxy:  
         tool\_data\_table\_config\_path: /cvmfs/data.galaxyproject.org/byhand/location/tool\_data\_table\_conf.xml,/cvmfs/data.galaxyproject.org/managed/location/tool\_data\_table\_conf.xml

A combinação do ansible-galaxy-tools para a instalação de ferramentas e do CVMFS para os dados de referência representa uma solução completa e automatizada para os dois maiores desafios de gerenciamento de conteúdo em uma instância local do Galaxy. A adoção dessas tecnologias transforma uma tarefa de administração manual e contínua em um processo declarativo e automatizado, liberando o tempo do administrador e garantindo a consistência do ambiente.

## **Seção 6: Segurança, Escalabilidade e Operações Avançadas**

Esta seção final aborda tópicos operacionais cruciais para a execução de um serviço seguro e multiusuário, garantindo a robustez e o desempenho da plataforma a longo prazo.

### **6.1. Protegendo seu Servidor Galaxy de Produção**

A segurança deve ser uma consideração primordial em qualquer implantação de produção. Isso inclui seguir as melhores práticas de segurança do sistema operacional e manter o Galaxy atualizado com os patches de segurança mais recentes.16

* **O id\_secret:** Esta é uma configuração de segurança crítica no arquivo galaxy.yml. Ela serve como a chave para a cifra Blowfish, que ofusca os IDs numéricos do banco de dados nas URLs voltadas para o usuário (como links para históricos ou conjuntos de dados). O valor padrão **deve obrigatoriamente ser alterado** para uma string longa e aleatória. A falha em fazer isso pode permitir que atacantes adivinhem URLs e acessem dados que deveriam ser privados.19 É importante notar que a alteração deste segredo invalidará todos os links compartilhados existentes.19  
* **Autenticação de Usuário:** O método de autenticação padrão, que armazena usuários e senhas no banco de dados interno do Galaxy, é adequado para pequenas instalações.47 No entanto, para ambientes de produção maiores ou institucionais, é altamente recomendável integrar-se a um sistema de autenticação externo. O Galaxy oferece suporte robusto para várias opções:  
  * **Tabela 3: Comparação dos Métodos de Autenticação de Usuário do Galaxy**

| Método | Descrição | Caso de Uso | Opções Chave de Configuração |
| :---- | :---- | :---- | :---- |
| **Banco de Dados Interno** | Padrão do Galaxy. Gerencia usuários e senhas hash no banco de dados do Galaxy. | Instalações pequenas, autônomas ou quando não há um provedor de identidade externo. | allow\_user\_creation, require\_login, enable\_user\_activation |
| **OIDC / OAuth2.0** | Permite que os usuários façam login usando provedores de identidade de terceiros (por exemplo, Google, Okta). | Integrar com serviços de login modernos baseados na web, melhorando a experiência do usuário. | enable\_oidc, oidc\_config\_file, oidc\_backends\_config\_file |
| **LDAP / Active Directory** | Delega a autenticação a um servidor LDAP ou Active Directory corporativo. | Ambientes institucionais ou corporativos com um diretório de usuários centralizado. | auth\_conf.xml com a configuração do plugin LDAP. |
| **REMOTE\_USER** | Confia em um cabeçalho HTTP (REMOTE\_USER) definido por um proxy reverso (NGINX, Apache) que lida com a autenticação. | Integração com sistemas de Single Sign-On (SSO) ou outros mecanismos de autenticação no nível do proxy. | use\_remote\_user: true, remote\_user\_header, remote\_user\_secret |

Fonte: 47

* **Permissões de Dados e Arquivos:**  
  * Execute sempre o processo Galaxy como um usuário não-root dedicado.6  
  * A separação de privilégios é fundamental. Se possível, o código da aplicação Galaxy e os dados dos usuários devem ser protegidos contra escrita pelo usuário do sistema que executa as tarefas de análise.16  
  * Para mitigar o risco de ferramentas mal comportadas corromperem dados, o Galaxy pode ser configurado para executar tarefas dentro de contêineres Docker isolados ou usar uma conta de usuário do sistema separada para a execução de tarefas (configurado via real\_system\_username).50  
* **Segurança do Lado do Cliente:** Por padrão, o Galaxy sanitiza saídas de ferramentas em HTML e SVG para prevenir ataques de Cross-Site Scripting (XSS). Esta proteção pode ser desativada seletivamente para ferramentas confiáveis, como o FastQC, para permitir a renderização completa de seus relatórios.19

### **6.2. Escalando para Múltiplos Usuários: Gerenciamento de Tarefas (Job Handling)**

A chave para escalar o desempenho do Galaxy não está em adicionar mais núcleos a um único processo (devido ao Global Interpreter Lock do Python), mas sim em escalar horizontalmente, executando múltiplos processos Galaxy que colaboram sobre o mesmo banco de dados.6

* **Web Workers vs. Job Handlers:** Em um ambiente escalado, é crucial separar os processos que atendem às requisições da web e da API (os web workers) dos processos que preparam, monitoram e finalizam as tarefas de análise (os job handlers). Essa separação garante que a interface do usuário permaneça responsiva e rápida, mesmo quando o sistema está sob carga pesada de processamento de tarefas em segundo plano.51  
* **Configuração:** Essa arquitetura de múltiplos processos é configurada através de dois arquivos principais: galaxy.yml e job\_conf.xml (ou o mais moderno job\_conf.yml).  
  * No galaxy.yml, a seção gravity é usada para definir "pools" de processos, especificando quantos processos devem ser dedicados a servir a web e quantos devem atuar como job handlers.53  
  * No job\_conf.xml, a seção \<handlers\> atribui IDs ou tags a esses pools de processos. A seção \<destinations\> então mapeia as ferramentas para diferentes executores de tarefas (como um executor local ou um executor de cluster como o Slurm), que por sua vez podem ser direcionados para serem gerenciados por handlers específicos.54  
* **Despacho de Tarefas:** Versões modernas do Galaxy utilizam um mecanismo de fila baseado no banco de dados com SELECT... FOR UPDATE SKIP LOCKED (em bancos de dados que o suportam, como PostgreSQL \>= 9.5). Isso permite um balanceamento de carga eficiente e robusto das tarefas entre os job handlers disponíveis, garantindo que as tarefas sejam distribuídas de forma justa e que a falha de um handler não paralise o sistema.51

### **6.3. Monitoramento e Relatórios**

* **Pilha de Monitoramento:** Um servidor de produção requer monitoramento contínuo para garantir a saúde e o desempenho do sistema. A pilha recomendada pela comunidade Galaxy consiste em **Telegraf** para a coleta de métricas, **InfluxDB** para o armazenamento de dados de séries temporais e **Grafana** para visualização e alertas.56  
  * **Configuração:** Roles Ansible estão disponíveis para todos os três componentes, simplificando a implantação. O Galaxy pode ser configurado para enviar métricas de desempenho (como tempos de resposta da API) diretamente para um listener statsd no Telegraf.56 Além disso, o utilitário  
    gxadmin pode ser usado em conjunto com o Telegraf para consultar métricas do banco de dados (como o tamanho da fila de tarefas) e enviá-las para o InfluxDB.56  
* **Aplicação de Relatórios do Galaxy:** O Galaxy inclui uma aplicação web separada, dedicada à geração de relatórios de uso. Ela é executada como um processo independente (sh run\_reports.sh) e se conecta ao mesmo banco de dados de produção do Galaxy.59 A aplicação de relatórios fornece visões detalhadas sobre o uso de tarefas, usuários, fluxos de trabalho e utilização de disco.59 Para ser acessível em um ambiente de produção, ela também deve ser exposta através do proxy reverso NGINX.59

## **Conclusão e Recomendações Estratégicas**

A implantação de uma instância local do Galaxy é um investimento significativo que pode capacitar enormemente a pesquisa ômica, fornecendo uma plataforma poderosa, acessível e reprodutível. O sucesso dessa empreitada depende de uma compreensão clara de seus componentes e da adoção de melhores práticas desde o início.

### **Síntese dos Princípios Chave**

A análise detalhada revela vários princípios fundamentais para a arquitetura de um servidor Galaxy robusto:

1. **Flexibilidade do SO:** O Galaxy é agnóstico em relação à distribuição Linux, com a escolha sendo uma questão de preferência administrativa.  
2. **Gerenciamento de Versão com Git:** As atualizações do núcleo da aplicação são gerenciadas exclusivamente via git, oferecendo controle granular.  
3. **Requisitos de Produção Não-Negociáveis:** Um ambiente de produção exige a substituição do SQLite e do servidor web embutido por PostgreSQL e um proxy reverso como o NGINX.  
4. **Automação como Melhor Prática:** A automação com Ansible não é apenas uma conveniência, mas a abordagem padrão-ouro para garantir uma infraestrutura reprodutível, consistente e de fácil manutenção.  
5. **Gerenciamento de Ecossistema Escalável:** O ToolShed e o CVMFS são as soluções definitivas para os desafios de gerenciamento de ferramentas e dados de referência em larga escala.

### **Caminho Recomendado para a Implantação**

Para garantir uma implantação bem-sucedida e sustentável, recomenda-se uma abordagem em fases:

1. **Fase 1: Instalação Manual para Aprendizado.** Comece seguindo os passos de instalação manual detalhados na Seção 2 em um servidor de teste ou máquina virtual. Este passo é inestimável para obter uma compreensão prática e profunda de todos os componentes móveis do Galaxy, desde a configuração do banco de dados até o proxy NGINX.  
2. **Fase 2: Transição para a Implantação Automatizada.** Uma vez que os componentes e suas interações sejam compreendidos, descarte a instalação manual. Utilize o conhecimento adquirido para construir um servidor de produção do zero, desta vez usando os **playbooks Ansible** detalhados na Seção 4\. Este é o passo mais crítico para criar uma infraestrutura que seja verdadeiramente gerenciável e versionada.  
3. **Fase 3: Integração do Ecossistema.** Com o servidor principal funcionando via Ansible, estenda os playbooks para incorporar a instalação automatizada de ferramentas (Seção 5.2) e a integração com o CVMFS para dados de referência (Seção 5.3). Esta fase completa a automação do ambiente, tornando a adição de novas capacidades analíticas um processo declarativo e simples.

Investir tempo em uma implantação automatizada e baseada nas melhores práticas da comunidade pagará dividendos significativos em termos de estabilidade, segurança e redução da sobrecarga administrativa. Essa abordagem robusta permite que a equipe de administração do sistema forneça um serviço confiável, liberando os pesquisadores para se concentrarem no que é mais importante: a ciência.

#### **Referências citadas**

1. galaxyproject/galaxy: Data intensive science for everyone. \- GitHub, acessado em junho 23, 2025, [https://github.com/galaxyproject/galaxy](https://github.com/galaxyproject/galaxy)  
2. Galaxy Installation and Initial Configuration \- MiModD Docs, acessado em junho 23, 2025, [https://mimodd.readthedocs.io/en/latest/install\_galaxy.html](https://mimodd.readthedocs.io/en/latest/install_galaxy.html)  
3. Installing L-Galaxies: Linux, acessado em junho 23, 2025, [https://lgalaxiespublicrelease.github.io/codeInstall\_linux.html](https://lgalaxiespublicrelease.github.io/codeInstall_linux.html)  
4. Installation in Ubuntu Server LTS 22.04 \- usegalaxy.org support \- Galaxy Community Help, acessado em junho 23, 2025, [https://help.galaxyproject.org/t/installation-in-ubuntu-server-lts-22-04/10323](https://help.galaxyproject.org/t/installation-in-ubuntu-server-lts-22-04/10323)  
5. How to set up Galaxy for research on AWS using Amazon Lightsail, acessado em junho 23, 2025, [https://aws.amazon.com/blogs/publicsector/how-to-set-up-galaxy-for-research-on-aws-using-amazon-lightsail/](https://aws.amazon.com/blogs/publicsector/how-to-set-up-galaxy-for-research-on-aws-using-amazon-lightsail/)  
6. Production Environments — Galaxy Project 25.1.dev0 documentation, acessado em junho 23, 2025, [https://docs.galaxyproject.org/en/latest/admin/production.html](https://docs.galaxyproject.org/en/latest/admin/production.html)  
7. Proxying Galaxy with Apache — Galaxy Project 21.09.1.dev0 documentation, acessado em junho 23, 2025, [https://docs.galaxyproject.org/en/release\_21.09/admin/apache.html](https://docs.galaxyproject.org/en/release_21.09/admin/apache.html)  
8. Standalone Server \- Galaxy Community Hub, acessado em junho 23, 2025, [https://galaxyproject.org/community/galaxy-admins/surveys/2012/](https://galaxyproject.org/community/galaxy-admins/surveys/2012/)  
9. Galaxy production environment — Laniakea 0.1 documentation \- Read the Docs, acessado em junho 23, 2025, [https://laniakea.readthedocs.io/en/v1.0.0/feat\_galaxy\_prod\_env.html](https://laniakea.readthedocs.io/en/v1.0.0/feat_galaxy_prod_env.html)  
10. Galaxy Server Install and Setup \- Jim Vallandingham, acessado em junho 23, 2025, [https://vallandingham.me/galaxy\_install.html](https://vallandingham.me/galaxy_install.html)  
11. Running Galaxy on Windows, acessado em junho 23, 2025, [https://galaxyproject.org/admin/config/windows/](https://galaxyproject.org/admin/config/windows/)  
12. Get Galaxy \- Galaxy Community Hub, acessado em junho 23, 2025, [https://galaxyproject.org/admin/get-galaxy/](https://galaxyproject.org/admin/get-galaxy/)  
13. Framework Dependencies — Galaxy Project 24.2.1.dev0 documentation, acessado em junho 23, 2025, [https://docs.galaxyproject.org/en/master/admin/framework\_dependencies.html](https://docs.galaxyproject.org/en/master/admin/framework_dependencies.html)  
14. Get a basic Galaxy server up and running \- GitHub Pages, acessado em junho 23, 2025, [https://crs4.github.io/Galaxy4Developers/lectures/05.get\_galaxy\_up\_and\_running/](https://crs4.github.io/Galaxy4Developers/lectures/05.get_galaxy_up_and_running/)  
15. Installing Tools into Galaxy, acessado em junho 23, 2025, [https://galaxyproject.org/admin/tools/add-tool-from-toolshed-tutorial](https://galaxyproject.org/admin/tools/add-tool-from-toolshed-tutorial)  
16. Galaxy from an administrator's point of view, acessado em junho 23, 2025, [https://training.galaxyproject.org/training-material/topics/admin/tutorials/introduction/slides-plain.html](https://training.galaxyproject.org/training-material/topics/admin/tutorials/introduction/slides-plain.html)  
17. Ten Simple Rules for Setting up a Galaxy Instance as a Service, acessado em junho 23, 2025, [https://galaxyproject.org/admin/ten-simple-steps-galaxy-as-a-service/](https://galaxyproject.org/admin/ten-simple-steps-galaxy-as-a-service/)  
18. Galaxy platform for accessible, reproducible, and collaborative data analyses: 2024 update | Nucleic Acids Research | Oxford Academic, acessado em junho 23, 2025, [https://academic.oup.com/nar/article/52/W1/W83/7676834](https://academic.oup.com/nar/article/52/W1/W83/7676834)  
19. Slides: Gearing towards production / Gearing ... \- Galaxy Training\!, acessado em junho 23, 2025, [https://training.galaxyproject.org/training-material/topics/admin/tutorials/production/slides-plain.html](https://training.galaxyproject.org/training-material/topics/admin/tutorials/production/slides-plain.html)  
20. Tutorial: Galaxy Installation and Administration, acessado em junho 23, 2025, [https://galaxyproject.org/events/gcc2014/training-day/admin-walkthrough/](https://galaxyproject.org/events/gcc2014/training-day/admin-walkthrough/)  
21. Galaxy production environment — Laniakea 2.0.0 documentation, acessado em junho 23, 2025, [https://laniakea.readthedocs.io/en/latest/user\_documentation/galaxy\_production\_environment/galaxy\_production\_environment\_configuration.html](https://laniakea.readthedocs.io/en/latest/user_documentation/galaxy_production_environment/galaxy_production_environment_configuration.html)  
22. An Ansible role for managing a PostgreSQL server \- GitHub, acessado em junho 23, 2025, [https://github.com/galaxyproject/ansible-postgresql](https://github.com/galaxyproject/ansible-postgresql)  
23. A simple Ansible role for managing PostgreSQL objects (users, groups, databases, and privileges). \- GitHub, acessado em junho 23, 2025, [https://github.com/galaxyproject/ansible-postgresql-objects](https://github.com/galaxyproject/ansible-postgresql-objects)  
24. community.postgresql \- Ansible Galaxy, acessado em junho 23, 2025, [https://galaxy.ansible.com/community/postgresql](https://galaxy.ansible.com/community/postgresql)  
25. Proxying Galaxy with NGINX, acessado em junho 23, 2025, [https://docs.galaxyproject.org/en/release\_18.01/admin/nginx.html](https://docs.galaxyproject.org/en/release_18.01/admin/nginx.html)  
26. Proxying Galaxy with NGINX — Galaxy Project 24.2.1.dev0 ..., acessado em junho 23, 2025, [https://docs.galaxyproject.org/en/master/admin/nginx.html](https://docs.galaxyproject.org/en/master/admin/nginx.html)  
27. galaxy update procedure \- Galaxy Community Help, acessado em junho 23, 2025, [https://help.galaxyproject.org/t/galaxy-update-procedure/4223](https://help.galaxyproject.org/t/galaxy-update-procedure/4223)  
28. The Galaxy Project: Data-intensive Science for Everyone, acessado em junho 23, 2025, [https://galaxyproject.github.io/](https://galaxyproject.github.io/)  
29. Hands-on: Connecting Galaxy to a compute cluster / Connecting ..., acessado em junho 23, 2025, [https://training.galaxyproject.org/training-material/topics/admin/tutorials/connect-to-compute-cluster/tutorial.html](https://training.galaxyproject.org/training-material/topics/admin/tutorials/connect-to-compute-cluster/tutorial.html)  
30. Ansible Galaxy \- Welcome to Galaxy, acessado em junho 23, 2025, [https://galaxy.ansible.com/](https://galaxy.ansible.com/)  
31. Galaxy Server administration / Ansible / Hands-on, acessado em junho 23, 2025, [https://training.galaxyproject.org/training-material/topics/admin/tutorials/ansible/tutorial.html](https://training.galaxyproject.org/training-material/topics/admin/tutorials/ansible/tutorial.html)  
32. Galaxy User Guide — Ansible Community Documentation, acessado em junho 23, 2025, [https://docs.ansible.com/ansible/latest/galaxy/user\_guide.html](https://docs.ansible.com/ansible/latest/galaxy/user_guide.html)  
33. Galaxy User Guide — Ansible Documentation \- Read the Docs, acessado em junho 23, 2025, [https://cn-ansibledoc.readthedocs.io/zh-cn/latest/galaxy/user\_guide.html](https://cn-ansibledoc.readthedocs.io/zh-cn/latest/galaxy/user_guide.html)  
34. Hands-on: Galaxy Installation with Ansible / Galaxy Installation with Ansible / Galaxy Server administration \- Galaxy Training\!, acessado em junho 23, 2025, [https://training.galaxyproject.org/training-material/topics/admin/tutorials/ansible-galaxy/tutorial.html](https://training.galaxyproject.org/training-material/topics/admin/tutorials/ansible-galaxy/tutorial.html)  
35. galaxyproject/ansible-galaxy: An Ansible role for managing a Galaxy server \- GitHub, acessado em junho 23, 2025, [https://github.com/galaxyproject/ansible-galaxy](https://github.com/galaxyproject/ansible-galaxy)  
36. Galaxy Project \- GitHub, acessado em junho 23, 2025, [https://github.com/galaxyproject](https://github.com/galaxyproject)  
37. Tool Shed: sharing Galaxy tools \- Galaxy Training\!, acessado em junho 23, 2025, [https://training.galaxyproject.org/training-material/topics/dev/tutorials/toolshed/slides.html](https://training.galaxyproject.org/training-material/topics/dev/tutorials/toolshed/slides.html)  
38. Galaxy ToolShed, acessado em junho 23, 2025, [https://galaxyproject.org/toolshed/](https://galaxyproject.org/toolshed/)  
39. An Ansible role for automated installation of tools from a Tool Shed into Galaxy. \- GitHub, acessado em junho 23, 2025, [https://github.com/galaxyproject/ansible-galaxy-tools](https://github.com/galaxyproject/ansible-galaxy-tools)  
40. Installing tools and workflows \- GalaxyKickStart, acessado em junho 23, 2025, [https://artbio.github.io/GalaxyKickStart/installing\_tools\_and\_workflows/](https://artbio.github.io/GalaxyKickStart/installing_tools_and_workflows/)  
41. ansible-galaxy-tools/files/tool\_list.yaml.sample at master \- GitHub, acessado em junho 23, 2025, [https://github.com/galaxyproject/ansible-galaxy-tools/blob/master/files/tool\_list.yaml.sample](https://github.com/galaxyproject/ansible-galaxy-tools/blob/master/files/tool_list.yaml.sample)  
42. A ready-to-use Ansible playbook for the Galaxy Tools role \- GitHub, acessado em junho 23, 2025, [https://github.com/afgane/galaxy-tools-playbook](https://github.com/afgane/galaxy-tools-playbook)  
43. usegalaxy.org Reference Data \- Galaxy Community Hub, acessado em junho 23, 2025, [https://galaxyproject.org/admin/reference-data-repo/](https://galaxyproject.org/admin/reference-data-repo/)  
44. Reference Data with CVMFS \- Galaxy Training\!, acessado em junho 23, 2025, [https://training.galaxyproject.org/training-material/topics/admin/tutorials/cvmfs/slides.html](https://training.galaxyproject.org/training-material/topics/admin/tutorials/cvmfs/slides.html)  
45. Reference Data with CVMFS \- Galaxy Training\!, acessado em junho 23, 2025, [https://training.galaxyproject.org/training-material/topics/admin/tutorials/cvmfs/tutorial.html](https://training.galaxyproject.org/training-material/topics/admin/tutorials/cvmfs/tutorial.html)  
46. CernVM-FS setup scripts for Galaxy Project repositories \- GitHub, acessado em junho 23, 2025, [https://github.com/qcif/cvmfs-setup-galaxy](https://github.com/qcif/cvmfs-setup-galaxy)  
47. Authentication — Galaxy Project documentation, acessado em junho 23, 2025, [https://docs.galaxyproject.org/en/release\_18.01/admin/authentication.html](https://docs.galaxyproject.org/en/release_18.01/admin/authentication.html)  
48. Authentication — Galaxy Project 25.0.dev0 documentation, acessado em junho 23, 2025, [https://docs.galaxyproject.org/en/latest/admin/authentication.html](https://docs.galaxyproject.org/en/latest/admin/authentication.html)  
49. User, Role, Group, Quota, and Authentication managment \- Galaxy Training\!, acessado em junho 23, 2025, [https://training.galaxyproject.org/training-material/topics/admin/tutorials/users-groups-quotas/slides-plain.html](https://training.galaxyproject.org/training-material/topics/admin/tutorials/users-groups-quotas/slides-plain.html)  
50. Security considerations — Galaxy Project 25.0.dev0 documentation, acessado em junho 23, 2025, [https://docs.galaxyproject.org/en/latest/admin/security.html](https://docs.galaxyproject.org/en/latest/admin/security.html)  
51. Scaling and Load Balancing — Galaxy Project 25.0.dev0 ..., acessado em junho 23, 2025, [https://docs.galaxyproject.org/en/latest/admin/scaling.html](https://docs.galaxyproject.org/en/latest/admin/scaling.html)  
52. Scaling and Load Balancing — Galaxy Project 21.09.1.dev0 documentation, acessado em junho 23, 2025, [https://docs.galaxyproject.org/en/release\_21.09/admin/scaling.html](https://docs.galaxyproject.org/en/release_21.09/admin/scaling.html)  
53. Galaxy Configuration — Galaxy Project 25.1.dev0 documentation, acessado em junho 23, 2025, [https://docs.galaxyproject.org/en/latest/admin/config.html](https://docs.galaxyproject.org/en/latest/admin/config.html)  
54. Galaxy Job Configuration — Galaxy Project 19.01 documentation, acessado em junho 23, 2025, [https://docs.galaxyproject.org/en/release\_19.01/admin/jobs.html](https://docs.galaxyproject.org/en/release_19.01/admin/jobs.html)  
55. Galaxy Job Configuration — Galaxy Project 24.2.1.dev0 documentation, acessado em junho 23, 2025, [https://docs.galaxyproject.org/en/master/admin/jobs.html](https://docs.galaxyproject.org/en/master/admin/jobs.html)  
56. Hands-on: Galaxy Monitoring with Telegraf and Grafana / Galaxy ..., acessado em junho 23, 2025, [https://training.galaxyproject.org/training-material/topics/admin/tutorials/monitoring/tutorial.html](https://training.galaxyproject.org/training-material/topics/admin/tutorials/monitoring/tutorial.html)  
57. Galaxy Monitoring with Telegraf and Grafana, acessado em junho 23, 2025, [https://training.galaxyproject.org/training-material/topics/admin/tutorials/monitoring/slides-plain.html](https://training.galaxyproject.org/training-material/topics/admin/tutorials/monitoring/slides-plain.html)  
58. Galaxy Monitoring with Telegraf and Grafana \- TeSS (Training eSupport System), acessado em junho 23, 2025, [https://tess.elixir-europe.org/materials/hands-on-for-galaxy-monitoring-with-telegraf-and-grafana-tutorial](https://tess.elixir-europe.org/materials/hands-on-for-galaxy-monitoring-with-telegraf-and-grafana-tutorial)  
59. Galaxy Reports — Galaxy Project 25.0.dev0 documentation, acessado em junho 23, 2025, [https://docs.galaxyproject.org/en/latest/admin/reports.html](https://docs.galaxyproject.org/en/latest/admin/reports.html)  
60. Galaxy Reports — Galaxy Project 19.09 documentation, acessado em junho 23, 2025, [https://docs.galaxyproject.org/en/release\_19.09/admin/reports.html](https://docs.galaxyproject.org/en/release_19.09/admin/reports.html)