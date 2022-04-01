
Serviço At Home


Especificação de Requisitos de Software 


Versão 1.0


















Grupo composto por:
João Pedro Furquim - 32155166
Naomi Marangoni - 32118341
Pedro Henrique Vicente - 42030358
 
Histórico de Revisão

Data	Versão	Descrição	Autor
28/03/2022	1.0	Especificação do Cenário	Naomi Sasai




 
Sumário

OBJETIVO DO DOCUMENTO	2
DEFINIÇÕES, ACRÔNIMOS E ABREVIAÇÕES	2
CASO DE USO – REALIZAR PAGAMENTO	3
CASO DE USO –ESCOLHER SERVIÇO	4
CASO DE USO – CONTRATAR PRESTADOR	5
REGRAS DE NEGÓCIO CASOS DE USO	6




 
Especificação de Requisitos de Software

Objetivo do Documento

Este documento identifica e descreve os requisitos do projeto Serviços At Home.
Logo, é apresentado o comportamento externo e interno do sistema, descrevendo também as regras e os requisitos não funcionais.


Definições, Acrônimos e Abreviações






 
Especificação do Cenário – Realizar Pagamento


 


Caso de Uso – Realizar Pagamento


Identificador	UC002
Nome	Realiza pagamento
Atores	Cliente e Profissional
Sumário	Fluxo de pagamento entre cliente e prestador de serviço

Complexidade	Alta
Regras de Negócio	RN1, RN2
Pré-condições	Informações do cliente e do profissional
Pós-condição	Estado do serviço deve estar confirmada
Pontos de Inclusão	Não há
Pontos de Extensão	Não há

Fluxo Principal:

Fluxo Principal
Ações do Ator	Ações do Sistema
1.	O profissional informa, valor, forma de pagamento aceitável e dados bancários.
	2.	Sistema armazena os dados.
3.	Sistema passa os dados para o cliente.
4.	Cliente aceita a proposta.	5.	Sistema envia formulário de prestação de serviço para o cliente.

6.	Cliente preenche o formulário (Nome, CPF, Endereço do serviço solicitado, Forma de pagamento)	7.	Sistema valida informações. 
8.	Sistema envia formulário preenchido para o Profissional.
9.	Sistema envia formulário para preenchimento de dados.
10.	Profissional preenche formulário (Nome, CPF, Dados bancários.	11.	Sistema envia formulário completo via e-mail para o cliente e o profissional.
12.	Profissional assina formulário	
13.	Cliente assina formulário	
	14.	Após recebimento do formulário com as assinaturas, o sistema requere o comprovante da transferência para o cliente. 
15.	Cliente envia comprovante	
	16.	Sistema envia o comprovante para o profissional
17.	Profissional confirmar recebimento	18.	Sistema envia uma mensagem de serviço pago com sucesso. 

Fluxos alternativos: 
Fluxo Alternativo – Pagamento em dinheiro
Ações do Ator	Ações do Sistema
1.	O Cliente informa que o pagamento sera efetuado em dinheiro vivo.	2.	Sistema envia código de recebimento para o cliente.
3.	Quando recebido o dinheiro, o profissional envia o código para o sistema.	
	4.	Sistema confirma código.
5.	Finaliza serviço.
	

Regras de Negócio Casos de Uso
Número	Regra de Negócio
RN1	A liberação do pagamento só vai ser disponibilizada quando ambos assinarem o formulário.
RN2	A confirmação do serviço só será efetiva quando o cliente enviar o comprovante de pagamento e o Profissional confirmar o recebimento.
	





Fluxo Principal: ESCOLHER SERVIÇO

Fluxo Principal
Ações do Ator	Ações do Sistema
16.	O escolhe o tipo de serviço que vai ser prestado.
	17.	Sistema exibe os tipos de serviços disponíveis
18.		19.	Redireciona para uma lista com os prestadores do tipo de serviço escolhido.



Fluxos de exceção
Fluxo de Exceção: Passo 2 (exemplo)
Ações do Ator	Ações do Sistema
2.	O escolhe o tipo de serviço que vai ser prestado.	3.	Nenhum serviço disponível.





Caso de Uso – Contratar Prestador


Identificador	UC002
Nome	Contratar prestador
Atores	Cliente 
Sumário	realizar uma atividade em troca de uma contraprestação (remuneração) do chamado tomador(cliente)
Complexidade	Média 
Regras de Negócio	
Pré-condições	Estar cadastrado no sistema junto a descrição do serviço de sua necessidade
 
Pós-condição	Prestador contratado
Pontos de Inclusão	Não há
Pontos de Extensão	Não há

Fluxo Principal:

Fluxo Principal
Ações do Ator	Ações do Sistema
1.	O cliente faz login no App	2.	Sistema acessa a conta 
3.	cliente solicita um pedido desejado 	4.	sistema oferece uma tela com opções de serviços
5.	cliente seleciona o serviço	6.	 sistema aprova seleção 
7.	Sistema pede algumas informações (requisitos básicos, como: data, endereço e nome)

8.	Cliente envia os dados pedidos	
	9.	Sistema manda as informações para o profissional aceitar
10.	Logo após confirmação do profissional, o sistema confirma o serviço 
11.	Sistema manda o cliente para a tela de pagamento.



Fluxos alternativos: 
Fluxo Alternativo – Passo 4 – cancelamento do serviço
Ações do Ator(cliente)	Ações do Sistema
1. O cliente solicita o cancelamento de serviço 	2. sistema processa o cancelamento 
3. sistema vai enviar um e-mail de confirmação para o profissional relatando o cancelamento 
4. sistema vai enviar um e-mail relatando a confirmação do cancelamento.


Regras de Negócio Casos de Uso
Número	Regra de Negócio
RN1	
RN2	
RN3	

