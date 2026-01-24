# 🔧 O que são regras udev

**udev (userspace device manager)** é o gerenciador de dispositivos do Linux em espaço de usuário.
Ele é responsável por detectar, nomear, inicializar e aplicar permissões a dispositivos de hardware no momento em que eles são conectados ou removidos do sistema.

Sempre que um dispositivo é plugado (USB, serial, câmera, etc.), o kernel:
1. Detecta o hardware
2. Notifica o udev
3. O udev executa regras para decidir:
   - Quem pode acessar o dispositivo
   - Com quais permissões
   - Qual nome ou grupo ele terá

## 📌 Por que as regras udev existem

Por padrão, dispositivos de hardware:
- São criados com permissões restritas
- Normalmente acessíveis apenas ao root

Isso é essencial para segurança do sistema.

As regras udev permitem:
- Conceder acesso controlado a usuários comuns
- Automatizar configurações de dispositivos
- Evitar o uso de sudo para ferramentas de desenvolvimento

## 🧠 udev no fluxo do sistema Linux

Fluxo simplificado:
```
Hardware conectado
        ↓
Kernel Linux detecta
        ↓
udev recebe evento (add/remove)
        ↓
Regras udev são avaliadas
        ↓
Permissões / nomes / grupos são aplicados
```

Sem uma regra udev apropriada:
- O dispositivo existe no sistema (lsusb)
- Mas o usuário não tem permissão para acessá-lo

## 🔌 udev e dispositivos USB

Quando um dispositivo USB é conectado, o udev pode identificar o hardware usando atributos como:
- **`idVendor`** → fabricante
- **`idProduct`** → produto
- **`serial`** → número de série
- **`subsystem`** → tipo de dispositivo (usb, block, tty, etc.)

Esses atributos são usados para casar (match) uma regra.

## 📱 udev e Android (ADB / Fastboot)

No desenvolvimento Android:
- O ADB e o Fastboot acessam dispositivos USB diretamente
- Sem regra udev:
  - O Android aparece no lsusb
  - Mas não aparece no adb devices

Além disso:
- Um mesmo aparelho pode se identificar com IDs diferentes dependendo do modo:
  - Sistema ligado (ADB) → `idVendor = 18d1` (Google)
  - Bootloader/Fastboot → `idVendor = fabricante` (ex: Motorola `22b8`)

Por isso, regras udev precisam cobrir todos os IDs relevantes.

## 🧾 Exemplo prático de regra udev
```bash
SUBSYSTEM=="usb", ATTR{idVendor}=="18d1", MODE="0666", GROUP="plugdev"
```

**Explicação campo a campo:** <br>
| Campo                    | Significado                                  |
| ------------------------ | -------------------------------------------- |
| `SUBSYSTEM=="usb"`       | Aplica a regra apenas a dispositivos USB     |
| `ATTR{idVendor}=="18d1"` | Identifica dispositivos do Google (ADB)      |
| `MODE="0666"`            | Permissão de leitura e escrita para usuários |
| `GROUP="plugdev"`        | Usuários do grupo `plugdev` podem acessar    |

Essa regra permite que ferramentas como **`adb`** funcionem sem sudo.

## 📂 Onde ficam as regras udev

As regras ficam em:
```bash
/etc/udev/rules.d/
```

Convenções importantes:
 - Arquivos terminam com `.rules`
 - A numeração (ex: `51-android.rules`) define a ordem de avaliação
 - Regras em `/etc` têm precedência sobre `/lib/udev`

## ⚠️ O que acontece sem regras udev (sintoma comum)
```bash
lsusb        # dispositivo aparece
adb devices  # lista vazia
```
Ou:
```bash
unauthorized
```

Esses sintomas indicam **problema de permissão**, não de driver.

## 🛡️ Segurança

As regras udev:
 - Não **“instalam drivers”**
 - Apenas controlam quem pode acessar o dispositivo
 - Devem ser específicas para evitar permissões excessivas
Em ambientes de desenvolvimento, permitir acesso a dispositivos Android é considerado seguro e padrão.

---

# ADB e Fastboot

# Vendor ID e Product ID

# Permissões USB no Linux

# Userspace vs Kernel

# SELinux no Android

# HAL (Hardware Abstraction Layer)

# Diferença entre driver e permissão

# Comando `mka` (Build)

## O que é o comando mka

mka é um **wrapper do sistema de build do Android**, baseado no make, que:
- Executa builds em paralelo
- Utiliza automaticamente o número de núcleos da máquina
- Respeita o ambiente configurado via envsetup.sh e lunch

Em termos práticos:
```bash
mka <target>
```

> **Significa:** <br>
> “Construa apenas o alvo (`target`) especificado dentro do sistema de build do Android.”

### mka kernel
**📌 Conceito**

Compila exclusivamente o kernel Linux configurado para o dispositivo selecionado.

O comando:
```bash
mka kernel
```

Ele atua apenas sobre:
- Código-fonte do kernel
- Configurações (defconfig)
- Device Tree (DT / DTB / DTBO)

**🔧 O que é gerado**

Dependendo da arquitetura e do dispositivo, o resultado pode ser:
- `Image`
- `Image.gz`
- `Image.gz-dtb`
- `zImage`

Esses arquivos ficam normalmente em:
```bash
out/target/product/<device>/obj/KERNEL_OBJ/
```

**✅ Quando usar**

- Alterações no kernel (drivers, scheduler, energia, etc.)
- Ajustes em defconfig
- Desenvolvimento ou debug de módulos do kernel
- Builds rápidos durante desenvolvimento de baixo nível

**⚠️ Limitação importante**

`mka kernel` **não gera uma imagem bootável do Android**.
Ele apenas compila o kernel, **sem empacotá-lo** para uso direto no dispositivo.

### mka bootimage
**📌 Conceito**

Gera a imagem de boot completa do Android, pronta para ser flashada no dispositivo.

O comando:
```bash
mka bootimage
```

Ele **engloba mais etapas** do que apenas a compilação do kernel.

**🔧 O que é incluído no `bootimage`**

O **boot.img** é composto por:
- Kernel Linux (gerado ou reutilizado)
- Ramdisk (init, scripts, fstab, init.rc, etc.)
- Header de boot (versão, offsets, cmdline)
- Parâmetros específicos do dispositivo

Arquivo gerado em:
```bash
out/target/product/<device>/boot.img
```

**✅ Quando usar**

- Após modificar:
  - Kernel
  - Ramdisk
  - Scripts de inicialização
  - Parâmetros de boot
- Para testes reais no dispositivo
- Antes de flash via fastboot

Exemplo:
```bash
fastboot flash boot boot.img
```

#### Diferença prática entre `mka kernel` e `mka bootimage`

Aspecto | `mka kernel` | `mka bootimage`
--      | --             | --
Compila o kernel | ✅ Sim | ✅ Sim (se necessário)
Gera ramdisk | ❌ Não | ✅ Sim
Gera `boot.img` | ❌ Não | ✅ Sim
Flash direto no device | ❌ Não | ✅ Sim
Build rápido | ✅ Mais rápido | ❌ Mais demorado
Uso principal | Desenvolvimento de kernel | Teste de boot

**Relação entre os comandos**

- **mka bootimage** depende do kernel
- Se o kernel já estiver compilado e não houver mudanças:
  - Ele pode ser reutilizado

- Caso contrário:
  - O kernel será recompilado automaticamente

> **📌 Resumidamente:**
>
> **`mka bootimage`** é um processo mais completo, enquanto
> **`mka kernel`** é focado exclusivamente no kernel.

# Gerenciando Arquivos Proprietários com TheMuppets
## 1. Introdução
No desenvolvimento de _custom ROMs_ baseadas no Android Open Source Project (AOSP) e LineageOS, o sistema é dividido em duas partes principais:
1. **Código Aberto (Open Source)**: Lógica do Android, Kernel e árvores de dispositivos (disponíveis nos repositórios oficiais).
2. **Arquivos Proprietários (Blobs)**: Drivers binários compilados (Câmera, GPU, Sensores, Modem) que pertencem às fabricantes (ex: Motorola, Qualcomm).

Devido a questões de licenciamento e direitos autorais (DMCA), o **LineageOS não hospeda os arquivos proprietários em seus repositórios oficiais**.

## 2. O que é o TheMuppets?
O **TheMuppets** é uma organização comunitária no GitHub, mantida por desenvolvedores e membros da comunidade LineageOS. Eles hospedam **repositórios "vendor"** que contêm todos os arquivos binários necessários para que a compilação de um dispositivo específico seja bem-sucedida.

### Características do TheMuppets
* **Facilidade**: Não requer o dispositivo físico conectado via USB para extrair arquivos.
* **Confiabilidade**: Os arquivos são extraídos de firmwares oficiais e verificados (Hashes) para garantir compatibilidade com a versão * específica do Android.
* **Reprodutibilidade**: Garante que qualquer pessoa com o mesmo manifesto possa gerar a mesma build.

---

# Comando `brunch` no LineageOS 21 (Android 14)

No ecossistema AOSP / LineageOS, o comando brunch é um atalho de alto nível utilizado para configurar o ambiente de build e compilar integralmente o sistema operacional Android para um dispositivo específico.

No LineageOS 21, baseado no Android 14, o brunch continua sendo o método padrão para gerar a ROM completa, incluindo kernel, framework, HALs, políticas SELinux e imagens finais.

## 🔧 Sintaxe do Comando
```bash
brunch <device_codename>
```
Exemplo:
```bash
brunch nio
```

Onde:
 - `nio` é o codename do dispositivo (Motorola G100 / Edge S – plataforma SM8250)
 - O build será gerado para o **LineageOS 21 (Android 14)**

## 🧩 O que o comando `brunch` faz internamente

O `brunch` é um wrapper que executa, de forma sequencial e automatizada, dois comandos principais:
```bash
lunch lineage_<device>-userdebug
mka bacon
```

### 1️⃣ Seleção do Target (lunch)

Ao executar brunch nio, o sistema equivale a:
```bash
lunch lineage_nio-userdebug
```

Essa etapa:
 - Define o produto alvo (**`lineage_nio`**)
 - Seleciona o tipo de build (**`userdebug`**)
 - Carrega os arquivos do device tree:
   - `BoardConfig.mk`
   - `device.mk`
   - `lineage_nio.mk`
 - Inicializa variáveis globais do ambiente de build

**Variáveis relevantes configuradas:**
 - `TARGET_DEVICE=nio`
 - `TARGET_PRODUCT=lineage_nio`
 - `TARGET_BUILD_VARIANT=userdebug`
 - `PLATFORM_VERSION=14`
 - `ANDROID_PLATFORM_VERSION=14`
 - `LINEAGE_VERSION=21.x`

### 2️⃣ Compilação Completa (mka bacon)

Após a configuração do target, o comando executa:
```bash
mka bacon
```

Essa etapa realiza a **compilação completa do sistema**, incluindo:

**🔨 Componentes compilados**
 - Kernel Linux
 - Device Tree Blob (DTB / DTBO)
 - HALs (Hardware Abstraction Layer)
 - Frameworks Android
 - Serviços nativos
 - Aplicações do sistema
 - Políticas SELinux (Android 14)

**📦 Imagens geradas**
 - boot.img
 - vendor_boot.img
 - dtbo.img
 - system.img
 - vendor.img
 - product.img
 - lineage-21-YYYYMMDD-UNOFFICIAL-nio.zip

**📁 Os artefatos finais são armazenados em:**
```bash
out/target/product/nio/
```

## 🧠 Quando usar brunch

O comando `brunch` é indicado quando há necessidade de:
 - Validar integração completa do sistema
 - Compilar alterações em:
   - HALs customizadas
   - Frameworks AOSP
   - Políticas SELinux
   - Kernel ou device tree
 - Gerar uma ROM flashável para testes ou distribuição

## ⚖️ Comparação com outros comandos de build

Comando                       | Finalidade
--                            | --
`brunch nio `                 | Build completo da ROM
`lunch lineage_nio-userdebug` | Apenas configura o ambiente
`mka bacon `                  | Compila após um `lunch` já definido
`mka bootimage`               | Recompila somente o `boot.img`
`mka systemimage`             | Recompila apenas o `system.img`
`mka vendorimage`             | Recompila apenas o `vendor.img`

## 🧪 Tipos de Build (Build Variants)

Variante    | Características
--          | --
`user`      | Produção, sem root, logs restritos
`userdebug` | Debug habilitado, `adb root`, logs estendidos
`eng`       | Engenharia, sem otimizações, uso interno

## 🔐 Impacto no SELinux (Android 14)

Durante o brunch:
 - As políticas SELinux são compiladas e validadas
 - Violações resultam em erro de build
 - Mudanças em HALs ou serviços nativos exigem:
   - Atualização de sepolicy
   - Correta definição de contextos e permissões

Isso torna o `brunch` essencial para **validar alterações de baixo nível**.

# ADB Wireless no LineageOS — Guia Passo a Passo

Esta seção descreve como habilitar e conectar o ADB Wireless (Depuração sem fio) em builds LineageOS, sem necessidade de cabo USB após o pareamento inicial.

## Pré-requisitos

* Telefone e PC na **mesma rede Wi‑Fi**.
* Opções do desenvolvedor habilitadas no telefone.
* `adb` funcional no PC.

## 1) Ativar Depuração sem fio no telefone

No telefone:

```
Configurações
→ Sistema
→ Opções do desenvolvedor
→ Depuração sem fio (Wireless debugging)
```

> * Ative **Depuração sem fio**.
> * Aguarde o serviço iniciar.

## 2) Abrir a tela de pareamento

Ainda em **Depuração sem fio**:

* Toque em:

> **Parear dispositivo com código de pareamento**

Você verá:

* **Endereço IP e Porta de pareamento** (ex.: 192.168.1.8:41391)
* **Código de 6 dígitos** (ex.: 937789)

> ⚠️ **Importante**
> O ip e a porta exibida nesta tela é **apenas para pareamento**.
> Ela não deve ser usada para `adb connect`.

## 3) Parear pelo PC

No PC, use exatamente o **IP** e a **porta de pareamento** mostrados na tela de pareamento por código:

```bash
adb pair IP:PORTA_PAREAMENTO
```

Exemplo:

```bash
adb pair 192.168.1.8:41391
```

Quando solicitado:

```
Enter pairing code: xxxxxx
```

Digite o **código de 6 dígitos** exibido no telefone na tela de Parear dispositivo com código de pareamento.

Resultado esperado:

```
Successfully paired to 192.168.1.8:41391 [guid=...]
```

## 4) Conectar via ADB Wireless

Volte à tela principal de **Depuração sem fio** no telefone.

Anote:

* **Endereço IP e porta** (ex.: 192.168.1.8:38751)

> ⚠️ **Esta é a porta de conexão real do ADB.**

No PC:

```bash
adb connect IP:PORTA_CONEXAO
```

Exemplo:

```bash
adb connect 192.168.1.8:38751
```

## 5) Verificar conexão

```bash
adb devices
```

Resultado esperado:

```
List of devices attached
192.168.1.8:38751    device
```

---

## Erros comuns

### ❌ Usar a porta errada

```bash
adb connect IP:PORTA_PAREAMENTO
```

Resultado:

```
failed to connect: Connection refused
```

**Causa:**

* A porta de pareamento fecha após o pareamento.
* Ela não aceita conexões ADB normais.

### ❌ Erro: Unable to start pairing client

```bash
adb pair IP:PORTA
```

**Causas comuns:**

* Porta incorreta (porta de conexão em vez da de pareamento).
* Serviço ADB Wireless ainda não inicializado no telefone.

**Correção:**

1. Desativar e reativar **Depuração sem fio**.
2. Abrir novamente: Parear dispositivo com código de pareamento
3. Usar o novo IP/porta exibido.

## Fluxo resumido

1. Telefone:
   * Ativar Depuração sem fio
   * Abrir "Parear dispositivo com código de pareamento"

2. PC:
   ```bash
   adb pair IP:PORTA_PAREAMENTO
   Enter pairing code: xxxxxx
   Successfully paired to 192.168.0.5:41391 [guid=adb-0075632217-yHrdlX]
   ```

3. Telefone:
   * Anotar IP e **porta de conexão**

4. PC:
   ```bash
   adb connect IP:PORTA_CONEXAO
   adb devices
   ```

## Observações

* O pareamento só precisa ser feito **uma vez** por rede.
* Se o Wi‑Fi mudar, será necessário parear novamente.
* Em builds Lineage instáveis, a tela de pareamento pode não abrir.
  Nesse caso, apenas `adb connect` pode funcionar.

## Exemplo real (Motorola G100 / Lineage 21)

```bash
adb pair 192.168.1.8:41391
Enter pairing code: 937789
Successfully paired to 192.168.1.8:41391 [guid=adb-0075632217-yHrdlX]

adb connect 192.168.1.8:38751
connected to 192.168.1.8:38751

adb devices
List of devices attached
192.168.1.8:38751    device
```