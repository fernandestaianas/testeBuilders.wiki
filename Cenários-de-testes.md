### **1.	Cenário de teste: Tela principal**
Roteiro de teste: 
1)	Entrar no app
Resultado esperado: Tela principal funcional e responsiva.
Resultado obtido:  Falha. 
1-	Erro no dimensionamento de tela fazendo com que os botões [Cadastrar] e [Entrar] fiquem junto a barra de baixo do celular.
2-	Imagem com baixa qualidade.
3-	Falta de gradiente na imagem de fundo.
 
![image](https://user-images.githubusercontent.com/53905944/183539187-49758cb4-d0d7-4675-a790-9ae4f6cc7f79.png)

### ** 2.	Cenário de teste: receber código sms**
Roteiro de teste: 
2)	Entrar no app
3)	Clicar no botão [cadastrar]
4)	Adicionar um número de celular
5)	Clicar no botão de enviar para receber o sms
Resultado esperado: ao colocar o numero de telefone, receber o código por sms
Resultado obtido: Falha.
1-	Falta de máscara (celular).
2-	Possível incluir letrar e caracteres especiais.
3-	Não recebimento do código de ativação.
  
![image](https://user-images.githubusercontent.com/53905944/183539257-55e125d1-f2ff-4839-9556-4627de161d71.png)
![image](https://user-images.githubusercontent.com/53905944/183539269-d4a228d5-158d-47ba-aa85-3d1b1f3acbd8.png)


### ** 3.	Cenário de teste: utilizar código recebido no sms
Roteiro de teste: 
1)	Entrar no app
2)	Clicar no botão [cadastrar]
3)	Adicionar um número de celular
4)	Clicar no botão de enviar para receber o sms
5)	Inserir código recebido
Resultado obtido:  Falha.
1-	Não há tela de código de ativação.


### ** 4.	Cenário de teste: inserir código invalido 
Roteiro de teste:
1)	Entrar no app
2)	Clicar no botão [cadastrar]
3)	Adicionar um número de celular
4)	Clicar no botão de enviar para receber o sms
5)	Inserir um código invalido

Resultado esperado: visualizar mensagem de código inválido [Código inválido. Tente novamente], e não prosseguir para próxima tela.
Resultado obtido: Falha.
1-	Não há tela de código de ativação.

### ** 5.	Cenário de teste: receber código ao clicar em reenviar
Roteiro de teste:
1)	Entrar no app
2)	Clicar no botão [cadastrar]
3)	Adicionar um número de celular
4)	Clicar no botão de enviar para receber o sms
5)	Clicar no botão [reenviar código]
Resultado esperado: receber um sms com código de confirmação
Resultado obtido: Falha.
1-	Não há tela de código de ativação.

### ** 6.	Cenário de teste:  mensagem de código invalido sumir em 6s
Roteiro de teste: 
1)	Entrar no app
2)	Clicar no botão [cadastrar]
3)	Adicionar um número de celular
4)	Clicar no botão de enviar para receber o sms
5)	Inserir um código invalido
6)	Aguardar 6 segundos
Resultado esperado: ao inserir um código invalido e visualizar a mensagem de erro [Código inválido. Tente novamente], aguardar 6 segundos e sumir.
Resultado obtido: Falha.
1-	Não há tela de código de ativação.

### ** 7.	Cenário de teste: clicar na mensagem de código invalido
Roteiro de teste:
1)	Entrar no app
2)	Clicar no botão [cadastrar]
3)	Adicionar um número de celular
4)	Clicar no botão de enviar para receber o sms
5)	Inserir um código invalido
6)	Clicar na mensagem
Resultado esperado: ao clicar na mensagem de código invalido, mensagem desaparece.
Resultado obtido: Falha.
1-	Não há tela de código de ativação.

### ** 8.	Cenário de teste: inserir números no Nome
Roteiro de teste:
1)	Entrar no app
2)	Clicar no botão [cadastrar]
3)	Adicionar um número de celular
4)	Clicar no botão de enviar para receber o sms
5)	Inserir código recebido
6)	Adicionar números no campo [nome]
Resultado esperado: não conseguir seguir para a próxima tela.
Resultado obtido: Falha.
1-	É possível seguir para próxima tela incluindo números.
 
![image](https://user-images.githubusercontent.com/53905944/183539333-ac34ec1c-f373-4c16-a5c4-e3be4d336676.png)

### ** 9.	Cenário de teste: inserir caracteres especiais no Nome
Roteiro de teste:
1)	Entrar no app
2)	Clicar no botão [cadastrar]
3)	Adicionar um número de celular
4)	Clicar no botão de enviar para receber o sms
5)	Inserir código recebido
6)	Adicionar caracteres especiais no campo [nome]
Resultado esperado: não conseguir seguir para a próxima tela.
Resultado obtido: Falha.
1-	É possível seguir para próxima tela incluindo caracteres especiais.
 
![image](https://user-images.githubusercontent.com/53905944/183539376-99741e21-40dd-4155-8544-0940e60ddfc9.png)


### ** 10.	Cenário de teste: inserir menos de 3 caracteres no campo [nome]
Roteiro de teste:
1)	Entrar no app
2)	Clicar no botão [cadastrar]
3)	Adicionar um número de celular
4)	Clicar no botão de enviar para receber o sms
5)	Inserir código recebido
6)	Adicionar 2 caracteres no campo [nome]
Resultado esperado: não conseguir seguir para a próxima tela.
Resultado obtido: Sucesso.

### ** 11.	Cenário de teste: inserir somente uma palavra no campo [nome]
Roteiro de teste:
1)	Entrar no app
2)	Clicar no botão [cadastrar]
3)	Adicionar um número de celular
4)	Clicar no botão de enviar para receber o sms
5)	Inserir código recebido
6)	Inserir apenas uma palavra no campo [nome]
Resultado esperado: não conseguir seguir para a próxima tela.
Resultado obtido:  Sucesso.

### ** 12.	Cenário de teste: não compartilhar localização
Roteiro de teste:
1)	Entrar no app
2)	Clicar no botão [cadastrar]
3)	Adicionar um número de celular
4)	Clicar no botão de enviar para receber o sms
5)	Inserir código recebido
6)	Adicionar Nome
7)	Clicar no botão [localização automática] 
8)	Clicar em [não] na mensagem de compartilhar localização
Resultado esperado: não conseguir visualizar as informações da tela principal
Resultado obtido: Sucesso.

### ** 13.	Cenário de teste: Visualizar tela principal com as informações corretas
Roteiro de teste:
1)	Entrar no app
2)	Clicar no botão [cadastrar]
3)	Adicionar um número de celular
4)	Clicar no botão de enviar para receber o sms
5)	Inserir código recebido
6)	Adicionar Nome
7)	Clicar no botão [localização automática] 
8)	Clicar em [sim] na mensagem de compartilhar localização
Resultado esperado: entrar na tela principal, visualizar as informações da sua localização, com Cidade/Estado, temperatura, chance de chuva, chuva, vento, raios, umidade e sensação.
Resultado obtido:  Falha. 
1-	Umidade escrito errado.
2-	Alterar frase “já é sensassao" para “sensação”.
3-	Nome do aplicativo escrito errado (Sowe)
4-	Imagem de fundo diferente do escopo. 
 

### ** 14.	Cenário de teste: alterar horário na tela principal
Roteiro de testes:
1)	Entrar no app
2)	Clicar no botão [cadastrar]
3)	Adicionar um número de celular
4)	Clicar no botão de enviar para receber o sms
5)	Inserir código recebido
6)	Adicionar Nome
7)	Clicar no botão [localização automática] 
8)	Clicar em [sim] na mensagem de compartilhar localização
9)	Clicar em mais de um horário 
Resultado esperado: verificar se as informações temperatura, chance de chuva, chuva, vento, raios, umidade e sensação, são alterados de acordo com a mudança.
Resultado obtido: Falha.
1-	Não é possível alterar horário.

![image](https://user-images.githubusercontent.com/53905944/183539419-be9710e7-90c7-4258-9f73-7b261edc698f.png)

### ** 15.	Cenário de teste: alterar data na tela principal
Roteiro de testes:
1)	Entrar no app
2)	Clicar no botão [cadastrar]
3)	Adicionar um número de celular
4)	Clicar no botão de enviar para receber o sms
5)	Inserir código recebido
6)	Adicionar Nome
7)	Clicar no botão [localização automática] 
8)	Clicar em [sim] na mensagem de compartilhar localização
9)	Alterar data 
Resultado esperado: verificar se as informações temperatura, chance de chuva, chuva, vento, raios, umidade e sensação, são alterados de acordo com a mudança.
Resultado obtido: Falha.
1-	Ao clicar no campo de data aparece a mensagem de compartilhar localização.
