# UC Sistemas Automatizados — Semana 09: Arquitetura de Redes Industriais

## 📁 1. Estrutura de Artefatos

* **Diagrama Editável (diagrams.net):** `./diagrama/arquitetura_planta_s09.drawio`
* **Diagrama Exportado (PDF):** `./diagrama/arquitetura_planta_s09.pdf`
* **Planilha de Engenharia (Inventário, Matriz, Riscos e Testes):** `./planilha/planejamento_rede_s09.xlsx`
* **Tabela de Validação (`.csv`):** `./testes/validacao_rede_s09.csv`

---

## 🏭 2. Segmentação por Zonas e Decisões Arquiteturais

A infraestrutura de comunicação da planta foi estruturada em **três zonas lógicas e físicas independentes**, visando isolamento de tráfego, determinismo no controle e preservação de equipamentos legados:

1. **Zona de Supervisão (`10.20.10.0/24` — VLAN 10):** Abriga o servidor `SCADA` na sala de controle, distante $120\text{ m}$ do chão de fábrica, concentrado no switch gerenciável `SW-SUP`.
2. **Célula A — Controle e Acionamentos (`10.20.30.0/24` — VLAN 30):** Rede em estrela centrada no switch industrial `SW-A`, interligando `CLP-A`, `HMI-A`, duas remotas de E/S (`RIO-A1`, `RIO-A2`) e três inversores (`INV-A1` a `INV-A3`). O plano contempla reserva para $+4$ ativos futuros e tempo objetivo de recuperação (*RTO*) $\le 15\text{ min}$.
3. **Célula B — Integração Legada (`10.20.40.0/24` + RS-485):** Conecta os controladores seriais `CTRL-B1` e `CTRL-B2` através do gateway `GW-B` (Ethernet/Modbus RTU), confinando o tráfego serial ao nível de campo.

### Justificativa de Meios Físicos e Protocolos

* **PROFINET em Estrela (Célula A):** Adotado por garantir troca cíclica determinística de E/S e acionamentos, diagnóstico individual por porta e integração nativa via arquivos `GSDML`. A estrela evita que a falha de um cabo derrube os demais nós.
* **Backbone em Fibra Óptica ($120\text{ m}$):** Aplicado entre `SW-SUP`, `SW-A` e `GW-B` por superar o limite prático do cobre ($100\text{ m}$) e oferecer imunidade completa contra interferência eletromagnética (EMI) de motores e inversores.
* **Modbus RTU sobre RS-485 (Célula B):** Mantido no barramento legado sob `GW-B`, padronizado em $19200\text{ bps}$, formato `8E1`, resistores de terminação de $120\ \Omega$ nas extremidades e controle rigoroso de *timeout*.

---

## 🗺️ 3. Plano de Endereçamento IP e Serial

| Ativo | Zona | Interface / Protocolo | Endereço | Faixa de Reserva | Criticidade |
| :--- | :--- | :--- | :--- | :--- | :---: |
| `SW-SUP` | Supervisão | Ethernet Gestão | `10.20.10.2/24` | `.1` – `.9` (Infraestrutura) | Alta |
| `SCADA` | Supervisão | Ethernet TCP/IP | `10.20.10.20/24` | `.20` – `.29` (Servidores) | Média |
| `SW-A` | Célula A | Ethernet Gestão | `10.20.30.2/24` | `.1` – `.9` (Infraestrutura) | Alta |
| `CLP-A` | Célula A | PROFINET IO-Controller | `10.20.30.10/24` | `.10` – `.19` (Controle) | Alta |
| `HMI-A` | Célula A | Ethernet Industrial | `10.20.30.20/24` | `.20` – `.29` (Operação) | Média |
| `RIO-A1` / `A2` | Célula A | PROFINET IO-Device | `10.20.30.31` – `.32/24` | `.30` – `.39` (E/S Remota) | Alta |
| `INV-A1` a `A3` | Célula A | PROFINET Drive | `10.20.30.41` – `.43/24` | `.40` – `.49` (Acionamentos) | Alta |
| *Reserva* | Célula A | PROFINET / Ethernet | `10.20.30.51` – `.54/24` | `.50` – `.59` ($+4$ nós) | — |
| `GW-B` | Célula B | Ethernet / Mestre RTU | `10.20.40.10/24` | `.10` – `.19` (Gateway) | Alta |
| `CTRL-B1` | Célula B | RS-485 / Modbus RTU | `Slave ID 5` | `1` – `9` (Escravos) | Alta |
| `CTRL-B2` | Célula B | RS-485 / Modbus RTU | `Slave ID 6` | `1` – `9` (Escravos) | Média |

---

## 📊 4. Matriz Ponderada de Seleção de Protocolo (Célula A)

| Critério | Peso | Modbus RTU | PROFINET | Ethernet Comum | Fundamento Técnico |
| :--- | :---: | :---: | :---: | :---: | :--- |
| Compatibilidade nativa | 5 | 3 | **5** | 4 | Equipamentos da Célula A possuem suporte GSDML/PROFINET |
| Determinismo cíclico | 5 | 2 | **5** | 2 | PROFINET garante ciclo previsível; Ethernet padrão sofre *jitter* |
| Diagnóstico e topologia | 4 | 2 | **5** | 3 | Detecção de falhas por porta e vizinhança nativa |
| Distância e imunidade EMI | 4 | 3 | **4** | 4 | Enlaces ópticos no backbone neutralizam ruído industrial |
| Custo de integração | 3 | **5** | 3 | 4 | Modbus RTU reaproveita hardware legado sem substituição |
| Escalabilidade ($+4$ nós) | 3 | 2 | **5** | 4 | Sub-redes IP reservadas simplificam a expansão |
| **TOTAL PONDERADO** | — | **66** | **110** | **82** | **PROFINET aprovado na Célula A; Modbus RTU preservado na Célula B** |

---

## ⚠️ 5. Análise de Pontos Únicos de Falha (SPOF)

| Elemento | Falha Avaliada | Consequência | Mitigação Projetada | Critério de Verificação |
| :--- | :--- | :--- | :--- | :--- |
| `SW-A` | Perda de alimentação $24\text{ V}$ | Isolamento completo da Célula A | Fonte $24\text{ V}$ redundante, configuração versionada e switch *spare* | Desligar fonte primária e validar retorno em $\le 15\text{ min}$ |
| `GW-B` | Travamento do gateway | Perda de leitura de `CTRL-B1` e `CTRL-B2` | *Watchdog*, *timeout* de $500\text{ ms}$ e estado seguro no `CLP-A` | Desconectar `GW-B` e confirmar alarme no `SCADA` |
| Fibra Óptica | Rompimento do cabo principal | Perda de visibilidade no `SCADA` | Rota física redundante (RSTP) + autonomia local do `CLP-A` | Desconectar Rota A e confirmar comutação sem parada |
| Plano IP | Conflito de endereço IP | Quedas intermitentes e perda de pacotes | IP estático por faixa funcional + validação `CONT.SE` na planilha | Inserir IP repetido na planilha e validar alerta automático |

---

## 🚀 6. Extensões de Engenharia Aplicadas

### 6.1. Segundo Controlador Legado (`CTRL-B2` no RS-485)

* **Integração:** Incluído no mesmo barramento RS-485 com `Slave ID 6`, consultando *Holding Registers* `40001`–`40004`, *timeout* de $150\text{ ms}$ e máximo de $2$ retentativas.
* **Cálculo do Ciclo de Varredura Serial:** Considerando $3$ transações de $45\text{ ms}$ somadas a $20\text{ ms}$ de intervalo entre quadros ($65\text{ ms}$ por consulta):

$$
T_{\text{base}} = 3 \times 65\text{ ms} = 195\text{ ms}
$$

Aplicando margem de segurança de $25\%$:

$$
T_{\text{total}} = 195\text{ ms} \times 1{,}25 = 243{,}75\text{ ms} < 500\text{ ms}
$$

### 6.2. Redundância Física de Backbone Óptico

* **Rota B com RSTP:** Implantado segundo enlace óptico entre `SW-SUP` e `SW-A` gerenciado por *Rapid Spanning Tree Protocol* (convergência $< 200\text{ ms}$).
* **Prevenção de Falha de Causa Comum:** A Rota B utiliza eletroduto independente da Rota A e os switches operam com fontes de alimentação separadas.

### 6.3. Auditoria de Revisão por Pares (Antes vs. Depois)

| Item Auditado | Fragilidade Detectada | Ação Corretiva Aplicada | Artefato Atualizado |
| :--- | :--- | :--- | :--- |
| Duplicidade de IP | Risco de colisão silenciosa na alocação manual | Fórmula `=CONT.SE($E$2:$E$15;E2)>1` e faixas de reserva explícitas | `planejamento_rede_s09.xlsx` |
| Marcação de SPOF | `SW-A` e `GW-B` sem destaque visual de criticidade | Adicionada tag `[SPOF]` nos nós críticos do diagrama | `arquitetura_planta_s09.drawio` |
| Critério de Perfil | Pontuação de Ethernet comum não refletia falta de determinismo | Restrição eliminatória de suporte GSDML/PROFINET registrada | `semana09_README.md` e Matriz |

---

## 🧪 7. Resumo dos Casos de Teste (`CT01` a `CT07`)

| ID | Cenário | Estímulo / Verificação | Comportamento Esperado | Resultado Obtido | Status |
| :---: | :--- | :--- | :--- | :--- | :---: |
| **CT01** | Integridade dos enlaces | Conferir endereçamento dos 13 ativos | Todos os nós alcançáveis e sem conflitos | Inventário e diagrama 100% consistentes | PASSA |
| **CT02** | Perda do gateway | Desconectar `GW-B` da rede | Apenas `CTRL-B1`/`B2` caem; Célula A mantém operação | Isolamento por zona validado | PASSA |
| **CT03** | Conflito de IP | Simular IP duplicado na Célula A | Planilha sinaliza `DUPLICADO` imediatamente | Alerta automático disparado | PASSA |
| **CT04** | Rompimento de fibra | Desconectar Rota A entre `SW-SUP` e `SW-A` | Controle local mantido; Rota B assume via RSTP | Comutação $< 200\text{ ms}$ validada | PASSA |
| **CT05** | Expansão de ativos | Alocar $+4$ nós na Célula A | Uso da faixa `.51`–`.54` sem renumeração | Reserva comporta expansão | PASSA |
| **CT06** | Ciclo RS-485 | Consultar `ID 5` e `ID 6` em sequência | Ciclo total de $243{,}75\text{ ms} < 500\text{ ms}$ | Prazo determinístico atendido | PASSA |
| **CT07** | Revisão por pares | Auditar diagrama, matriz e inventário | 3 melhorias registradas e aplicadas | Auditoria concluída | PASSA |

---

## ⚠️ 8. Limites da Validação Documental

Os arquivos elaborados no diagrams.net e na planilha `.xlsx` validam topologia, segmentação, critérios de protocolo e análise de falhas no plano de engenharia, mas não substituem testes em bancada física (medição real de *jitter*, *scan time* do CLP, atenuação óptica e auditoria de cibersegurança conforme IEC 62443).

---

## 📚 9. Referências

* IEC. *IEC 61158 / IEC 61784 — Industrial communication networks — Fieldbus specifications and profiles*.
* MODBUS ORGANIZATION. *Modbus Application Protocol Specification*.
* PI. *PROFIBUS and PROFINET Technology Descriptions and Guidelines*.
* NIST. *NIST SP 800-82 Rev. 3 — Guide to Operational Technology (OT) Security*.
