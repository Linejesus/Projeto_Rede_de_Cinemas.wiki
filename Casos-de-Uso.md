## Diagrama de Casos de Uso
<br>


<br>

## Descrição dos Casos de Uso 

### UC 01 – Sincronizar lista oficial de filmes
| Identificação | UC 01 – Sincronizar lista oficial de filmes |
|---------------|-----------------------|
| Função | Permite que o cinema se mantenha atualizado com os filmes que podem ser exibidos conforme a Agência de Cinema (ANCINE) permite. |
| Atores | ANCINE |
| Pré-condição | O sistema deve estar disponível para registro. |
| Pós-condição | O sistema deve disponibilizar a lista oficial de filmes da ANCINE. |
| Fluxo principal | 1. O sistema faz uma requisição ao sistema da ANCINE buscando os títulos liberados<br>2. A partir do retorno da requisição o sistema vai atualizar a sua lista de filmes disponíveis. |
| Fluxo Alternativo |  |
| Fluxo Exceção | 1a. Caso o sistema da ANCINE esteja fora do ar a lista atual do cinema é mantida até que seja possível realizar uma nova requisição. |

---

### UC 02 – Gerenciar salas
| Identificação | UC 02 – Gerenciar salas |
|---------------|-------------------------|
| Função | Permite que os administradores gerenciem as salas do cinema. |
| Atores | Administrador |
| Pré-condição | O sistema deve disponibilizar a lista oficial de filmes da ANCINE. |
| Pós-condição | O sistema deve disponibilizar as salas disponíveis do cinema. |
| Fluxo principal | 1.	O administrador acessa a funcionalidade “Gerenciar Salas” <br>2. O administrador escolhe a opção desejada: <br>• Cadastrar sala<br>• Remover sala<br>3. O sistema executa a ação selecionada<br>4. O sistema confirma a alteração |
| Fluxo Alternativo | 2a. Ao selecionar a opção “Cadastrar sala”, o administrador deve informar as informações daquela sala como número da sala, se tem capacidade para sessões 3D e etc.<br>3a. O sistema valida se a sala cadastrada não existe.<br>4a. Se não existir o sistema retorna ao passo 3 do fluxo principal.<br><br>2b. Ao selecionar a opção “Remover sala”, o administrador deve confirmar se deseja realmente remover aquela sala<br>3b. Ao confirmar o fluxo retorna ao passo 3 do fluxo principal. |
| Fluxo Exceção | 3a. Caso a sala já existe é mostrado na tela que “A sala que está sendo cadastrada já existe” e a operação não é concluída. |

---

### UC 03 – Gerenciar assentos
| Identificação | UC 03 – Gerenciar assentos |
|---------------|--------------------------------|
| Função | Permite que os administradores gerenciem os assentos das salas. |
| Atores | Administrador |
| Pré-condição | Deve haver uma sala cadastrada no sistema. |
| Pós-condição | O sistema apresenta os assentos atualizados. |
| Fluxo principal | 1.	O administrador acessa a funcionalidade “Gerenciar assentos”<br>2. O sistema apresenta as salas cadastradas.<br>3. O administrador seleciona a sala desejada.<br>4. O sistema exibe o mapa de assentos da sala<br>5. O administrador escolhe a opção desejada:<br>• Cadastrar assento<br>• Editar assento<br>• Remover assento<br>6. O sistema executa a ação selecionada<br>7. O sistema confirma a alteração |
| Fluxo Alternativo | 2a. Ao selecionar a opção “Cadastrar assento”, o administrador deve informar a posição do assento e se ele pertence ou não a lista de melhores assentos.<br>3a. O sistema valida se o assento cadastrado não existe.<br>4a. Se não existir o sistema retorna ao passo 3 do fluxo principal.<br><br>2b. Ao selecionar a opção “Editar assento”, o administrador deve selecionar o assento que quer editar.<br>3b. O administrador deve selecionar se o assento pertence ou não a lista de melhores assentos.<br>4b. Depois de selecionar o sistema retorna ao passo 3 do fluxo principal.<br><br>2c. Ao selecionar a opção “Remover assento”, o administrador deve confirmar se deseja realmente remover aquela sala<br>3c. Ao confirmar o fluxo retorna ao passo 3 do fluxo principal. |
| Fluxo Exceção | 4a. Se já existe um assento cadastro com aquelas informações o sistema informa que o assento já existe e não realiza o cadastro novamente. |

---

### UC 04 – Gerenciar filmes
| Identificação | UC 04 – Gerenciar filmes |
|---------------|-------------------------------|
| Função | Permite que os administradores gerenciem a lista de filmes disponível para as sessões. |
| Atores | Administrador |
| Pré-condição | O sistema deve disponibilizar a lista oficial de filmes da ANCINE. |
| Pós-condição | O sistema deve apresentar quais salas exibem quais filmes. |
| Fluxo principal | 1.	O administrador acessa a funcionalidade “Gerenciar filmes”<br>2. O sistema apresenta a lista de filmes disponíveis.<br>3. O administrador seleciona o filme que desejada.<br>4. O administrador escolhe a opção desejada:<br>• Disponibilizar filme<br>• Remover filme<br>5. O sistema executa a ação selecionada<br>6. O sistema confirma a alteração |
| Fluxo Alternativo | 4a. Ao selecionar a opção “Disponibilizar filme” o administrador, vai adicionar o filme da lista de todos os filmes disponíveis da ANCINE a lista de filmes que vão ser exibidos no cinema<br>4b. Ao selecionar a opção “Remover filmes” o administrador remove o filme da lista dos filmes que vão ser exibidos no cinema |
| Fluxo Exceção |  |

---

### UC 05 – Gerenciar sessões
| Identificação | UC 05 – Gerenciar sessões |
|---------------|-------------------------------------------|
| Função | Permite que os administradores gerenciem as sessões existentes e cadastrem novas sessões. |
| Atores | Administrador |
| Pré-condição | O sistema deve possuir salas cadastradas e uma lista de filmes cadastrado também |
| Pós-condição | O sistema deve disponibilizar as sessões para os clientes. |
| Fluxo principal | 1.	O administrador acessa a funcionalidade “Gerenciar sessões”<br>2. O administrador escolhe a opção desejada:<br>• Cadastrar nova sessão<br>• Editar sessão<br>• Remover sessão<br>3. O sistema executa a ação selecionada<br>4. O sistema confirma a alteração |
| Fluxo Alternativo | 4a.  ao selecionar a opção “Cadastrar nova sessão” o sistema vai apresentar os filmes disponíveis na lista do cinema.<br>5a. Ao selecionar o filme o sistema vai listar as salas disponíveis que ainda não possuem sessões.<br>6a. O administrador vai selecionar a sala que vai exibir aquele filme<br>7a. O sistema vai pedir para o administrador as informações da sessão (horário, se é 3D ou não, dias de exibição e tudo mais)<br>8a. O administrador vai preencher as informações e o sistema deve cadastrar a nova sessão e permitir que os clientes a vejam.<br>9a. O fluxo retorna ao passo 3 do fluxo principal.<br><br>4b. Ao selecionar a opção “Editar sessão” o sistema vai apresentar as salas com sessões cadastradas e quais filmes estão em cada sala.<br>5b. O administrador vai selecionar a sala que deseja.<br>6b. O sistema vai apresentar as informações das sessões daquela sala.<br>7b. O administrador seleciona a sessão que quer editar.<br>8b. O administrador vai fornecer as novas informações daquela sessão (novo horário, novo dia e etc.)<br>9b. O fluxo volta ao passo 3 do fluxo principal.<br><br>4c. Ao selecionar a opção “Remover sessão” o sistema vai apresentar as salas com sessões cadastradas e quais filmes estão em cada sala.<br>5c. O administrador vai selecionar a sala que deseja.<br>6c. O sistema vai apresentar as informações das sessões daquela sala.<br>7c. O administrador seleciona a sessão que quer remover.<br>8c. O sistema valida se nenhum ingresso daquela sessão foi vendido, caso não tenha sido exibe um pedido de confirmação de exclusão ao administrador.<br>9c. O administrador confirma a exclusão da sessão<br>10c. O fluxo volta ao passo 3 do fluxo principal. |
| Fluxo Exceção | 8c. Caso a sessão já tenha ingressos vendidos o sistema da erro e exibe uma mensagem informando que não pode excluir aquela sessão. |

---

### UC 06 – Consultar catálogo
| Identificação | UC 06 – Consultar catálogo |
|---------------|----------------------------------------|
| Função | Permite que clientes pesquisem filmes e sessões disponíveis para assistir. |
| Atores | Cliente |
| Pré-condição | O sistema deve estar disponível para registro. |
| Pós-condição | O sistema exibe a lista de filmes em cartaz. |
| Fluxo principal | 1. O cliente acessa a funcionalidade "Pesquisar".<br>2. O sistema exibe campo de busca.<br>3. O cliente preenche o campo com o termo de pesquisa.<br>4. O sistema verifica os filmes equivalentes ao termo de pesquisa.<br>5. O sistema exibe uma lista de filmes disponíveis para a compra do ingresso.<br>6. O cliente pode selecionar o filme que quer ver dentro dos disponíveis |
| Fluxo Alternativo | 1a. O cliente navega pela página inicial em vez de usar a busca.<br>2a. O cliente seleciona o filme dentro das opções disponíveis na página inicial |
| Fluxo Exceção | 4a. Se o cliente pesquisar um filme que não está em cartaz, o sistema exibe uma mensagem informando que o filme não foi encontrado. |

---

### UC 07 – Realizar cadastro 
| Identificação | UC 07 – Realizar cadastro  |
|---------------|-----------------------------|
| Função | Permite que clientes se cadastrem no sistema do cinema. |
| Atores | Cliente |
| Pré-condição | O sistema deve estar disponível para registro. |
| Pós-condição | Permite que os dados dos clientes sejam armazenados, criando assim uma conta no sistema. |
| Fluxo principal | 1. O cliente acessa a funcionalidade "Cadastrar-se".<br>2. O sistema exibe um formulário solicitando nome, data de nascimento, e-mail, CPF, senha, endereço, telefone.<br>3. O cliente preenche os campos obrigatórios.<br>4. O cliente confirma o envio.<br>5. O sistema valida os dados.<br>6. O sistema registra o usuário no banco de dados.<br>7. O sistema envia confirmação para o cliente. |
| Fluxo Alternativo |  |
| Fluxo Exceção | 5a. Se o cliente não preencher os campos obrigatórios (nome, data de nascimento, e-mail, CPF, senha, endereço, telefone), o sistema exibe mensagem de erro destacando os campos faltantes.<br>O fluxo retorna ao passo 2 do fluxo principal.<br><br>5b. Se o cliente já possuir cadastro, o sistema exibe mensagem de erro informando que os dados já foram armazenados. |

---

### UC 08 – Cadastrar-se no programa de fidelidade
| Identificação | UC 08 – Cadastrar-se no programa de fidelidade |
|---------------|----------------------------------------|
| Função | Permite que os dados dos clientes sejam armazenados, criando assim uma conta no sistema. |
| Atores | Cliente |
| Pré-condição | O sistema deve estar disponível para registro. |
| Pós-condição | O cliente é registrado na base de dados com os dados informados.<br>O cliente recebe confirmação do registro via sistema. |
| Fluxo principal | 1. O cliente acessa a funcionalidade "Cadastrar-se no programa de fidelidade".<br>2. O sistema exibe um formulário solicitando e-mail, CPF e senha.<br>3. O cliente preenche os campos obrigatórios.<br>4. O cliente confirma o envio.<br>5. O sistema valida os dados.<br>6. O sistema registra o usuário no banco de dados.<br>7. O sistema envia confirmação para o cliente. |
| Fluxo Alternativo |  |
| Fluxo Exceção | 5a. Se o cliente não preencher os campos obrigatórios (e-mail, CPF e senha), o sistema exibe mensagem de erro destacando os campos faltantes.<br>O fluxo retorna ao passo 2 do fluxo principal.<br><br>5b. Se o cliente já possuir cadastro, o sistema exibe mensagem de erro informando que os dados já foram armazenados. |

---

### UC 09 – Selecionar os assentos
| Identificação | UC 09 – Selecionar os assentos |
|---------------|-----------------------------|
| Função | Permite ao cliente selecionar os assentos dentro da sessão. |
| Atores | Cliente |
| Pré-condição | O sistema deve estar disponível para registro. |
| Pós-condição |  |
| Fluxo principal | 1. O sistema verifica se faltam mais de 2 dias para a sessão escolhida e se está cadastrado no programa de fidelidade para ser elegível a utilizar os melhores assentos.<br>2. O sistema bloqueia os melhores assentos.<br>3. O sistema exibe o mapa de assentos em tempo real.<br>4. O cliente seleciona os assentos desejados.<br>5. O cliente confirma a escolha.<br>6. O sistema valida os dados.<br>7. O sistema direciona o cliente para a seleção do tipo de ingresso. |
| Fluxo Alternativo | 2a. O sistema libera os melhores assentos para os clientes cadastrados no programa de fidelidade comprados com pelo menos 2 dias de antecedência. O fluxo retorna ao passo 3 do fluxo principal.<br><br>2b. O sistema libera os melhores assentos para todos os clientes se faltar menos de 2 dias para a sessão. O fluxo retorna ao passo 3 do fluxo principal. |
| Fluxo Exceção | 4a. Se o cliente selecionar um assento que já foi vendido, o sistema exibe mensagem informando que aquele assento não está disponível. |

---

### UC 10 – Fazer login
| Identificação | UC 10 – Fazer login |
|---------------|------------------------------|
| Função | Vincular a compra ao cliente. |
| Atores | Cliente |
| Pré-condição | O sistema deve estar disponível para registro.<br>O cliente ter concluído a seleção dos assentos. |
| Pós-condição | O cliente poderá seguir com o fluxo de compra desses ingressos. |
| Fluxo principal | 1. Sistema apresenta um formulário solicitando e-mail e senha.<br>2. Cliente preenche as informações obrigatórias (e-mail e senha) e tenta fazer o login.<br>3. Sistema valida o login.<br>4. Caso o login seja valido o cliente pode seguir o fluxo de compra dos assentos que foram selecionados.<br> |
| Fluxo Alternativo |  |
| Fluxo Exceção | 4a. Caso o login não foi valido o sistema mostra na tela que o e-mail ou a senha estão incorretos. |

---

### UC 11 – Selecionar o tipo de ingresso
| Identificação | UC 11 – Selecionar o tipo de ingresso |
|---------------|------------------------|
| Função | Permitir que o cliente escolha o tipo de ingresso (inteira, meia, gratuito). |
| Atores | Cliente |
| Pré-condição | O sistema deve estar disponível para registro.<br>O cliente ter concluído a seleção dos assentos. |
| Pós-condição | O cliente poderá realizar o pagamento do seu ingresso. |
| Fluxo principal | 1. Sistema apresenta tipos de ingresso.<br>2. Cliente seleciona tipo.<br>3. Sistema calcula preço. |
| Fluxo Alternativo | 2a. Se o cliente fizer parte do programa de fidelidade e for o mês do seu aniversário ele poderá selecionar como tipo do ingresso o ingresso de aniversário.<br>3a. O sistema não fara a cobrança do ingresso se for do tipo de aniversário |
| Fluxo Exceção |  |

---

### UC 12 – Comprar ingresso
| Identificação | UC 12 – Comprar ingresso |
|---------------|-------------------------------|
| Função | O cliente poderá comprar o ingresso para a sessão selecionada. |
| Atores | Cliente e API de Pagamento |
| Pré-condição | O sistema deve estar disponível para registro. |
| Pós-condição | O sistema registra o pagamento.<br>O sistema gera uma confirmação do pagamento. |
| Fluxo principal | 1. O cliente acessa a funcionalidade "Pagamento".<br>2. O sistema exibe opções de pagamento via API.<br>3. O cliente seleciona "Cartão de Crédito".<br>4. O cliente informa os dados do cartão de crédito.<br>5. O cliente confirma o pagamento.<br>6. O sistema registra o pagamento.  <br>7. O sistema envia uma confirmação do pagamento para o cliente.<br>8. O ingresso é enviado pelo sistema via e-mail para o cliente  |
| Fluxo Alternativo | 3a. O cliente seleciona “Pix”, o sistema exibe um QR Code e um código de transação.<br>O fluxo retorna para o passo 5 do fluxo principal.<br><br>8a. O cliente recebe o ingresso impresso fisicamente na bilheteria informando o código da compra. |
| Fluxo Exceção | 5a. Se o pagamento do cliente falhar ou não for autorizado, o sistema exibe mensagem de erro informando que o pagamento não foi concluído.<br>O fluxo retorna ao passo 1 do fluxo principal. |

---

### UC 13 – Gerar relatórios
| Identificação | UC 13 – Gerar relatórios |
|---------------|-------------------------------|
| Função | Permite que a ANCINE receba informações sobre as vendas da rede de cinemas. |
| Atores | ANCINE |
| Pré-condição | O sistema deve ter compras registradas. |
| Pós-condição | A ANCINE recebe relatórios consolidados via sistema. |
| Fluxo principal | 1. Após o término de cada sessão, o sistema gera relatórios automáticos.<br>2. O sistema registra para cada sessão, a quantidade de ingressos vendidos e a renda obtida, além de registrar a quantidade de ingressos de meia-entrada vendidos por categoria (estudantes, maiores de 65 anos, professores).<br>3. O sistema permite a emissão de relatórios consolidados por filme, sala, cinema e período.<br>4. O sistema mantém o histórico de reservas e vendas para auditoria. |
| Fluxo Alternativo |  |
| Fluxo Exceção | 2a. Se o sistema não tiver registros de compras, o sistema exibe uma mensagem informando que não há dados para exibir. |