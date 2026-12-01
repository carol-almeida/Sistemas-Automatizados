# UC Sistemas Automatizados — Semana 07: Programação Sequencial de CLP

## 🔗 1. Simulação e Artefatos

* **Projeto Ladder (PLC Simulator Online):** [Abrir Simulação no PLC Simulator Online](https://app.plcsimulator.online/1qNLllgVXBDudVHQjGqR)
* **Planilha de Validação (`.csv`):** `./validacao_sequencial_s07.csv`

---

## 🏷️ 2. Mapeamento de Tags e Parâmetros

O projeto utiliza **lógica positiva**, em que o estado lógico `1` indica sinal ativo ou condição de segurança saudável (identificada pelo sufixo `_OK`):

| Tag / Bloco | Categoria | Estado Inicial | Parâmetro / Função no Processo |
| :--- | :--- | :---: | :--- |
| `START` | `BOOL` (Entrada) | `0` | Solicitação de partida com atraso temporizado |
| `STOP_OK` | `BOOL` (Entrada) | `1` | Permissivo de parada (`0` cancela a contagem e desliga saídas) |
| `EMG_OK` | `BOOL` (Entrada) | `1` | Permissivo de emergência (`0` inibe imediatamente qualquer atuação) |
| `SENSOR_PECA` | `BOOL` (Entrada) | `0` | Sensor de detecção de passagem de peça na esteira |
| `RESET_LOTE` | `BOOL` (Entrada) | `0` | Comando manual para zerar o acumulador de peças |
| `TON_START` | `TON` (Temporizador) | `PT = 3 s` (`3000 ms`) | Temporizador de atraso na energização para liberação do motor |
| `CTU_LOTE` | `CTU` (Contador) | `PV = 6` | Contador crescente responsável pelo controle de lote |
| `MOTOR_DELAY` | `BOOL` (Saída) | `0` | Energizada após $3\text{ s}$ contínuos de `START` com permissivos em `1` |
| `LOTE_OK` | `BOOL` (Saída) | `0` | Indicador de lote finalizado ($CV \ge 6$) |

---

## ⚙️ 3. Arquitetura Lógica e Regras de Prioridade

### 3.1. Temporização de Partida (`TON_START` e `MOTOR_DELAY`)

* **Condição de habilitação ($PT = 3\text{ s}$):**

$$
\text{TON\_START.IN} = \text{START} \cdot \text{STOP\_OK} \cdot \text{EMG\_OK}
$$

* **Condição de acionamento da saída:**

$$
\text{MOTOR\_DELAY} = \text{TON\_START.Q} \cdot \text{STOP\_OK} \cdot \text{EMG\_OK}
$$

* **Dinâmica:** A perda de qualquer permissivo (`STOP_OK = 0` ou `EMG_OK = 0`) ou a liberação de `START` antes ou depois dos $3\text{ s}$ zera instantaneamente o tempo decorrido ($ET = 0$) e desenergiza a saída ($Q = 0$).

### 3.2. Detecção de Borda na Contagem de Peças

Como um sensor óptico ou indutivo permanece acionado por múltiplos ciclos de varredura (*scan*), a contagem por nível geraria incrementos duplicados. Por isso, o contador `CTU_LOTE` é excitado por um detector de borda de subida ($0 \rightarrow 1$):

$$
\text{PULSO} = \text{SENSOR\_PECA} \cdot \neg \text{SENSOR\_ANT}
$$

Dessa forma, cada peça que cruza o sensor gera exatamente um incremento no acumulador ($CV$).

### 3.3. Reset Seguro com Prioridade

A zeragem do lote tem precedência sobre eventos simultâneos de contagem, porém só é liberada quando o equipamento está parado e sem falhas ativas:

$$
\text{RESET\_PERMITIDO} = \text{RESET\_LOTE} \cdot \text{STOP\_OK} \cdot \text{EMG\_OK} \cdot \neg \text{MOTOR\_DELAY}
$$

---

## 🧪 4. Matriz de Validação e Resultados

Os cenários abaixo (também disponíveis em `./validacao_sequencial_s07.csv`) validam a temporização, a contagem por borda, o reset condicionado e a prioridade de parada/emergência:

| ID | Estado Inicial | Evento Aplicado | Comportamento Esperado | Resultado Obtido | Status |
| :---: | :--- | :--- | :--- | :--- | :---: |
| **T01** | `TON` zerado (`START = 0`) | Manter `START = 1` por $2{,}0\text{ s}$ ($< 3\text{ s}$) | $ET < PT$, `Q = 0`, `MOTOR_DELAY = 0` | `MOTOR_DELAY = 0` | PASSA |
| **T02** | `TON` zerado, permissivos = `1` | Manter `START = 1` por $3{,}0\text{ s}$ ($\ge 3\text{ s}$) | $ET \ge PT$, `Q = 1`, `MOTOR_DELAY = 1` | `MOTOR_DELAY = 1` | PASSA |
| **T03** | `TON` em curso ($ET = 1{,}5\text{ s}$) | Abrir parada (`STOP_OK = 0`) | $ET = 0$, `Q = 0`, `MOTOR_DELAY = 0` | `MOTOR_DELAY = 0` | PASSA |
| **T04** | `MOTOR_DELAY = 1` (`Q = 1`) | Acionar emergência (`EMG_OK = 0`) | $ET = 0$, `Q = 0`, `MOTOR_DELAY = 0` | `MOTOR_DELAY = 0` | PASSA |
| **T05** | Emergência liberada, `START = 0` | Restaurar `EMG_OK = 1` sem acionar `START` | Sem religamento (`MOTOR_DELAY = 0`) | `MOTOR_DELAY = 0` | PASSA |
| **C01** | $CV = 0$, permissivos = `1` | Transição $0 \rightarrow 1$ mantida em `SENSOR_PECA` | $CV = 1$ (apenas um incremento por borda) | `CV = 1` | PASSA |
| **C02** | $CV = 5$, permissivos = `1` | 6ª transição $0 \rightarrow 1$ em `SENSOR_PECA` | $CV = 6$ e `LOTE_OK = 1` | `CV = 6`, `LOTE_OK = 1` | PASSA |
| **R01** | $CV = 6$, `MOTOR_DELAY = 0` | Acionar `RESET_LOTE = 1` com máquina parada | $CV = 0$ e `LOTE_OK = 0` | `CV = 0`, `LOTE_OK = 0` | PASSA |
| **R02** | $CV = 6$, `MOTOR_DELAY = 1` | Acionar `RESET_LOTE = 1` com máquina em marcha | Reset bloqueado ($CV$ permanece em `6`) | `CV = 6` | PASSA |

---

## ⚠️ 5. Tradução GRAFCET $\rightarrow$ Ladder e Limitações do Simulador

1. **Correspondência entre Etapas e Memórias (IEC 60848 $\rightarrow$ IEC 61131-3):** Em processos sequenciais com múltiplas etapas (por exemplo, *E0 Transportar*, *E1 Encher* e *E2 Liberar*), cada etapa é implementada por um bit interno exclusivo, utilizando instruções de *SET* para ativar a etapa seguinte e *RESET* para desativar a anterior. As bobinas de atuação (`M_EST`, `Y_VALV`) ficam condicionadas ao bit da etapa correspondente em série com os permissivos de segurança (`STOP_OK` e `EMG_OK`).
2. **Restrições do Ambiente Web:** A resolução do temporizador `TON` e a captura de bordas estão sujeitas ao tempo de varredura (*scan time*) do simulador no navegador. Além disso, o corte lógico das saídas por `EMG_OK = 0` valida apenas o algoritmo do CLP, não substituindo dispositivos físicos de segurança (relés/CLPs de segurança certificados e avaliação de risco segundo a ISO 12100).

---

## 📚 6. Referências

* IEC. *IEC 61131-3:2025 — Programmable controllers — Part 3: Programming languages*.
* IEC. *IEC 60848:2013 — GRAFCET specification language for sequential function charts*.
* PETRUZELLA, F. D. *Programmable Logic Controllers*. McGraw-Hill.
* PLC SIMULATOR ONLINE. *Documentation: timers, counters and Ladder elements*. Disponível em: [https://plcsimulator.online/docs/](https://plcsimulator.online/docs/).
