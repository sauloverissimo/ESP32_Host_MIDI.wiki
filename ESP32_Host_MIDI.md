Welcome to the ESP32_Host_MIDI wiki!
# ESP32_Host_MIDI - Wiki 📡🎹

## 📌 Sobre a Biblioteca
A **ESP32_Host_MIDI** é uma biblioteca para o ESP32 que permite a comunicação via **USB MIDI Host** e **BLE MIDI**. Foi desenvolvida para integrar dispositivos MIDI com a placa **ESP32-S3** e o **T-Display S3**, proporcionando uma interface gráfica para exibir as mensagens recebidas.

A biblioteca suporta:
- **MIDI via USB OTG**
- **MIDI via Bluetooth Low Energy (BLE MIDI)**
- **Exibição de mensagens MIDI no T-Display S3**
- **Saída de áudio MIDI via DAC PCM5102A**

---

## 📂 Estrutura dos Arquivos

### 📁 Diretório Principal
- **`.gitignore`** → Arquivos ignorados no repositório.
- **`LICENSE.txt`** → Licença do projeto.
- **`README.md`** → Apresentação e instruções básicas.
- **`library.properties`** → Metadados da biblioteca para integração com o Arduino IDE.

### 📁 Pasta `src/` - Implementação da Biblioteca

#### **ESP32_Host_MIDI**
- **`ESP32_Host_MIDI.h / ESP32_Host_MIDI.cpp`** → Gerencia a comunicação MIDI via **USB Host**.
  - `begin()`: Inicializa a comunicação USB MIDI.
  - `task()`: Processa eventos USB e recebe mensagens MIDI.
  - `onMidiMessage(const uint8_t *data, size_t length)`: Chamada quando uma mensagem MIDI é recebida.

- **`ESP32_Host_MIDI_Config.h`** → Define os **pinos** utilizados para a comunicação USB e o display.

#### **MIDI BLE**
- **`ESP32_BLE.h / ESP32_BLE.cpp`** → Implementa o **servidor MIDI BLE**.
  - `begin()`: Inicializa o servidor BLE e publica o serviço MIDI.
  - `task()`: Processa eventos BLE periodicamente.
  - `setMidiMessageCallback()`: Define um callback para tratar mensagens MIDI BLE.
  - `sendMidiMessage()`: Envia mensagens MIDI para dispositivos conectados.

#### **Manipulação MIDI**
- **`MIDI_handler.h / MIDI_handler.cpp`** → Fornece funções para processar e interpretar mensagens MIDI:
  - **Formato RAW:** `[0x09, 0x90, 0x3C, 0x64]`
  - **Número da Nota:** `60`
  - **Tipo de Mensagem:** `NoteOn`, `NoteOff`, `Control Change`
  - **Status:** `9n`

### 📁 Pasta `examples/T-Display-S3/` - Exemplos
- **`ESP32_Host_MIDI.ino`** → Código exemplo que:
  - Recebe mensagens MIDI via **USB** e **BLE**.
  - Interpreta as mensagens utilizando `MIDI_handler`.
  - Exibe os dados no **T-Display S3**.

- **`ESP32_PCM5102A_MIDI.h / ESP32_PCM5102A_MIDI.cpp`** → Integra a saída de áudio MIDI com o **DAC PCM5102A**.

- **`displayhandler.h / displayhandler.cpp`** → Gerencia o **display T-Display S3** utilizando a biblioteca LovyanGFX.

- **`datahandler.h`** → Define tipos de dados para organizar mensagens MIDI estruturadas.

### 📁 Pasta `examples/T-Display-S3/images/` - Imagens do Projeto
- ![ESP32_Host_MIDI](examples/T-Display-S3/images/ESP32_Host_MIDI_1.jpeg)
- ![ESP32_Host_MIDI](examples/T-Display-S3/images/ESP32_Host_MIDI_2.jpeg)

---

## 🎛️ Funcionamento

### 🔌 **Recepção de MIDI USB-OTG**
1. O ESP32 captura mensagens MIDI de um controlador conectado via USB OTG.
2. Os dados são processados pelo `MIDI_handler`.
3. As mensagens MIDI podem ser exibidas no **T-Display S3** ou convertidas em som via **PCM5102A**.

### 📡 **Recepção de MIDI BLE**
1. O ESP32 atua como um **servidor MIDI BLE**.
2. Dispositivos externos (como um teclado MIDI BLE) enviam mensagens.
3. O ESP32 recebe e processa os dados, enviando para exibição ou reprodução.

### 📺 **Exibição no Display**
1. As mensagens MIDI recebidas são formatadas.
2. O **DisplayHandler** exibe os dados no **T-Display S3**.
3. A última linha (octave) é destacada para melhor visualização.

---

## 📢 Como Contribuir
Contribuições são bem-vindas! Para sugerir melhorias ou reportar problemas, crie uma **issue** ou envie um **pull request** no repositório do GitHub.