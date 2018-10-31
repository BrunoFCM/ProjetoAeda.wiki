Esta é uma classe que representa um cartão de débito/crédito associado a um User.

Os seus dados-membro são
-card_number (um string correspondente ao número de identificação do cartão)
-balance (um integer correspondente ao saldo do cartão)
-valid (om bool que indica a validade do número)

Os seus construtores são:
-Card(string number);
-Card(string number, int bal);
Cada um toma o valor de number e atribui-o a card_number, verificando de seguida a validade deste através da função-membro privada check_validity(). O segundo construtor atribui o valor de bal para o dado-membro balance, caso o número seja válido.
Caso  não seja atribui-do um valor a balance, o valor fica inicializado como 0.


Progresso: Não testada/Incompleta