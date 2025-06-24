# **Os Dois Paradigmas da Análise Bioinformática: Um Relatório Comparativo sobre Pipelines de Linha de Comando e a Plataforma Galaxy**

## 

## **Introdução: A Encruzilhada da Bioinformática \- Código vs. Cliques**

A bioinformática moderna encontra-se numa encruzilhada metodológica, uma observação perspicaz para qualquer profissional que transite de uma disciplina biológica para o campo computacional. Por um lado, existe um vibrante ecossistema centrado na linha de comando (CLI \- *Command-Line Interface*), onde os profissionais desenvolvem, executam e partilham *pipelines* de análise complexos através de código. Por outro, plataformas integradas e com interface gráfica do utilizador (GUI \- *Graphical User Interface*), como o proeminente projeto Galaxy, oferecem um caminho acessível para a análise de dados, muitas vezes sem a necessidade de escrever uma única linha de código. A prevalência da abordagem de linha de comando, apesar da existência de alternativas aparentemente mais simples, não é uma mera questão de preferência, mas sim o reflexo de uma escolha fundamental entre dois paradigmas distintos, cada um com a sua própria filosofia, conjunto de capacidades e compromissos.

Este relatório visa desconstruir esta dicotomia, fornecendo uma análise exaustiva das duas abordagens. Para avaliar de forma justa e abrangente cada paradigma, a análise será estruturada em torno de quatro pilares fundamentais que definem a qualidade e a utilidade de qualquer abordagem computacional na ciência:

1. **Acessibilidade:** A facilidade com que utilizadores com diferentes níveis de experiência computacional podem aprender e utilizar o sistema para obter resultados significativos.  
2. **Flexibilidade:** A capacidade de personalizar, modificar e inovar nas análises, adaptando ferramentas e fluxos de trabalho a novas questões científicas ou a dados não convencionais.  
3. **Escalabilidade:** A capacidade de lidar eficientemente com o volume crescente de dados biológicos, desde alguns gigabytes até petabytes, e de utilizar recursos computacionais de forma eficaz, desde um *laptop* pessoal a supercomputadores (*High-Performance Computing* \- HPC) e ambientes de nuvem.  
4. **Reprodutibilidade:** A capacidade de garantir que uma análise completa possa ser repetida, por outros ou pelo mesmo investigador no futuro, obtendo exatamente os mesmos resultados. Este é um pilar não negociável da ciência moderna.

Ao longo deste relatório, será realizada uma imersão profunda no ecossistema da linha de comando, desde os seus fundamentos na filosofia Unix até aos modernos Sistemas de Gestão de Fluxos de Trabalho (*Workflow Management Systems* \- WMS) e tecnologias de contentorização. Em seguida, será explorada a plataforma Galaxy, não apenas como uma GUI, mas como um ecossistema completo com uma filosofia robusta. Para tornar estes conceitos concretos, será apresentado um estudo de caso prático — a análise de chamada de variantes — implementado em ambos os paradigmas. Finalmente, o relatório culminará numa matriz de decisão detalhada, concebida para orientar os profissionais na escolha da ferramenta mais adequada para a sua tarefa, equipa e objetivos, esclarecendo em última análise por que motivo tantos profissionais optam por dominar o poder e a precisão da linha de comando.

## **Secção 1: O Ecossistema da Linha de Comando: Um Mundo de Poder e Precisão**

A abordagem da linha de comando na bioinformática não é um método monolítico, mas sim um ecossistema em evolução que amadureceu de *scripts* simples e frágeis para práticas de engenharia de *software* altamente estruturadas, robustas e reprodutíveis. Esta evolução foi impulsionada pela necessidade de gerir a crescente complexidade, escala e exigências de rigor da investigação genómica.

### **1.1 A Fundação: A Filosofia Unix na Bioinformática**

A base do trabalho computacional em bioinformática é a *shell* Unix, um programa que apresenta uma interface de linha de comando (CLI) que permite controlar o computador através de comandos de texto.1 Para o bioinformata, a

*shell* (como o Bash, *Bourne-Again SHell*) não é apenas uma ferramenta; é o ambiente de laboratório principal, oferecendo um controlo direto, granular e poderoso sobre o sistema e os dados.2 Este ambiente é governado por uma filosofia de design elegante e eficaz, muitas vezes resumida como "fazer uma coisa e fazê-la bem".3

Em vez de criar programas monolíticos que tentam fazer tudo, a filosofia Unix favorece a criação de ferramentas pequenas e especializadas que executam uma única tarefa de forma eficiente. Ferramentas de bioinformática canónicas como o bwa (para alinhamento de leituras), samtools (para manipulação de ficheiros de alinhamento) e fastqc (para controlo de qualidade) são exemplos perfeitos deste princípio.4 O verdadeiro poder emerge da capacidade de encadear estas ferramentas através de um mecanismo chamado

*piping*. O *pipe* (representado pelo caractere |) redireciona a saída (*output*) de um programa para a entrada (*input*) do seguinte, permitindo a construção de *pipelines* complexos a partir de componentes simples e modulares.5

No entanto, a execução manual de uma longa cadeia de comandos é morosa e propensa a erros. É aqui que entram as linguagens de *scripting*. Linguagens como Python, R e Perl são utilizadas não apenas para análises estatísticas ou visualizações (por exemplo, usar o pacote DESeq2 num *script* R para análise de expressão diferencial), mas também para automatizar a execução de ferramentas de linha de comando.4 Um investigador pode escrever um

*script* que encapsula uma sequência de comandos, transformando um processo manual de várias etapas num único comando automatizado. Esta automação é crucial, pois não só poupa tempo em tarefas repetitivas, mas também aumenta drasticamente a reprodutibilidade e reduz a probabilidade de erro humano.1

### **1.2 Orquestrar a Complexidade: A Ascensão dos Sistemas de Gestão de Fluxos de Trabalho (WMS)**

Embora os *scripts* de *shell* ou Python sejam excelentes para tarefas simples, as suas limitações tornam-se evidentes à medida que a complexidade da análise aumenta. Um *pipeline* de genómica moderno pode envolver dezenas de etapas, múltiplos parâmetros, processamento de centenas de amostras em paralelo e a necessidade de lidar com falhas de tarefas individuais. Gerir esta complexidade com *scripts* simples torna-se rapidamente impraticável, difícil de manter e propenso a erros.7 A gestão de dependências entre tarefas, a paralelização eficiente em múltiplos núcleos de CPU ou nós de um

*cluster*, o reinício automático de tarefas falhadas e a garantia de que os resultados são portáteis entre diferentes sistemas computacionais são desafios significativos.

Para resolver estes problemas, a comunidade desenvolveu os Sistemas de Gestão de Fluxos de Trabalho (WMS \- *Workflow Management Systems*), também conhecidos como motores de fluxo de trabalho. Um WMS é um *framework* de *software* especializado, concebido para orquestrar e automatizar *pipelines* computacionais complexos.7 Em vez de escrever código imperativo que dita

*como* executar cada passo, o utilizador descreve o fluxo de trabalho de forma declarativa: define as etapas individuais (tarefas ou processos), os seus *inputs* e *outputs*. O motor do WMS analisa estas definições para inferir as dependências, construindo um Grafo Acíclico Dirigido (DAG \- *Directed Acyclic Graph*) do fluxo de trabalho. Com base neste DAG, o motor gere a execução de todo o *pipeline*, tratando automaticamente da paralelização, gestão de dependências, tratamento de erros e registo de informação.9 Esta abordagem separa a lógica científica do

*pipeline* da sua execução técnica, tornando as análises mais robustas, escaláveis e portáteis.

### **1.3 Imersão Profunda nos WMS Modernos: Nextflow e Snakemake**

Dentro do ecossistema de WMS, dois sistemas emergiram como os mais populares e influentes na bioinformática: Nextflow e Snakemake. Embora ambos resolvam o mesmo problema fundamental, fazem-no com filosofias e abordagens distintas, refletindo uma especialização dentro da comunidade que se alinha com diferentes objetivos de projeto e perfis de utilizador.

#### **1.3.1 Nextflow: A Potência Orientada a Processos**

O Nextflow é um WMS reativo e um sistema de fluxo de dados concebido para escalabilidade e reprodutibilidade, especialmente em ambientes de computação de alto desempenho (HPC) e na nuvem.9

* **Paradigma:** A sua arquitetura é "orientada a processos" e baseia-se em dois conceitos centrais: *channels* (canais) e *processes* (processos).10 Os dados fluem através de canais assíncronos. Um processo é uma tarefa que é acionada quando recebe os dados de que necessita dos seus canais de entrada. Após a execução, o processo envia os seus resultados para canais de saída, que podem, por sua vez, alimentar outros processos.7 Este modelo de fluxo de dados é inerentemente paralelo e torna a escrita de  
  *pipelines* paralelos e distribuídos extraordinariamente simples. A ordem de execução não é definida pela ordem em que os processos são escritos no *script*, mas sim pelas conexões de dados entre eles.10  
* **Linguagem:** O Nextflow utiliza uma Linguagem Específica de Domínio (DSL \- *Domain-Specific Language*) construída sobre a linguagem de programação Groovy, que por sua vez é uma extensão da Java.6 Embora isto confira ao Nextflow um poder e uma expressividade consideráveis, pode apresentar uma curva de aprendizagem mais acentuada para investigadores cuja principal linguagem de programação é Python ou R e que não estão familiarizados com o ecossistema Java.8  
* **Pontos Fortes:** A principal vantagem do Nextflow reside no seu suporte excecional e nativo para uma vasta gama de executores, incluindo gestores de filas de HPC (como SLURM, PBS, LSF) e plataformas de nuvem (Amazon Web Services \- AWS, Google Cloud Platform \- GCP, e Microsoft Azure).9 A configuração para estes ambientes é frequentemente direta, permitindo que o mesmo  
  *pipeline* seja executado num *laptop*, num *cluster* local ou na nuvem com alterações mínimas no ficheiro de configuração.12 Esta robustez e escalabilidade tornaram o Nextflow a escolha preferida para  
  *pipelines* de produção em larga escala, em consórcios de investigação e na indústria.8 A comunidade nf-core é um exemplo notável do seu sucesso, oferecendo um conjunto curado de  
  *pipelines* de análise de bioinformática, revistos por pares e construídos segundo as melhores práticas, que qualquer pessoa pode reutilizar.9

#### **1.3.2 Snakemake: O Construtor de Regras Pythonico**

O Snakemake é um WMS que adota uma abordagem diferente, inspirada na clássica ferramenta de automação de compilação Unix, make.6

* **Paradigma:** O seu modelo é "orientado a ficheiros". Em vez de definir processos que comunicam através de canais, o utilizador define "regras" (*rules*).14 Cada regra descreve como gerar um ou mais ficheiros de  
  *output* a partir de um ou mais ficheiros de *input*, juntamente com o comando ou *script* para o fazer.15 O Snakemake analisa estas regras e, quando lhe é pedido para gerar um ficheiro final, constrói o DAG de dependências de trás para a frente, inferindo a cadeia de operações necessária com base nos nomes dos ficheiros de  
  *input* e *output* de cada regra.6 O sistema de  
  *wildcards* do Snakemake é particularmente poderoso, permitindo a criação de regras genéricas que se aplicam a muitas amostras.  
* **Linguagem:** A maior vantagem do Snakemake é a sua sintaxe baseada em Python.14 As definições de regras são uma extensão da sintaxe Python, o que significa que os utilizadores podem integrar código Python complexo diretamente no seu ficheiro de fluxo de trabalho (  
  *Snakefile*) para definir lógica condicional, manipular nomes de ficheiros ou realizar tarefas personalizadas.6 Dada a predominância do Python na ciência de dados e na comunidade académica, isto torna o Snakemake extremamente acessível e intuitivo para um grande número de investigadores.8  
* **Pontos Fortes:** A integração profunda com Python confere ao Snakemake uma flexibilidade imensa. É excelente para a prototipagem rápida de fluxos de trabalho e é amplamente utilizado em laboratórios de investigação académica para projetos de pequena a média escala, onde a flexibilidade e a facilidade de desenvolvimento são cruciais.8 Embora historicamente mais focado em ambientes de servidor único e  
  *clusters* HPC 16, o Snakemake tem vindo a expandir as suas capacidades de execução na nuvem, com suporte para Kubernetes, Google Cloud Life Sciences e outras plataformas.19 A sua base de utilizadores na academia é muito forte, e é frequentemente elogiado pela legibilidade dos seus fluxos de trabalho.8

A divergência entre estas duas ferramentas de ponta não indica uma falha, mas sim a maturidade do campo. O Nextflow, apoiado por uma empresa (Seqera Labs) 6, está otimizado para a implementação robusta e escalável que a indústria e os grandes consórcios exigem. O Snakemake, um projeto académico, responde perfeitamente às necessidades de flexibilidade e desenvolvimento iterativo da investigação académica, aproveitando a familiaridade da comunidade com o Python.

| Característica | Nextflow | Snakemake |
| :---- | :---- | :---- |
| **Paradigma Central** | Orientado a processos (fluxo de dados). Os dados fluem através de canais que acionam processos. 7 | Orientado a ficheiros (baseado em dependências). As regras definem como criar ficheiros de saída a partir de ficheiros de entrada. 6 |
| **Linguagem** | DSL baseada em Groovy/Java. 6 | Sintaxe baseada em Python. Permite a integração total de código Python. 8 |
| **Gestão de Dependências** | Implícita através do fluxo de dados entre processos via canais. 10 | Implícita através da correspondência de nomes de ficheiros de entrada/saída entre regras para construir um DAG. 6 |
| **Modelo de Paralelismo** | Paralelismo máximo por defeito. Os processos são executados assim que os seus dados de entrada estão disponíveis. 8 | O paralelismo é determinado pelo DAG. As tarefas sem dependências podem ser executadas em paralelo. 8 |
| **Suporte HPC** | Excelente e nativo. Suporta uma vasta gama de gestores de filas (SLURM, LSF, SGE, PBS, etc.) "out-of-the-box". 9 | Forte. Suporta SLURM e outros gestores através de perfis de configuração e plugins. 16 |
| **Suporte na Nuvem** | Excelente e nativo. Suporte integrado para AWS Batch, Google Cloud Batch e Azure Batch. 9 | Em desenvolvimento, mas funcional. Suporte através de Kubernetes, Google Cloud Life Sciences, Azure Batch, etc., muitas vezes requerendo mais configuração. 8 |
| **Integração de Contentores** | Nativa e transparente com Docker, Singularity/Apptainer, Podman, etc. 20 | Nativa e transparente com Docker, Singularity/Apptainer. Pode ser combinada com a gestão de ambientes Conda. 23 |
| **Comunidade** | Forte adoção na indústria e em grandes consórcios. A comunidade nf-core fornece pipelines de alta qualidade. 8 | Base de utilizadores muito forte na academia e na ciência de dados. 8 |
| **Caso de Uso Ideal** | Pipelines de produção em larga escala, ambientes de nuvem e HPC, onde a escalabilidade e a robustez são primordiais. 8 | Prototipagem rápida, projetos de investigação de pequena a média escala, fluxos de trabalho que requerem lógica Python complexa e utilizadores com forte background em Python. 8 |

### **1.4 A Pedra Angular da Ciência Moderna: Garantir a Reprodutibilidade com Contentores**

Um dos maiores desafios na ciência computacional é a reprodutibilidade. Um *pipeline* que funciona perfeitamente na máquina de um investigador pode falhar noutra devido a diferenças subtis nas versões do *software*, nas bibliotecas do sistema, nas variáveis de ambiente ou no próprio sistema operativo. Este problema, por vezes apelidado de "inferno das dependências" (*dependency hell*), é uma barreira significativa à validação e colaboração científica.7

A solução que emergiu como o padrão de ouro para este problema é a tecnologia de contentorização, com o Docker e o Singularity (agora Apptainer) como as ferramentas mais proeminentes.7 Um contentor é uma unidade de

*software* leve, autónoma e executável que empacota uma aplicação e todas as suas dependências — código, bibliotecas, ferramentas de sistema, ficheiros de configuração — num ambiente isolado. Isto garante que a aplicação será executada da mesma forma, independentemente do ambiente do hospedeiro. O Docker é extremamente popular para desenvolvimento, enquanto o Singularity/Apptainer foi concebido especificamente para ambientes HPC, onde a segurança e a execução sem privilégios de administrador são cruciais.22

A verdadeira revolução na bioinformática reprodutível ocorreu quando os WMS integraram nativamente o suporte a contentores. Tanto o Nextflow como o Snakemake permitem que o utilizador especifique uma imagem de contentor (por exemplo, uma imagem Docker ou Singularity) para cada processo ou regra no fluxo de trabalho.9 Quando o

*pipeline* é executado, o WMS trata de tudo: descarrega automaticamente a imagem de contentor correta do repositório (como o Docker Hub), inicia o contentor e executa o comando da tarefa dentro desse ambiente perfeitamente definido e isolado.20

Esta combinação de um WMS (para orquestração do fluxo de trabalho) e um motor de contentorização (para gestão do ambiente de *software*) representa o estado da arte na criação de *pipelines* de bioinformática que são verdadeiramente portáteis, escaláveis e, acima de tudo, reprodutíveis. Elimina a frase "mas funcionou na minha máquina" do léxico científico, fornecendo um mecanismo robusto para encapsular e partilhar uma análise computacional completa.

## **Secção 2: A Plataforma Galaxy: A Democratização da Biologia Computacional**

Em contraste com o ecossistema da linha de comando, que evoluiu para dar aos especialistas um poder e controlo máximos, a plataforma Galaxy foi concebida desde o início com um objetivo diferente: a democratização. A sua filosofia central é tornar a análise computacional complexa acessível a todos os cientistas, independentemente da sua experiência em programação.25 Não se trata apenas de uma GUI, mas de um ecossistema completo e opinativo, concebido para guiar os utilizadores através de análises que são acessíveis, reprodutíveis e transparentes por defeito.

### **2.1 Filosofia Central: Acessibilidade, Reprodutibilidade e Transparência (Princípios FAIR)**

A missão do Galaxy está profundamente alinhada com os princípios FAIR (*Findable, Accessible, Interoperable, Reusable* \- Encontrável, Acessível, Interoperável, Reutilizável), que se tornaram o padrão de ouro para a gestão de dados científicos.28 O Galaxy materializa estes princípios numa plataforma web aberta que visa capacitar os biólogos de bancada e os clínicos, que possuem um profundo conhecimento do domínio biológico mas podem não ter as competências computacionais para utilizar ferramentas de linha de comando.25

A plataforma atinge este objetivo através de uma abordagem que privilegia a transparência e a reprodutibilidade como características intrínsecas, e não como um esforço adicional por parte do utilizador. Enquanto na linha de comando a reprodutibilidade é uma disciplina que deve ser aprendida e praticada (através do uso de WMS, contentores, controlo de versões, etc.) 1, o Galaxy integra-a no seu próprio tecido. O sistema foi concebido para capturar automaticamente toda a informação necessária para que qualquer utilizador possa repetir e compreender uma análise computacional completa, desde os dados de entrada até ao resultado final.25 Este foco na reprodutibilidade "por defeito" é talvez a sua caraterística filosófica mais distintiva e valiosa, especialmente em contextos de ensino 31 e em ambientes regulados como os laboratórios de diagnóstico clínico, onde um registo de auditoria transparente e imutável é essencial.29

### **2.2 A Experiência do Utilizador: Uma Visita Guiada**

A filosofia do Galaxy manifesta-se na sua icónica interface de três painéis, concebida para guiar o utilizador de forma intuitiva através do processo de análise 32:

1. **Painel de Ferramentas (Esquerda):** Este painel lista todas as ferramentas de análise disponíveis, organizadas por categoria (por exemplo, "NGS: QC and manipulation", "NGS: Mapping"). Os utilizadores podem pesquisar e selecionar a ferramenta que desejam executar.  
2. **Painel Central de Análise:** Quando uma ferramenta é selecionada, o painel central apresenta um formulário. Neste formulário, o utilizador especifica os parâmetros da análise, como os ficheiros de entrada (selecionados a partir do histórico), os parâmetros da ferramenta (através de menus suspensos, caixas de seleção e campos de texto) e os nomes dos ficheiros de saída.  
3. **Painel de Histórico (Direita):** Este é o coração da reprodutibilidade no Galaxy. O histórico é um registo automático e cronológico de toda a análise.30 Cada passo — desde o  
   *upload* de um ficheiro até à execução de uma ferramenta com um conjunto específico de parâmetros — é registado como um item no histórico. Cada item pode ser examinado, renomeado, visualizado ou utilizado como *input* para passos subsequentes. Um histórico funciona como um caderno de laboratório digital e automático, documentando exatamente o que foi feito, quando e como. Estes históricos podem ser guardados, partilhados com colaboradores ou publicados juntamente com um artigo, tornando a análise completamente transparente.25

Para além da execução de ferramentas individuais, o Galaxy permite a criação de *pipelines* complexos através de um editor de fluxos de trabalho (*workflow*) gráfico.30 Os utilizadores podem ligar ferramentas arrastando e largando-as na tela do editor, conectando as saídas de umas às entradas de outras. Isto permite a construção de fluxos de trabalho sofisticados sem escrever código.33 Uma vez criado, um fluxo de trabalho pode ser guardado e executado repetidamente em diferentes conjuntos de dados, garantindo que a mesma análise é aplicada de forma consistente, o que é fundamental para a reprodutibilidade.27

### **2.3 Um Ecossistema Rico: Ferramentas, Instâncias e Comunidade**

O Galaxy é mais do que apenas um *software*; é um projeto comunitário global e um ecossistema vibrante.30

* **O Galaxy ToolShed:** Para facilitar a integração de novas ferramentas, a comunidade desenvolveu o ToolShed. Funciona como uma "loja de aplicações" para a bioinformática, onde os programadores podem partilhar as suas ferramentas depois de as "embrulharem" num formato XML padrão do Galaxy.7 Isto permite que os administradores de instâncias Galaxy procurem e instalem facilmente milhares de ferramentas com as suas dependências, tornando-as disponíveis para os seus utilizadores através da interface gráfica.26  
* **Modelos de Implementação:** A utilização do "Galaxy" pode significar várias coisas, dependendo das necessidades do utilizador em termos de recursos, privacidade e personalização:  
  * **Servidores Públicos:** O projeto Galaxy e os seus parceiros mantêm servidores públicos de acesso livre, como usegalaxy.org (EUA), usegalaxy.eu (Europa) e usegalaxy.org.au (Austrália).25 Estes servidores oferecem acesso gratuito a enormes recursos computacionais e a um vasto conjunto de ferramentas pré-instaladas. São um recurso fantástico para ensino e para investigadores com recursos limitados. No entanto, podem ter tempos de espera em fila, quotas de armazenamento e não são adequados para dados sensíveis ou identificáveis de pacientes devido a preocupações com a privacidade.31  
  * **Instâncias Locais ou Institucionais:** O Galaxy é um *software* de código aberto que pode ser descarregado e instalado num computador pessoal (Mac ou Linux), num servidor de laboratório ou num *cluster* institucional.30 Esta abordagem oferece controlo total sobre as ferramentas instaladas, a configuração, a privacidade dos dados e os recursos computacionais. É a solução preferida para laboratórios que trabalham com dados sensíveis ou que necessitam de  
    *pipelines* altamente personalizados, mas requer esforço e conhecimentos de administração de sistemas para a sua manutenção.31

### **2.4 Para Além da GUI: Controlo Programático e Automação de Alto Débito**

Uma crítica comum ao Galaxy é que, sendo baseado numa GUI, não é adequado para a automação em larga escala. Esta é uma visão desatualizada e imprecisa. A dicotomia "CLI vs. Galaxy" é, na realidade, falsa, porque a plataforma foi concebida com uma poderosa camada de automação.

O Galaxy possui uma Interface de Programação de Aplicações (API \- *Application Programming Interface*) abrangente, que expõe quase todas as funcionalidades da plataforma a um controlo programático.26 Utilizando esta API, um programador pode escrever

*scripts* para interagir com o Galaxy da mesma forma que um utilizador o faria através do navegador, mas de forma automatizada.

Para facilitar esta interação, a comunidade desenvolveu duas ferramentas cruciais:

* **BioBlend:** Uma biblioteca Python que fornece uma forma simples e "pythonica" de interagir com a API do Galaxy. Com o BioBlend, um *script* Python pode carregar dados, organizar ficheiros em coleções, iniciar a execução de fluxos de trabalho, verificar o seu estado e descarregar os resultados.35  
* **Planemo:** Um conjunto de ferramentas de linha de comando concebido para o desenvolvimento de ferramentas e fluxos de trabalho do Galaxy, mas que também inclui o subcomando planemo run. Este comando permite a execução de um fluxo de trabalho do Galaxy diretamente a partir da linha de comando, especificando o servidor Galaxy, a chave de API do utilizador, o fluxo de trabalho a executar e os dados de entrada.35

A existência destas ferramentas quebra a barreira entre os dois mundos. Um laboratório pode adotar um modelo híbrido poderoso: um bioinformata experiente pode utilizar a interface gráfica do Galaxy para desenvolver e validar interativamente um fluxo de trabalho complexo, aproveitando a facilidade de uso e a visualização. Uma vez que o fluxo de trabalho está validado, ele pode ser entregue a um técnico de laboratório ou integrado num sistema automatizado na forma de um simples *script* que utiliza o Planemo ou o BioBlend para executar esse mesmo fluxo de trabalho em novos lotes de dados, sem nunca ter de abrir um navegador.35 Este modelo híbrido combina a acessibilidade da GUI para o desenvolvimento com o poder da automação da CLI para a produção, representando uma "terceira via" que aproveita o melhor de ambos os mundos.

## **Secção 3: Uma História de Dois Pipelines: Um Estudo de Caso Prático na Chamada de Variantes**

Para tornar concretos os conceitos abstratos discutidos até agora, esta secção irá percorrer uma análise de bioinformática padrão — a chamada de variantes genéticas (*variant calling*) — demonstrando como seria implementada em cada um dos dois paradigmas. Este exercício irá iluminar as diferenças fundamentais na experiência do utilizador, no nível de abstração e nos requisitos de conhecimento.

### **3.1 O Objetivo Científico**

O objetivo da análise é simples de enunciar, mas complexo de executar: partindo de dados brutos de sequenciação de nova geração (NGS), contidos em ficheiros FASTQ, e de um genoma de referência, o objetivo é identificar as posições no genoma da amostra que diferem da referência. Estas diferenças, conhecidas como variantes (polimorfismos de nucleótido único \- SNPs, e pequenas inserções e deleções \- indels), são então reportadas num ficheiro de formato padronizado, o *Variant Call Format* (VCF).

### **3.2 A Implementação na Linha de Comando (BWA-Samtools-BCFtools)**

A implementação na linha de comando envolve a execução de uma série de ferramentas especializadas, encadeadas manualmente ou através de um *script*. Um *pipeline* típico, utilizando o conjunto de ferramentas BWA-Samtools-BCFtools, seguiria os seguintes passos concetuais 36:

1. **Indexação da Referência:** Antes de qualquer alinhamento, o genoma de referência (em formato FASTA) tem de ser indexado. Este passo pré-processa a referência para criar estruturas de dados que permitem um alinhamento rápido. O utilizador executa um comando como bwa index ref.fasta. Este é um passo explícito e necessário que o utilizador tem de realizar.36  
2. **Alinhamento das Leituras:** O passo seguinte é alinhar as leituras NGS (ficheiros FASTQ) contra o genoma de referência indexado. Utilizando o BWA-MEM, o comando seria algo como bwa mem ref.fasta reads\_1.fastq reads\_2.fastq \> aln.sam. Este comando produz um ficheiro no formato SAM (*Sequence Alignment Map*), um formato de texto legível por humanos que descreve o alinhamento de cada leitura.38  
3. **Conversão de Formato, Ordenação e Indexação:** O formato SAM é verboso e ineficiente para processamento. Por isso, é quase sempre convertido para o seu equivalente binário, o formato BAM (*Binary Alignment Map*), que é comprimido e mais rápido de processar. Em seguida, o ficheiro BAM tem de ser ordenado por coordenadas genómicas. Finalmente, o ficheiro BAM ordenado é indexado para permitir o acesso rápido a leituras que se alinham a uma região específica do genoma. Estes passos são realizados com o samtools:  
   * samtools view \-bS aln.sam \> aln.bam (converte SAM para BAM)  
   * samtools sort aln.bam \-o aln.sorted.bam (ordena o BAM)  
   * samtools index aln.sorted.bam (cria um ficheiro de índice .bai)  
     O utilizador tem de gerir estes ficheiros intermédios e compreender o propósito de cada formato.37  
4. **Chamada de Variantes:** Com um ficheiro BAM ordenado e indexado, o passo seguinte é a chamada de variantes propriamente dita. O samtools mpileup percorre o alinhamento e calcula as probabilidades de genótipo em cada posição. A sua saída é então "pipada" para o bcftools call, que utiliza estas probabilidades para chamar SNPs e indels.36 O comando tem a forma  
   samtools mpileup \-uf ref.fasta aln.sorted.bam | bcftools call \-mv \-o calls.vcf.  
5. **Filtragem de Variantes:** Este é um passo crítico e muitas vezes o mais complexo. A chamada de variantes em bruto contém muitos falsos positivos devido a erros de sequenciação e de alinhamento. O utilizador tem de aplicar filtros para remover estas chamadas de baixa qualidade. Utilizando o bcftools filter, o utilizador constrói uma expressão de filtragem baseada em vários campos do ficheiro VCF, como a qualidade da chamada (QUAL), a profundidade de leitura (DP), e outros.39 A escolha dos limiares de filtragem requer conhecimento e experiência, e o utilizador tem controlo total — e responsabilidade total — sobre este passo.

Nesta abordagem, o utilizador está em controlo direto de cada passo. Ele interage com múltiplos formatos de ficheiro, é responsável por encadear os comandos corretamente, gere os ficheiros intermédios e tem de tomar decisões informadas sobre dezenas de parâmetros em cada ferramenta.

### **3.3 A Implementação na Plataforma Galaxy**

A mesma análise no Galaxy segue uma lógica semelhante, mas a experiência do utilizador é radicalmente diferente, sendo guiada por formulários e abstraindo a complexidade da linha de comando.32

1. **Carregamento de Dados:** O utilizador começa por carregar os ficheiros FASTQ e o genoma de referência FASTA para o seu histórico atual, utilizando a interface de *upload* do Galaxy.  
2. **Controlo de Qualidade:** O utilizador pode selecionar a ferramenta FastQC no painel de ferramentas, escolher os ficheiros FASTQ do seu histórico como *input* e clicar em "Execute". Os relatórios de qualidade aparecem como novos itens no histórico. Ferramentas como o MultiQC podem então ser usadas para agregar estes relatórios, novamente através de um formulário simples.  
3. **Alinhamento:** O utilizador seleciona a ferramenta BWA-MEM no painel de ferramentas. No formulário, seleciona os ficheiros de leituras e o genoma de referência a partir de menus suspensos que listam os itens do seu histórico. Após clicar em "Execute", o Galaxy executa o alinhamento nos seus servidores e um novo item, um conjunto de dados BAM, aparece no histórico. O utilizador pode nunca chegar a ver o ficheiro SAM intermédio; o Galaxy gere essa transição de forma transparente.  
4. **Pós-processamento:** Se for necessário filtrar ou ordenar o ficheiro BAM, o utilizador seleciona a ferramenta Samtools view ou Samtools sort, aponta para o ficheiro BAM no seu histórico, define as opções no formulário e executa. Um novo ficheiro BAM processado é adicionado ao histórico.  
5. **Chamada de Variantes e Filtragem:** O utilizador seleciona uma ferramenta de chamada de variantes como o FreeBayes ou o bcftools call. No formulário, ele especifica o ficheiro BAM processado e o genoma de referência. Os parâmetros da ferramenta, incluindo os limiares de filtragem, são apresentados como opções no formulário. Após a execução, o ficheiro VCF final aparece no histórico.  
6. **Visualização:** Uma grande vantagem do Galaxy é a integração. O utilizador pode clicar no ficheiro BAM ou VCF no seu histórico e visualizá-lo diretamente num visualizador de genoma integrado, como o JBrowse, sem ter de descarregar ficheiros ou instalar *software* adicional.40

### **3.4 Justaposição e Análise**

A comparação direta destes dois fluxos de trabalho revela as trocas fundamentais entre os paradigmas:

* **Curva de Aprendizagem e Tempo para o Resultado:** Para um principiante, o caminho do Galaxy é inegavelmente mais rápido para obter um resultado inicial. A interface guiada elimina a necessidade de memorizar a sintaxe dos comandos, os nomes dos parâmetros e a lógica de encadeamento.33 A abordagem CLI exige um investimento de tempo significativo para aprender os fundamentos da  
  *shell*, as especificidades de cada ferramenta e para depurar erros de sintaxe ou de lógica.2  
* **Flexibilidade e Resolução de Problemas:** A força da CLI torna-se aparente quando algo corre mal ou quando é necessária uma análise não-padrão. Se um resultado for inesperado, o utilizador da CLI tem flexibilidade ilimitada. Ele pode inspecionar qualquer ficheiro intermédio (por exemplo, o SAM), testar um parâmetro obscuro que não está exposto na GUI, ou substituir facilmente uma ferramenta por outra.3 O utilizador do Galaxy está limitado às opções que o programador da ferramenta decidiu expor no formulário da GUI.33 A resolução de problemas é muitas vezes mais difícil quando a mecânica interna está escondida.  
* **Nível de Abstração e Conhecimento Adquirido:** Esta é a diferença mais profunda. O Galaxy abstrai a mecânica da análise — os comandos, os formatos de ficheiro, a "canalização" dos dados — para que o utilizador se possa concentrar no "quê" da sua análise (os *inputs*, os parâmetros chave, os *outputs*). A CLI, pelo contrário, força o utilizador a envolver-se diretamente com o "como". Um utilizador do Galaxy pode não saber o que é um ficheiro SAM ou por que motivo um BAM precisa de ser ordenado; ele simplesmente transita de um conjunto de dados FASTQ para um BAM no seu histórico.32 Um utilizador da CLI  
  *tem* de saber a diferença para poder usar o samtools view e o samtools sort corretamente.38 Esta abstração é a maior força do Galaxy para a acessibilidade 27 e a sua maior fraqueza para o desenvolvimento de uma compreensão profunda e flexível da análise.3  
* **Natureza do Artefacto Reprodutível:** Ambos os métodos produzem um ficheiro VCF. No entanto, o artefacto que garante a reprodutibilidade é diferente. O utilizador da CLI produz um *script* (ou um fluxo de trabalho Nextflow/Snakemake) que é um registo portátil e autónomo do *método*. Este *script* pode ser executado em qualquer sistema que tenha as dependências instaladas. O utilizador do Galaxy produz um "Histórico" e um "Fluxo de Trabalho", que são registos perfeitos do método, mas que existem e são executáveis dentro do ecossistema Galaxy.43 Embora possam ser exportados e importados para outras instâncias Galaxy, a sua portabilidade para fora desse ecossistema não é direta.

Em suma, a escolha entre os dois não é sobre qual é "melhor", mas sobre qual o objetivo do utilizador: aplicar um método conhecido de forma rápida e reprodutível (vantagem do Galaxy) ou desenvolver, depurar e compreender profundamente um método (vantagem da CLI).

## **Secção 4: A Matriz de Decisão: Escolher a Ferramenta Certa para a Tarefa, a Equipa e o Tempo**

A decisão entre adotar um paradigma de linha de comando ou uma plataforma como o Galaxy não é trivial e depende de um conjunto multifacetado de fatores que vão desde o objetivo científico imediato até à estratégia de carreira a longo prazo. Esta secção sintetiza as análises anteriores numa estrutura prática para a tomada de decisão, começando com uma comparação direta e culminando com uma exploração das razões pelas quais a proficiência na linha de comando continua a ser uma competência indispensável para o bioinformata profissional.

### **4.1 Uma Comparação Multi-Eixo**

A tabela seguinte fornece uma matriz comparativa detalhada, justapondo o paradigma moderno da linha de comando (representado por um WMS com contentores) com a plataforma Galaxy. Esta matriz serve como um resumo executivo de todo o relatório, destilando as complexidades de cada abordagem em dimensões chave para facilitar uma avaliação informada.

**Tabela 2: Linha de Comando vs. Galaxy \- Uma Matriz de Características e Filosofia**

| Eixo de Comparação | Pipeline de Linha de Comando Moderno (WMS \+ Contentores) | Plataforma Galaxy |
| :---- | :---- | :---- |
| **Filosofia Central** | Poder, controlo e flexibilidade. O utilizador tem controlo total sobre cada aspeto da análise e do ambiente computacional. 2 | Acessibilidade, reprodutibilidade guiada e transparência. O sistema guia o utilizador e garante a reprodutibilidade por defeito. 25 |
| **Flexibilidade** | Ilimitada. Capacidade de utilizar qualquer ferramenta, qualquer parâmetro e escrever código personalizado para tarefas não convencionais. Permite a inovação metodológica. 3 | Limitada. Restrita às ferramentas disponíveis no ToolShed e aos parâmetros expostos na interface gráfica de cada ferramenta. 33 |
| **Escalabilidade** | Nativamente concebida para paralelização massiva em HPC e na nuvem. O utilizador tem controlo direto e granular sobre os recursos alocados a cada tarefa. 9 | A escalabilidade depende da infraestrutura subjacente da instância Galaxy. Pode ser altamente escalável, mas é gerida pelo sistema, não diretamente pelo utilizador. 26 |
| **Reprodutibilidade** | Alcançada através do uso disciplinado de WMS, contentores e controlo de versões. Requer esforço e conhecimento do utilizador, mas oferece a máxima portabilidade. 9 | Integrada por defeito através de Históricos e Fluxos de Trabalho. Menos esforço para o utilizador, mas o artefacto reprodutível está mais ligado ao ecossistema Galaxy. 25 |
| **Acessibilidade e Curva de Aprendizagem** | Acentuada. Requer a aprendizagem da *shell*, de uma linguagem de *scripting*, da sintaxe do WMS e de conceitos de contentorização. 2 | Suave. Concebida para não-programadores com uma interface gráfica intuitiva e orientada por formulários. Ideal para principiantes. 25 |
| **Velocidade de Desenvolvimento** | Mais lenta para o desenvolvimento inicial de um *pipeline* devido à necessidade de codificação e depuração. Extremamente rápida para re-executar ou escalar um *pipeline* existente. | Mais rápida para análises exploratórias iniciais e para utilizadores não familiarizados com código. A automação em larga escala pode ser mais complexa sem o uso da API. 35 |
| **Gestão de Recursos** | Explícita e granular. O utilizador define os recursos (CPUs, memória, tempo) para cada passo do *pipeline*, permitindo uma otimização fina. 15 | Abstrata. O administrador do Galaxy configura como os trabalhos são enviados para os recursos subjacentes; o utilizador tem pouco ou nenhum controlo direto. 26 |
| **Utilizador Ideal** | Bioinformata profissional, biólogo computacional, investigador a desenvolver novos métodos, cientista de dados. | Biólogo de bancada, clínico, estudante, investigador a aplicar métodos padrão, educador. |

### **4.2 A Lógica do Profissional: Porque a Linha de Comando é Indispensável para a Investigação e Desenvolvimento**

Dada a acessibilidade e o poder do Galaxy, a questão central permanece: porque é que a linha de comando não só persiste, mas prospera como o ambiente de eleição para tantos bioinformatas? A resposta reside num conjunto de vantagens estratégicas que são cruciais para a investigação de ponta e o desenvolvimento de novas metodologias.

* **Acesso à Vanguarda:** Novos algoritmos, ferramentas e métodos de análise são quase invariavelmente lançados primeiro como ferramentas de linha de comando. Existe um atraso, por vezes significativo, até que estas ferramentas sejam "embrulhadas" de forma estável e disponibilizadas no Galaxy ToolShed. Os investigadores que trabalham na fronteira do conhecimento não se podem dar ao luxo de esperar. A linha de comando dá-lhes acesso imediato à inovação.3  
* **Flexibilidade Incomparável:** A investigação é, por natureza, exploratória. Muitas vezes, envolve fazer perguntas que exigem combinações de ferramentas não convencionais, parâmetros obscuros ou a integração de *scripts* personalizados que os criadores de uma GUI não poderiam ter antecipado. A linha de comando oferece a capacidade "todo-o-terreno" de fazer exatamente o que se pretende, em vez de se estar confinado ao que a GUI permite fazer. É a diferença entre seguir um protocolo pré-definido e ter a liberdade de desenhar um protocolo inteiramente novo.3  
* **Escalabilidade e Controlo de Infraestrutura Absolutos:** Para análises que envolvem milhares de amostras, terabytes de dados ou que requerem uma otimização fina do desempenho num supercomputador, o controlo direto oferecido por um WMS como o Nextflow ou o Snakemake é insubstituível. A capacidade de definir com precisão os recursos para cada tarefa, de otimizar a transferência de dados e de interagir diretamente com os gestores de filas de HPC ou com as APIs da nuvem é essencial para a eficiência em larga escala.9  
* **Automação de Ponta a Ponta:** A linha de comando é a linguagem da automação. Permite aos bioinformatas construir sistemas totalmente integrados que podem ir desde a recolha automática de dados brutos de um sequenciador, passando pelo processamento e análise, até à inserção dos resultados numa base de dados ou à geração de figuras para publicação, tudo sem intervenção manual. Esta capacidade de criar sistemas autónomos é fundamental para a bioinformática de produção.  
* **Uma Competência Fundamental e Transferível:** A proficiência na linha de comando Unix é uma das competências mais fundamentais e transferíveis na ciência computacional. O investimento na sua aprendizagem abre portas não só na bioinformática, mas também em campos como a ciência de dados, a engenharia de *software* e a administração de sistemas. É um investimento de carreira a longo prazo que capacita um cientista a resolver uma gama muito mais vasta de problemas computacionais, tornando-o um colaborador mais valioso e independente.1

## **Conclusão: Um Ecossistema Complementar, Não uma Competição**

A análise detalhada dos paradigmas da linha de comando e da plataforma Galaxy revela que a sua coexistência no campo da bioinformática não é um sinal de divisão, mas sim de maturidade. Não se trata de uma competição em que um deve suplantar o outro, mas sim de um ecossistema rico e complementar, onde cada abordagem possui um conjunto distinto de pontos fortes que a tornam ideal para diferentes contextos, utilizadores e objetivos. A escolha não é sobre qual é intrinsecamente "melhor", mas sobre qual é a ferramenta certa para o trabalho em questão.

O paradigma da linha de comando, especialmente quando aumentado com Sistemas de Gestão de Fluxos de Trabalho e contentorização, representa o auge do poder, da flexibilidade e do controlo. É a escolha indispensável para:

* **Investigação e Desenvolvimento:** Quando se desenvolvem novos métodos, se exploram análises não convencionais ou se trabalha na vanguarda do campo.  
* **Análises em Larga Escala:** Quando a eficiência e o controlo granular sobre recursos de HPC ou da nuvem são necessários para processar grandes volumes de dados.  
* **Automação Completa:** Quando o objetivo é construir sistemas de análise robustos e autónomos.  
* **Desenvolvimento Profissional:** Para qualquer pessoa que aspire a uma carreira como bioinformata ou biólogo computacional, a proficiência na linha de comando é uma competência essencial e não negociável.

A plataforma Galaxy, por outro lado, destaca-se como uma solução excecional para a democratização da análise de dados, focando-se na acessibilidade e na reprodutibilidade guiada. É a ferramenta ideal para:

* **Educação e Formação:** Para introduzir estudantes e cientistas de outras áreas aos conceitos e práticas da bioinformática de forma intuitiva.  
* **Aplicação de Fluxos de Trabalho Padrão:** Quando se aplicam métodos bem estabelecidos a novos dados e a prioridade é a rapidez e a consistência.  
* **Capacitação de Não-Programadores:** Para permitir que biólogos de bancada e clínicos analisem os seus próprios dados, colmatando a lacuna entre a geração de dados e a sua interpretação.  
* **Ambientes Regulados:** Em contextos clínicos ou farmacêuticos, onde um registo de auditoria transparente e facilmente partilhável de cada passo da análise é de importância crítica.

Para um profissional biomédico a entrar no campo da bioinformática, a conclusão mais construtiva é ver estas duas abordagens não como escolhas mutuamente exclusivas, mas como componentes de um futuro conjunto de ferramentas. É perfeitamente razoável e, de facto, estratégico, sentir-se à vontade para utilizar o Galaxy para obter rapidamente resultados em análises padrão, ao mesmo tempo que se investe o tempo e o esforço necessários para dominar a linha de comando. Para uma carreira que envolva não apenas *utilizar* a bioinformática como uma caixa negra, mas verdadeiramente *fazer* bioinformática — criar, inovar e resolver problemas computacionais complexos — o domínio do ecossistema da linha de comando é o caminho para o poder, a flexibilidade e a compreensão mais profundos do campo.

#### **Referências citadas**

1. Introduction to the Command Line for Genomics, acessado em junho 24, 2025, [https://edcarp.github.io/shell-genomics-eddie/aio/](https://edcarp.github.io/shell-genomics-eddie/aio/)  
2. Graphical user interface (GUI) vs command line interface (CLI) \- WalkMe, acessado em junho 24, 2025, [https://www.walkme.com/blog/graphical-user-interface-vs-command-line-interface/](https://www.walkme.com/blog/graphical-user-interface-vs-command-line-interface/)  
3. Command-line vs GUI? : r/bioinformatics \- Reddit, acessado em junho 24, 2025, [https://www.reddit.com/r/bioinformatics/comments/gluj7j/commandline\_vs\_gui/](https://www.reddit.com/r/bioinformatics/comments/gluj7j/commandline_vs_gui/)  
4. What is the difference between a Bioinformatics pipeline and workflow?, acessado em junho 24, 2025, [https://bioinformatics.stackexchange.com/questions/7347/what-is-the-difference-between-a-bioinformatics-pipeline-and-workflow](https://bioinformatics.stackexchange.com/questions/7347/what-is-the-difference-between-a-bioinformatics-pipeline-and-workflow)  
5. What's the advantage of bash on bioinformatics? \- Reddit, acessado em junho 24, 2025, [https://www.reddit.com/r/bioinformatics/comments/e5qj7b/whats\_the\_advantage\_of\_bash\_on\_bioinformatics/](https://www.reddit.com/r/bioinformatics/comments/e5qj7b/whats_the_advantage_of_bash_on_bioinformatics/)  
6. Workflow Managers in Data Science: Nextflow and Snakemake \- GitHub Pages, acessado em junho 24, 2025, [https://marcsingleton.github.io/posts/workflow-managers-in-data-science-nextflow-and-snakemake/](https://marcsingleton.github.io/posts/workflow-managers-in-data-science-nextflow-and-snakemake/)  
7. Workflow managers — OH SFS Handbook v0.0.1 documentation, acessado em junho 24, 2025, [https://oh-sfs-handbook.readthedocs.io/en/latest/Compute/workflows.html](https://oh-sfs-handbook.readthedocs.io/en/latest/Compute/workflows.html)  
8. Nextflow vs Snakemake: A Comprehensive Comparison of Workflow ..., acessado em junho 24, 2025, [https://tasrieit.com/nextflow-vs-snakemake-comprehensive-comparison-of-workflow-management](https://tasrieit.com/nextflow-vs-snakemake-comprehensive-comparison-of-workflow-management)  
9. Workflow management systems in Bioinformatics \- biomadeira, acessado em junho 24, 2025, [https://biomadeira.github.io/2022-10-25-workflow-management](https://biomadeira.github.io/2022-10-25-workflow-management)  
10. Overview — Nextflow documentation, acessado em junho 24, 2025, [https://www.nextflow.io/docs/latest/basic.html](https://www.nextflow.io/docs/latest/basic.html)  
11. Executors — Nextflow documentation, acessado em junho 24, 2025, [https://www.nextflow.io/docs/latest/executor.html](https://www.nextflow.io/docs/latest/executor.html)  
12. Google Cloud — Nextflow documentation, acessado em junho 24, 2025, [https://www.nextflow.io/docs/latest/google.html](https://www.nextflow.io/docs/latest/google.html)  
13. Azure — Nextflow documentation, acessado em junho 24, 2025, [https://www.nextflow.io/docs/latest/azure.html](https://www.nextflow.io/docs/latest/azure.html)  
14. oh-sfs-handbook.readthedocs.io, acessado em junho 24, 2025, [https://oh-sfs-handbook.readthedocs.io/en/latest/Compute/workflows.html\#:\~:text=Snakemake%20is%20another%20workflow%20manager,the%20steps%20in%20a%20pipeline.](https://oh-sfs-handbook.readthedocs.io/en/latest/Compute/workflows.html#:~:text=Snakemake%20is%20another%20workflow%20manager,the%20steps%20in%20a%20pipeline.)  
15. Snakefiles and Rules | Snakemake 8.5.3 documentation \- Read the Docs, acessado em junho 24, 2025, [https://snakemake.readthedocs.io/en/v8.5.3/snakefiles/rules.html](https://snakemake.readthedocs.io/en/v8.5.3/snakefiles/rules.html)  
16. snakemake-executor-plugin-slurm/docs/further.md at main \- GitHub, acessado em junho 24, 2025, [https://github.com/snakemake/snakemake-executor-plugin-slurm/blob/main/docs/further.md](https://github.com/snakemake/snakemake-executor-plugin-slurm/blob/main/docs/further.md)  
17. Cluster Execution — Snakemake 7.19.1 documentation \- Read the Docs, acessado em junho 24, 2025, [https://snakemake.readthedocs.io/en/v7.19.1/executing/cluster.html](https://snakemake.readthedocs.io/en/v7.19.1/executing/cluster.html)  
18. Cluster Execution — Snakemake 7.6.2 documentation, acessado em junho 24, 2025, [https://snakemake.readthedocs.io/en/v7.6.2/executing/cluster.html](https://snakemake.readthedocs.io/en/v7.6.2/executing/cluster.html)  
19. Cloud execution — Snakemake 7.32.1 documentation \- Read the Docs, acessado em junho 24, 2025, [https://snakemake.readthedocs.io/en/v7.32.1/executing/cloud.html](https://snakemake.readthedocs.io/en/v7.32.1/executing/cloud.html)  
20. Configuration files \- Nextflow workshop, acessado em junho 24, 2025, [https://vibbits-nextflow-workshop.readthedocs.io/en/latest/nextflow/configs.html](https://vibbits-nextflow-workshop.readthedocs.io/en/latest/nextflow/configs.html)  
21. Containers — Nextflow documentation, acessado em junho 24, 2025, [https://www.nextflow.io/docs/latest/container.html](https://www.nextflow.io/docs/latest/container.html)  
22. Singularity containers — Nextflow 0.30.2 documentation, acessado em junho 24, 2025, [https://nextflow1.readthedocs.io/en/latest/singularity.html](https://nextflow1.readthedocs.io/en/latest/singularity.html)  
23. Distribution and Reproducibility \- Snakemake \- Read the Docs, acessado em junho 24, 2025, [https://snakemake.readthedocs.io/en/v5.7.3/snakefiles/deployment.html](https://snakemake.readthedocs.io/en/v5.7.3/snakefiles/deployment.html)  
24. Distribution and Reproducibility | Snakemake 9.6.1 documentation, acessado em junho 24, 2025, [https://snakemake.readthedocs.io/en/stable/snakefiles/deployment.html](https://snakemake.readthedocs.io/en/stable/snakefiles/deployment.html)  
25. About Galaxy Project, acessado em junho 24, 2025, [https://galaxyproject.org/galaxy-project/](https://galaxyproject.org/galaxy-project/)  
26. The Galaxy platform for accessible, reproducible and collaborative ..., acessado em junho 24, 2025, [https://pmc.ncbi.nlm.nih.gov/articles/PMC6030816/](https://pmc.ncbi.nlm.nih.gov/articles/PMC6030816/)  
27. Galaxy: A Free NGS Workflow Management System \- Bitesize Bio, acessado em junho 24, 2025, [https://bitesizebio.com/13584/galaxy-a-free-ngs-workflow-management-system/](https://bitesizebio.com/13584/galaxy-a-free-ngs-workflow-management-system/)  
28. Galaxy US \- Galaxy Community Hub, acessado em junho 24, 2025, [https://galaxyproject.org/us/](https://galaxyproject.org/us/)  
29. (PDF) Evaluation of Galaxy as a User-friendly Bioinformatics Tool for Enhancing Clinical Diagnostics in Genetics Laboratories \- ResearchGate, acessado em junho 24, 2025, [https://www.researchgate.net/publication/384365430\_Evaluation\_of\_Galaxy\_as\_a\_User-friendly\_Bioinformatics\_Tool\_for\_Enhancing\_Clinical\_Diagnostics\_in\_Genetics\_Laboratories](https://www.researchgate.net/publication/384365430_Evaluation_of_Galaxy_as_a_User-friendly_Bioinformatics_Tool_for_Enhancing_Clinical_Diagnostics_in_Genetics_Laboratories)  
30. Galaxy (computational biology) \- Wikipedia, acessado em junho 24, 2025, [https://en.wikipedia.org/wiki/Galaxy\_(computational\_biology)](https://en.wikipedia.org/wiki/Galaxy_\(computational_biology\))  
31. Galaxy Genome Browser : r/bioinformatics \- Reddit, acessado em junho 24, 2025, [https://www.reddit.com/r/bioinformatics/comments/ui1vih/galaxy\_genome\_browser/](https://www.reddit.com/r/bioinformatics/comments/ui1vih/galaxy_genome_browser/)  
32. Galaxy Tutorial for Bioinformatics Variant Calling with FreeBayes \- YouTube, acessado em junho 24, 2025, [https://www.youtube.com/watch?v=ohs0jucBBP0](https://www.youtube.com/watch?v=ohs0jucBBP0)  
33. Bioinformatics Software: Comparing Popular Bioinformatics Pipelines: Pros and Cons, acessado em junho 24, 2025, [https://fastercapital.com/content/Bioinformatics-Software--Comparing-Popular-Bioinformatics-Pipelines--Pros-and-Cons.html](https://fastercapital.com/content/Bioinformatics-Software--Comparing-Popular-Bioinformatics-Pipelines--Pros-and-Cons.html)  
34. Get Galaxy \- Galaxy Community Hub, acessado em junho 24, 2025, [https://galaxyproject.org/admin/get-galaxy/](https://galaxyproject.org/admin/get-galaxy/)  
35. Automating Galaxy workflows using the command ... \- Galaxy Training\!, acessado em junho 24, 2025, [https://training.galaxyproject.org/training-material/topics/galaxy-interface/tutorials/workflow-automation/tutorial.html](https://training.galaxyproject.org/training-material/topics/galaxy-interface/tutorials/workflow-automation/tutorial.html)  
36. Wrangling Genomics: Variant Calling Workflow, acessado em junho 24, 2025, [https://www.hadriengourle.com/wrangling-genomics/01-variant\_calling\_workflow/](https://www.hadriengourle.com/wrangling-genomics/01-variant_calling_workflow/)  
37. BWA and samtools and variant calling — angus 6.0 documentation \- Read the Docs, acessado em junho 24, 2025, [https://angus.readthedocs.io/en/2017/variant-calling.html](https://angus.readthedocs.io/en/2017/variant-calling.html)  
38. Variant calling using command-line tools \- Bioinformatics Documentation, acessado em junho 24, 2025, [https://www.melbournebioinformatics.org.au/tutorials/tutorials/variant\_calling\_gatk1/variant\_calling\_gatk1/](https://www.melbournebioinformatics.org.au/tutorials/tutorials/variant_calling_gatk1/variant_calling_gatk1/)  
39. Variant calling \- bcftools mpileup \- Samtools, acessado em junho 24, 2025, [https://samtools.github.io/bcftools/howtos/variant-calling.html](https://samtools.github.io/bcftools/howtos/variant-calling.html)  
40. Microbial Variant Calling \- Galaxy Training Network, acessado em junho 24, 2025, [https://training.galaxyproject.org/training-material/topics/variant-analysis/tutorials/microbial-variants/tutorial.html](https://training.galaxyproject.org/training-material/topics/variant-analysis/tutorials/microbial-variants/tutorial.html)  
41. Variant calling \- bacteria \- Galaxy Australia Training \- GitHub Pages, acessado em junho 24, 2025, [https://galaxy-au-training.github.io/tutorials/modules/snippy/](https://galaxy-au-training.github.io/tutorials/modules/snippy/)  
42. fastercapital.com, acessado em junho 24, 2025, [https://fastercapital.com/content/Bioinformatics-Software--Comparing-Popular-Bioinformatics-Pipelines--Pros-and-Cons.html\#:\~:text=%2D%20It%20is%20scalable%20and%20portable,some%20specialized%20tools%20or%20pipelines.](https://fastercapital.com/content/Bioinformatics-Software--Comparing-Popular-Bioinformatics-Pipelines--Pros-and-Cons.html#:~:text=%2D%20It%20is%20scalable%20and%20portable,some%20specialized%20tools%20or%20pipelines.)  
43. biostar-central/docs/recipes/faq.md at master \- GitHub, acessado em junho 24, 2025, [https://github.com/ialbert/biostar-central/blob/master/docs/recipes/faq.md](https://github.com/ialbert/biostar-central/blob/master/docs/recipes/faq.md)  
44. GUI vs. CLI: What Are the Differences? \- Shardeum, acessado em junho 24, 2025, [https://shardeum.org/blog/gui-vs-cli/](https://shardeum.org/blog/gui-vs-cli/)  
45. Getting started with command line bioinformatics \- YouTube, acessado em junho 24, 2025, [https://www.youtube.com/watch?v=p7pA4OLB2X4](https://www.youtube.com/watch?v=p7pA4OLB2X4)###