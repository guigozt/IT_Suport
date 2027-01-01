# 📱 Dispositivos Móveis, Baterias e Periféricos

## 📲 Características dos Dispositivos Móveis

Dispositivos móveis são computadores portáteis alimentados por bateria. Podem ser:
- **Uso geral:** Smartphones e tablets.
- **Especializados:** Monitores de fitness (smartwatches) e leitores digitais (e-readers).

### Arquitetura Integrada (SoC)
Para economizar espaço e energia, componentes como **CPU, RAM e armazenamento** costumam ser soldados na placa-mãe ou integrados em um único chip chamado **SoC (*System on a Chip*)**.

### Conectividade, Sistema e Privacidade
- **Periféricos:** Conectam-se principalmente via **Bluetooth** ou cabos. Um dispositivo móvel também pode atuar como periférico de outro computador.
- **Conectores:** Podem ser padrão (como USB-C) ou proprietários (comuns em aparelhos à prova d'água ou marcas específicas).
- **Sistemas Operacionais:** Otimizados para alto desempenho com baixo consumo de bateria.

> [!IMPORTANT]
> **Privacidade e BYOD:** Em ambientes corporativos **BYOD (*Bring Your Own Device* — Traga seu próprio dispositivo)**, o técnico deve ter cuidado redobrado para respeitar a privacidade dos dados pessoais do usuário.

---

## 🔋 Baterias Recarregáveis e Carregamento

Dispositivos móveis usam baterias recarregáveis que podem ser carregadas por cabos, bases (*docks*) ou carregamento sem fio.

- **Ciclo de vida:** Medido em ciclos completos de carga e descarga. Com o tempo, a bateria envelhece, demora mais para carregar e segura menos carga.
- **Circuito de carregamento:** Gerencia a entrada de energia, convertendo-a para o nível seguro que a bateria suporta.

> [!CAUTION]
> **Segurança com Baterias:**
> - Sempre use o **carregador correto** para evitar danos ao aparelho ou à bateria.
> - **Temperaturas extremas** podem danificar a bateria e causar **inchaço, ruptura ou incêndio**.
> - Alguns dispositivos reduzem o desempenho de propósito para preservar baterias antigas até que sejam substituídas.

---

## 🔌 Periféricos, USB e Padrões de Vídeo

**Periféricos** são dispositivos externos (mouse, teclado, monitor) que adicionam funcionalidades ao computador.

### Padrão USB (*Universal Serial Bus*)
É a conexão mais usada para periféricos. A velocidade é medida em **megabits por segundo (Mb/s)** *(lembrando que 1 byte = 8 bits)*.

| Versão USB | Cor Comum da Porta | Destaque |
| :--- | :--- | :--- |
| **USB 2.0** | ⚫ Preta | Velocidade básica, amplamente compatível |
| **USB 3.0** | 🔵 Azul | Muito mais rápida para transferência de dados |
| **USB 3.1** | 🟢 Azul-petróleo (*Teal*) | Ainda mais veloz |
| **USB Tipo-C** | 🔄 Reversível | Padrão mais moderno; transmite **dados, vídeo e energia** |

> [!TIP]
> **Retrocompatibilidade:** Portas USB são retrocompatíveis. Você pode ligar um dispositivo USB 2.0 em uma porta USB 3.0, mas ele funcionará na velocidade do USB 2.0.

### Padrões de Vídeo Comuns
| Padrão | O que transmite |
| :--- | :--- |
| **DVI** | Somente **vídeo** |
| **HDMI** | **Áudio e vídeo** juntos |
| **DisplayPort** | **Áudio e vídeo** juntos (muito comum em monitores de alta performance) |
