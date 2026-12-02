# Laboratório Azure — Criação de Máquina Virtual

Projeto desenvolvido como parte do bootcamp da DIO para os estudos da certificação AZ-900 (Microsoft Azure Fundamentals).

## Objetivo

Documentar, passo a passo, a criação e a configuração de uma máquina virtual no Microsoft Azure, registrando os conceitos aprendidos e evidências de cada etapa.

## Ambiente utilizado

- **Plataforma:** Microsoft Azure
- **Sistema operacional da VM:** WinServer 2022
- **Região:** East US
- **Nome da máquina virtual:** EP01VM
- **Outros recursos:** Nenhum

## Registro das 20 etapas

> Como usar: em cada etapa, substitua os textos entre colchetes pelas informações do que você realmente fez. Salve a captura de tela correspondente na pasta `images`, usando exatamente o nome indicado (por exemplo, `etapa-01.png`). A imagem aparecerá automaticamente nesta seção do GitHub.

## Etapa 01 — primeiros passos

**Objetivo:** realizar as primeiras ações para o inicio da criação da máquina virtual
**Procedimento realizado:**
1. selecionar o grupo de recursos caso não haja um pode ser criado na hora, nomear a maquina virtual e escolher a região que ela será alocada em servidor.
2. E  importante reforçar que se pode criar a mesma maquina em servidores em locais diferentes para redundância e também melhoria de conectividade porem isso resultará em aumento no custo do consumo, além disso ao depender da região o valor pode mudar para mais ou menos mesmo a máquina sendo exatamente a mesma.  

**Resultado:** com esses dados preenchidos podemos seguir para o próximo passo

![Captura de tela da etapa 01](images/etapa-01.png)


## Etapa 02 — Selecionar a imagem

**Objetivo:** Determinar qual o S.O que a maquina vai usar

**Procedimento realizado:**
1. Na aba Image você deve selecionar qual o modelo e tipo de imagem que pretende usar na sua VM.
2. E importante saber que se escolheu uma versão um pouco mais desatualizada de um S.O não tem problema e possível realizar uma atualização como em qualquer máquina.

**Resultado:** após a marcação do sistema operacional seguiremos para o tamanho da imagem.

![Captura de tela da etapa 02](images/etapa-02.png)


## Etapa 03 — Seleção do tamanho da imagem

**Objetivo:** Determinar alguns dos recursos básicos da máquina virtual

**Procedimento realizado:**
1. Nesse ponto você escolhe o tamanho da sua máquina virtual Processador, memoria ram.
2. E importante saber para o que sua máquina virtual será usada e quais recursos de tamanho melhor atendem a esses pré-requisitos em caso de não saber a plataforma do Azure consegue lhe orientar com o uso da IA Copilot.
**Resultado:** Com isto finalizado, você pode colocar um usuário para acesso na máquina.
![Captura de tela da etapa 03](images/etapa-03.png)


## Etapa 04 — Selecione o disco de armazenamento.

**Objetivo:** determinar o tamanho e qualidade do armazenamento utilizado pela máquina virtual

**Procedimento realizado:**
1. o tamanho padrão ofertado de imagem e de 127GiB porem pode ser alocado até 2Tb de armazenamento
2. é recomendado que o tipo de disco permaneça em SSD Premium porem existe outras opções mais baratas.

**Resultado:** siga para rede

![Captura de tela da etapa 04](images/etapa-04.png)


## Etapa 05 — Conexão e rede
**Objetivo:** Definir tipos e configurações de rede que irão ser integradas a máquina virtual
**Procedimento realizado:**
1. em caso de já haver criado uma Virtual network basta selecionar caso contrario uma será criada na hora basta selecionar a edição.
2. a Subnet será criada junto a Virtual Net, porem e possível realizar edições e customizar essa sub-rede como preferir.

**Resultado:** seguir para gerenciamento

![Captura de tela da etapa 05](images/etapa-05.png)


## Etapa 06 — Gerenciamento

**Objetivo:** aqui e possível realizar o gerenciamento de acessos  
**Procedimento realizado:**
1. aqui não iremos realizar alterações baseado que é apenas um teste
2. Vale a pena ressaltar que aqui e possível definir algumas mecânicas de segurança como MFA exemplo o Microsoft entra ID

**Resultado:** verificar a baixo

![Captura de tela da etapa 06](images/etapa-06.png)


## Etapa 07 — Ainda em gerenciamento.

**Objetivo:** Aqui e possível realizar o uso de alguns benefícios interessantes.

**Procedimento realizado:**
1. Mesmo não tendo sido feito nesse exemplo aqui e possível realizar a configuração de desligamento automático e Site Recovery para casos de desastre.
2. e importante deixar a parte de patch dinâmico ativo.

**Resultado:** Siga para monitoramento 

![Captura de tela da etapa 07](images/etapa-07.png)


## Etapa 08 — Sistema de monitoramento

**Objetivo:** como o próprio nome indica e aqui onde faremos verificações de integridade de alguns recursos do sistema da VM

**Procedimento realizado:**
1. deixamos apenas a opção de de conta de armazenamento gerenciada habilitada
2. aqui pode também ser ativado as opções de diagnostico de convidado do SO e monitoramento de integridade do aplicativo

**Resultado:** Siga para Avançado
![Captura de tela da etapa 08](images/etapa-08.png)


## Etapa 09 — Avançados

**Objetivo:** Aqui podemos determinar pre configurações de personalização da nossa VM

**Procedimento realizado:**
1. Neste exemplo não realizamos nenhuma alteração
2. Porem vale pontuar que aqui se é possível realizar comandos de personalização um exemplo claro é a implementação de pacotes de recursos linux sem a necessidade de configurar posteriormente dentro do próprio SO

**Resultado:** Siga para marcas ou Tags
![Captura de tela da etapa 09](images/etapa-09.png)


## Etapa 10 — Marcas

**Objetivo:** classificar com Subcategorias ou semelhanças que facilitem a identificação de funcionalidades semelhantes entre os produtos visando filtrar produtos de um nicho mais próximo das características um do outro.

**Procedimento realizado:**
1. neste caso como é um teste apenas não realizamos alterações
2. pode ser sinalizado e alterado a qualquer momento.

**Resultado:** Siga para Revisar e Criar.

![Captura de tela da etapa 10](images/etapa-10.png)


## Etapa 11 — Revisão e criaçãp

**Objetivo:** nesta etapa a plataforma identifica se os parâmetros estão em conformidade para a criação da VM, após a verificação nos é pedido que aguardemos a implantação do produto em nossa galeria de dispositivos 

**Procedimento realizado:**
1. deve apenas aguardar até que a implementação seja concluída sem fechar a aba
2. nessa etapa o sistema informará que todas as configurações de grupo de segurança e de rede estarão em pleno funcionamento.
**Resultado:** [Informe o que aconteceu e como confirmou que deu certo.]

![Captura de tela da etapa 11](images/etapa-11.png)


## Etapa 12 — Visão geral da maquina virtual

**Objetivo:** aqui podemos observar detalhes da nossa maquina virtual assim como os principais, status da maquina, ip publico, local de alocação, ID de assinatura, sistema, tamanho, dentre outros

**Procedimento realizado:**
1. nessa etapa deve-se observar se esta tudo de acordo com o que é necessário para o serviço que esta maquina irá realizar
2. e importante observar que no canto superior esquerdo tem uma opção de conectar sem realizar esse ato antes não será possível realizar conexão com a maquina virtual mesmo que ela esteja em funcionamento pleno.

**Resultado:** Valide as propriedades do equipamento
![Captura de tela da etapa 12](images/etapa-12.png)


## Etapa 13 — Propriedades do equipamento

**Objetivo:** ainda nesta etapa e possível realizar alterações em propriedades, monitoramento, funcionalidades e consultar recomendações assim como acesso a tutoriais.

**Procedimento realizado:**
1. Valide e reforce se esta tudo ok
2. Relembrando que a área de tutoriais e bastante clara e intuitiva para auxiliar no uso da ferramenta
**Resultado:** Siga para disponibilidade
![Captura de tela da etapa 13](images/etapa-13.png)


## Etapa 14 — Disponibilidade

**Objetivo:** Averiguar se em caso de múltipla disponibilidade todas estão em conformidade e pleno funcionamento

**Procedimento realizado:**
1. neste caso não realizamos uma seleção de múltipla disponibilidade
2. e útil para averiguar em casos de catástrofes ou calamidades que indisponibilizam o uso do equipamento dando a oportunidade de aumentar o dimensionamento de disponibilidade nas maquinas clone em outros servidores. 

**Resultado:** Siga para a área de segurança

![Captura de tela da etapa 14](images/etapa-14.png)


## Etapa 15 — Segurança da VM

**Objetivo:** aqui podemos observar os serviços de segurança disponíveis e habilitados da VM junto com algumas extensões pre-programadas

**Procedimento realizado:**
1. ao validar se esta tudo em conforme siga para o próximo passo
2. em caso de incerteza consulte a área de recomendações para melhorias de segurança

**Resultado:** siga para próxima etapa

![Captura de tela da etapa 15](images/etapa-15.png)


## Etapa 16 — Conexão com a maquina

**Objetivo:** conforme foi explicado anteriormente, deve-se conectar a maquina antes do acesso real para que assim seja disponibilizado os serviços da mesma.

**Procedimento realizado:**
1. em canto superior esquerdo clique em conectar
2. em caso de múltiplos meios de conexão previamente configurados se é possível realizar conexões por meio dessa área. 

**Resultado:** após a conexão siga para o meio de acesso

![Captura de tela da etapa 16](images/etapa-16.png)


## Etapa 17 — Acesso via RDP

**Objetivo:** Realizar a verificação do acesso e concluir o mesmo

**Procedimento realizado:**
1. após realizar a verificação de acesso clicando na opção em tela você poderá baixar o arquivo RDP ou ter acesso via o ip publico disponibilizado após a criação da VM.
2. aqui se e possível averiguar a porta de conexão para conhecimentos e futuros ajustes
**Resultado:** Baixe o arquivo RDP
![Captura de tela da etapa 17](images/etapa-17.png)


## Etapa 18 — Arquivo RDP

**Objetivo:** Meio selecionado para acesso da maquina virtual

**Procedimento realizado:**
1. Após baixar execute o arquivo selecionando as funções que você deseja permitir que a maquina virtual tenha acesso ou compartilhamento exemplo área de transferência ou impressoras.
2. E importante verificar essas permissões para um pleno funcionamento de atividades as quais elas competem 

**Resultado:** o Sistema deve pedir uma senha

![Captura de tela da etapa 18](images/etapa-18.png)


## Etapa 19 — Acesso de usuário 

**Objetivo:** aqui devemos logar com o usuário que criamos no inicio da nossa VM

**Procedimento realizado:**
1. O usuário já deve reconhecer e aparecer automaticamente apenas digite a senha determinada anteriormente
2. em casos de MFA anteriormente configurada nesta etapa será solicitado a validação.

**Resultado:** o Sistema deve carregar a maquina virtual.

![Captura de tela da etapa 19](images/etapa-19.png)


## Etapa 20 — Uso da maquina.

**Objetivo:** aqui já podemos utilizar a nossa maquina virtual para as finalidades a qual ela foi criada.

**Procedimento realizado:**
1. acessamos as áreas principais de informações e serviços no nosso servidor Windows server 2022.
2. ao depender das configurações selecionadas deve se observar se os serviços estão em pleno funcionamento.

**Resultado:** se tudo estiver conforme o padrão divirta-se

![Captura de tela da etapa 20](images/etapa-20.png)

## Conclusão

a criação de maquinas virtuais se mostra um serviço pratico porem que exige atenção para que serviços e desempenho sejam atendidos de forma padrão e exemplar sem muitas dificuldades para que o usuário final possa executar suas tarefas observando que o exagero de recursos pode causar também um custo desnecessário para a empresa, recomendo que para evitar isso deve-se conhecer os tipos de tamanho de maquinas virtuais ou consultar as recomendações da Microsoft via Copilot 

