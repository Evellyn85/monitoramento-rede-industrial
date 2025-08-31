# Monitoramento de Rede Industrial com Prometheus, SNMP e Grafana

Este é um projeto acadêmico que implementa uma stack de monitoramento em tempo real para dispositivos de rede (simulados ou reais) utilizando o protocolo SNMP e ferramentas open-source. O sistema é totalmente conteinerizado com Docker para fácil replicação e portabilidade.

## 🚀 Arquitetura da Solução

* **Coleta de Dados:** Protocolo `SNMPv2c`
* **Agente SNMP:** `snmpd` (configurado no host ou em um dispositivo de rede)
* **Exporter:** `Prometheus SNMP Exporter` (traduz métricas SNMP para o formato Prometheus)
* **Armazenamento de Métricas:** `Prometheus` (banco de dados de séries temporais)
* **Sistema de Alertas:** `Prometheus Alertmanager` (recebe e gerencia alertas)
* **Visualização:** `Grafana` (criação de dashboards interativos)
* **Orquestração:** `Docker Compose` (gerencia todos os serviços em containers)

## ⚙️ Como Executar

1.  Certifique-se de que o **Docker** e o **Docker Compose** estão instalados na sua máquina.
2.  Clone este repositório: `git clone <URL_DO_SEU_REPO>`
3.  Navegue para a pasta do projeto: `cd <NOME_DA_PASTA>`
4.  Ajuste o IP do seu dispositivo SNMP no arquivo `prometheus/prometheus.yml`.
5.  Execute o comando para iniciar toda a stack em segundo plano:
    ```bash
    docker compose up -d
    ```

## 🖥️ Acessando os Serviços

Após a execução, os serviços estarão disponíveis nos seguintes endereços:

* **Grafana:** `http://localhost:3000` (usuário: admin, senha: admin)
* **Prometheus:** `http://localhost:9090`
* **Alertmanager:** `http://localhost:9093`
