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
**`Notas:`** O comando `echo "export PATH=$PATH:~/bin/" >> ~/.bashrc` adiciona o diretório `~/bin` à variável de ambiente `PATH` dentro do arquivo de configuração do Bash (.bashrc), permitindo que scripts ou binários nessa pasta sejam executados de qualquer lugar do terminal."

### 4. Inicialização o Repo do LineageOS/AOSP
Crie um diretório para armazenar o código-fonte do AOSP:
```bash
mkdir -p ~/android/lineage23
cd ~/android/lineage23
```

Inicialize o repositório Repo dentro do diretório:
```bash
repo init --depth=1 -u https://github.com/LineageOS/android.git -b lineage-23.0
```
**`Notas:`** A opção `--depth=1` configura o Git para baixar apenas a versão mais atual do código-fonte, sem baixar todo o histórico dos repositórios.

#### 4.1. Sincronização do código (LineageOS/AOSP)
Processo executado para deixar o diretório local com o mesmo código do servidor remoto ("sincronização"). A sincronização baixa todo o código-fonte do LineageOS/AOSP. Para sincronizar o repositório local, execute:
```bash
repo sync -c -j$(nproc)
```

#### 4.2. Tratamento de Binários Grandes (Git LFS) e WebView
Durante a sincronização, o Android utiliza binários pré-compilados do Chromium (WebView). Se o Git LFS não estiver configurado corretamente, o build falhará ocasionando um erro java.util.zip.ZipException: zip END header not found.


**Diagnóstico do Problema** <br>
Se o arquivo abaixo tiver apenas alguns bytes e for do tipo ASCII text, ele é apenas um ponteiro e o binário real não foi baixado:
```bash
file external/chromium-webview/prebuilt/x86_64/webview.apk
```
<br>

> **Solução Passo a Passo** <br>
1. **`Forçar o Download dos Binários`**: Entre na pasta do projeto e force o pull dos arquivos grandes:
```Bash
cd ~/android/lineage23/external/chromium-webview/prebuilt/x86_64
git lfs pull
cd ~/android/lineage23
```
2. **`Verificar a Integridade`**: O arquivo deve ter aproximadamente 311MB e ser identificado como um pacote Android:
```Bash
ls -lh external/chromium-webview/prebuilt/x86_64/webview.apk
# Saída esperada: ~311M
```

### 5. Configuração do Ambiente LineageOS/AOSP para compilação (build)
Antes de compilar ou usar qualquer um dos comandos específicos do AOSP, é necessário configurar o ambiente (terminal) usando o script envsetup.sh abaixo:
```bash
cd ~/android/lineage23
source build/envsetup.sh
```
**`Notas:`** O `source` executa comandos de um script mudando o ambiente do terminal atual (ao invés de criar um novo ambiente para o script). Já o `envsetup.sh` é o script que configura no ambiente uma série de funções/comandos que facilitam o uso do AOSP. Este script precisa ser executado sempre que você abre um novo terminal.

Selecione o produto (versão do Android) que será executado pelo emulador:
```bash
lunch lineage_sdk_phone_x86_64-bp2a-userdebug
```
**`Notas:`** O comando `lunch` seleciona o produto de destino que será trabalhado na sessão do terminal. Portanto, é configurado uma série de variáveis de ambiente do seu terminal relacionadas ao dispositivo selecionado.

### 6. Compilação e execução do LineageOS/AOSP pelo emulador
Para compilar execute o comando:
```bash
m
```
E para executar o emulação do Android após a compilação, execute:
```bash
emulator &      # Executa o emulator em background (sem prender o terminal)
```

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

