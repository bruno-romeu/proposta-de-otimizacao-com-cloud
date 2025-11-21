## Relatório de Proposta de Otimização de Custos e Desempenho em Cloud (AWS)

---

### **Introdução**

Este relatório visa apresentar soluções estratégicas em **Amazon Web Services (AWS)** para o nosso hub de farmácias. O objetivo principal é **reduzir significativamente os custos operacionais** e, simultaneamente, **aumentar o desempenho, a escalabilidade e a resiliência** da infraestrutura que suporta a conexão com as diversas indústrias e lojas parceiras. A adoção de serviços *cloud-native* da AWS permite uma transição de custos de Capital (CAPEX) para custos Operacionais (OPEX), otimizando o gasto com TI para o crescimento do negócio.

---

### **Soluções Propostas em AWS**

Abaixo, apresentamos 3 ferramentas-chave da AWS que, quando implementadas em conjunto, fornecem uma base robusta para a otimização de custos e desempenho.

#### **Etapa 1: Otimização da Infraestrutura Central**

* **Nome da ferramenta:** **Amazon EC2 (Elastic Compute Cloud) com Savings Plans e Auto Scaling**
* **Foco da ferramenta:** **Cálculo, Economia e Escalabilidade de Servidores**
* **Descrição de caso de uso:** Substituir servidores *on-premises* ou máquinas virtuais alocadas de forma estática por instâncias  **Amazon EC2** .
  * **Redução de Custos:** Utilizar **Savings Plans** para compromissos de uso (1 ou 3 anos) que oferecem descontos significativos (até 72%), transformando custos fixos e altos em custos mais previsíveis e baixos.
  * **Aumento de Desempenho:** Implementar **Auto Scaling Groups** para que a capacidade de cálculo seja **ajustada automaticamente** em resposta à demanda de tráfego do hub (picos de pedidos, integração de novas lojas), garantindo que o sistema funcione com alto desempenho sem a necessidade de manter recursos excessivos ociosos. Isso garante que você pague apenas pelo que usa, quando realmente precisa.

#### **Etapa 2: Gerenciamento e Análise de Dados de Integração**

* **Nome da ferramenta:** **Amazon S3 (Simple Storage Service) e Amazon Glacier (para Arquivos)**
* **Foco da ferramenta:** **Armazenamento de Alto Desempenho e Arquivamento de Baixo Custo**
* **Descrição de caso de uso:** Armazenar de forma segura todos os dados de transações, logs de integração e documentos regulatórios do hub.
  * **Redução de Custos:** Configurar políticas de ciclo de vida do **S3** para que os dados acessados com pouca frequência (logs antigos, registros de anos anteriores) sejam automaticamente movidos para classes de armazenamento mais frias, como **S3 Standard-Infrequent Access** ou  **Amazon Glacier** , onde o custo por GB é significativamente menor (centavos).
  * **Aumento de Desempenho:** O **S3** oferece durabilidade e disponibilidade de dados de nível superior, além de ser o ponto de partida para serviços de análise. A alta performance de acesso ao S3 é fundamental para a **latência** nas operações do hub, garantindo que as consultas e integrações sejam rápidas.

#### **Etapa 3: Aceleração de APIs e Conexão com Parceiros**

* **Nome da ferramenta:** **Amazon API Gateway e AWS Lambda (Serverless)**
* **Foco da ferramenta:** **Integração Desacoplada e Execução de Código Sem Servidor**
* **Descrição de caso de uso:** Expor e gerenciar as APIs que o hub utiliza para se conectar com as indústrias e lojas (pedidos, inventário, preços).
  * **Redução de Custos:** O **API Gateway** e o **Lambda** são serviços  **Serverless** . Você  **não paga por servidores ociosos** . O custo é baseado estritamente no número de requisições de API e no tempo de execução do código Lambda. Em momentos de baixo tráfego, o custo é drasticamente reduzido.
  * **Aumento de Desempenho:** O **API Gateway** atua como uma  **camada de segurança e aceleração** , gerenciando *throttling* (limitação de taxa) e autorização. O **Lambda** permite que as funções de integração sejam executadas em paralelo e com alto desempenho, melhorando o tempo de resposta das transações.

---

### **Conclusão: Por Que Implementar AWS?**

A implementação dos serviços da AWS não é apenas uma migração tecnológica; é uma **decisão de negócio estratégica** que impacta diretamente a linha de fundo:

1. **Otimização de Custos (OPEX vs. CAPEX):** A estrutura de pagamento conforme o uso da AWS elimina a necessidade de grandes investimentos iniciais em hardware (CAPEX) e permite o controle granular dos gastos, especialmente com o uso de **Savings Plans** (EC2) e a arquitetura **Serverless** (Lambda/API Gateway).
2. **Aumento Exponencial do Desempenho e Escalabilidade:** Com **Auto Scaling** (EC2) e serviços Serverless, o hub de farmácias terá a capacidade de  **crescer elasticamente** , suportando facilmente novos parceiros e picos de demanda (Black Friday, campanhas sazonais) sem falhas de sistema ou lentidão, algo vital para a reputação do hub.
3. **Resiliência e Foco no Negócio:** A AWS gerencia a segurança física, a manutenção da infraestrutura e a replicação de dados (S3), liberando sua equipe de TI para **focar na inovação** e na construção de valor para o negócio (como novos relatórios de análise de dados), em vez de se preocupar com a manutenção de servidores.

A adoção da AWS garante que o hub esteja preparado para o futuro, sendo mais **ágil, econômico e eficiente** no ecossistema da saúde e varejo farmacêutico.
