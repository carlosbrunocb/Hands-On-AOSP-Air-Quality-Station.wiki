# **![Ícone do IoT](https://img.icons8.com/material/24/android-os--v1.png) [DevTitans] Equipe 01:  Hands-On Air Quality Station**
> [Introdução](#Introdução)

> [Sobre](#Sobre)

> [Setup e Configuração do Sistema](#Setup)

> [Firmware](#Firmware)

> [HAL](#HAL)

> [App](#App)

> [Desenvolvedores](#desenvolvedores)

# Introdução
Repositório do projeto de desenvolvimento e implementação da estação de monitoramento da qualidade do ar integrado ao sistema Android (AOSP). 
O projeto abrange quatro etapas de desenvolvimento:
- `SENSORIAMENTO DO AR` Prototipação do hardware e implementação do Firmware.
  - Montagem do ESP32 com os sensores de partículas (SDS011); gás (MQ2); monóxido de carbono (MQ7); e, temperatura e umidade (DHT11).
  - Firmware de controle dos sensores e protocolo de comunicação serial (USB/Wi-Fi).
- `Kernel e HAL` Definir arquivos de configuração para suporte e carregamento de driver e permissões SE-Linux; e Implementação da HAL customizada (Multi-HAL) para injetar dados no Framework Android.
- `Integração do Framework` Configuração XML de sensores, Dynamic Sensors e SensorManager.
- `APP Nativo` Implementação de uma aplicação de usuário para o sistema Android customizado.
  - App para visualizar as leituras dos sensores e para emitir notificações caso a qualidade do ar esteja em níveis perigosos a saúde humana.

## <a id="Sobre"></a> <img width="24" height="24" src="https://img.icons8.com/material/24/about--v1.png" alt="about--v1"/> Sobre o Projeto
### O QUE É?
Uma estação de monitoramento da qualidade do ar baseada em hardware ESP32, equipada com sensores de partículas (SDS011 - PM2.5/PM10), gases inflamáveis (MQ2), gás tóxico (MQ7, Monóxido de Carbono - CO), e, temperatura e umidade (DHT11). E, integrada como um recurso nativo do sistema Android (AOSP).

### POR QUE?
Para tornar dados ambientais acessíveis a qualquer aplicativo do sistema através da API padrão `SensorManager`. Isso habilita o desenvolvimento de apps de saúde, automação residencial e alertas nativos sem depender de SDKs proprietários ou apps externos.

### COMO FUNCIONA
- **Coleta**: ESP32 lê sensores continuamente.
- **Transporte**: Envio serial via USB (CDC/ACM) ou Wi-Fi.
- **Integração**: HAL customizada (Multi-HAL) injeta dados no Framework Android.
- **Uso**: App de Sistema exibe gráficos e dados sensoriados em tempo real.

## <a id="Setup"></a> <img width="24" src="https://img.icons8.com/ios-filled/50/sync-settings.png" alt="sync-settings"/> Setup e Configuração do Sistema
Nesta seção, descrevemos os passos necessários para configurar a máquina para o desenvolvimento do projeto em `AOSP` usando **`LineageOS`**, a instalação das ferramentas de compilação e sincronização do código-fonte do projeto.

### 1. Pré-requisitos do Sistema
Para compilar o LineageOS/AOSP e o Firmware, recomendamos:
- **SO**: Ubuntu 20.04 LTS ou 22.04 LTS (x64).
- **Hardware**: Mínimo de 16GB RAM, 32GB a 48GB de Swap e 350GB de espaço em disco (SSD recomendado).
- **Ferramentas**: Git, Python 3, e bibliotecas de compilação.

#### 1.1. Instalação de Pacotes Necessários
O processo de compilação e execução do Android requer uma série de utilitários instalados em sua máquina de trabalho. Para isso, execute o comando abaixo para instalar os pacotes necessários:
```bash
sudo apt install adb bc bison build-essential ccache curl flex g++-multilib gcc-multilib git gnupg gperf imagemagick lib32ncurses-dev lib32readline-dev lib32z1-dev libcurl4t64 liblz4-tool libncurses-dev libssl-dev libxml2 libxml2-utils lzop openjdk-17-jdk pngcrush python-is-python3 python3 python3-mako rsync schedtool squashfs-tools unzip xsltproc zip zlib1g-dev libgl1-mesa-dev libx11-dev x11proto-core-dev fontconfig kpartx screen
```

#### 1.2. Configuração de Memória Swap
A compilação do **LineageOS/AOSP** é um processo altamente intensivo em memória RAM. Mesmo em máquinas com 16 GB ou mais, é comum ocorrerem falhas de build, travamentos do soong, ninja ou do próprio sistema caso não exista **memória swap configurada adequadamente**.

**a. Verificação da Situação Atual da Memória** <br>
Antes de criar a swap, verifique se já existe alguma configurada:
```bash
free -h
```
Saída esperada (exemplo):
```bash
Mem.:   31Gi   6.3Gi   21Gi
Swap:   0B     0B      0B
```

**b. Criar o arquivo de swap (32 GB recomendado)**
```bash
sudo fallocate -l 32G /swapfile
```

> 💡 Sugestão de tamanho
> - 16 GB RAM → swap de 48 GB
> - 32 GB RAM → swap de 32 GB

**c. Ajustar permissões (obrigatório)**
```bash
sudo chmod 600 /swapfile
```

**d. Formatar o arquivo como swap**
```bash
sudo mkswap /swapfile
```

**e. Ativar a swap imediatamente**
```bash
sudo swapon /swapfile
```

**f. Ativação Permanente da Swap (fstab)** <br>
Para garantir que a swap seja ativada automaticamente a cada boot, edite o arquivo **`/etc/fstab`**:
```bash
sudo nano /etc/fstab
```
Adicione apenas uma linha ao final do arquivo:
```bash
/swapfile none swap sw 0 0
```

> ⚠️ Importante
> - Evite múltiplas entradas de swap no fstab
> - Caso exista **`/swap.img`**, mantenha apenas uma opção ativa

**g. Aplicar e Validar a Configuração** <br>
Recarregue todas as entradas de swap:
```bash
sudo swapoff -a
sudo swapon -a
```
Verifique novamente:
```bash
swapon --show
```
Saída esperada:
```bash
NAME      TYPE SIZE USED PRIO
/swapfile file  32G   0B   -2
```
E:
```bash
free -h
```

**h. Ajustes de Kernel Recomendados para Build Android** <br>
Para builds grandes como o AOSP, é recomendável aumentar alguns limites do kernel.
Crie o arquivo:
```bash
sudo nano /etc/sysctl.d/99-lineage-build.conf
```
Adicione o conteúdo:
```bash
vm.swappiness=10
vm.max_map_count=1048576
fs.inotify.max_user_watches=524288
kernel.pid_max=4194304
```
Aplique as configurações:
```bash
sudo sysctl --system
```

### 2. Instalação e configuração do Git
Para instalar o git, execute:
```bash
sudo apt update
sudo apt install git
sudo apt install wget python3 python-is-python3
```

Configure o Git para usar seu nome e e-mail:
```bash
git config --global user.name [Seu Nome]
git config --global user.email [Seu E-Mail]
```

#### 2.1. Instalação do Git LFS (Large File Storage)
O Git LFS é uma extensão de código aberto para o Git que permite gerenciar arquivos grandes (como vídeos, bases de dados, imagens de alta resolução ou binários) de forma eficiente. O LineageOS precisa dessa ferramenta para gerenciar e baixar o conteúdo do Chromium WebView prebuilt que compõem a sua build para criação da imagem.
Para instalar o Instalar o git-lfs execute:
```bash
sudo apt update
sudo apt install git-lfs
git lfs install
```

Para verificar a versão execute:
```bash
git lfs version
```

### 3. Configuração do Repo
O código-fonte do Android é composto por vários repositórios Git diferentes. Para gerenciar esses vários repositórios, usa-se a ferramenta **`Repo`**.
Para instalar o repo, execute:
```bash
mkdir bin; cd bin                                             # Cria e entra no diretório de binários (executáveis)
wget https://storage.googleapis.com/git-repo-downloads/repo   # Faz download do repo
chmod 755 repo                                                # Configura a permissão para execução do repo
export PATH=$PATH:~/bin/                                      # Adiciona o diretório ~/bin/ no PATH
echo "export PATH=$PATH:~/bin/" >> ~/.bashrc                  # Executado quando um terminal novo é aberto
```
> **Notas:** <br>
> O comando `echo "export PATH=$PATH:~/bin/" >> ~/.bashrc` adiciona o diretório `~/bin` à variável de ambiente `PATH` dentro do arquivo de configuração do Bash (.bashrc), permitindo que scripts ou binários nessa pasta sejam executados de qualquer lugar do terminal."

### 4. Inicialização o Repo do LineageOS/AOSP
Crie um diretório para armazenar o código-fonte do AOSP:
```bash
mkdir -p ~/android/lineage
cd ~/android/lineage
```

Inicialize o repositório Repo dentro do diretório:
```bash
repo init -u https://github.com/LineageOS/android.git -b lineage-21.0 --git-lfs
```

> **Notas:** <br>
> O parâmetro **`--git-lfs`** instrui a ferramenta **Repo a habilitar e integrar o Git LFS (Large File Storage)** durante a sincronização dos repositórios. Com isso, arquivos de grande porte (como blobs binários, firmware, imagens e prebuilts) são automaticamente baixados em seu conteúdo real, em vez de permanecerem apenas como ponteiros de texto (.gitattributes) no repositório.
>
> **`Atenção`** Esse parâmetro não instala o **Git LFS**, mas garante que ele seja utilizado corretamente durante o **`repo sync`**, desde que o **`git-lfs`** esteja previamente instalado no sistema.

 - comando alternativo:
```bash
repo init --depth=1 -u https://github.com/LineageOS/android.git -b lineage-21.0 --git-lfs
```

> **Notas:** <br>
> A opção `--depth=1` configura o Git para baixar apenas a versão mais atual do código-fonte, sem baixar todo o histórico dos repositórios.

#### 4.1. Sincronização do código (LineageOS/AOSP)
Processo executado para deixar o diretório local com o mesmo código do servidor remoto ("sincronização"). A sincronização baixa todo o código-fonte do LineageOS/AOSP. Para sincronizar o repositório local, execute:
```bash
repo sync -c -j$(nproc)
```

> **`Falha [Chromium (WebView)]`**: Se na etapa de sincronização o for gerado um ponteiro (arquivo de texto ACSII) na pasta `chromium-webview/prebuilt/arm64/` e não estiver o arquivo **`webview.apk`** completo com tamanho entre **160~240M** tente **executar os passos na secção 4.2 para solucionar o problema manualmente**.
> ```bash
> ls -lha ~/android/lineage/external/chromium-webview/prebuilt/arm64/webview.apk
> -rw-rw-r-- 1 cb-dev cb-dev 237M jan 22 22:28 external/chromium-webview/prebuilt/arm64/webview.apk
> ```

#### 4.2. Tratamento de Binários Grandes (Git LFS) e WebView
Durante a sincronização, o Android utiliza binários pré-compilados do Chromium (WebView). Se o Git LFS não estiver configurado corretamente, o build falhará ocasionando um erro java.util.zip.ZipException: zip END header not found.


**Diagnóstico do Problema** <br>
Se o arquivo abaixo tiver apenas alguns bytes e for do tipo ASCII text, ele é apenas um ponteiro e o binário real não foi baixado:
```bash
file external/chromium-webview/prebuilt/arm64/webview.apk
```
<br>

> **Solução Passo a Passo** <br>
1. **`Forçar o Download dos Binários`**: Entre na pasta do projeto e force o pull dos arquivos grandes:
```Bash
cd ~/android/lineage/external/chromium-webview/prebuilt/arm64
git lfs pull
cd ~/android/lineage
```
2. **`Verificar a Integridade`**: O arquivo deve ter aproximadamente 160~320MB e ser identificado como um pacote Android:
```Bash
ls -lh external/chromium-webview/prebuilt/arm64/webview.apk
# Saída esperada: ~311M
```

### 5. Configuração do Ambiente LineageOS/AOSP para compilação (build)
Antes de compilar ou usar qualquer um dos comandos específicos do AOSP, é necessário configurar o ambiente (terminal) usando o script envsetup.sh abaixo:
```bash
cd ~/android/lineage
source build/envsetup.sh
```
> **Notas:** <br>
> O `source` executa comandos de um script mudando o ambiente do terminal atual (ao invés de criar um novo ambiente para o script). Já o `envsetup.sh` é o script que configura no ambiente uma série de funções/comandos que facilitam o uso do AOSP. Este script precisa ser executado sempre que você abre um novo terminal.

Execute o comando para configurar o dispositivo específico para build:
```bash
breakfast nio
```

> **Notas:** <br>
> No ecossistema de desenvolvimento da LineageOS, é necessário executar o comando `breakfast` que é uma função estendida do ambiente de build (envsetup.sh) projetada para automatizar a configuração de dispositivos específicos.
>
> _Definição_ <br>
> O comando breakfast <codinome_do_dispositivo> é utilizado para preparar a árvore de fontes para a compilação de um dispositivo alvo. Ele combina a configuração de variáveis de ambiente com a resolução automática de dependências de repositórios.
>
> _Funcionamento Interno_ <br>
> Ao executar o comando (ex: breakfast nio), o sistema realiza as seguintes operações:
> - **Invocação do Roomservice**: O script consulta o utilitário roomservice.py, que verifica se os repositórios necessários para o dispositivo > (Device Tree, Kernel e Vendor) estão presentes localmente no diretório .repo/local_manifests/.
> - **Resolução de Dependências**: Caso os fontes não sejam encontrados, o roomservice consulta os repositórios oficiais da LineageOS no GitHub. Se houver uma correspondência para o codinome fornecido, ele baixa automaticamente os manifestos necessários.
> - **Configuração de Build (Lunch)**: Após garantir que os fontes estão presentes, o comando executa internamente o comando lunch, selecionando o alvo correspondente (geralmente no formato lineage_<codinome>-userdebug).

#### 5.1. Configuração de blobs proprietárias
Diferente do Android (que é código aberto), **os drivers para componentes específicos** como o processador Snapdragon 870, o modem, os sensores da câmera e o leitor de digitais são de propriedade da **Motorola** e da **Qualcomm**.
- A LineageOS **não tem permissão legal para hospedar esses arquivos binários** diretamente no GitHub deles.
- Por isso, o repositório que você baixado tem apenas o **"esqueleto" das instruções de build** faltando os arquivos reais para fazer o hardware funcionar.

Para completar a configuração é podemos seguir dois caminhos: excutar o script **`extract-files.py`** para extrair esses arquivos diretamente de um dispositivo que já esteja rodando o sistema ou realizar o download dos repositórios **"TheMuppets"**, que contém todos os arquivos proprietários de centenas de celulares.

**Método A: Usar o script `extract-files.py`**

Siga as seguintes etapas e comandos:

1. Conecte o celular via usb com a mesma versão do sistema operacional do lineage, e em modo desenvolvedor configurado para modo usb e root debbuging.
2. No terminal execute os comandos:
```bash
adb root
cd ~/android/lineage/device/motorola/nio/
```
3. Execute script:
```bash
./extract-files.py
```

> **ATENÇÃO:** <br>
> Caso o adb não detecte ou reconheça os dispositivo, execute os passos da secção 5.2 para solucionar o problema. <br>
> Ex.:
> ```
> adb devices
> List of devices attached
> ```

**Método B: Usar repositórios "TheMuppets"** <br>
Para integrar os repositórios do TheMuppets ao seu ambiente de build, utilizamos o sistema de **Local Manifests** do comando repo.

**Localização**

O arquivo deve ser criado em: **`~/android/lineage/.repo/local_manifests/nio_vendor.xml`**

**Estrutura do Arquivo (Exemplo para Moto G100)**

Este manifesto instrui o sincronizador a buscar os drivers específicos do modelo (nio) e os drivers comuns da plataforma Snapdragon 870 (sm8250-common).

```xml
<?xml version="1.0" encoding="UTF-8"?>
<manifest>
  <remote name="muppets" fetch="https://github.com/TheMuppets" />

  <project name="proprietary_vendor_motorola_nio" path="vendor/motorola/nio" remote="muppets" revision="lineage-21" />
  <project name="proprietary_vendor_motorola_sm8250-common" path="vendor/motorola/sm8250-common" remote="muppets" revision="lineage-21" />
</manifest>
```

#### 5.2 📱 Configuração de ADB no Ubuntu para Dispositivos Android (Motorola G100)
**A. Contexto do Problema**

Durante a configuração do ambiente de desenvolvimento Android no Ubuntu, o dispositivo Motorola G100 não é listado pelo comando
**`adb devices`** nas condições em que o cabo USB estar conectado e a Depuração USB habilitada no aparelho. Portanto, o ADB não reconhece o dispositivo, impedindo o uso de comandos de desenvolvimento, debug e flash.

**B. Verificação Inicial: Detecção USB pelo Sistema Operacional** 

O primeiro passo foi verificar se o kernel Linux estava detectando o dispositivo USB corretamente, é utilizando o comando:
```bash
lsusb
```
Resultado observado:
```bash
Bus 003 Device 102: ID 18d1:4e11 Google Inc. Nexus One
```

**Interpretação técnica:** <br>
- **`18d1`** → Vendor ID do Google
- **`4e11`** → Interface ADB (Android Debug Bridge)
- **`Nexus One`** → Identificação legada do ADB

**C. Entendimento do Problema Real**

No Linux, não existem “drivers ADB” como no Windows.
O acesso a dispositivos USB é controlado por **regras udev**.

**Sem essas regras:**
- O dispositivo aparece no lsusb
- Mas o usuário não tem permissão de acesso
- O ADB não lista o dispositivo em adb devices

**Além disso:**
- Dispositivos Android podem se apresentar com Vendor ID do fabricante (ex: Motorola) 
- Ou com Vendor ID do Google (18d1) quando em modo ADB

👉 Para este caso, o sistema não tinha permissão para o **Vendor ID 18d1**.

**D. Solução: Configuração das Regras udev**

Crie um arquivo de regras Android
```bash
sudo nano /etc/udev/rules.d/51-android.rules
```

Adicione as seguintes linhas:
```bash
SUBSYSTEM=="usb", ATTR{idVendor}=="22b8", MODE="0666", GROUP="plugdev"
SUBSYSTEM=="usb", ATTR{idVendor}=="18d1", MODE="0666", GROUP="plugdev"
```

> **Explicação das regras:**
> 
> | Campo | Descrição |
> | :--- | :--- |
> | `SUBSYSTEM=="usb"` | Aplica a regra a dispositivos USB |
> | `idVendor=="22b8"` | Motorola (modo fastboot / fabricante) |
> | `idVendor=="18d1"` | Google (modo ADB) |
> | `MODE="0666"` | Permissão de leitura/escrita para usuários |
> | `GROUP="plugdev"` | Permite acesso a usuários do grupo plugdev |

Recarrege regras **udev**:
```bash
sudo udevadm control --reload-rules
sudo udevadm trigger
```

Após isso, o cabo USB deve ser desconectado e reconectado. Além disso, reinicialize do Servidor ADB para garantir que o ADB aplique as novas permissões:
```bash
adb kill-server
adb start-server
adb devices
```


### 6. Compilação LineageOS/AOSP 
Para compilação completa do sistema, volte ao diretório **raiz do LineageOS** e executar o comando **`brunch nio`** (wrapper - seleciona o alvo, _target_, e realiza a compilação) :
```bash
croot
brunch nio
```

### 7. [FLASH] Instalação da ROM no Motorola G100 (Fastboot & Recovery)
Descrição passo a passo da etapa do processo de instalação da imagem compilada (**LineageOS 21 | Android 14**) no dispositivo. O procedimento envolve a atualização do Recovery via Fastboot, a limpeza obrigatória das partições (Format Data) e a instalação do sistema via ADB Sideload.

> ```
> ATENÇÃO: Este procedimento apaga todos os dados do armazenamento interno do dispositivo. Certifique-se de ter um backup.
> ```

#### 7.1. Localização e Verificação dos Arquivos

Após a compilação (`brunch nio`), os arquivos necessários estarão no diretório de saída. Navegue até ele e verifique a existência das imagens:

```bash
cd ~/android/lineage/out/target/product/nio/
ls -lh boot.img dtbo.img vendor_boot.img lineage-*.zip
```

**Arquivos obrigatórios**:
 - `boot.img`: Imagem de boot (Kernel).
 - `dtbo.img`: Overlay da árvore de dispositivos (Device Tree Blob Overlay).
 - `vendor_boot.img`: Imagem de boot do fornecedor (contém o ramdisk do recovery).
 - `lineage-21.0-xxxxxxxx-UNOFFICIAL-nio.zip`: O pacote de instalação do sistema.

#### 7.2. Atualização das Imagens de Partição (Fastboot)

O Motorola G100 utiliza partições A/B, onde o ambiente de recuperação (Recovery) está integrado às imagens de boot.
1. Conecte o dispositivo ao computador via USB.
2. Reinicie o dispositivo em modo Bootloader/Fastboot:

```bash
adb reboot bootloader
```

> **Alternativa física**: Com o celular desligado, segure **`Volume Menos + Power`**.

3. Execute os comandos abaixo para gravar as novas imagens nas partições ativas:

```bash
fastboot flash boot boot.img
fastboot flash dtbo dtbo.img
fastboot flash vendor_boot vendor_boot.img
```

#### 7.3. Acesso ao Recovery e Formatação (Format Data)

Devido a execução de instalação de uma nova ROM, é **mandatório** formatar a partição de dados para remover a criptografia antiga e evitar bootloops.
1. No celular (ainda na **tela de Bootloader**), use os **botões de volume para selecionar** a opção **`Recovery Mode`** e pressione **Power**.
2. Ao iniciar o LineageOS Recovery (ícone roxo/laranja), navegue via toque:
   - Vá em **`Factory Reset`**.
   - Selecione **`Format data / factory reset`**.
   - Confirme a ação selecionando **`Format data`**.

> **Nota:** Aguarde a mensagem **`"Data wipe complete"`** no rodapé da tela antes de prosseguir.

#### 7.4. Instalação do Sistema (ADB Sideload)

Com a partição de dados limpa, será realizado o **envio e instalação do pacote ZIP**.
1. No celular, volte ao menu principal do Recovery (seta no canto superior esquerdo).
2. Selecione `Apply Update` &#10230; `Apply from ADB`.
3. No terminal do computador, envie o pacote de instalação pelo comando:

```bash
adb sideload lineage-21.0-20260123-UNOFFICIAL-nio.zip
```

> **Comportamentos Esperados durante a Instalação:**
>
> - **Aviso de Assinatura**: O celular exibirá a mensagem: "Signature verification failed" ou "Install anyway?". Isso ocorre porque a build é "UNOFFICIAL" e assinada com chaves de teste.
>   - **`👉 Ação`** Toque em Yes no celular.
>
> - **Barra de Progresso (Terminal)**: É normal que o terminal pare em **47%** com a mensagem **`Total xfer: 1.00x`**. Isso **não é um erro**. O ADB reporta o fim da transferência do arquivo, enquanto a instalação continua no celular. 
>   - **`👉 Ação`** Verifique a tela do celular. Se o rodapé exibir **"Script succeeded: result was [1.000000]"**, a instalação foi concluída com sucesso.

#### 7.5. Finalização e Primeiro Boot

1. Após a conclusão do sideload, o celular retornará ao menu do Recovery.
2. (Opcional) Se desejar instalar Google Apps (GApps), faça um Reboot to Recovery (Advanced > Reboot to recovery) e repita o processo de sideload com o pacote GApps.
3. Para finalizar, selecione:
   - **`Reboot system now`**

O dispositivo irá reiniciar. O **primeiro boot pode levar entre 2 a 5 minutos até a exibição da animação** de inicialização do LineageOS.

## <a id="Firmware"></a> <img width="24" height="24" src="https://img.icons8.com/external-solidglyph-m-oki-orlando/32/external-firmware-cyber-security-solid-solidglyph-m-oki-orlando.png" alt="external-firmware-cyber-security-solid-solidglyph-m-oki-orlando"/> Firmware

## <a id="HAL"></a><img width="24" height="24" src="https://img.icons8.com/ios-filled/50/sheets.png" alt="sheets"/> HAL

## <a id="App"></a><img width="24" height="24" src="https://img.icons8.com/ios-filled/50/apple-app-store--v2.png" alt="apple-app-store--v2"/> App

## <a id="desenvolvedores"></a> ![](https://img.icons8.com/ios-glyphs/24/conference--v1.png) Desenvolvedores
Equipe de desenvolvedores, suas responsabilidades e contribuições.

<img height="256" alt="card-CB" src="https://github.com/user-attachments/assets/3e39da40-7f0d-4da6-9263-94b50530c113" />

### Carlos Bruno Oliveira Lopes

<img height="256" alt="card-Vicente" src="https://github.com/user-attachments/assets/04983d18-e78c-4e07-bd7a-378ce2a572b8" />

### Vicente Farias Neto

<img height="256" alt="card-Felipe" src="https://github.com/user-attachments/assets/a1bbcdb7-53cd-4a27-bcc5-8eec5d8c9fd1" />

### Felipe Da Silva Vieira

<img height="256" alt="card-Josinel" src="https://github.com/user-attachments/assets/9f0cb74d-5dbf-41a6-ad53-90f4d420f95d" />

### Josinel Da Silva Galucio

