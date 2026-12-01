# UC Sistemas Automatizados — Semana 08: Sistemas Supervisórios (HMI R-101)

## 🔗 1. Protótipo Interativo e Artefatos

* **Protótipo Navegável (HTML5 / Web HMI):** `./hmi_r101.html`
* **Dicionário de Tags (`.csv`):** `./testes/tags.csv`
* **Casos de Teste Executados (`.csv`):** `./testes/casos_teste.csv`

---

## 🎯 2. Escopo do Processo e Arquitetura de Telas

O sistema supervisório modela a operação do **Reservatório R-101**, instrumentado com transmissor de nível `LT-101` ($0$ a $100\%$), bomba de alimentação `P-101` e bomba de drenagem `P-102`, operando sob os modos `LOCAL`/`REMOTO` e `MANUAL`/`AUTO`.

### Mapa de Navegação (Bidirecional)

```text
[ Processo (Visão Geral) ] <---> [ Alarmes (Lista & Reconhecimento) ]
           ^
           |
           v
[ Manutenção (Diagnóstico & Matriz de Permissivos) ]
```

1. **Tela Processo:** Apresenta nível gráfico e numérico (`LT_101_PV` + `%`), indicador de qualidade (`GOOD`/`BAD`), estado real dos atuadores (`RUN`/`STOP`/`UNKNOWN`), modos de operação (`AUTO`/`MANUAL`, `REMOTO`/`LOCAL`), faixa superior com o alarme mais crítico, comandos com modal de confirmação específica para **Parar P-101** e painel de simulação de cenários (Normal $66\%$, Atenção H $78\%$, Crítico HH $92\%$, Falha `P-101` e Falha `COMM_PLC = 0`).
2. **Tela Alarmes:** Exibe lista cronológica com `Data/Hora`, `Prioridade`, `Fonte`, `Mensagem`, `Estado` (*Ativo Não Reconhecido*, *Reconhecido*, *Normalizado*) e `Ação Recomendada`, contemplando os alarmes `A01` a `A04` com função de reconhecimento.
3. **Tela Manutenção:** Mostra status de comunicação (`COMM_PLC`), *timestamp* da última atualização, matriz auditável de permissivos da `P-101` (`COMM_PLC = GOOD`, `MODO = REMOTO`, `NIVEL_OK = 1`, `EMG_OK = 1`, `P101_FAIL = 0`), histórico de último comando *versus* retorno de campo e controle de restrição por perfil de acesso.

---

## 🚨 3. Matriz de Alarmes e Regras de Apresentação

| ID | Tag / Condição | Prioridade | Mensagem na HMI | Ação Recomendada ao Operador |
| :---: | :--- | :---: | :--- | :--- |
| **A01** | `LT_101_PV >= 75%` (`ALM_H`) | Média | R-101 Nível Alto (H) — Atenção | Verificar vazão de entrada/saída e acompanhar tendência |
| **A02** | `LT_101_PV >= 90%` (`ALM_HH`) | Alta | R-101 HH Nível Alto — Não Reconhecido | Interromper enchimento (`P-101`) e drenar se permitido |
| **A03** | `P101_FAIL = 1` | Alta | Falha ativa na bomba P-101 | Parar sequência automática e acionar equipe de manutenção |
| **A04** | `COMM_PLC = 0` (`BAD`) | Alta | Falha de comunicação — comandos bloqueados | Validar enlace de rede/CLP; não confiar em leituras antigas |

---

## 🧪 4. Casos de Teste Executados (`T01` a `T05` e `P01`)

| ID | Cenário | Estímulo / Ação | Resultado Esperado | Resultado Obtido | Situação |
| :---: | :--- | :--- | :--- | :--- | :---: |
| **T01** | Condição normal | `PV = 66%`, `QUAL = GOOD`, `COMM_PLC = 1` | Normal; `P-101 RUN`; comandos disponíveis | `66% GOOD`, comandos ativos | PASSA |
| **T02** | Atenção nível H | `PV = 78%` ($\ge 75\%$), `QUAL = GOOD` | Alarme `A01` (Média) visível com orientação | `A01` exibido na lista e resumo | PASSA |
| **T03** | Alarme crítico HH | `PV = 92%` ($\ge 90\%$), `QUAL = GOOD` | `A02` (Alta) destacado com cor + texto + ícone | `A02` ativo sem ocultar `92%` | PASSA |
| **T04** | Falha de comunicação | `COMM_PLC = 0` (`QUAL = BAD`) | `PV` substituído por `---`, `UNKNOWN`, comandos bloqueados | `---` exibido e botões bloqueados | PASSA |
| **T05** | Parar P-101 | Clicar em **Parar P-101** | Modal específico; separa `CMD` enviado de `RUN = 0` | Confirmação e retorno separados | PASSA |
| **P01** | Navegação bidirecional | Percorrer Processo, Alarmes e Manutenção | Ida e retorno em 1 clique sem telas presas | Navegação completa validada | PASSA |

---

## ⚠️ 5. Decisões de Projeto e Limites do Protótipo

1. **Separação entre Controle e Supervisão:** Intertravamentos críticos (como a parada automática da bomba ao atingir nível $\ge 90\%$) residem deterministicamente no CLP; a HMI apenas apresenta estados, registra eventos e envia solicitações sujeitas à validação de permissivos.
2. **Distinção entre Comando (`CMD`) e Estado (`RUN`):** Acionar um botão na HMI gera apenas uma solicitação (`P101_CMD`); a interface aguarda o retorno real do processo (`P101_RUN`) para confirmar a mudança, evitando "comandos fantasmas".
3. **Redundância Visual e Qualidade de Dado:** Nenhum estado depende exclusivamente de cor (sempre acompanhado de texto e ícone). Sob `COMM_PLC = BAD`, valores numéricos são ocultados (`---`) para impedir decisões baseadas em dados desatualizados.
4. **Limites da Simulação:** O protótipo em HTML5 valida ergonomia, hierarquia visual (ISA-101), matriz de alarmes e fluxos de navegação em tempo real no navegador, não executando comunicação industrial física (OPC UA / Modbus) nem armazenamento histórico em banco de dados SCADA.

---

## 📚 6. Referências

* ISA. *ISA-101.01: Human Machine Interfaces for Process Automation Systems*.
* ISA. *ISA-18.2: Management of Alarm Systems for the Process Industries*.
* IEC. *IEC 62443: Industrial communication networks — Network and system security*.
