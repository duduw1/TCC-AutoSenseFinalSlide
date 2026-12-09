# AutoSense — Roteiro e Texto dos Slides da Apresentação (14 Slides)

Este documento contém todo o texto da apresentação de slides do **AutoSense** organizado slide a slide para fácil leitura, revisão e edição.

---

## 📌 Slide 1: Capa (Título da Apresentação)
- **Título Principal:** AutoSense
- **Subtítulo:** Sistema de Telemetria e Detecção de Anomalias Veiculares
- **Descrição Curta:** Uma solução acessível de Internet das Coisas (IoT) e Inteligência Artificial para diagnóstico automotivo.
- **Autores:** Lucas Dias Borges | Robson Duarte Vicente | Gilson Junio Pacheco Silva
- **Instituição:** Instituto de Ciências Exatas e de Informática (ICEI) – PUC Minas

---

## 📌 Slide 2: Contextualização (O Cenário Automotivo Atual)
- **Título:** Contextualização: O Cenário Automotivo Atual
- **Computadores sobre Rodas:**
  - Veículos atuais são sistemas embarcados complexos que monitoram dezenas de sensores via **ECU**.
  - Todos esses dados trafegam e podem ser lidos pela tomada de diagnóstico **OBD-II**.
  - A imensa quantidade de dados gerados **não é aproveitada** pelo motorista comum.
- **Modelos Tradicionais de Manutenção:**
  - **Manutenção Reativa:** O conserto só é realizado **depois** que a falha mecânica/elétrica já aconteceu.
  - **Manutenção Preventiva Rígida:** Trocas baseadas unicamente em intervalos fixos de tempo ou km (ex: troca de óleo).
  - **Lacuna:** Falta uma plataforma integrada para coleta, histórico e análise do estado real do carro.

---

## 📌 Slide 3: O Problema & A Solução Proposta
- **Título:** O Problema & A Solução Proposta
- **O Problema (Alerta / Vermelho):**
  - **Luz de Injeção (DTCs) Tardia:** Códigos de falha só acendem quando o defeito grave já ocorreu.
  - **Quebra Repentina:** Carro para inesperadamente na rua ou rodovia, causando **guinchos, perigo e custos altíssimos**.
  - Sem mecanismo que alerte o motorista sobre desvios gradativos do veículo.
- **A Solução AutoSense (Sucesso / Verde):**
  - **Detecção Precoce:** Sistema que analisa padrões com IA e alerta anomalias **antes da quebra**.
  - **Exemplo Prático:** Alerta de aquecimento gradual ou variação na borboleta *antes* do motor ferver ou falhar.
  - **Benefícios:** Maior confiança no veículo, segurança e redução drástica dos custos de manutenção.

---

## 📌 Slide 4: Visão Geral do AutoSense (Fluxo em 3 Etapas)
- **Título:** Visão Geral do AutoSense: Fluxo em 3 Etapas
- **Etapa 1 — Coleta Embarcada:** Placa conectada ao carro lê dados da ECU (RPM, Temperatura, Carga) em tempo real via K-Line.
- **Etapa 2 — App Móvel:** Exibe o painel ao vivo via BLE e atua como Gateway enviando os dados (BLE → 4G/MQTT) (*integração MQTT em andamento*).
- **Etapa 3 — Nuvem & IA:** Servidor backend armazena o histórico e algoritmos de IA detectam anomalias preventivas (*fase TCC II*).
- **Objetivo Principal:** Democratizar a telemetria automotiva, entregando diagnóstico inteligente e acessível na palma da mão do condutor comum.

---

## 📌 Slide 5: Entendendo as Tecnologias (Sem Complicação)
- **Título:** Entendendo as Tecnologias (Sem Complicação)
- **Bloco 1 — ECU & OBD-II:**
  - **ECU:** Computador central que controla o motor.
  - **OBD-II:** Padrão universal de conector de diagnóstico.
  - *(Foto exibida: Conector físico OBD-II)*
- **Bloco 2 — Linha K & Pinout:**
  - **Linha K:** Fio de comunicação serial (12V).
  - **L9637D:** Chip que traduz 12V para 3.3V da nossa placa.
  - *(Foto exibida: Pinout dos pinos do conector)*
- **Bloco 3 — ESP32 & BLE:**
  - **ESP32:** Microcontrolador (cérebro) da placa embarcada.
  - **BLE:** Bluetooth leve que envia os dados para o celular.
- **Conexão do Fluxo:** ECU (12V) → Linha K → L9637D → UART (3.3V) → ESP32 → Bluetooth → Celular → 4G/5G → Nuvem com IA.

---

## 📌 Slide 6: Arquitetura Completa do Sistema
- **Título:** Arquitetura Completa do Sistema
- **Diagrama de Fluxo:** `Veículo / ECU` → `Módulo ESP32 + L9637D` → `App Android (BLE)` → `Broker MQTT` → `Backend Python / PostgreSQL / IA`
- **Mídia:** Imagem do Diagrama de Arquitetura (`autosense diagrama.jpg`).

---

## 📌 Slide 7: Módulo Embarcado (Funcionamento do Hardware)
- **Título:** Módulo Embarcado: Funcionamento do Hardware
- **Tarefas do Firmware no ESP32:**
  1. **Slow Init:** Envia pulso de 5 baud para conectar à ECU (ISO 14230 / KWP2000).
  2. **Leitura de PIDs:** Requisita continuamente: RPM, Temperatura (°C), Abertura da Borboleta (%) e Carga Calculada (%).
  3. **BLE:** Valida checksum e envia via Bluetooth.
- **Destaques de Engenharia:**
  - **Proteção Elétrica:** O CI L9637D isola o ESP32 contra picos de 14V da bateria.
  - **Tempo Real:** Respostas seriais em milissegundos sem afetar a dirigibilidade.
  - **Baixo Custo:** Componentes de hardware totalizam menos de R$ 80,00.

---

## 📌 Slide 8: Aplicativo Móvel (Painel de Bordo & Gateway IoT)
- **Título:** Aplicativo Móvel: Painel de Bordo & Gateway IoT
- **Funções do App Móvel:**
  - **Painel ao Vivo:** Exibe dados operacionais em tempo real com interface intuitiva.
  - **Ponte IoT (Gateway):** Recebe dados via Bluetooth e retransmite via 4G/5G usando protocolo MQTT.
  - **Modo Offline:** Buffer local para armazenar dados em zonas sem sinal celular.
- **Mídia:** Imagem da tela do aplicativo (`app autosense.jpeg`).

---

## 📌 Slide 9: Nuvem & Backend (Infraestrutura de Dados)
- **Título:** Nuvem & Backend: Infraestrutura de Dados
- **Componentes de Nuvem:**
  1. **Broker MQTT:** Mosquitto para recepção assíncrona, leve e escalável dos dados telemétricos.
  2. **Backend Python:** Servidor em FastAPI responsável pelas regras de negócio, autenticação e APIs.
  3. **Banco PostgreSQL:** Armazenamento de séries temporais para análise histórica e treinamento da IA.
- **Destaque:** Escalabilidade — Estrutura desacoplada que permite conectar múltiplos veículos sem sobrecarregar o sistema.

---

## 📌 Slide 10: Inteligência Artificial (Detecção de Anomalias)
- **Título:** Inteligência Artificial: Detecção de Anomalias
- **Aprendizado Não Supervisionado:** Como não existem falhas previamente rotuladas para todos os veículos, a IA aprende o padrão de comportamento saudável do carro específico.
- **Algoritmos Explorados:** Isolation Forest, One-Class SVM e Autoencoders.
- **O que a IA identifica?** Aumento atípico de temperatura em rotação constante, perda de eficiência do motor e oscilações anômalas na borboleta.

---

## 📌 Slide 11: Resultados Preliminares (Testes em Protoboard)
- **Título:** Resultados Preliminares: Testes em Protoboard
- **Resultados de Bancada:**
  - **Conversão de Tensão:** O CI L9637D converteu com sucesso os sinais de 12V da linha K para 3.3V da UART do ESP32.
  - **Handshake Válido:** Comunicação Slow Init estabelecida com a ECU sem perda de bytes.
  - **BLE Estável:** Leitura de dados transmitida continuamente ao smartphone.
- **Mídia:** Foto da montagem do circuito em protoboard (`circuito.jpeg`).

---

## 📌 Slide 12: Próximas Etapas (Cronograma TCC II)
- **Título:** Próximas Etapas (Cronograma TCC II)
- **Etapas Planejadas:**
  1. **Placa PCB Final:** Desenvolvimento e fabricação da placa de circuito impresso dedicada (módulo compacto para o carro).
  2. **Testes em Campo:** Coleta intensiva de telemetria em condições reais de rodagem veicular em diferentes rotas.
  3. **Calibração da IA:** Ajuste fino dos modelos analíticos de detecção de anomalias com a base de dados real.
- **Meta Final:** Entregar o protótipo físico finalizado, integrado ao aplicativo móvel e com IA validada em veículo real.

---

## 📌 Slide 13: Conclusão & Impacto do Projeto
- **Título:** Conclusão & Impacto do Projeto
- **Conquistas Parciais:** Arquitetura integrada (Hardware → App → Nuvem → IA), protótipo físico de baixo custo validado em bancada e comunicação estável via K-Line, BLE e MQTT.
- **Impacto Esperado:** Economia (evitar manutenções corretivas pesadas), Acessibilidade e Segurança.

---

## 📌 Slide 14: Agradecimentos
- **Título:** Muito Obrigado!
- **Mensagem:** Estamos à disposição para perguntas e considerações da Banca.
- **Contatos dos Desenvolvedores:**
  - Lucas Dias Borges — `diaslucas8822@gmail.com`
  - Robson Duarte Vicente — `robsontigm@gmail.com`
  - Gilson Junio Pacheco Silva — `gilsondeelt@gmail.com`
- **Instituição:** Pontifícia Universidade Católica de Minas Gerais (PUC Minas)
