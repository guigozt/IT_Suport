# 🛠️ BIOS, UEFI e Montagem do Computador

## 💻 Inicialização: Drivers, BIOS e UEFI

### Comunicação com Periféricos
Dispositivos como teclado e mouse enviam sinais que a CPU não entende sozinha. Os **Drivers** são programas que ensinam a CPU a interpretar e controlar esses dispositivos.

### BIOS vs. UEFI e o Processo de Boot
- **BIOS:** Software armazenado em memória **ROM** que inicializa o hardware e carrega o sistema operacional.
- **UEFI:** Versão moderna do BIOS, com interface melhor, mais recursos de segurança e suporte a hardwares novos.
- **CMOS:** Chip que guarda configurações básicas (data, hora e ordem de *boot*).

```mermaid
flowchart LR
    LIGA["🔌 Ligar PC"] --> BIOS["⚙️ BIOS / UEFI"]
    BIOS --> POST["🔍 POST\n(Autoteste de Hardware)"]
    POST -->|Sucesso| BOOT["💿 Carrega Sistema\nOperacional"]
    POST -->|Erro| BEEP["🔊 Códigos de Beep\n(Diagnóstico)"]
```

> [!TIP]
> **No Suporte Técnico:** É muito comum acessar o BIOS/UEFI para alterar a **ordem de boot** (por exemplo, para iniciar o computador por um pendrive e reinstalar o sistema operacional).

---

## 🛡️ Segurança Antiestática (ESD)

A **descarga eletrostática (ESD)** pode queimar componentes eletrônicos sensíveis sem que você perceba.

- Mantenha as peças dentro dos **sacos antiestáticos** até o momento exato da instalação.
- Use uma **pulseira antiestática** ou toque em uma superfície metálica aterrada antes de manusear as peças.

---

## 🧰 Passo a Passo da Montagem

### 1. Placa-mãe e CPU
1. **Placa-mãe:** Verifique se é compatível com o gabinete e fixe-a usando os **standoffs** (espaçadores) para evitar contato direto com o metal do gabinete.
2. **CPU:** Alinhe cuidadosamente os marcadores de orientação da CPU com o soquete da placa-mãe e trave-a com firmeza.
3. **Pasta Térmica e Dissipador:** Aplique uma camada fina e uniforme de pasta térmica sobre a CPU. Fixe o dissipador apertando os parafusos em **lados opostos (em X)** e conecte o cabo da ventoinha na placa-mãe.

### 2. Memória RAM e Armazenamento (SSD)
1. **Memória RAM:** Localize os slots **DIMM**, alinhe o chanfro do pente de memória e pressione até ouvir um **clique** nas travas.
2. **SSD:** Encaixe o SSD na baia apropriada do gabinete e conecte-o à placa-mãe com um **cabo SATA** (que só encaixa em uma direção).

### 3. Ventoinha e Fonte de Alimentação
1. **Ventoinha do gabinete:** Fixe-a no encaixe traseiro e conecte o cabo na placa-mãe (geralmente identificado como `rear fan`).
2. **Fonte de Alimentação:** Instale a fonte com cuidado para não bater na placa-mãe, parafuse-a e organize os cabos.

### 4. Conectores, Placa de Vídeo e Testes
- **Alimentação:** Conecte o cabo principal de **24 pinos** na placa-mãe e o cabo de energia da **CPU**. *(Conectores **Molex** antigos ainda podem ser usados com adaptadores para dispositivos SATA).*
- **Cabos do gabinete:** Ligue os fios dos botões (Power/Reset) e LEDs na placa-mãe.
- **Placa de Vídeo:** Insira no slot **PCI Express (PCIe)** com pressão moderada até ouvir o clique da trava.

> [!NOTE]
> **Finalização:** Feche o gabinete, conecte monitor, teclado e mouse, e ligue o computador. Se aparecer uma mensagem indicando ausência de sistema operacional, significa que o hardware foi montado corretamente e está pronto para receber o sistema!
