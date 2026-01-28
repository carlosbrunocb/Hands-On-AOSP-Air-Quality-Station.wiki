> [Introdução](#Introdução)

> [Instalação no Smartphone](#Instalação-no-Smartphone)

> [Instalação no Desktop](#Instalação-no-Desktop)


# Introdução
O LineageOS é uma distribuição de sistema operacional livre e de código aberto para dispositivos móveis, construída diretamente sobre a base do Android Open Source Project (AOSP). Surgido em 2016 como sucessor espiritual do projeto CyanogenMod, o LineageOS consolidou-se como a maior e mais popular ROM customizada do cenário Android, servindo como referência para desenvolvimento independente de firmware.

Enquanto o AOSP fornece o código-fonte "puro" e genérico mantido pelo Google — contendo o kernel Linux, bibliotecas, runtime e o framework de aplicações —, o LineageOS atua como uma camada de refinamento e extensão. Ele integra ao AOSP suporte extendido de hardware (device trees para centenas de modelos), aplicativos nativos otimizados e recursos de personalização que não existem no código base do Google, tudo isso sem a imposição dos serviços proprietários (Google Mobile Services), oferecendo um ambiente focado em privacidade e performance.

Para desenvolvedores e engenheiros de sistemas embarcados, o LineageOS é frequentemente preferido em relação ao AOSP "cru" (raw AOSP) devido à sua infraestrutura de build robusta e à manutenção de drivers para dispositivos legados. O projeto preenche a lacuna deixada pelos fabricantes originais, estendendo a vida útil de equipamentos através de atualizações de segurança e versões de sistema operacional que o hardware original não receberia oficialmente.

Principais características técnicas:

- `BASE AOSP` Segue rigorosamente o ciclo de lançamentos do Google, mantendo compatibilidade com as APIs e definições de segurança mais recentes.

- `Vendor Agnostic` Reduz a dependência de bloatwares e customizações pesadas de fabricantes (OEMs), entregando uma experiência próxima ao "Android Puro".

- `Trust Interface` Implementa ferramentas centralizadas de gerenciamento de permissões e privacidade que oferecem controle granular sobre o acesso dos aplicativos aos recursos de hardware. 

# Instalação no Desktop

Agora vamos baixar o código fonte do Lineage OS 21.0 para o nosso Moto G100 e para isso precisamos seguir praticamente o mesmo caminho para obter o código-fonte do AOSP original com apenas algumas alterações.

Para realizar o download do repositório no desktop, é importante que o usuário cumpra seguintes requisitos de hardware apresentados anteriormente.

Antes de iniciar os procedimentos, devemos ter as ferramentas git e python3 instaladas corretamente, para isso, execute os seguintes comandos :

```sh 
sudo apt update
sudo apt install git
sudo apt install wget python3 python-is-python3
```
Devemos também configurar o seu usuário e seu email:

```sh
git config --global user.name [Seu Nome]
git config --global user.email [Seu E-Mail]
```
após este procedimento, precisamos instalar a seguinte extensão do git:

```sh
sudo apt install git-lfs
git lfs install
```
Está extensão nos permite baixar arquivos grande como vídeos, base de dados e imagens de alta resolução de maneira eficiente. 

Para saber se a extensão foi corretamente baixada e instalada, execute:

```sh
git lfs version
```

Agora vamos realizar a configuração dos diretórios para o downdload do repositório do Lineage!


Na pasta diretório padrão de usuário, home/user, utilize os seguintes comando:
```sh 
cd ~                                                          # Volta para o diretório padrão
mkdir bin; cd bin                                             # Cria e entra no diretório de binários (executáveis)
wget https://storage.googleapis.com/git-repo-downloads/repo   # Faz download do repo
chmod 755 repo                                                # Configura a permissão para execução do repo
export PATH=$PATH:~/bin/                                      # Adiciona o diretório ~/bin/ no PATH
echo "export PATH=$PATH:~/bin/" >> ~/.bashrc                  # Executado quando um terminal novo é aberto 
```

Para iniciar o repositório, digite:
```sh
cd ~/android/lineage

repo init --depth=1 -u https://github.com/LineageOS/android.git -b lineage-21.0 --git-lfs
```

Este comando irá baixar todos os arquivos do diretório repo, a tag --depth=1 indica que vamos usar apenas a último commit de cada repositório Git. Para este caso, iremos utilizar a versão 21.0 do Lineage. Para realizar o download do repositório, escreva:
```sh
repo sync -c -j$(nproc) 
```

Nesta etapa, será baixado o AOSP inteiro, o que leva um bom tempo. Siga os próximos passos apenas depois de terminar o download.


Após realizar o download, podemos verificar que a sua estrutura é parecido com um a de um AOSP genérico, disponibilizado pela Google. Porém, algumas ferramentas utilizadas pelos usuários e definidas pelo source build/envsetup.sh são bem diferentes.

Considerando que já temos os códigos fonte do Lineage e já estamos no diretório raiz dele, vamos precisar de mais um recurso para compilar a nossa própria versão do LineageOS, para isso precisamos extrair os arquivos proprietários do celular que instalamos o sistema anteriormente:
```sh
source build/envsetup.sh

breakfast nio
```
O comando source é utilizado para que possamos utilizar alguns comandos específicos do Android como, mka bacon, brunch, breakfast, etc. Caso queira verificar a lista de comandos disponíveis no envsetup.sh basta realizar a sua leitura digitando cat vendor/lineage/build/envsetup.sh.

Já o comando breakfast, é utilizado para selecionar o dispositivo nio(G100). 

Você vai perceber que o terminal irá informar uma mensagem de erro, mas isso já é esperado. Contudo, podemos ver com os comandos 'ls device' e 'ls kernel' que agora temos, respectivamente, os arquivos que definem o hardware do nosso celular e o kernel modificado.

O breakfast por se só não consegue baixar os drivers do smartphone( neste caso g100), ele apenas cria os diretórios onde ficam armazenas
essas informações. Os drivers em questão são proprietários, ou seja, não são hospedados pela Lineage. 
Para resolver-mos essa pedência, vamos utilizar os repositórios do "TheMuppets", que contém todos os arquivos proprietários de centenas de celulares, junto com do sistema de Local Manifest do comando repo.


O arquivo deverá ser criado em:

```sh
~/android/lineage/.repo/local_manifests/nio_vendor.xml
```

Estrutura do Arquivo (Exemplo para Moto G100)

Este manifesto instrui o sincronizador a buscar os drivers específicos do modelo (nio) e os drivers comuns da plataforma Snapdragon 870 (sm8250-common).

```sh
<?xml version="1.0" encoding="UTF-8"?>
<manifest>
  <remote name="muppets" fetch="https://github.com/TheMuppets" />

  <project name="proprietary_vendor_motorola_nio" path="vendor/motorola/nio" remote="muppets" revision="lineage-21" />
  <project name="proprietary_vendor_motorola_sm8250-common" path="vendor/motorola/sm8250-common" remote="muppets" revision="lineage-21" />
</manifest>
```

após a criação do arquivo, precisamos sincronizar o repositório novamente, para isso execute o seguinte comando:

```sh
repo sync -c -j$(nproc)   
```

Depois deste passo, podemos executar o comando breakafast, desta nenhuma mensagem de erro será exibida:
```sh
breakfast nio
```

Com isso o nosso ambiente está configurado e podemos fazer alterações no código.

Aqui não é necessário baixar o repositório do kernel específico do nosso dispositivo pois o próprio ambiente do LineageOS faz isso quando executamos o comando 'breakfast nio'. Podemos acessar esse repositório em:
```sh
cd ~/android/lineage

cd kernel/motorola/sm8250
```
Podemos perceber que o nome da pasta não contém o codinome do aparelho ('nio') e sim o codenome do seu chipset 'sm8250' (Snapdragon 865), o diretório se encontra nesse [link do GitHub](https://github.com/moto-sm8250/android_kernel_motorola_sm8250/tree/lineage-21-MMI-T1RAS33.55-15-10-6). Para compilar o kernel basta voltar a raiz do LineageOS e executar o comando 'brunch':
```sh
croot
brunch nio
```

O comando brunch será usado para compilar-mos o kernel do disposivo nio.
Pronto! Agora temos o LineageOS com o kernel mais recente para o nosso dispositivo. Podemos, agora, fazer personalizações! Nas próximas seções, iremos instalar o LineageOS no nosso smartphone motorola.

Caso tenha alguma dúvida sobre o porque utilizar os comandos, cujas tags parecem não fazer muito sentido, sinta-se livre para verificar a sessão [[Home]] para explicação mais detalhada dos comandos.

# Instalação no Smartphone

Caso não tenha baixado o AOSP seja genérico ou não, é possível que as ferramentas do Android e do fastboot não estejam instaladas, para resolver isso, basta digitar no terminal o seguinte comando:
```sh
sudo apt update
sudo apt install android-tools-adb android-tools-fastboot   
```

Para verificar se está tudo correto, digite o seguinte comando:
```sh
adb version   
```
A saída deste comando deve retornar a versão atual do ADB, local de instalação e a versão do kernel.

Antes de fazer qualquer alteração no código-fonte, precisamos aprender a usar as ferramentas do Android para gravar uma imagem no celular. Esse é um passo importante pois você vai repetir o processo de gravação a cada vez que você compilar o Android.
Vamos começar gravando a imagem oficial do LineageOS para o Moto G100. Considerando que o celular está com a imagem padrão de fábrica, precisamos alterar algumas partições para usar o LineageOS corretamente. O primeiro passo é instalar as partições de boot e gravar a imagem de RECOVERY. Nesse ambiente, vamos ter algumas opções extras, como formatar o celular e principalmente de gravar uma imagem completa.

Primeiramente precisamos criar os diretórios onde estaram as imagens para que possamos carregá-las para dentro do dispositivo, para isso vamos criar o seguinte repositório para armazenar os arquivos:

```sh
mkdir -p ~/android/flash/full

cd ~/android/flash/full
```

Em seguida entre precisamos dos arquivos contidos no seguinte caminho. 

```sh
~/android/lineage/out/target/product/nio
```

Nesta página,após ter executado o comando brunch nio ou ter executado os comandos mka, tem-se os arquivos compilados na sessão de "instalação no desktop" do LineageOS 21. Copie os seguintes arquivos para o caminho acima:  

- `dtbo.img`
- `vendor_boot.img`
- `lineage-23.0-20260112-nightly-nio-signed.zip`
- `boot.img`

Para isso execute:

```sh
cd ~/android/flash/full
cp -i \
~/android/lineage/out/target/product/nio/boot.img \
~/android/lineage/out/target/product/nio/vendor_boot.img \
~/android/lineage/out/target/product/nio/dtbo.img \
~/android/lineage/out/target/product/nio/lineage-21.0-20260128-UNOFFICIAL-nio.zip \
.
```
A tag -i serve para verificar a existência desses arquivos, caso já estejam na pasta, pergunta se deve ser feito a substituição ou não deles.

CUIDADO! Aparelhos saídos da fábricas possuem normalmente apenas um dos slot carregados com os arquivos de boot, ou seja, se imagem que for carregada estiver com algum problema que não permita acessar o RECOVERY MODE, o celular está condenado! o que chamamos de "hardbricked device" algo como, dispositivo muito quebrado, pois várias de suas funções foram perdidas ou sobrescritas impossibilitando o seu funcionamento.

Para evitar este problema basta que o segundo slot esteja preenchindo com alguma partição já compilada, para isso utilize basta clicar [aqui](https://mirrorbits.lineageos.org/tools/copy-partitions-20220613-signed.zip) para baixar arquivo que copia a sua ROM atual para este segundo slot. Em caso de problemas com o primeiro slot que foi alterado, o próprio sistema verifica e inicia o conteúdo do segundo slot.
Salve o arquivo no mesmo diretório que estão os arquivos de boot.


Após realizar a copía dos arquivos, conecte o smartphone via USB, apartir deste ponto, dependendo da sua distribuição Linux, é preciso configurar as portas usb para que o sistema identifique corretamente o smartphone. Para isso siga o passo a passo na sessão de [[Notas Técnicas, Conceitos e Comandos]]

Com todas as configurações e permissões habilitadas, deve-mos realizar o carregamento da imagem para dispositivo, certifique-se que o dispositivo tenha esteja com as seguintes configurações desbloqueadas, bastando para entrar no menu de configurações e seguir o seguinte caminho:

```sh 
→ System 
→ Developer Options 
→ clique em USB debbuging, Rooted debugging e Wireless debugging.

```

Agora com essas opções habilitas, conecte o smartphone na USB, e digite no terminal o seguinte comando:

```sh 

cd ~/android/flash/full

fastboot devices
```
O comando acima deverá retornar algo como:

```sh 

0075632217	fastboot
```

Agora sim temos certeza que as configurações realizadas estão corretas, agora vamos realizar o carregamento da imagem para o dispostivo, para isso, digite o seguinte comando:

```sh
adb reboot bootloader
```

O dispositivo irá ser reiniciado e será carregado a tela de boot, após isso, você irá ver que a interface parece de um terminal do Linux, agora podemos digitar os seguintes comandos:

```sh

fastboot flash dtbo dtbo.img
fastboot flash vendor_boot vendor_boot.img
fastboot flash boot boot.img
```

Os comandos acima servem para carregar,respecitivamente, as novas instruções de hardware para o kernel gerenciar os sensores, câmeras dentre outros componentes em nível lógico( 0 e 1), a nova instrução para auxiliar o bootloader a carregar as funções básicas para a incialização do Recovery mode e por um novo kernel completo. 

Com isso feito, agora vamos precisar realizar no RECOVERY MODE, para entrar nele faça o seguinte:

```sh

 segure os botões DIMINUIR_VOLUME e BOTAO_ENERGIA sem parar até aparecer um menu do lineage após o aparelho desligar.
```

Agora realize as seguintes alterações

```sh
Toque na opção Factory reset → Format data/factory reset → Format data. Em seguida, retorne para o Menu Principal.
```






Baixe também o arquivo copy-partitions.zip deste endereço: https://mirrorbits.lineageos.org/tools/copy-partitions-20220613-signed.zip. Não se esqueça de salvar esses arquivos no diretório ~/android/flash/full.

Por padrão o nosso modelo de celular não vem com o modo recovery instalado. Vamos usar a ferramenta fastboot para instalar o modo recovery do LineageOS. Para isso, o primeiro passo é habilitar a Depuração USB do celular. Para isso, siga [esse tutorial](https://www.techtudo.com.br/dicas-e-tutoriais/2018/06/como-ativar-a-depuracao-usb-do-android.ghtml).
Em seguida, precisamos deixar o nosso celular no modo "bootloader". Para isso, basta conectar o dispositivo na porta USB e digitar no terminal:
```sh
adb reboot bootloader
```
O modo "bootloader" é muito bonito. A tela do celular vai ter o estilo minimalista de um terminal Linux. Dentro desse ambiente, insira os seguintes comandos no computador. Esses comandos vão substituir as partições dtbo e vendor_boot originais pelas partições modificadas do LineageOS.
```sh
fastboot flash dtbo dtbo.img
fastboot flash vendor_boot vendor_boot.img
```

Grave a partição boot modificada com o modo recovery e fastboot do LineageOS:
```sh
fastboot flash boot boot.img
```

Agora devemos realizar a instalação da Imagem do LineageOS via RECOVERY MODE

Primeiro, precisamos da imagem do LineageOS 23 mais recente. Caso você ainda não tenha baixado ou queira obter a versão mais atualizada, acesse o link https://lineage-archive.timschumi.net/#nio e baixe o arquivo .zip mais recente do LineageOS 23 para o dispositivo nio (Moto G100).

Agora, acesse o modo RECOVERY do dispositivo, para isso basta segurar os botões DIMINUIR_VOLUME e BOTAO_ENERGIA sem parar até aparecer um menu do lineage após o aparelho desligar.

Dentro do modo RECOVERY, primeiro formate a memória do celular. Para isso:
```sh
Toque na opção Factory reset → Format data/factory reset → Format data. Em seguida, retorne para o Menu Principal.
```

Faça o sideload da Imagem copy-partitions. Nesse aparelho, é possível que o slot inativo contenha dados de firmware muito desatualizado. Isso pode resultar em hard brick em alguns casos. Para evitar isso vamos copiar o conteúdo do slot atual para o slot inativo.
```sh
Escolha a opção Apply Update > Apply from ADB
```

No seu notebook faça o sideload com o comando: 
```sh
adb sideload copy-partitions.zip
```

Faça o sideload da imagem do LineageOS. Ainda no menu Apply update, clique novamente em Apply from ADB. Em seguida, faça o sideload com o comando: 
```sh
adb sideload lineage-23.0-20260112-nightly-nio-signed.zip
```
Volte ao menu principal e clique em Reboot system now, você será redirecionado ao menu do bootloader. Após o celular iniciar ative o menu de Desenvolvedor:
```sh
Abra o aplicativo de configurações → About phone → clique em Build number 5 vezes
```
Ative o modo de depuração e root debugging:
```sh
Abra o aplicativo de configurações 
→ System 
→ Developer Options 
→ clique em USB debbuging, Rooted debugging e Wireless debugging.
```

Pronto agora seu dispositivo já está carregado com a Imagem do LineageOS! Podemos seguir com a instalação no desktop!
