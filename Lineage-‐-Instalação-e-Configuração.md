> [Introdução](#Introdução)

> [Instalação](#Instalação)

# Introdução
O LineageOS é uma distribuição de sistema operacional livre e de código aberto para dispositivos móveis, construída diretamente sobre a base do Android Open Source Project (AOSP). Surgido em 2016 como sucessor espiritual do projeto CyanogenMod, o LineageOS consolidou-se como a maior e mais popular ROM customizada do cenário Android, servindo como referência para desenvolvimento independente de firmware.

Enquanto o AOSP fornece o código-fonte "puro" e genérico mantido pelo Google — contendo o kernel Linux, bibliotecas, runtime e o framework de aplicações —, o LineageOS atua como uma camada de refinamento e extensão. Ele integra ao AOSP suporte extendido de hardware (device trees para centenas de modelos), aplicativos nativos otimizados e recursos de personalização que não existem no código base do Google, tudo isso sem a imposição dos serviços proprietários (Google Mobile Services), oferecendo um ambiente focado em privacidade e performance.

Para desenvolvedores e engenheiros de sistemas embarcados, o LineageOS é frequentemente preferido em relação ao AOSP "cru" (raw AOSP) devido à sua infraestrutura de build robusta e à manutenção de drivers para dispositivos legados. O projeto preenche a lacuna deixada pelos fabricantes originais, estendendo a vida útil de equipamentos através de atualizações de segurança e versões de sistema operacional que o hardware original não receberia oficialmente.

Principais características técnicas:

- `BASE AOSP` Segue rigorosamente o ciclo de lançamentos do Google, mantendo compatibilidade com as APIs e definições de segurança mais recentes.

- `Vendor Agnostic` Reduz a dependência de bloatwares e customizações pesadas de fabricantes (OEMs), entregando uma experiência próxima ao "Android Puro".

- `Trust Interface` Implementa ferramentas centralizadas de gerenciamento de permissões e privacidade que oferecem controle granular sobre o acesso dos aplicativos aos recursos de hardware. 

# Instalação

Para realizar o download do repositório no desktop, é importante que o usuário cumpra os seguintes requisitos de hardware apresentados anteriormente.

Na pasta diretório padrão de usuário, home/user, utilize os seguintes comando:
```sh 
mkdir -p ~/bin

mkdir -p ~/android/lineage
```
Para iniciar o repositório, digite:
```sh
cd ~/android/lineage

repo init --depth=1 -u https://github.com/LineageOS/android.git -b lineage-23.0
```
Este comando irá baixar todos os arquivos do diretório repo, a tag --depth=1 indica que vamos usar apenas a último commit de cada repositório Git. Para este caso, iremos utilizar a versão 23.0 do Lineage. Para realizar o download do repositório, escreva:
```sh
repo sync
```
Nesta etapa, será baixado o AOSP inteiro, o que leva um bom tempo. Siga os próximos passos apenas depois de terminar o download.

Após realizar o download, podemos verificar que a sua estrutura é parecido com um a de AOSP genérico, disponibilizado pela Google. Porém, algumas ferramentas utilizadas pelos usuários e definidas pelo source build/envsetup.sh são bem diferentes.

Para que possamos utilizar o smartphone Motorola G100, devemos utilizar o seguinte comando:
```sh
source build/envsetup.sh

breakfast nio
```
O comando source é utilizado para que possamos utilizar alguns comandos específicos do Androd como, m, lunch, breakfast, etc. Caso queira verificar a lista de comandos disponíveis no envsetup.sh basta realizar a sua leitura digitando cat envsetup.sh.

Já o comando breakfast, é utilizado para compilar o dispositivo nio(G100). 

Você vai perceber que o terminal irá informar uma mensagem de erro, mas isso já é esperado. Contudo, podemos ver com os comandos 'ls device' e 'ls kernel' que agora temos, respectivamente, os arquivos que definem o hardware do nosso celular e o kernel modificado.

Com o smartphone conectado na via USB, vamos inserir os seguintes comandos:
```sh
adb root

cd ~/android/lineage/device/motorola/nio/
./extract-files.sh
```
O primeiro comando é essencial, lembre-se de sempre inserir "adb root" antes do "adb shell" para ter privilégio root no terminal do Android.
O script "extract-files.sh" vai extrair todos os arquivos proprietários definidos no arquivo proprietary-files.txt. É necessário que o nosso dispositivo esteja com o root habilitado pois o script que estamos usando copia arquivos protegidos do sistema que não seria possível acessar sem o root.

Depois deste passo, podemos executar o comando breakafas, desta nenhuma mensagem de erro será exibida:
```sh
breakfast nio
```


