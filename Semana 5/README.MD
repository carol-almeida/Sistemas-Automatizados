# UC Sistemas Automatizados — Semana 05: Sistemas Sequenciais e GRAFCET/SFC

## 🎯 1. Objetivo e Artefatos Entregues

Modelar, documentar e validar por percurso manual o comportamento sequencial cíclico de um semáforo veicular utilizando a notação **GRAFCET (IEC 60848)** no diagrams.net.

* **Arquivo-fonte editável (`.drawio`):** `./semaforo_grafcet.drawio`
* **Evidência visual exportada (`.png`):** `./semaforo_grafcet.png`
* **Tabela auditável de cenários (`.csv`):** `./cenarios_validacao.csv`

---

## 📐 2. Convenções, Hipóteses e Critérios de Segurança

1. **Etapa Inicial Inequívoca (`E0`):** Representada por quadrado duplo ($X_0 = 1$ na inicialização). O sistema inicia obrigatoriamente em `VERMELHO = 1`, assegurando que o tráfego permaneça retido até que o ciclo completo seja estabelecido.
2. **Exclusividade das Ações:** Cada etapa energiza exatamente uma saída luminosa (`VERMELHO`, `VERDE` ou `AMARELO`), mantendo as demais em `0` enquanto a etapa estiver ativa.
3. **Origem e Unidade das Temporizações:** Os temporizadores iniciam a contagem no exato instante em que a respectiva etapa é ativada, com unidade expressa em segundos ($\text{s}$).
4. **Tempo Nominal de Ciclo ($T_c$):**

$$
T_c = t_{E0} + t_{E1} + t_{E2} = 8\text{ s} + 10\text{ s} + 3\text{ s} = 21\text{ s}
$$

Capacidade teórica nominal:

$$
\frac{3600\text{ s}}{21\text{ s}} \approx 171{,}4\text{ ciclos/hora}
$$

---

## 🔄 3. Especificação Estrutural do GRAFCET

### 3.1. Tabela de Etapas e Ações

| Etapa | Tipo | Situação Operacional | Ação Associada (`= 1`) | Saídas Inativas (`= 0`) |
| :---: | :--- | :--- | :---: | :--- |
| **E0** | Inicial (borda dupla) | Sinal fechado (retenção) | `VERMELHO = 1` | `VERDE = 0`, `AMARELO = 0` |
| **E1** | Normal | Sinal aberto (circulação) | `VERDE = 1` | `VERMELHO = 0`, `AMARELO = 0` |
| **E2** | Normal | Atenção / transição para parada | `AMARELO = 1` | `VERMELHO = 0`, `VERDE = 0` |

### 3.2. Tabela de Transições e Receptividades

| Transição | Evolução (De $\rightarrow$ Para) | Receptividade | Condição de Disparo |
| :---: | :---: | :--- | :--- |
| **T0** | `E0` $\rightarrow$ `E1` | $t(E0) \ge 8\text{ s}$ ($X_0$ ativa por $8\text{ s}$) | `E0` ativa e temporizador atingir $8{,}0\text{ s}$ |
| **T1** | `E1` $\rightarrow$ `E2` | $t(E1) \ge 10\text{ s}$ ($X_1$ ativa por $10\text{ s}$) | `E1` ativa e temporizador atingir $10{,}0\text{ s}$ |
| **T2** | `E2` $\rightarrow$ `E0` | $t(E2) \ge 3\text{ s}$ ($X_2$ ativa por $3\text{ s}$) | `E2` ativa e temporizador atingir $3{,}0\text{ s}$ (fecha o ciclo) |

---

## 🖼️ 4. Diagrama GRAFCET (Evidência Visual)

![Diagrama GRAFCET do Semáforo Veicular](./semaforo_grafcet.png)

---

## 🧪 5. Percurso Manual e Tabela de Cenários de Teste

Validação cobrindo inicialização segura, fronteiras temporais (imediatamente antes e no instante exato de disparo) e condição de falha (ver arquivo `./cenarios_validacao.csv`):

| ID | Cenário Testado | Etapa Atual | Tempo / Evento Aplicado | Transição | Próxima Etapa | VERMELHO | VERDE | AMARELO | Situação |
| :---: | :--- | :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **CT01** | Inicialização segura | — | $t = 0{,}0\text{ s}$ (Power-on / Reset) | Inicial | `E0` | `1` | `0` | `0` | PASSA |
| **CT02** | Fronteira antes de T0 | `E0` | $7{,}9\text{ s}$ ($< 8{,}0\text{ s}$) | Nenhuma | `E0` | `1` | `0` | `0` | PASSA |
| **CT03** | Limite exato de T0 | `E0` | $8{,}0\text{ s}$ ($\ge 8{,}0\text{ s}$) | `T0` | `E1` | `0` | `1` | `0` | PASSA |
| **CT04** | Fronteira antes de T1 | `E1` | $9{,}9\text{ s}$ ($< 10{,}0\text{ s}$) | Nenhuma | `E1` | `0` | `1` | `0` | PASSA |
| **CT05** | Limite exato de T1 | `E1` | $10{,}0\text{ s}$ ($\ge 10{,}0\text{ s}$) | `T1` | `E2` | `0` | `0` | `1` | PASSA |
| **CT06** | Fronteira antes de T2 | `E2` | $2{,}9\text{ s}$ ($< 3{,}0\text{ s}$) | Nenhuma | `E2` | `0` | `0` | `1` | PASSA |
| **CT07** | Limite exato de T2 | `E2` | $3{,}0\text{ s}$ ($\ge 3{,}0\text{ s}$) | `T2` | `E0` | `1` | `0` | `0` | PASSA |
| **CT08** | Falha de timer em E1 | `E1` | Timer travado em $t < 10{,}0\text{ s}$ | Nenhuma | `E1` | `0` | `1` | `0` | PASSA |

---

## 📚 6. Referências

* IEC. *IEC 60848:2013 — GRAFCET specification language for sequential function charts*.
* IEC. *IEC 61131-3:2025 — Programmable controllers — Part 3: Programming languages*.
* LAMB, F. *Industrial Automation: Hands-On*. McGraw-Hill, 2013.
* PRUDENTE, F. *Automação Industrial — PLC: Programação e Aplicações*. Rio de Janeiro: LTC.
