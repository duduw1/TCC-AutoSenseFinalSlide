# AutoSense — Roteiro e Texto dos Slides da Apresentação

Este documento contém todo o texto da apresentação de slides do **AutoSense** organizado slide a slide para fácil leitura, revisão e edição.

---

## 📌 Slide 1: Capa (Título da Apresentação)
- **Título Principal:** AutoSense
- **Subtítulo:** Telemetria Veicular em Tempo Real & Detecção Inteligente de Anomalias
- **Descrição Curta:** Uma solução acessível de Internet das Coisas (IoT) e Inteligência Artificial para diagnóstico automotivo.
- **Autores:** Lucas Dias Borges | Robson Duarte Vicente | Gilson Junio Pacheco Silva
- **Instituição:** Instituto de Ciências Exatas e de Informática (ICEI) – PUC Minas

---

## 📌 Slide 2: O Cenário Atual (Problema vs. Solução)
- **Título:** O Cenário Atual: Como cuidamos dos carros hoje?
- **O Problema Atual (Alerta / Vermelho):**
  - **Cegueira Operacional:** O motorista só descobre uma falha quando a luz da injeção acende no painel.
  - **Custo Elevado:** Manutenções corretivas (após quebrar) custam até 5x mais que ações preditivas.
  - **Equipamentos Restritos:** Scanners profissionais são caros (≥ R$ 5.000) e restritos a oficinas.
- **A Proposta AutoSense (Solução / Verde):**
  - **Monitoramento Contínuo:** Leitura de dados diretamente da central eletrônica do carro.
  - **Diagnóstico Preditivo:** Inteligência Artificial que identifica comportamento anômalo antes da quebra.
  - **Baixo Custo & Acessível:** Módulo embarcado econômico integrado ao celular do motorista.

---

## 📌 Slide 3: Visão Geral do AutoSense (Fluxo em 3 Etapas)
- **Título:** Visão Geral do AutoSense: Fluxo em 3 Etapas
- **Etapa 1 — Coleta Embarcada:** Placa conectada ao carro lê dados da ECU (RPM, Temperatura, Carga) em tempo real via K-Line.
- **Etapa 2 — App Móvel:** Exibe o painel ao vivo para o motorista e atua como Gateway enviando os dados (BLE → 4G/MQTT).
- **Etapa 3 — Nuvem & IA:** Servidor backend armazena o histórico e algoritmos de IA detectam anomalias preventivas.
- **Objetivo Principal:** Democratizar a telemetria automotiva, entregando diagnóstico inteligente e acessível na palma da mão do condutor comum.

---

## 📌 Slide 4: Entendendo as Tecnologias (Sem Complicação)
- **Título:** Entendendo as Tecnologias (Sem Complicação)
- **Bloco 1 — ECU & OBD-II:**
  - **ECU:** O computador central do carro que controla o motor.
  - **OBD-II:** Padrão universal de tomada e mensagens de diagnóstico.
- **Bloco 2 — Linha K & L9637D:**
  - **Linha K:** Fio de comunicação serial do carro (12V).
  - **L9637D:** Chip que traduz 12V do carro para 3.3V da nossa placa.
- **Bloco 3 — ESP32 & BLE:**
  - **ESP32:** O microcontrolador (cérebro) da placa embarcada.
  - **BLE:** Bluetooth leve que envia os dados para o celular.
- **Conexão do Fluxo:** ECU (12V) → Linha K → L9637D → UART (3.3V) → ESP32 → Bluetooth → Celular → 4G/5G → Nuvem com IA.

---

## 📌 Slide 5: Arquitetura Completa do Sistema
- **Título:** Arquitetura Completa do Sistema
- **Diagrama de Blocos:**
  `Veículo / ECU` → `Módulo ESP32 + L9637D` → `App Android (BLE)` → `Broker MQTT` → `Backend Python / PostgreSQL / IA`
- **Mídia:** Imagem do Diagrama de Arquitetura (`autosense diagrama.jpg`).

---

## 📌 Slide 6: Módulo Embarcado (Funcionamento do Hardware)
- **Título:** Módulo Embarcado: Funcionamento do Hardware
- **Tarefas do Firmware no ESP32:**
  1. **Slow Init:** Envia pulso de 5 baud para conectar à ECU (ISO 14230 / KWP2000).
  2. **Leitura de PIDs:** Requisita continuamente:
     - Rotação do Motor (RPM)
     - Temperatura do Motor (°C)
     - Abertura da Borboleta (%)
     - Carga Calculada (%)
  3. **BLE:** Valida checksum e envia via Bluetooth.
- **Destaques de Engenharia:**
  - **Proteção Elétrica:** O CI L9637D isola o ESP32 contra picos de 14V da bateria.
  - **Tempo Real:** Respostas seriais em milissegundos sem afetar a dirigibilidade.
  - **Baixo Custo:** Componentes de hardware totalizam menos de R$ 80,00.

---

## 📌 Slide 7: Aplicativo Móvel (Painel de Bordo & Gateway IoT)
- **Título:** Aplicativo Móvel: Painel de Bordo & Gateway IoT
- **Funções do App Móvel:**
  - **Painel ao Vivo:** Exibe dados operacionais em tempo real com interface intuitiva.
  - **Ponte IoT (Gateway):** Recebe dados via Bluetooth e retransmite via 4G/5G usando protocolo MQTT.
  - **Modo Offline:** Buffer local para armazenar dados em zonas sem sinal celular.
- **Mídia:** Imagem da tela do aplicativo (`app autosense.jpeg`).

---

## 📌 Slide 8: Nuvem & Backend (Infraestrutura de Dados)
- **Título:** Nuvem & Backend: Infraestrutura de Dados
- **Componentes de Nuvem:**
  1. **Broker MQTT:** Mosquitto para recepção assíncrona, leve e escalável dos dados telemétricos.
  2. **Backend Python:** Servidor em FastAPI responsável pelas regras de negócio, autenticação e APIs.
  3. **Banco PostgreSQL:** Armazenamento de séries temporais para análise histórica e treinamento da IA.
- **Destaque:** Escalabilidade — Estrutura desacoplada que permite conectar múltiplos veículos sem sobrecarregar o sistema.

---

## 📌 Slide 9: Inteligência Artificial (Detecção de Anomalias)
- **Título:** Inteligência Artificial: Detecção de Anomalias
- **Aprendizado Não Supervisionado:** Como não existem falhas previamente rotuladas para todos os veículos, a IA aprende o padrão de comportamento saudável do carro específico.
- **Algoritmos Explorados:**
  - **Isolation Forest:** Isola leituras fora do padrão normal.
  - **One-Class SVM:** Delimita a fronteira dos dados saudáveis.
  - **Autoencoders:** Redes neurais que medem o erro de reconstrução do sinal.
- **O que a IA identifica?**
  - Aumento atípico de temperatura em rotação constante.
  - Perda de eficiência do motor (relação Carga vs RPM).
  - Oscilações anômalas no sensor da borboleta.

---

## 📌 Slide 10: Resultados Preliminares (Testes em Protoboard)
- **Título:** Resultados Preliminares: Testes em Protoboard
- **Resultados de Bancada:**
  - **Conversão de Tensão:** O CI L9637D converteu com sucesso os sinais de 12V da linha K para 3.3V da UART do ESP32.
  - **Handshake Válido:** Comunicação Slow Init estabelecida com a ECU sem perda de bytes.
  - **BLE Estável:** Leitura de dados transmitida continuamente ao smartphone.
- **Mídia:** Foto da montagem do circuito em protoboard (`circuito.jpeg`).

---

## 📌 Slide 11: Próximas Etapas (Cronograma TCC II)
- **Título:** Próximas Etapas (Cronograma TCC II)
- **Etapas Planejadas:**
  1. **Placa PCB Final:** Desenvolvimento e fabricação da placa de circuito impresso dedicada (módulo compacto para o carro).
  2. **Testes em Campo:** Coleta intensiva de telemetria em condições reais de rodagem veicular em diferentes rotas.
  3. **Calibração da IA:** Ajuste fino dos modelos analíticos de detecção de anomalias com a base de dados real.
- **Meta Final:** Entregar o protótipo físico finalizado, integrado ao aplicativo móvel e com IA validada em veículo real.

---

## 📌 Slide 12: Conclusão & Impacto do Projeto
- **Título:** Conclusão & Impacto do Projeto
- **Conquistas Parciais:**
  - Arquitetura completa integrada (Hardware → App → Nuvem → IA).
  - Protótipo físico de baixo custo validado em bancada.
  - Comunicação estável via K-Line (ISO 14230), BLE e MQTT.
- **Impacto Esperado:**
  - **Economia:** Redução de custos ao evitar manutenções corretivas pesadas.
  - **Acessibilidade:** Tecnologia preditiva ao alcance de motoristas comuns.
  - **Segurança:** Prevenção de quebras inesperadas em vias e rodovias.

---

## 📌 Slide 13: Agradecimentos
- **Título:** Muito Obrigado!
- **Mensagem:** Estamos à disposição para perguntas e considerações da Banca.
- **Contatos dos Desenvolvedores:**
  - Lucas Dias Borges — `diaslucas8822@gmail.com`
  - Robson Duarte Vicente — `robsontigm@gmail.com`
  - Gilson Junio Pacheco Silva — `gilsondeelt@gmail.com`
- **Instituição:** Pontifícia Universidade Católica de Minas Gerais (PUC Minas)
