# ChargeGrid - Gestão Inteligente e Comercial de Eletropostos

## Integrantes

| Nome                       | RM     |
| -------------------------- | ------ |
| Enzo Seiji Delgado Tabuchi | 573156 |
| Henrique Almeida Lucareli  | 569183 |
| Leonardo Scotti Tobias     | 573305 |
| Luca Almeida Lucareli      | 569061 |
| Natan Silva da Costa       | 573100 |

---

### O Problema

A infraestrutura elétrica em áreas urbanas não foi projetada para a carga simultânea de múltiplos veículos elétricos. O custo na rede e o risco de disparos de disjuntores em horários de pico são os bem difíceis para estabelecimentos comerciais.

### Os 4 Pilares do ChargeGrid.

- **Controle de Demanda:** Quando chegar em horário de pico, o ChargeGrid reduz a potência que serão entregues aos carros (ex: de 7kW para 3.5kW).

- **IA Aplicada:** A IA pode cruzar os dados do usuário e faz uma previsão de quanto o usuário, com seu histórico, ficará no estabelecimento. Além também de conseguir prever a chegada do horário de pico com isso.

- **Tarifação e Pagamento:** Quando o carro chega a 100% de carga, o motorista recebe uma notificação. Se ele não tirar o carro da vaga em até 10 minutos, haverá uma cobrança de taxa por minuto ocupado (se for em horário de pico, podemos reduzir o tempo para 5 minutos). | Outra ideia foi cobrar baseado no horário de pico, ou seja, quando for um horário mais cheio, o preço será cobrado mais caro.

- **Protocolos Abertos:** Pelo **Modbus** nós garantimos que o carregador da GoodWe consiga saber exatamente a quantidade de energia gasta no prédio em tempo real. Com a **OCCPP** permitimos que o sistema de cobrança de energia converse diretamente com a cancela do estacionamento. Como por exemplo, se o cliente não pagar no app, a cancela não libera a saída do estacionamento.

### Hardware de Referência

Utilizaremos a linha GoodWe HCA G2 (Modelo GW7K-HCA-20):

- **Potência:** 7kW (Monofásico)
- **Modos de Operação:** Carregamento Rápido, Prioridade Solar, FV + Bateria, Agendamento e Controle Dinâmico.
- **Conectividade:** Integração via APP **SEMS+** (monitoramento).

### Sustentabilidade e Eficiência

- **Análise Preditiva de Carga:** O sistema analisa padrões históricos de consumo do estabelecimento e sessões de recarga anteriores para prever os próximos picos de demanda.

- **Sincronização Fotovoltaica:** Ao prever a curva de geração solar do dia, o sistema "sugere" ou agenda as recargas mais pesadas para os momentos de maior irradiação, maximizando a eficiência energética e garantindo que o veículo se mova com energia 100% limpa.

### Prováveis Tecnologias
- **FrotEnd:** React/JS
- **BackEnd:** GoLang ou NestJS
- **Baco de Dados:** MySQL
- **Automação/IA/RPA:** Python
- **Devops/Organização:** Azure Devops & GitHub

### Fundamentação em SERS (Soluções Em Energias Renováveis e Sustentáveis)

*   **Otimização de Consumo:** O controle dinâmico de demanda evita a sobrecarga da infraestrutura local em horários de pico. Em vez de exigir ampliações físicas caras na rede elétrica, o sistema gerencia algoritmicamente a potência entregue, mitigando riscos e custos.

*   **Modelos Preditivos e Machine Learning:** Através do uso de Python, a solução implementa análise preditiva para antecipar picos de consumo e estimar o tempo de permanência dos usuários, transformando dados históricos em ações automatizadas de eficiência.

*   **Sincronização Fotovoltaica:** O sistema aplica o Gerenciamento do Lado da Demanda (DSM) ao cruzar a previsão da curva de geração solar com a demanda de recarga. Isso incentiva o abastecimento nos momentos de maior irradiação, garantindo o uso de energia 100% limpa e renovável.

*   **Coleta de Dados em Tempo Real:** A integração dos protocolos Modbus e OCPP funciona como a infraestrutura de telemetria necessária para alimentar os modelos matemáticos de eficiência energética, permitindo que a tomada de decisão ocorra em tempo real.
