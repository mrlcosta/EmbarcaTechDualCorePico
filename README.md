# Sistema de Monitoramento de Sensores - Dual Core

Sistema de monitoramento de sensores ambientais implementado na Raspberry Pi Pico W utilizando **arquitetura dual-core** para processamento paralelo de dados.

## Arquitetura Dual-Core

Este projeto explora os **dois núcleos ARM Cortex-M0+** da RP2040 para maximizar a eficiência do processamento:

### Core 0 (FreeRTOS)
Responsável pelas operações principais do sistema:

- **Task 1 - Polling Wi-Fi**: Mantém a conexão Wi-Fi ativa
- **Task 2 - Leitura de Sensores**: 
  - Lê dados dos sensores BMP280 (pressão/temperatura) e AHT20 (temperatura/umidade)
  - Calcula altitude estimada
  - Envia dados para o Core 1 via FIFO
  - Atualiza variáveis para o servidor HTTP
- **Servidor HTTP**: Serve interface web com gráficos em tempo real

### Core 1 (Bare-metal)
Dedicado ao processamento dos dados recebidos:

- Recebe dados do Core 0 via **FIFO mailbox**
- Processa e exibe informações no console
- Controla LED azul como indicador visual de atividade
- Executa sem overhead do sistema operacional

## Comunicação entre Cores

A comunicação utiliza a **FIFO mailbox** do RP2040, que permite transferência de dados de forma thread-safe:

```
Core 0 (Sender)                    Core 1 (Receiver)
     |                                    |
     |-- int32_t (temperatura BMP) -->   |
     |-- double (altitude) ---------->   | (dividido em 2x uint32_t)
     |-- float (temperatura AHT) ---->   |
     |-- float (umidade) ------------>   |
     |                                    |
     v                                    v
  Continua loop                    Processa e exibe
```

### Conversão de Tipos

Como a FIFO aceita apenas `uint32_t`, os dados são convertidos:

- **int32_t** → 1 `uint32_t` (cast direto)
- **float** → 1 `uint32_t` (reinterpretação de bits)
- **double** → 2 `uint32_t` (64 bits divididos em high/low)

## Hardware

### Sensores
- **BMP280**: Pressão atmosférica e temperatura (I2C0 - pinos 0/1)
- **AHT20**: Temperatura e umidade relativa (I2C1 - pinos 2/3)

### Periféricos
- **LED Azul**: GPIO 12 (controlado pelo Core 1)
- **Botão B**: GPIO 6 (reset para modo BOOTSEL)
- **Wi-Fi**: Módulo CYW43 integrado (Pico W)

## Software

### Dependências
- Pico SDK 2.2.0
- FreeRTOS Kernel
- lwIP (TCP/IP stack)
- mbedtls (TLS/SSL)

### Bibliotecas Utilizadas
- `pico/multicore.h` - Gerenciamento de múltiplos núcleos
- `FreeRTOS.h` - Sistema operacional em tempo real
- `hardware/i2c.h` - Comunicação I2C
- `pico/cyw43_arch.h` - Wi-Fi

## Compilação

```bash
mkdir build
cd build
cmake ..
make
```

## Configuração

### Wi-Fi
Edite as credenciais no arquivo `sensores_dual_core.c`:

```c
#define WIFI_SSID "sua_rede"
#define WIFI_PASS "sua_senha"
```

### FreeRTOS Path
No `CMakeLists.txt`, ajuste o caminho do FreeRTOS:

```cmake
set(FREERTOS_KERNEL_PATH "/caminho/para/FreeRTOS-Kernel")
```

## Interface Web

Após conectar ao Wi-Fi, acesse o IP exibido no console. A interface apresenta:

- Gráficos em tempo real (Chart.js)
- Atualização automática a cada segundo
- Visualização de 3 métricas principais:
  - Temperatura BMP280
  - Umidade relativa
  - Altitude estimada

## Funcionamento

1. **Inicialização**: Core 0 configura hardware, conecta ao Wi-Fi e inicia servidor HTTP
2. **Launch Core 1**: `multicore_launch_core1(core1_entry)` ativa o segundo núcleo
3. **Loop Contínuo**:
   - Core 0 lê sensores a cada 1 segundo
   - Envia dados via FIFO
   - Atualiza servidor web
4. **Processamento Paralelo**:
   - Core 1 recebe dados instantaneamente
   - Processa sem bloquear Core 0
   - Pisca LED como feedback visual

## Vantagens da Arquitetura Dual-Core

- **Melhor Performance**: Leitura de sensores não bloqueia comunicação de rede
- **Responsividade**: Servidor HTTP responde rapidamente mesmo durante leituras I2C
- **Modularidade**: Fácil adicionar processamento adicional no Core 1
- **Debugging**: Mensagens separadas por núcleo facilitam análise

## Estrutura do Código

```
sensores_dual_core.c
├── Bibliotecas e Includes
├── mbedtls_ms_time()          [Função de tempo para mbedtls]
├── Definições e Variáveis
├── Protótipos
├── core1_entry()              [Função principal do Core 1]
├── vPollingTask()             [Task FreeRTOS - Wi-Fi]
├── vLeituraSensoresTask()     [Task FreeRTOS - Sensores]
├── main()                     [Core 0 setup + launch Core 1]
├── setup()                    [Configuração de hardware]
├── gpio_irq_handler()         [Interrupção de botões]
├── calculate_altitude()       [Cálculo barométrico]
└── Funções HTTP               [Servidor web]
```

## Console Output

```
Core 0: Pressao = 101.325 kPa
Core 0: Temperatura BMP: = 23.50 C
Core 0: Altitude estimada: 10.25 m
Core 0: Temperatura AHT: 24.10 C
Core 0: Umidade: 65.30 %
Core 0: Dados enviados para o núcleo 1

Core 1: Temperatura BMP: 23.50 C
Core 1: Altitude: 10.25 m
Core 1: Temperatura AHT: 24.10 C
Core 1: Umidade: 65.30 %
Core 1: Dados recebidos com sucesso!
```

## Troubleshooting

### mbedtls Error
Se encontrar erro `No mbedtls_ms_time available`, verifique:
- `MBEDTLS_PLATFORM_MS_TIME_ALT` está definido em `mbedtls_config_examples_common.h`
- Função `mbedtls_ms_time()` está implementada

### FIFO Full/Empty
- Core 1 deve consumir dados na mesma taxa que Core 0 produz
- FIFO tem capacidade de 8 palavras de 32 bits

### Wi-Fi não conecta
- Verifique credenciais
- Confirme que está usando Pico W (não Pico padrão)
- Rede deve ser 2.4GHz (não suporta 5GHz)

## Licença

Projeto educacional desenvolvido para o EmbarcaTech.
