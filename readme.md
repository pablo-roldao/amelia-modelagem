# Robô Assistente: Modelo de Rede de Petri Colorida
Este repositório contém um modelo de **Rede de Petri Colorida (CPN)** para um projeto de assistente robótico, desenvolvido no CPN IDE. O objetivo é simular e validar o comportamento de um sistema de monitoramento de saúde, garantindo a segurança e o bem-estar do usuário.

## Visão Geral do Sistema
O modelo representa o fluxo de controle e dados de um robô assistente que integra funcionalidades de monitoramento de saúde. A estrutura geral do robô pode ser visualizada na página de orquestração abaixo.
![Módulo de orquestramento](images/orquestramento.png)


## Funcionalidades Principais
O modelo foi dividido em módulos para organizar as diferentes funções do robô, cada uma focada em uma área de monitoramento e interação com o usuário.

### Gerenciamento de Medicação
Este módulo permite ao robô adicionar e remover lembretes de medicação, monitorar o horário atual e disparar notificações. O modelo simula as interações do usuário, que pode confirmar a ingestão, adiar o lembrete ou ignorá-lo. Em casos de múltiplos adiamentos ou falta de resposta, um alerta é enviado para um responsável.
![Módulo de medicação](images/medicacao-1.png)
![Módulo de medicação](images/medicacao-2.png)

### Detecção de Parada Cardiorrespiratória (PCR)
Este módulo monitora dados vitais por meio de sensores (ECG e respiração) para diagnosticar uma condição de PCR. A condição é definida pela combinação de "Assistolia" no ECG e "Ausente" na respiração. Em caso de detecção, o robô reage de duas maneiras, dependendo da presença de alguém por perto:
1. Com alguém por perto: O robô fornece instruções de Reanimação Cardiopulmonar (RCP).
2. Sem ninguém por perto: O robô ativa um modo de guia e notifica os serviços de emergência (SAMU) e um responsável.
![Módulo de PCR](images/pcr.png)

### Detecção de Queda
O sistema detecta um evento de queda e inicia um processo de verificação. Ele aguarda uma resposta do usuário para confirmar seu bem-estar. Se não houver resposta dentro de um tempo limite, o robô assume que o usuário precisa de ajuda e notifica um responsável ou os serviços de emergência (SAMU).
![Módulo de quedas](images/queda.png)


## Páginas do Modelo

O projeto é organizado em páginas, cada uma representando uma parte do sistema.
* Página Principal (robo-assistente): Gerencia o estado geral do robô, que pode ser desligado, esperando ou monitorando. As transições permitem ligar, desligar e alternar entre esses modos de operação.
* Sub-páginas (medicacao, pcr, queda): Detalham a lógica de cada funcionalidade específica e interagem com a página principal através de portas de entrada e saída (In/Out).
* Conjuntos de Cores e Variáveis

O modelo utiliza diversos tipos de dados (conjuntos de cores) para representar informações. Por exemplo:
* **ESTADO**: Define os diferentes modos operacionais do robô.
* **LEMBRETE**: Um tipo de dado composto que agrupa medicação, horário e dosagem.
* **LISTA_LEMBRETES**: Uma lista para armazenar todos os lembretes de medicação.
* **LEITURA_SENSOR**: Um tipo de dado para armazenar informações de sensores, incluindo o tipo de sensor, seu valor e um timestamp.
* As variáveis (e.g., estado, lembretes, leituras) são usadas para representar o estado dinâmico do sistema.


## Como Executar o Modelo
Este projeto foi desenvolvido utilizando o CPN IDE. Para visualizar e interagir com o modelo, é necessário ter o CPN IDE instalado e abrir o arquivo amelia.cpn.