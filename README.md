# 🤖 UC Sistemas Automatizados — Portfólio de Engenharia e Entregas

![Status](https://img.shields.io/badge/Status-Conclu%C3%ADdo-2ea043?style=for-the-badge)
![Normas](https://img.shields.io/badge/Normas-IEC%2061131--3%20%7C%20IEC%2060848%20%7C%20ISA--101-0f4c81?style=for-the-badge)
![Ferramentas](https://img.shields.io/badge/Simula%C3%A7%C3%A3o-CircuitVerse%20%7C%20PLC%20Simulator%20%7C%20Draw.io-334155?style=for-the-badge)

Repositório dedicado ao versionamento, documentação técnica, modelagem e validação de projetos desenvolvidos ao longo da Unidade Curricular de **Sistemas Automatizados**. O acervo percorre toda a jornada da automação industrial moderna: da lógica combinacional e modelagem sequencial (GRAFCET) até a programação de CLPs em Ladder, desenvolvimento de interfaces supervisórias (HMI), arquitetura de redes industriais (PROFINET/Modbus/MQTT) e dossiê completo de integração, *startup* e manutenção.

---

## 📂 1. Mapa Completo do Repositório

| Pasta | Módulo / Projeto | Foco Técnico | Principais Artefatos |
| :--- | :--- | :--- | :--- |
| [**`A3 - Semáforo inteligente`**](./A3%20-%20Sem%C3%A1foro%20inteligente) | **Projeto Integrador A3** | Semáforo Inteligente | Documentação completa, lógica de controle e arquivos do projeto final A3 |
| [**`Semana 1`**](./Semana%201) | Fundamentos de Automação | Conceitos base e sistemas | Documentação e entregas iniciais da UC |
| [**`Semana 2`**](./Semana%202) | Instrumentação e Arquitetura | Sensores, atuadores e sinais | Atividades práticas e especificações da Semana 02 |
| [**`Semana 3`**](./Semana%203) | Modelagem de Sistemas | Estruturação lógica de processos | Documentação e modelagem da Semana 03 |
| [**`Semana 4`**](./Semana%204) | Sistemas Discretos e Lógica Combinacional | Álgebra booleana, portas lógicas e Ladder | Simulações (CircuitVerse + Ladder), tabelas-verdade e análise de mutação |
| [**`Semana 5`**](./Semana%205) | Sistemas Sequenciais e GRAFCET / SFC | Controle cíclico de semáforo (IEC 60848) | `semaforo_grafcet.drawio`, `semaforo_grafcet.png`, `cenarios_validacao.csv` e `LIMITES_E_MELHORIAS.md` |
| [**`Semana 6`**](./Semana%206) | CLP e Linguagem Ladder | Partida com selo e parada prioritária | Simulação Ladder, equações booleanas e `testes_ladder_s06.csv` |
| [**`Semana 7`**](./Semana%207) | Programação Sequencial de CLP | Temporizadores (`TON`), contadores (`CTU`) e bordas | Simulação Ladder, reset controlado e `validacao_sequencial_s07.csv` |
| [**`Semana 8`**](./Semana%208) | Sistemas Supervisórios (HMI R-101) | HMI de Alta Performance (ISA-101 / ISA-18.2) | Protótipo interativo `hmi_r101.html`, `dicionario_tags_r101.csv` e `validacao_hmi_r101.csv` |
| [**`Semana 9`**](./Semana%209) | Arquitetura de Redes Industriais | Zonas, VLANs, PROFINET, RS-485 e RSTP | `arquitetura_planta_s09.drawio`/`.pdf`, `planejamento_rede_s09.xlsx` e `validacao_rede_s09.csv` |
| [**`Semana 11`**](./Semana%2011) | **TP11 — Integração, Startup e Manutenção** | Célula de separação e transferência (`v1.0.0`) | Dossiê completo: Ladder, GRAFCET, HMI/MQTT, 66 testes, comissionamento e manutenção |

---

## 🔗 2. Central de Simulações Executáveis Online

Todos os circuitos digitais e programas de CLP podem ser abertos e testados diretamente no navegador, sem necessidade de instalação local:

| Semana | Descrição da Simulação | Plataforma | Acesso Direto |
| :---: | :--- | :--- | :---: |
| **Semana 04** | Portas lógicas (Alarme condicionado e Intertravamento de motores) | CircuitVerse | [Abrir Projeto](https://circuitverse.org/users/465690/projects/semana-4-5c746aa2-9e9b-4583-8093-5cb41722935c) |
| **Semana 04** | Partida condicionada, alarme e intertravamento em Ladder | PLC Simulator Online | [Abrir Simulação](https://app.plcsimulator.online/z2xooSzKiKEqykWJ5J0R) |
| **Semana 06** | Partida com selo, permissivos prioritários (`EMG_OK`, `OL_OK`, `STOP_OK`) e sinalizações | PLC Simulator Online | [Abrir Simulação](https://app.plcsimulator.online/lTdeTHANU9ZFeMeqxY8W) |
| **Semana 07** | Partida temporizada (`TON` 3 s), contagem por borda (`CTU` lote = 6) e reset seguro | PLC Simulator Online | [Abrir Simulação](https://app.plcsimulator.online/1qNLllgVXBDudVHQjGqR) |
| **Semana 11** | Célula completa de separação e transferência (`M1`, `A1`, `X0`–`X4`, manual/auto, falhas) | PLC Simulator Online | [Abrir Simulação](https://app.plcsimulator.online/urkflBCLkYo2YMsZPOFK) |

---

## 📘 3. Resumo Técnico das Principais Entregas

* **Semanas 01 a 03 — Base Conceitual e Modelagem:** Introdução à automação industrial, levantamento de sensores/atuadores, sinais discretos e estruturação inicial de sistemas automatizados.
* **Semana 04 — Lógica Combinacional:** Modelagem booleana com lógica positiva ($M = S \cdot G \cdot \neg E$), alarme condicionado à manutenção, arbitragem determinística entre motores com prioridade e análise de mutação para eliminação de falhas lógicas.
* **Semana 05 — GRAFCET / SFC:** Especificação sequencial cíclica de um semáforo veicular ($T_c = 21\text{ s}$) com inicialização segura em `E0` (`VERMELHO = 1`), exclusividade de saídas, validação de fronteiras temporais e documento técnico de limites e melhorias.
* **Semana 06 — CLP e Ladder:** Implementação de partida direta com selo e parada prioritária em série antes do ramo de retenção, garantindo ausência de religamento automático após falha térmica (`OL_OK`) ou emergência (`EMG_OK`).
* **Semana 07 — Programação Sequencial:** Uso de temporizador `TON` ($PT = 3\text{ s}$), detector de borda de subida para contagem unitária de peças em `CTU` ($PV = 6$) e bloqueio de *reset* enquanto a máquina estiver em marcha.
* **Semana 08 — Supervisório (HMI R-101):** Protótipo web interativo (`hmi_r101.html`) com navegação bidirecional entre **Processo**, **Alarmes** e **Manutenção**, modal de confirmação separando `CMD` de `RUN`, ocultação segura de leitura (`---`) sob `COMM_PLC = BAD` e matriz de permissivos com controle de perfil.
* **Semana 09 — Redes Industriais:** Arquitetura em 3 zonas (Supervisão VLAN 10, Célula A PROFINET Estrela VLAN 30 e Célula B Legado RS-485 Modbus RTU), backbone óptico redundante RSTP ($120\text{ m}$), matriz ponderada de protocolos, análise de SPOF e cálculo de ciclo serial ($243{,}75\text{ ms} < 500\text{ ms}$).
* **Semana 11 — TP11 (Dossiê Completo):** Integração de ponta a ponta de uma célula de separação e transferência com 40 tags padronizadas, 18 rungs Ladder, 66 casos de teste aprovados, 12 mutantes reprovados, telemetria unidirecional MQTT via gateway/DMZ, plano de comissionamento e árvore de diagnóstico de manutenção.
* **A3 — Semáforo Inteligente:** Projeto integrador da unidade curricular aplicando os conceitos de lógica, temporização, segurança e documentação técnica.

---

## 🧪 4. Metodologia de Validação e Qualidade

Todas as entregas práticas seguem critérios padronizados de engenharia e verificação:
1. **Lógica Positiva e *Fail-Safe*:** Sinais críticos de segurança (`E0_OK`, `G1_OK`, `STOP_OK`, `EMG_OK`, `OL_OK`) modelados com convenção NF (`0` = falha ou cabo rompido), garantindo transição imediata para o estado seguro.
2. **Testes Auditáveis em CSV:** Casos de teste estruturados com pré-condição, estímulo, resultado esperado, resultado obtido e status (`PASSA`), cobrindo operação nominal, fronteiras temporais e cenários de falha.
3. **Análise de Mutação:** Verificação de defeitos propositais (como `STOP_OK` dentro do ramo de selo ou `FAULT` acoplado ao `SAFE`) para comprovar a eficácia da suíte de testes.
4. **Separação entre Controle e Supervisão:** Intertravamentos críticos residem exclusivamente no CLP; a HMI e o canal MQTT atuam apenas em supervisão, diagnóstico e solicitações sujeitas a permissivos.

---

## 🛠️ 5. Como Abrir e Reproduzir os Artefatos

* **Simulações Web (CircuitVerse / PLC Simulator Online):** Clique diretamente nos links da Seção 2.
* **Protótipo HMI (`Semana 8/hmi_r101.html`):** Baixe o arquivo e abra em qualquer navegador moderno (Chrome, Edge, Firefox) para interagir com os cenários, alarmes e comandos.
* **Diagramas Editáveis (`.drawio`):** Abra no [diagrams.net (Draw.io)](https://app.diagrams.net/) selecionando *Abrir diagrama existente*.
* **Planilhas e Testes (`.csv` e `.xlsx`):** Podem ser visualizados diretamente na interface do GitHub ou abertos no Microsoft Excel, LibreOffice Calc ou Google Sheets.

---

## 📚 6. Normas Técnicas e Referências Gerais

* **IEC 61131-3:2025** — *Programmable controllers — Part 3: Programming languages.*
* **IEC 60848:2013** — *GRAFCET specification language for sequential function charts.*
* **ISO 12100:2010** — *Safety of machinery — General principles for design — Risk assessment and risk reduction.*
* **ISA-101.01 & ISA-18.2** — *Human Machine Interfaces for Process Automation Systems* e *Management of Alarm Systems.*
* **IEC 61158 / IEC 61784 / IEC 62443** — *Industrial communication networks (PROFINET/Fieldbus) and Network/System Security.*
* **NIST SP 800-82 Rev. 3** — *Guide to Operational Technology (OT) Security.*
* **CAMARGO, V. L. A.** *Elementos de automação.* São Paulo: Saraiva, 2014.
* **LAMB, F.** *Automação industrial na prática.* Porto Alegre: AMGH, 2015.
* **PETRUZELLA, F. D.** *Programmable Logic Controllers.* McGraw-Hill.
* **PRUDENTE, F.** *Automação industrial: PLC, programação e aplicações.* Rio de Janeiro: LTC.
