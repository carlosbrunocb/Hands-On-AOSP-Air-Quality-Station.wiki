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