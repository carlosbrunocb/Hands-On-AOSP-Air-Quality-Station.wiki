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


# ADB e Fastboot

# Vendor ID e Product ID

# Permissões USB no Linux

# Userspace vs Kernel

# SELinux no Android

# HAL (Hardware Abstraction Layer)


# Diferença entre driver e permissão