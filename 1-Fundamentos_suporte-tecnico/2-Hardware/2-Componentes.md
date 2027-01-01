# 🔧 Componentes Principais do Computador

## 🧠 CPU (Processador)

A CPU funciona como uma calculadora extremamente poderosa que processa dados binários usando um **conjunto de instruções embutido** (como somar, subtrair e copiar dados). Todo programa é formado pela combinação dessas instruções simples.

### Fabricantes e Compatibilidade
- **Principais fabricantes:** Intel (ex: Core i7), AMD (ex: Athlon, Ryzen) e Qualcomm.
- **Soquete:** Ao escolher uma CPU, é obrigatório verificar se ela é compatível com o **soquete** da placa-mãe. Os principais tipos são **LGA** (pinos na placa-mãe) e **PGA** (pinos no processador).

### Arquitetura e Resfriamento
- **32 bits vs. 64 bits:** Indica a quantidade de dados que a CPU consegue processar por vez de forma eficiente (sistemas modernos usam 64 bits).
- **Resfriamento:** Como a CPU esquenta muito durante o uso, ela precisa de um **dissipador de calor** e uma **ventoinha (cooler)** para evitar superaquecimento.

---

## ⚡ Memória RAM

A RAM (*Random Access Memory*) é uma memória **volátil**, ou seja, **perde todos os dados quando o computador é desligado**. Para que qualquer programa seja executado, ele precisa ser carregado na RAM para que a CPU o acesse rapidamente.

### Tipos e Evolução
- **DRAM:** Tipo mais comum, que armazena bits em capacitores microscópicos.
- **DIMM:** Formato físico dos módulos (pentes) de memória usados em desktops, que variam em tamanho e número de pinos.
- **SDRAM:** Memória sincronizada com o clock do sistema para maior velocidade.
- **DDR SDRAM (*Double Data Rate*):** Versão mais rápida e eficiente, que evoluiu em gerações (**DDR1, DDR2, DDR3, DDR4, DDR5**).

> [!TIP]
> A **compatibilidade entre a RAM e a placa-mãe** é essencial. Um pente DDR4, por exemplo, não encaixa nem funciona em uma placa-mãe feita para DDR3.

---

## 🔌 Placa-mãe

A placa-mãe conecta todos os componentes internos e periféricos externos (mouse, teclado, monitor).

### Chipset: Northbridge e Southbridge
O **chipset** gerencia a comunicação interna da placa-mãe:
- **Northbridge:** Conecta componentes de alta velocidade, como **RAM** e **placa de vídeo**, à CPU. *(Em CPUs modernas, o Northbridge costuma vir integrado ao próprio processador).*
- **Southbridge:** Gerencia controladores mais lentos, como portas **USB**, áudio e **entrada/saída (I/O)**.

### Slots de Expansão e Fatores de Forma
- **PCI Express (PCIe):** Slots de expansão usados para adicionar placas extras, como **placas de vídeo** dedicadas.
- **Fator de Forma:** Define o tamanho físico da placa-mãe e quantos componentes cabem nela. O padrão mais comum é o **ATX**, com versões menores como **Mini-ITX** e **Nano-ITX** para gabinetes compactos.

---

## 💾 Armazenamento e Unidades de Dados

### Unidades de Medida
| Unidade | Equivalência | O que representa |
| :--- | :--- | :--- |
| **Bit** | `0` ou `1` | Menor unidade de informação |
| **Byte** | `8 bits` | Armazena aproximadamente 1 caractere |
| **Kilobyte (KB)** | `1.024 bytes` | Pequenos arquivos de texto |
| **Gigabyte (GB)** | `~1 bilhão de bytes` | Fotos, músicas, vídeos e sistemas |

### HDD vs. SSD
| Característica | HDD (*Hard Disk Drive*) | SSD (*Solid State Drive*) |
| :--- | :--- | :--- |
| **Como funciona** | Discos giratórios e braço mecânico (medido em **RPM**) | Microchips sem partes móveis |
| **Velocidade** | Mais lento | Muito mais rápido |
| **Resistência** | Sensível a quedas e impactos | Mais resistente a danos físicos |
| **Custo** | Mais barato por GB | Mais caro por GB |

### Interfaces de Conexão
- **SATA:** Comum em HDDs e SSDs tradicionais; permite troca a quente (*hot swappable*).
- **NVMe:** Interface muito mais rápida para SSDs modernos, conectada diretamente via barramento PCIe.

---

## 🔋 Fonte de Alimentação (PSU)

A energia da tomada é **Corrente Alternada (AC)**, que muda de direção constantemente. Como o computador usa **Corrente Contínua (DC)** de baixa voltagem, a fonte faz essa conversão.

```mermaid
flowchart LR
    TOMADA["🔌 Tomada (AC)"] --> FONTE["⚡ Fonte de Alimentação\n(Converte AC para DC)"]
    FONTE --> PLACA["🖥️ Placa-mãe e Componentes (DC)"]
```

### Conceitos Elétricos Essenciais
- **Voltagem (V):** É a "pressão" que empurra a eletricidade. Usar a voltagem errada pode queimar o equipamento.
- **Corrente / Amperagem (A):** É a quantidade de eletricidade que flui. Carregadores com maior amperagem carregam mais rápido.
- **Potência / Wattagem (W):** É o resultado de `Voltagem × Corrente`.

> [!WARNING]
> **Atenção à Potência:** Uma fonte com wattagem insuficiente não consegue alimentar o computador corretamente, causando desligamentos ou falhas. Saber diagnosticar e trocar fontes é uma habilidade-chave no suporte técnico.
