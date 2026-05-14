# ChargeGrid — Gestão Inteligente e Comercial de Eletropostos

Solução baseada no ecossistema GoodWe para o EV Challenge 2026.

## Integrantes

| Nome                       | RM     |
| -------------------------- | ------ |
| Luca Almeida Lucareli      | 569061 |
| Leonardo Scotti Tobias     | 573305 |
| Henrique Almeida Lucareli  | 569183 |
| Natan Silva da Costa       | 573100 |
| Enzo Seiji Delgado Tabuchi | 573156 |

---

### O Problema

A infraestrutura elétrica urbana não foi projetada para a carga simultânea de múltiplos veículos elétricos. O custo de upgrades na rede e o risco de disparos de disjuntores em horários de pico são os maiores obstáculos para estabelecimentos comerciais.

### Os 4 Pilares do ChargeGrid.

Nossa arquitetura baseia-se em quatro fundamentos técnicos extraídos da mentoria GoodWe:

- **Controle de Demanda:** Gerenciamento da potência entregue com base no medidor, reduzindo custos de infraestrutura.
- **IA Aplicada:** Previsão de picos de consumo, análise de sessões e precificação dinâmica.
- **Tarifação e Pagamento:** Cobrança dinâmica acionada por APIs para viabilizar modelos de negócio sustentáveis.
- **Protocolos Abertos:** Integração atual via Modbus (comunicação com inversor e smart meter) e roadmap para OCPP (interoperabilidade futura).

### Hardware de Referência

Utilizaremos a linha GoodWe HCA G2 (Modelo GW7K-HCA-20):

- **Potência:** 7kW (Monofásico)
- **Modos de Operação:** Carregamento Rápido, Prioridade Solar, FV + Bateria, Agendamento e Controle Dinâmico.
- **Conectividade:** Integração via APP **SEMS+** (monitoramento).

### Sustentabilidade e Eficiência

- **Análise Preditiva de Carga:** O sistema analisa padrões históricos de consumo do estabelecimento e sessões de recarga anteriores para prever os próximos picos de demanda.

- **Gestão de Horários de Ponta (Peak Shaving):** A IA identifica automaticamente os horários de tarifa elevada (pico). Com base na previsão de demanda, o sistema desacelera o carregamento dos veículos ou utiliza o excedente solar para suprir o prédio, evitando o consumo da rede quando a energia é mais cara.

- **Sincronização Fotovoltaica:** Ao prever a curva de geração solar do dia, o sistema "sugere" ou agenda as recargas mais pesadas para os momentos de maior irradiação, maximizando a eficiência energética e garantindo que o veículo se mova com energia 100% limpa.
