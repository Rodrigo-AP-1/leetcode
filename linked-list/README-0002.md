# Rodrigo Anchieta Prates

# 2. Add Two Numbers

Voce recebe duas listas ligadas nao vazias com digitos em ordem invertida. Some os dois numeros e devolva a soma como lista ligada.

Exemplo:

Input: l1 = [2,4,3], l2 = [5,6,4]
Output: [7,0,8]
Explicacao: 342 + 465 = 807.

Codigo da aula: nao passa.
Codigo de casa: 10/10.


No meu Codigo de Aula

O que eu fiz que funciona:

Criei um no cabeca com malloc
Deixei um while que continua enquanto alguma lista ainda tem no
Entendi que a soma e l1->val + l2->val

O que eu fiz que nao funciona:

O retorno e cabeca->next, e esse next ficou NULL, entao a funcao devolve lista vazia
O no atual foi alocado mas nunca foi ligado na cabeca
atual->next nao foi inicializado, entao atual = atual->next anda em lixo
Nao tratei quando uma lista acaba antes da outra
A variavel val era para ser o vai-um, mas eu nunca atualizei ela
Nao separei o digito (soma % 10) do vai-um (soma / 10)
Os dois malloc vazam


IA

Usei IA em uma parte so: ligar os nos da resposta e separar o digito (soma % 10) do vai-um (soma / 10). O no cabeca, o while e a soma dos dois valores eu tinha feito na aula.
