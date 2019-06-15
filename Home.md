**Princípios**


***
O DBS deverá estar distribuído lógica e fisicamente, bem como ser replicado para melhorar
a disponibilidade e tolerância a falhas.

• Deverá ser garantida a consistência dos dados e haver armazenamento persistente dos dados
bancários;

• Para implementação do DBS, deverá ser utilizado o middleware Java RMI;

• Um serviço desejável é o envio de notificação no e-mail do cliente para saques superiores a
R$100. Deverá ser utilizado a tecnologia JMS;

• Dinheiro (virtual) será criado na abertura de uma conta, porém não poderá ser “perdido”
dentro do sistema bancário distribuído;

• Haverá, pelo menos, 2 servidores que atenderão as requisições, havendo balanceamento de
carga entre eles.
***


**Operações**
***


O DBS deverá permitir que os clientes façam as seguintes operações:

• Abertura de conta, identificada por um número e acessada por uma senha;

• Consulta do saldo da conta;

• Consulta de extrato das movimentações financeiras;

• Transferência de dinheiro entre contas do mesmo banco;

• Saque em conta;

• Depósito em conta
***


**Testes**
***


O projeto deverá ser executado em um ambiente distribuído real. Para isso, darei disponibilidade
para que os testes sejam executados ao longo das aulas. Ademais, posso auxiliar com a reserva dos
laboratórios da UFG
***


**Documentação**
***


O relatório deverá conter diagramas apropriados ilustrando a arquitetura projetada e justificar as
escolhas efetuadas:

• Deverá ser documentada a arquitetura de software, ou seja, a organização lógica dos
componentes de software;

• Deverá ser documentada a arquitetura do sistema, ou seja, a realização física dos
componentes de software em máquinas reais.

A captura da tela (print screen) das máquinas utilizadas no teste deverá estar no relatório. O códigofonte deverá estar bem documentado e disponível em alguma conta no github. 

