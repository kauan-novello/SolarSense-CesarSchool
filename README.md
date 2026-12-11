# SolarSense

[![CI](https://github.com/kauan-novello/SolarSense-CesarSchool/actions/workflows/ci.yml/badge.svg)](https://github.com/kauan-novello/SolarSense-CesarSchool/actions/workflows/ci.yml)
![ESP32](https://img.shields.io/badge/ESP32-FreeRTOS-E7352C)
![Python](https://img.shields.io/badge/Python-3.12-3776AB)
![React](https://img.shields.io/badge/React-TypeScript-61DAFB)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED)

Monitoramento não invasivo de usinas fotovoltaicas: uma ESP32 mede o ambiente ao lado dos painéis e lê o inversor, um modelo de aprendizado de máquina calcula quanto a usina deveria gerar com o clima de cada hora, e o dashboard compara o esperado com o real.

![Dashboard do SolarSense: resumo do desempenho da usina](docs/img/dashboard-resumo.png)

Quem tem uma usina pequena raramente sabe se ela está gerando o que deveria. O aplicativo do inversor mostra quanto foi gerado, mas não quanto era esperado para aquele dia, com aquele céu. Uma perda de 10% por sujeira ou por uma string com defeito se confunde com a variação do clima. O SolarSense responde a essa pergunta com dados de uma usina real de 36 kWp em Jaboatão dos Guararapes (PE).

O repositório reúne os projetos de duas disciplinas da CESAR School em torno do mesmo sistema:

1. **Sistemas Embarcados (SE)**: aquisição de dados IoT não invasiva do sistema fotovoltaico (ESP32 + MQTT + dashboard em tempo real).
2. **Aprendizado de Máquina (AM/ML1)**: previsão horária de energia, com MLflow, Airflow e Docker, usando os dados do SE e do inversor.

**Documentos:** [relatório de SE (CSBC)](docs/Projeto_Embarcados_Grupo8.pdf) · [relatório de AM (SBC)](reports/SolarSense_Relatorio_ML.pdf) · [esquemático](schematics/solarsense-esquematico.png) · [notebook de análise exploratória](notebooks/01_eda.ipynb)

## O que o SolarSense faz

### Monitoramento ao vivo

A ESP32 lê irradiância (LDR), temperatura, umidade, pressão e particulados, consulta o inversor por Modbus RTU e publica tudo por MQTT a cada 2 segundos, por IPv6 quando a rede oferece e por IPv4 quando não. O dashboard mostra as leituras no momento em que chegam, junto com o histórico por estação do ano.

![Aba de monitoramento: métricas do inversor e do ambiente em tempo real](docs/img/dashboard-monitoramento.png)

### Geração esperada × real

A cada hora, o modelo estima quanto a usina deveria ter gerado com o clima que fez e prevê as próximas horas a partir da previsão do tempo. Quando a geração real fica abaixo do esperado, a diferença aparece no gráfico e no indicador de desempenho.

![Geração real × esperada pelo modelo e previsão de geração](docs/img/dashboard-predicoes.png)

### Modelo de previsão

Cinco modelos (KNN, Árvore de Decisão, Random Forest, AdaBoost e MLP) são ajustados por Grid Search e comparados a um baseline físico (radiação × potência instalada × Performance Ratio), com validação que respeita a ordem do tempo. O campeão é escolhido pelo erro na validação temporal, nunca pelo teste. Números do retreino de 07/12/2026, no período de teste:

| Modelo | RMSE por hora | R² | Erro no total do dia |
|---|---|---|---|
| **Random Forest (campeão)** | **1,84 kWh** | **0,948** | **6%** |
| Baseline físico | 2,46 kWh | 0,908 | 8% |

O painel do modelo no dashboard lê essas métricas do MLflow e mostra também treino × validação (overfitting) e o resíduo por hora do dia:

![Painel do modelo: comparação dos cinco modelos e do baseline](docs/img/dashboard-modelo.png)

A análise completa (13 visualizações, tratamento dos dados e comparação das estratégias de validação) está no [notebook](notebooks/01_eda.ipynb) e no [relatório de AM](reports/SolarSense_Relatorio_ML.pdf).

### Pipeline de MLOps

O Airflow roda o pipeline de hora em hora (clima → base horária → energia esperada → previsão) e retreina os modelos toda segunda-feira. Cada treino fica registrado no MLflow com parâmetros, métricas, gráficos e o modelo; o campeão vai para o registro com o apelido `champion` e passa a ser usado nas previsões sem mudar código.

<img src="docs/img/mlflow.png" alt="Execuções de treino no MLflow" width="85%">

*MLflow: cada retreino com o baseline e os cinco modelos.*

<img src="docs/img/airflow.png" alt="DAGs do pipeline no Airflow">

*Airflow: pipeline horário e retreino semanal.*

### Alertas por e-mail

Quando a temperatura, a umidade, os particulados ou a temperatura do painel passam do limite, o dono da usina recebe um e-mail. Os detalhes estão em [Alertas por e-mail](#alertas-por-e-mail).

![Alertas recebidos na caixa de teste (Mailpit)](docs/img/alertas-mailpit.png)

## Arquitetura

```mermaid
flowchart LR
    ESP["ESP32 + sensores<br/>(Modbus no inversor)"] -- MQTT --> MQ["Mosquitto"]
    WS["weather-station<br/>(ESP virtual, Open-Meteo)"] -- MQTT --> MQ
    MQ --> BE["Backend<br/>(FastAPI)"]
    SG["sungrow-collector<br/>(API iSolarCloud)"] --> PG[("Postgres")]
    BE <--> PG
    AF["Airflow"] --> ML["ML<br/>(src/)"]
    ML <-->|"lê para treino,<br/>grava previsões"| PG
    ML --> MF["MLflow"]
    MF -->|"métricas do modelo"| BE
    BE -- REST --> FE["Frontend<br/>(React)"]
```

- **Embarcado** (`esp32-esp8266/`): firmware PlatformIO/Arduino. Lê os sensores e publica em `solarsense/{device_id}/readings`, onde `device_id` é o MAC da placa.
- **Backend** (`applications/backend/`): FastAPI + SQLAlchemy + Alembic. Ingere as leituras e o inversor pelo MQTT, expõe a API, envia alertas por e-mail e prevê cada hora nova com o modelo campeão.
- **sungrow-collector** (`applications/sungrow-collector/`): lê o inversor pela API iSolarCloud a cada 5 minutos.
- **weather-station** (`applications/weather-station/`): publica o clima horário da Open-Meteo no mesmo contrato MQTT da ESP, para a usina que ainda não tem placa instalada.
- **ML** (`src/`, `dags/`, `notebooks/`): cinco modelos (KNN, Árvore de Decisão, Random Forest, AdaBoost e MLP) comparados no MLflow contra um baseline físico; o campeão é registrado e usado nas previsões. O Airflow roda o pipeline horário e o retreino semanal.
- **Frontend** (`applications/frontend/`): React + Vite + TypeScript + Tailwind. `applications/frontend-mockup/` é o protótipo clicável com dados fictícios usado para validar a UX.

O dashboard é único para as duas disciplinas, já que o edital do AM/ML1 exige que ele mostre métricas do SE.

### Por que um monorepo

As duas disciplinas avaliam a organização do GitHub com base na estrutura sugerida em cada edital. O repositório é único, organizado em 4 entidades — Embarcado, Backend, ML e Frontend — acopladas por um Postgres compartilhado: o Backend e os coletores escrevem, o ML lê e grava previsões, e o Frontend fala apenas com a API do Backend. Os nomes de pasta seguem o que cada edital pede; as duas listas não colidem e convivem na raiz.

### Segurança elétrica

Nenhum componente do protótipo toca a fiação de potência, nem do lado CC (painéis) nem do lado CA (rede). A geração vem do próprio inversor: pela porta RS-485 (Modbus RTU), lida pela ESP32, e pela API iSolarCloud, lida pelo `sungrow-collector`.

## Como rodar

```bash
cp .env.example .env
docker compose up --build
```

O `docker compose` recusa subir enquanto faltar alguma variável obrigatória e informa qual é.

| Variável | Uso |
|---|---|
| `POSTGRES_PASSWORD` | senha do Postgres |
| `JWT_SECRET_KEY` | chave de assinatura da sessão (`openssl rand -hex 32`) |
| `MQTT_DEVICE_PASSWORD` | senha do usuário `device` do broker (ESP32 e weather-station) |
| `MQTT_BACKEND_PASSWORD` | senha do usuário `backend` do broker |
| `SOLARSENSE_SYSTEM_ID` | sistema usado pelo pipeline de ML e pelo coletor |
| `DATABASE_URL` | só para rodar `src/` ou o backend fora do Docker |

O coletor do inversor usa um arquivo próprio: `applications/sungrow-collector/.env`, a partir do `.env.example` da mesma pasta.

| Serviço | Porta | Observação |
|---|---|---|
| `mosquitto` | 1883 | broker MQTT, com autenticação |
| `postgres` | 5432 | |
| `backend` | 8000 | aplica as migrações ao iniciar |
| `mlflow` | 5000 | apenas em `localhost` |
| `airflow` | 8081 | apenas em `localhost` |
| `frontend` | 5173 | dashboard (nginx com o build do React; repassa `/api` para o backend) |
| `sungrow-collector`, `weather-station`, `ml` | — | sem porta exposta |

O dashboard fica em `http://localhost:5173`. O serviço `ml` roda um treino completo ao subir e termina; depois disso o Airflow cuida da inferência (de hora em hora) e do retreino (toda segunda-feira).

Para desenvolver o frontend com hot-reload, fora do Docker:

```bash
cd applications/frontend
npm install
npm run dev
```

Para desenvolver com hot-reload do backend e Jupyter Lab em `localhost:8888`:

```bash
docker compose -f docker-compose.yml -f docker-compose.dev.yml up --build
```

### Firmware

```bash
cd esp32-esp8266
pio run -e esp32dev-live -t upload
pio device monitor
```

Na primeira inicialização a placa abre a rede Wi-Fi `SolarSense-XXXX`. No portal, informe o Wi-Fi, o endereço do servidor, a porta, o usuário `device` e a senha definida em `MQTT_DEVICE_PASSWORD`. Para reabrir o portal, segure o botão BOOT por 3 segundos. Depois de salvar, a placa fica 10 minutos em modo de pareamento e aparece no app para ser vinculada a um sistema.

<details>
<summary><b>Ambientes do PlatformIO</b></summary>

| Ambiente | Uso |
|---|---|
| `esp32dev-live` | placa principal: LDR, BMP280, DHT11, ZPH02 e leitura do inversor por Modbus, publicação a cada 2 s |
| `esp32dev-inverter-sim` | segunda ESP32 fazendo o papel do inversor (escravo Modbus) |
| `esp32dev` | sensores reais, publicação a cada 15 s |
| `esp32dev-bench` | valores simulados, sem nenhum sensor ligado |
| `esp32dev-live-legacy` | mesmo que `esp32dev-live` no core Arduino 2.0.17, sem IPv6 (volta segura) |

Os ambientes usam o core Arduino 3.3 (plataforma pioarduino), exceto o `-legacy`. Os testes do protocolo Modbus rodam na placa: `pio test -e esp32dev-bench -f test_modbus_rtu`.

</details>

<details>
<summary><b>Tarefas do FreeRTOS</b></summary>

O firmware roda sobre FreeRTOS, com cinco tarefas fixadas no core de aplicação:

| Tarefa | Prioridade | Função |
|---|---|---|
| `mqtt` | 3 | única dona do cliente MQTT: conecta, mantém a conexão e publica o que sai da fila |
| `sensors` | 2 | lê os sensores a cada intervalo fixo (`vTaskDelayUntil`) e grava a última leitura na fila |
| `button` | 2 | acordada por uma interrupção (task notification) quando o botão BOOT é pressionado; confirma os 3 s e abre o portal |
| `inverter` | 2 | mestre Modbus: consulta o inversor a cada 10 s e grava a leitura em uma segunda fila |
| `wifi` | 1 | verifica o Wi-Fi a cada 5 s e reconecta se ele cair |

A fila guarda só a leitura mais recente (`xQueueOverwrite`), para que uma leitura velha nunca seja publicada com o horário de agora. Um mutex protege a porta serial, usada por todas as tarefas.

</details>

<details>
<summary><b>Console serial</b></summary>

Com a placa no USB (`pio device monitor`, 115200 baud), dá para configurar sem o portal:

| Comando | Efeito |
|---|---|
| `wifi <rede>` e `senha <senha>` | Wi-Fi (aplicado no `salvar`) |
| `mqtt <host>[:porta]` ou `mqtt [ipv6]:porta` | servidor MQTT principal |
| `mqtt-fallback <host>` | servidor alternativo em IPv4 |
| `mqtt-user <usuário>`, `mqtt-pass <senha>` | credenciais do broker |
| `status` | rede, IPs e servidor em uso |
| `salvar` | grava e reinicia |

</details>

<details>
<summary><b>Leitura do inversor (Modbus RTU)</b></summary>

A placa principal é mestre Modbus RTU (9600 8N1, escravo 1, função 0x04) e lê de uma vez os registradores 5003 a 5038 do Sungrow SG36CX-P2: energia do dia e total, temperatura interna, tensões e correntes MPPT, potência CC e CA, frequência e estado. O resultado vai para `solarsense/{device_id}/inverter` e aparece no dashboard com `source = modbus`.

Ligação com um módulo MAX485 (alimentado em 5 V): DI no GPIO26, DE e RE juntos no GPIO27 e RO no GPIO25 por um divisor 1 kΩ / 2 kΩ, porque o RO sai em 5 V. Na bancada, a segunda ESP32 gravada com `esp32dev-inverter-sim` responde com o mesmo mapa de registradores, seguindo uma curva solar comprimida em 10 minutos. Sem os módulos, as duas placas também se falam por UART direta (GPIO26 de uma no GPIO25 da outra, nos dois sentidos, e GND comum).

</details>

<details>
<summary><b>IPv6</b></summary>

A placa habilita IPv6 e pega endereço global por SLAAC. O servidor principal pode ser um endereço IPv6 (`mqtt [2804:…]:1883`). Se a rede não entregar IPv6 global em 15 s, ou se o principal não responder, a placa conecta no servidor alternativo em IPv4 (`mqtt-fallback`) e tenta voltar ao principal a cada 60 s. O IP usado vai no campo `device_ip` e aparece no dashboard. A rede do Docker Compose tem IPv6 habilitado.

</details>

Sem placa, o simulador publica no mesmo contrato:

```bash
cd applications/backend
MQTT_USERNAME=device MQTT_PASSWORD=... python scripts/simulate_esp32.py A1B2C3D48823 --pairing
```

### Circuito

![Esquemático de ligações do ESP32](schematics/solarsense-esquematico.png)

O arquivo vetorial está em [`schematics/solarsense-esquematico.svg`](schematics/solarsense-esquematico.svg). Os pinos seguem `esp32-esp8266/include/config.h`: LDR no GPIO36, BME280/BMP280 em I²C (GPIO21 e GPIO22), DHT11 no GPIO4, ZPH02 na UART2 (GPIO16), MAX485 no GPIO25 (RO), GPIO26 (DI) e GPIO27 (DE/RE), e o botão BOOT no GPIO0.

## Alertas por e-mail

O backend acompanha temperatura ambiente, umidade, particulados e temperatura do painel. Cada grandeza abre um episódio quando passa do limite e só o fecha quando volta abaixo do limite menos uma margem, para não disparar várias vezes com o valor oscilando. Um novo e-mail da mesma grandeza só sai depois de `ALERT_COOLDOWN_MIN` (30 min). O destinatário é o e-mail de cadastro do dono da usina.

| Grandeza | Limite | Margem |
|---|---|---|
| Temperatura ambiente | 40 °C | 2 °C |
| Umidade | 95 % | 3 % |
| Particulados | 20 % | 5 % |
| Temperatura do painel | 65 °C | 5 °C |

Os limites e o servidor SMTP (`SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASSWORD`, `SMTP_FROM`, `SMTP_STARTTLS`) vêm do `.env`; ver `.env.example`. Sem `SMTP_HOST`, nenhum e-mail é enviado.

Para testar sem conta de e-mail, use o Mailpit (caixa em `http://localhost:8025`):

```bash
docker compose -f docker-compose.yml -f docker-compose.dev.yml up -d mailpit
SMTP_HOST=mailpit SMTP_PORT=1025 SMTP_STARTTLS=false docker compose up -d --no-deps backend
cd applications/backend
python scripts/simulate_esp32.py <device_id> --temp 42 --umidade 97 --particulados 25 --count 3
```

## Segurança

- O broker não aceita conexões anônimas. O usuário `device` só publica em `solarsense/+/readings` e `solarsense/+/inverter`, e o usuário `backend` só lê desses tópicos (`infra/mosquitto/acl`). As senhas vêm do `.env` e o arquivo de senhas é gerado quando o container sobe.
- O firmware não carrega credenciais: Wi-Fi, servidor e usuário/senha do broker são informados no portal e ficam na NVS da placa.
- A sessão do app é um JWT em cookie `httpOnly`. Toda rota de sistema verifica o dono no servidor.
- O tráfego MQTT não usa TLS; o broker é pensado para a rede local da instalação.

## Testes

```bash
cd applications/backend && pip install -r requirements-dev.txt && pytest
cd applications/sungrow-collector && pip install -e ".[dev]" && pytest
cd applications/weather-station && pip install -e ".[dev]" && pytest
cd applications/frontend && npm ci && npx tsc -b && npm run lint
```

Os mesmos comandos, mais `ruff` e `mypy`, rodam no GitHub Actions a cada push (`.github/workflows/ci.yml`).

## Estrutura do repositório

```
├── docker-compose.yml        orquestração dos serviços
├── docker-compose.dev.yml    overrides de desenvolvimento
├── infra/                    configuração do Mosquitto, Postgres e Airflow
├── applications/
│   ├── backend/              SE — API, ingestão MQTT, alertas e inferência
│   ├── frontend/             dashboard
│   ├── frontend-mockup/      protótipo clicável com dados fictícios
│   ├── sungrow-collector/    coletor do inversor
│   └── weather-station/      ESP virtual com clima da Open-Meteo
├── esp32-esp8266/            SE — firmware
├── schematics/               SE — esquemático das ligações (SVG e PNG)
├── docs/                     SE — relatório final (CSBC) e do Check Point (PDF); imagens do README
├── reports/                  AM/ML1 — relatório final (SBC, PDF)
├── data/raw/                 AM/ML1 — dados do INMET usados na comparação
├── notebooks/                AM/ML1 — análise exploratória
├── src/                      AM/ML1 — features, treino e previsão
├── dags/                     AM/ML1 — pipeline no Airflow
├── Dockerfile                AM/ML1 — imagem de treino
└── requirements.txt          AM/ML1 — dependências Python
```

O edital do AM/ML1 sugere a estrutura abaixo; o próprio edital permite ajustes. Como o repositório é compartilhado com o SE, as pastas equivalentes ficam assim:

| Sugerido no edital do AM/ML1 | Neste repositório |
|---|---|
| `embedded/` | `esp32-esp8266/` (ESP32 físico) e `applications/weather-station/` (embarcado simulado) |
| `api/` | `applications/backend/` (API com as inferências) |
| `app/` | `applications/frontend/` (dashboard único, que também mostra as métricas do SE, como o edital pede) |
| `mlruns/` | `mlruns/server/` (banco e artefatos do servidor do MLflow; fora do git) |
| `data/`, `notebooks/`, `src/`, `dags/`, `reports/` | iguais |

## SE — Sistemas Embarcados

**Tema do edital:** Elétrica.

- **Relatório final (CSBC):** [`docs/Projeto_Embarcados_Grupo8.pdf`](docs/Projeto_Embarcados_Grupo8.pdf)
- **Relatório do Check Point:** [`docs/Relatorio_CheckPoint_SolarSense.pdf`](docs/Relatorio_CheckPoint_SolarSense.pdf)

Cronograma (SE 2026.2):
- 27/10 — definição da ideia
- 17/11 — Check Point
- 03/12 (23h59) — entrega de relatório + repositório
- 12/12 — apresentação na Mostra TechDesign

## AM/ML1 — Aprendizado de Máquina (Machine Learning I)

- **Autor:** Kauan Victório Novello de Souza ([@kauan-novello](https://github.com/kauan-novello))
- **Instituição:** CESAR School
- **Nome da solução:** SolarSense
- **Relatório:** [`reports/SolarSense_Relatorio_ML.pdf`](reports/SolarSense_Relatorio_ML.pdf)
- **Google Sites:** não se aplica; o site é um entregável do Projeto 6, que o autor não cursa.

O modelo estima a energia que a usina deveria gerar a cada hora a partir do clima (radiação, temperatura do ar, hora e época do ano). Comparar esse valor com a geração real do inversor mostra se a usina está rendendo o esperado. Os dados vêm de uma usina real de 36 kWp em Jaboatão dos Guararapes (PE).

- Dados: histórico do inversor (alvo) e clima horário da Open-Meteo nas coordenadas da usina (features); EDA em `notebooks/01_eda.ipynb`.
- Modelos: KNN, Árvore de Decisão, Random Forest, AdaBoost e Multilayer Perceptron, comparados via MLflow.
- Validação: holdout temporal, validação cruzada em série temporal e Grid Search.
- O dashboard inclui métricas do modelo e métricas do SE, servidas pela API do Backend.
- Instruções para executar: seção [Como rodar](#como-rodar).
