RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS
Data: 17/12/2025 Empresa: Abstergo Industries Responsável: [Seu Nome Completo]

Introdução
Este relatório apresenta o processo de implementação de ferramentas na empresa Abstergo Industries, realizado por [Seu Nome Completo]. O objetivo do projeto foi elencar 3 serviços AWS, com a finalidade de realizar diminuição de custos imediatos.

Descrição do Projeto
O projeto de implementação de ferramentas foi dividido em 3 etapas, cada uma com seus objetivos específicos. A seguir, serão descritas as etapas do projeto:

Etapa 1: Armazenamento Inteligente
Nome da ferramenta: Amazon S3 Intelligent-Tiering

Foco da ferramenta: Otimização automática de custos de armazenamento de dados.

Descrição de caso de uso: A Abstergo possui petabytes de dados de pesquisa (DNA e simulações históricas). Ativando o Intelligent-Tiering, os dados que não são acessados por 30 dias ou mais são movidos automaticamente para camadas de acesso frequente ou infrequente, gerando economia sem necessidade de intervenção manual ou risco de perda de performance.

Etapa 2: Dimensionamento de Recursos (Right Sizing)
Nome da ferramenta: AWS Compute Optimizer

Foco da ferramenta: Recomendação de redimensionamento de instâncias para evitar desperdício.

Descrição de caso de uso: O serviço analisou as instâncias EC2 dos servidores do Animus. Identificou-se que muitos servidores estavam superdimensionados (provisionados com mais CPU/Memória do que o necessário). O Compute Optimizer recomendou tipos de instâncias menores e mais baratas, mantendo a performance necessária e reduzindo o custo fixo mensal.

Etapa 3: Computação de Baixo Custo
Nome da ferramenta: Amazon EC2 Spot Instances

Foco da ferramenta: Utilização de capacidade ociosa da AWS com descontos de até 90%.

Descrição de caso de uso: Para o processamento de renderizações e cálculos pesados que não são críticos em tempo real (batch processing), migramos o workload para Instâncias Spot. Isso permite que a Abstergo realize processamentos massivos pagando uma fração do preço das instâncias On-Demand.

Conclusão
A implementação de ferramentas na empresa Abstergo Industries tem como esperado a redução de até 40% nos custos mensais de infraestrutura e a automação do ciclo de vida dos dados, o que aumentará a eficiência e a produtividade da empresa. Recomenda-se a continuidade da utilização das ferramentas implementadas e a busca por novas tecnologias que possam melhorar ainda mais os processos da empresa.

Anexos
Relatório de Análise de Custos (Antes vs. Depois) - AWS Cost Explorer.

Manual de Configuração do S3 Lifecycle Policies.

Matriz de Comparação de Preços EC2 (On-Demand vs. Spot).

Assinatura do Responsável pelo Projeto:

CARLOS EDUARDO OLIVEIRA RAMOS
