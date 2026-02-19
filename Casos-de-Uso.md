## Diagrama de Casos de Uso
<br>
<img width="1142" height="921" alt="Diagrama_Caso_de_Uso" src="https://github.com/user-attachments/assets/56e33c0b-64ab-48f0-ad8b-d8e2207b0580" />

<br><br><br>

## Descrição dos Casos de Uso 

### UC 01 – Sincronizar lista oficial de filmes
| Identificação | UC 01 – Sincronizar lista oficial de filmes |
|---------------|-----------------------|
| Função | Permite que o cinema se mantenha atualizado com os filmes que podem ser exibidos conforme a Agência Nacional do Cinema (ANCINE). |
| Atores | ANCINE |
| Pré-condição | O sistema da rede de cinemas deve estar disponível para uso.<br>A integração com o sistema da ANCINE deve estar previamente configurada. |
| Pós-condição | O sistema deve disponibilizar a lista oficial de filmes da ANCINE. |
| Fluxo principal | 1. O sistema inicia automaticamente o processo de sincronização por rotina mensal.<br>2. O sistema envia uma requisição ao sistema da ANCINE solicitando a lista de filmes autorizados para exibição.<br>3. O sistema da ANCINE retorna os dados dos filmes contendo título, descrição, classificação indicativa, duração, gênero, formatos disponíveis.<br>4. O sistema recebe os dados.<br>5. O sistema compara a lista recebida com a base de dados local.<br>6. O sistema atualiza os registros existentes quando houver alteração. |
| Fluxo Alternativo |  |
| Fluxo Exceção | 2a. Se o sistema não receber resposta do sistema da ANCINE dentro do tempo limite, o sistema registra a falha de comunicação, o sistema mantém a última lista válida armazenada, o sistema agenda uma nova tentativa de sincronização. |

---

### UC 02 – Gerenciar salas
| Identificação | UC 02 – Gerenciar salas |
|---------------|-------------------------|
| Função | Permite que os administradores gerenciem as salas do cinema. |
| Atores | Administrador |
| Pré-condição | O sistema deve possuir a lista oficial de filmes sincronizada. |
| Pós-condição | O sistema deve disponibilizar as salas cadastradas em cada cinema. |
| Fluxo principal | 1.	O administrador acessa a funcionalidade “Gerenciar salas”.<br>2. O sistema exibe a lista de salas já cadastradas.<br>3. O administrador seleciona a ação desejada: “Cadastrar Sala” ou “Remover Sala”.<br>3a. Se o administrador selecionar a opção “Cadastrar Sala”, o sistema exibe um formulário solicitando o identificador da sala, a capacidade máxima e o tipo de projeção (2D, 3D). E o administrador preenche os dados solicitados.<br>3b. Se o administrador selecionar a opção “Remover Sala”, o administrador escolhe a sala desejada para a remoção.<br>4.	O sistema solicita a confirmação da ação escolhida.<br>5.	O administrador confirma.<br>6.	O sistema valida as informações.<br>7. O sistema executa a ação solicitada.<br>8. O sistema exibe a confirmação da ação realizada. |
| Fluxo Alternativo | |
| Fluxo Exceção | 6a. Se o administrador não preencher os campos obrigatórios, o sistema exibe mensagem de erro destacando os campos faltantes. O fluxo retorna ao passo 3a do fluxo principal.<br><br>6b. Se o administrador tentar cadastrar uma sala com o mesmo identificador no mesmo cinema, o sistema exibe uma mensagem informando que a sala informada já foi cadastrada. O fluxo retorna ao passo 3a do fluxo principal.<br><br>6c. Se o administrador tentar remover uma sala com sessões programadas para ocorrer, o sistema exibe uma mensagem informando que a sala não pode ser removida pois possui sessões programadas. O fluxo retorna ao passo 2 do fluxo principal. |

---

### UC 03 – Gerenciar assentos
| Identificação | UC 03 – Gerenciar assentos |
|---------------|--------------------------------|
| Função | Permite que os administradores gerenciem os assentos das salas. |
| Atores | Administrador |
| Pré-condição | O sistema deve ter ao menos uma sala previamente cadastrada. |
| Pós-condição | O sistema disponibiliza os assentos para a programação de sessões. |
| Fluxo principal | 1.	O administrador acessa a funcionalidade “Gerenciar assentos”.<br>2. O sistema apresenta a lista de salas cadastradas.<br>3. O administrador seleciona a sala desejada.<br>4. O sistema exibe o mapa de assentos da sala.<br>5. O administrador seleciona a ação desejada: “Cadastrar Assento”, “Editar Assento” ou “Remover Assento”.<br>5a. Se o administrador selecionar a opção “Cadastrar Assento”, o sistema exibe um formulário solicitando a fileira, coluna, número do assento e tipo do assento (comum, melhores assentos, PCD). E o administrador preenche os dados solicitados.<br>5b. Se o administrador selecionar a opção “Editar Assento”, o administrador escolhe o assento desejado, o sistema exibe os dados atuais do assento, e o administrador altera os dados.<br>5c. Se o administrador selecionar a opção “Remover Assento”, o administrador escolhe o assento desejado para a remoção.<br>6. O sistema solicita a confirmação da ação escolhida.<br>7. O administrador confirma.<br>8. O sistema valida as informações.<br>9. O sistema executa a ação solicitada.<br>10. O sistema atualiza o mapa de assentos.<br>11. O sistema exibe a confirmação da ação realizada. |
| Fluxo Alternativo |  |
| Fluxo Exceção | 8a. Se o administrador não preencher os campos obrigatórios, o sistema exibe mensagem de erro destacando os campos faltantes. O fluxo retorna ao passo 5a do fluxo principal.<br><br>8b. Se o administrador tentar cadastrar um assento que já existe, o sistema exibe uma mensagem informando que o assento informado já foi cadastrado. O fluxo retorna ao passo 5a do fluxo principal.<br><br>8c. Se o administrador tentar cadastrar mais assentos do que a capacidade máxima da sala, o sistema exibe uma mensagem informando que a quantidade de assentos não pode ultrapassar a capacidade máxima. O fluxo retorna ao passo 5 do fluxo principal. |

---

### UC 04 – Gerenciar filmes
| Identificação | UC 04 – Gerenciar filmes |
|---------------|-------------------------------|
| Função | Permite que os administradores gerenciem a lista de filmes disponível para as sessões. |
| Atores | Administrador |
| Pré-condição | O sistema deve possuir a lista oficial de filmes sincronizada com a ANCINE. |
| Pós-condição | O sistema disponibiliza o catálogo de filmes em cartaz atualizado. |
| Fluxo principal | 1.	O administrador acessa a funcionalidade “Gerenciar Filmes”.<br>2. O sistema exibe a lista de filmes atualmente em cartaz no cinema.<br>3. O administrador seleciona a ação desejada: “Disponibilizar Filme” ou “Remover Filme”.<br>3a. Se o administrador selecionar a opção “Disponibilizar Filme”, o sistema exibe a lista de filmes autorizados pela ANCINE, o administrador seleciona um filme da lista oficial, o sistema exibe os detalhes do filme (título, duração, gênero, classificação indicativa, formatos disponíveis.<br>3b. Se o administrador selecionar a opção “Remover Filme”, o sistema exibe a lista de filmes atualmente em cartaz no cinema, o administrador escolhe o filme desejado para a remoção.<br>4. O sistema solicita a confirmação da ação escolhida.<br>5. O administrador confirma.<br>6.	O sistema valida as informações.<br>7. O sistema executa a ação solicitada.<br>8. O sistema atualiza o catálogo de filmes em cartaz.<br>9. O sistema exibe a confirmação da ação realizada. |
| Fluxo Alternativo |  |
| Fluxo Exceção | 8a. Se o administrador tentar disponibilizar um filme que já está na lista dos filmes em cartaz, o sistema exibe uma mensagem informando que o filme informado já está na lista de filmes em cartaz. O fluxo retorna ao passo 3 do fluxo principal.<br><br>6b. Se o administrador tentar remover um filme com sessões programadas para ocorrer, o sistema exibe uma mensagem informando que o filme não pode ser removido pois possui sessões programadas. O fluxo retorna ao passo 3 do fluxo principal. |

---

### UC 05 – Gerenciar sessões
| Identificação | UC 05 – Gerenciar sessões |
|---------------|-------------------------------------------|
| Função | Permite que os administradores gerenciem as sessões existentes e cadastrem novas sessões. |
| Atores | Administrador |
| Pré-condição | O sistema deve possuir salas previamente cadastradas.<br>O sistema deve possuir assentos previamente cadastrados.<br>O sistema deve possuir filmes disponibilizados em cartaz. |
| Pós-condição | O sistema disponibiliza as sessões para a consulta e compra pelos clientes. |
| Fluxo principal | 1.	O administrador acessa a funcionalidade “Gerenciar as sessões”.<br>2. O sistema exibe a programação atual de sessões cadastradas.<br>3. O administrador escolhe a ação desejada: “Cadastrar Sessão”, “Editar Sessão” e “Remover Sessão”.<br>3a. Se o administrador selecionar a opção “Cadastrar Sessão”, o sistema apresenta a lista de filmes em cartaz, o administrador seleciona o filme desejado, o sistema apresenta as salas compatíveis com o formato do filme (2D/3D), o administrador seleciona a sala, o sistema exibe um formulário solicitando a data da sessão, o horário de início, o formato de exibição (dublado/legendado), e o administrador preenche as informações obrigatórias.<br>3b. Se o administrador selecionar a opção “Editar Sessão”, o administrador escolhe a sessão desejada, o sistema exibe os dados atuais da sessão, e o administrador altera os dados.<br>3c. Se o administrador selecionar a opção “Remover Sessão”, o administrador escolhe a sessão desejada para a remoção.<br>4. O sistema solicita a confirmação da ação escolhida.<br>5. O administrador confirma.<br>6. O sistema valida as informações.<br>7. O sistema executa a ação solicitada.<br>8. O sistema atualiza a programação de sessões.<br>9. O sistema exibe a confirmação da ação realizada. |
| Fluxo Alternativo |  |
| Fluxo Exceção | 6a. Se o administrador não preencher os campos obrigatórios, o sistema exibe mensagem de erro destacando os campos faltantes. O fluxo retorna ao passo 3a do fluxo principal.<br><br>6b. Se o administrador tentar cadastrar uma sessão na mesma sala e período de uma outra sessão, o sistema exibe uma mensagem informando que já existe uma sessão programada para este horário nesta sala. O fluxo retorna ao passo 3a do fluxo principal.<br><br>6c. Se o administrador tentar remover uma sessão que já tenha ingressos vendidos, o sistema exibe uma mensagem informando que não é possível remover a sessão pois já existem ingressos vendidos. O fluxo retorna ao passo 3 do fluxo principal. |

---

### UC 06 – Consultar catálogo
| Identificação | UC 06 – Consultar catálogo |
|---------------|----------------------------------------|
| Função | Permite que clientes pesquisem filmes e sessões disponíveis para a compra de ingressos. |
| Atores | Cliente |
| Pré-condição | O sistema deve possuir filmes e sessões cadastradas. |
| Pós-condição | O cliente pode prosseguir para a compra do ingresso. |
| Fluxo principal | 1. O cliente acessa a "Página Inicial".<br>2. O sistema solicita o cinema desejado.<br>3. O cliente seleciona o cinema desejado.<br>4. O sistema exibe os filmes em cartaz naquele cinema, com uma descrição do filme, a classificação indicativa, a duração, os formatos disponíveis.<br>5. O cliente seleciona um filme.<br>6. O sistema apresenta as datas disponíveis para exibição.<br>7. O cliente seleciona a data desejada.<br>8. O sistema exibe os horários das sessões disponíveis naquela data.<br>9. O cliente seleciona uma sessão.<br>10. O sistema direciona o cliente para a compra do ingresso. |
| Fluxo Alternativo | 1. O cliente acessa a funcionalidade "Pesquisar".<br>2. O sistema exibe campo de busca.<br>3. O cliente preenche o campo com o termo de pesquisa.<br>4. O sistema verifica os filmes equivalentes ao termo de pesquisa.<br>5. O sistema exibe uma lista de filmes disponíveis para a compra do ingresso.<br>6. O cliente seleciona um filme.<br>7. O sistema apresenta as datas disponíveis para exibição.<br>8. O cliente seleciona a data desejada.<br>9. O sistema exibe os horários das sessões disponíveis naquela data.<br>10. O cliente seleciona uma sessão.<br>11. O sistema direciona o cliente para a compra do ingresso. |
| Fluxo Exceção | 4a. Se o cliente pesquisar um filme que não está em cartaz, o sistema exibe uma mensagem informando que o filme não foi encontrado. |

---

### UC 07 – Cadastrar-se no programa de fidelidade
| Identificação | UC 07 – Cadastrar-se no programa de fidelidade |
|---------------|----------------------------------------|
| Função | Permite que o cliente realize o cadastro no programa de fidelidade do cinema, criando uma conta que possibilita o acesso a benefícios exclusivos, como reserva de melhores assentos e recebimento de ingresso de aniversário. |
| Atores | Cliente |
| Pré-condição | O sistema deve estar disponível para registro. |
| Pós-condição | O cliente é registrado no programa de fidelidade.<br>O sistema associa o cliente aos benefícios do programa.<br>O cliente recebe confirmação do registro via sistema. |
| Fluxo principal | 1. O cliente acessa a funcionalidade "Cadastrar-se no programa de fidelidade".<br>2. O sistema exibe um formulário solicitando nome, data de nascimento, e-mail, CPF, senha, telefone.<br>3. O cliente preenche os campos obrigatórios.<br>4. O cliente confirma o envio.<br>5. O sistema valida os dados.<br>6. O sistema registra o usuário no banco de dados.<br>7. O sistema envia confirmação para o cliente. |
| Fluxo Alternativo |  |
| Fluxo Exceção | 5a. Se o cliente não preencher os campos obrigatórios (nome, data de nascimento, e-mail, CPF, senha, telefone.), o sistema exibe mensagem de erro destacando os campos faltantes. O fluxo retorna ao passo 2 do fluxo principal.<br><br>5b. Se o cliente já possuir cadastro, o sistema exibe mensagem de erro informando que os dados já foram armazenados. |

---

### UC 08 – Autenticar-se
| Identificação | UC 08 – Autenticar-se  |
|---------------|-----------------------------|
| Função | Permite que o cliente se autentique no sistema, possibilitando o acesso à compra de ingressos e ao uso do programa de fidelidade. |
| Atores | Cliente |
| Pré-condição | O sistema deve estar disponível para uso. |
| Pós-condição | O cliente pode acessar as funcionalidades de compra e benefícios. |
| Fluxo principal | 1. O cliente acessa a funcionalidade "Cadastrar-se".<br>2. O sistema exibe um formulário solicitando nome, e-mail, CPF e senha.<br>3. O cliente preenche os campos obrigatórios.<br>4. O cliente confirma o envio.<br>5. O sistema valida os dados.<br>6. O sistema registra o usuário no banco de dados.<br>7. O sistema envia confirmação para o cliente. |
| Fluxo Alternativo | 1. O cliente acessa a funcionalidade "Login".<br>2. O sistema apresenta um formulário solicitando e-mail e senha.<br>3. O cliente preenche os campos obrigatórios.<br>4. O cliente confirma o envio.<br>5. O sistema valida os dados.<br>6. O sistema confere as informações do usuário com o banco de dados.<br>7. O sistema envia confirmação de login realizado para o cliente |
| Fluxo Exceção | 5a. Se o cliente não preencher os campos obrigatórios (nome, e-mail, CPF, senha), o sistema exibe mensagem de erro destacando os campos faltantes. O fluxo retorna ao passo 2 do fluxo principal.<br><br>6b. Se o cliente já possuir cadastro, o sistema exibe mensagem de erro informando que os dados já foram armazenados. O fluxo direciona para o passo 1 do fluxo alternativo.<br><br>7c. Se o usuário não possuir o cadastro, o sistema exibe mensagem de erro destacando que não encontrou o e-mail na base de dados. O fluxo direciona para o passo 1 do fluxo principal. |

---

### UC 09 – Comprar ingresso
| Identificação | UC 09 – Comprar ingresso |
|---------------|-------------------------------|
| Função | Permite que o cliente realize a compra de um ingresso para uma sessão específica. |
| Atores | Cliente e API de Pagamento |
| Pré-condição | O sistema deve estar disponível para uso.<br>O cliente deve ter consultado o catálogo.<br>O cliente deve estar autenticado no sistema. |
| Pós-condição | O sistema registra os assentos vinculando-os ao cliente.<br>O sistema registra o pagamento.<br>O cliente recebe o ingresso.<br>O sistema gera uma confirmação da compra para o cliente. |
| Fluxo principal | 1. O cliente acessa a sessão desejada.<br>2. O sistema verifica a disponibilidade da sessão, a antecedência mínima em relação à data da sessão, e se o cliente pertence ao programa de fidelidade.<br>3. O sistema aplica as regras de liberação dos melhores assentos.<br>4. O sistema exibe o mapa de assentos em tempo real.<br>5. O cliente seleciona o(s) assento(s) desejado(s).<br>6.  O cliente confirma a seleção de assentos.<br>7. O sistema valida a disponibilidade dos assentos.<br>8. O sistema direciona o cliente para a seleção do tipo de ingresso.<br>9. O sistema apresenta os tipos de ingresso (comum, melhores assentos, PCD).<br>10. O cliente seleciona o tipo de ingresso.<br>11. O sistema calcula o valor total da compra considerando os tipos de ingresso.<br>12. O sistema direciona o cliente para as opções de pagamento.<br>13. O sistema exibe opções de pagamento via API.<br>14. O cliente seleciona "Cartão de Crédito".<br>15. O cliente informa os dados do cartão de crédito.<br>16. O cliente confirma o pagamento.<br>17. O sistema registra o pagamento.<br>18. O sistema envia uma confirmação do pagamento para o cliente.<br>19. O ingresso é enviado pelo sistema via e-mail para o cliente.<br>20. O sistema gera uma confirmação da compra para o cliente. |
| Fluxo Alternativo | 2a. Se faltar mais de 2 dias para a sessão e o cliente for do programa de fidelidade, o sistema libera os melhores assentos. O fluxo retorna ao passo 4 do fluxo principal.<br><br>2b. Se faltar menos de 2 dias para a sessão, o sistema libera todos os assentos para qualquer cliente. O fluxo retorna ao passo 4 do fluxo principal.<br><br>9c. Se o cliente estiver cadastrado no programa de fidelidade e está no mês do seu aniversário, o sistema disponibiliza a opção de ingresso de aniversário, o cliente seleciona o ingresso de aniversário, o sistema aplica valor zero à compra. O fluxo retorna ao passo 18 do fluxo principal.<br><br>14d. O cliente seleciona “Pix”, o sistema exibe um QR Code e um código de transação. O fluxo retorna para o passo 17 do fluxo principal. |
| Fluxo Exceção | 5e. Se o cliente selecionar um assento que já foi vendido, o sistema exibe mensagem informando que aquele assento não está disponível.<br><br>16f. Se o pagamento do cliente falhar ou não for autorizado, o sistema exibe mensagem de erro informando que o pagamento não foi concluído. O fluxo retorna ao passo 12 do fluxo principal. |

---

### UC 10 – Gerar relatórios
| Identificação | UC 10 – Gerar relatórios |
|---------------|-------------------------------|
| Função | Permite que o sistema envie relatórios consolidados para à ANCINE e para fins de auditoria. |
| Atores | ANCINE |
| Pré-condição | O sistema deve possuir compras de ingressos registradas. |
| Pós-condição | A ANCINE recebe os relatórios consolidados por meio do sistema. |
| Fluxo principal | 1. Após o término de cada sessão, o sistema registra automaticamente a quantidade de ingressos vendidos, os tipos de ingressos vendidos e o valor total arrecadado.<br>2. O sistema consolida os dados da sessão no banco de dados.<br>3. O sistema exibe o relatório contendo a identificação da sessão, o filme exibido, o cinema, a sala e o período de exibição, a quantidade de ingressos vendidos, a quantidade de meias-entradas por categoria (estudantes, maiores de 65 anos, professores), o valor total arrecadado.<br>4. O sistema envia os relatórios consolidados à ANCINE.<br>5. O sistema mantém o histórico de reservas e vendas para auditoria. |
| Fluxo Alternativo |  |
| Fluxo Exceção | 4a. O sistema identifica falha no envio dos dados, o sistema registra a falha, o sistema agenda uma nova tentativa de envio, o sistema notifica o administrador sobre a falha. |