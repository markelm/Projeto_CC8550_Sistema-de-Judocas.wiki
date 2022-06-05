Casos de teste

### 1. Adicionar Aluno

|IDENTIFICADOR DO CASO DE TESTE:|E1 - Aadicionar Aluno|
| :- | :- |
|DESCRIÇÃO:|Registra dados do aluno no sistema|
|Pré-Condições|<p>1. O secretário está com o sistema iniciado na tela principal.</p><p>2. A taxa de filiação já foi paga;</p>|
|Fluxo de ações|<p>1. O usuário seleciona a opção “Cadastrar Aluno” do sistema</p><p>2. O usuário insere os dados do Aluno no sistema;</p><p>3. O usuário seleciona a opção “Confirmar Cadastro”</p><p>4. O Sistema confirma a filiação do Aluno e fornece o número de filiado;</p>|
|Pós Condições|O Sistema emitiu a carteira de filiado|
|CRITÉRIO DE SUCESSO:|<p>Segurança: O sistema exibe a tela de cadastro do aluno com os campos a serem preenchidos vazios</p><p>Segurança: O sistema confirma o cadastro do aluno</p>|

### 2. Buscar Aluno

|IDENTIFICADOR DO CASO DE TESTE:|E2 - Buscar Aluno|
| :- | :- |
|DESCRIÇÃO:|Pesquisa por alunos cadastrados no sistema|
|Pré-Condições|<p>1. Já existem alunos cadastrados no sistema;</p><p>2. O secretário já sabe qual aluno vai buscar e algumas dados sobre ele;</p><p>3. O secretário está com o sistema iniciado na tela principal.</p>|
|Fluxo de ações|<p>1. O usuário seleciona a opção “Pesquisar Aluno” no sistema;</p><p>2. O usuário efetua a busca do aluno com os dados que ele já tem conhecimento</p><p>3. O usuário seleciona a opção “Buscar”;</p><p></p>|
|Pós Condições|x|
|CRITÉRIO DE SUCESSO:|<p>Segurança: O sistema exibe a tela de busca de aluno com os campos a serem preenchidos vazios</p><p>Segurança: o sistema retorna apenas os dados do aluno que foi pesquisado</p>|

### 3. Atualizar Aluno

|IDENTIFICADOR DO CASO DE TESTE:|E3 - Atualizar Aluno|
| :- | :- |
|DESCRIÇÃO:|Atualiza os dados pessoais de um aluno previamente cadastrado no sistema.|
|Pré-Condições|<p>1. O usuário sabe o número de registro do Aluno na Federação, ou sabe outras informações para que possa localizá-lo no sistema;</p><p>2. O usuário está com o sistema iniciado na tela principal.</p>|
|Fluxo de ações|<p>1. O usuário seleciona a opção “Atualizar Aluno” no sistema;</p><p>2. O usuário fornece ao sistema o número de registro do Aluno a ser atualizado;</p><p>3. O usuário fornece os novos dados do Aluno;</p><p>4. O usuário seleciona a opção “Atualizar Dados”</p><p></p>|
|Pós Condições|x|
|CRITÉRIO DE SUCESSO:|<p>Segurança: O sistema exibe a tela de atualização de aluno com os campos a preencher vazios;</p><p>Segurança: O Sistema confirma a atualização dos dados do Aluno;</p>|

### 4. Adicionar Professor

|IDENTIFICADOR DO CASO DE TESTE:|E4 - Adicionar Professor|
| :- | :- |
|DESCRIÇÃO:|Registra um professor no sistema|
|Pré-Condições|<p>1. O usuário está com o sistema iniciado na tela principal.</p><p>2. O Professor foi autorizado pela Federação para ministrar aulas de judô;</p>|
|Fluxo de ações|<p>2. O usuário seleciona a opção “Cadastrar Professor” no sistema;</p><p>3. Se o Professor já tem registro no Sistema como Aluno</p><p>`  `3.1 O usuário seleciona a opção “Buscar Filiado”;</p><p>`  `3.2 O usuário informa os dados que sabe sobre o Professor;</p><p>`  `3.3 O usuário seleciona a opção “Buscar”</p><p>`  `3.4 O usuário seleciona o professor que está procurando;</p><p>4. Senão</p><p>`  `4.1 O usuário insere os dados do Professor ao Sistema;</p><p>5. O usuário insere as Entidades em que o professor ministra aulas;</p><p>6. O usuário seleciona a opção “Confirmar Cadastro”;</p>|
|Pós Condições|x|
|CRITÉRIO DE SUCESSO:|<p>Segurança: O sistema exibe com campos vazios a tela de cadastro de professores</p><p>Segurança: O sistema mostra a tela de busca de filiados com os campos vazios</p><p>Segurança: O sistema retorna uma lista de possíveis professores</p><p>Segurança: O Sistema deve confirmar o cadastro do Professor e informar o número de filiado do mesmo;</p><p></p>|

### 5. Buscar Professor

|IDENTIFICADOR DO CASO DE TESTE:|E5 - Buscar professor|
| :- | :- |
|DESCRIÇÃO:|Pesquisa por professores cadastrados no sistema|
|Pré-Condições|<p>1. Já existem professores cadastrados no sistema de judocas;</p><p>2. O usuário já sabe qual professor vai buscar e algumas dados sobre ele;</p><p>3. O usuário está com o sistema iniciado na tela principal.</p>|
|Fluxo de ações|<p>1. O usuário seleciona a opção “Pesquisar Professor” no sistema;</p><p>2. O usuário fornece ao sistema os dados que ele já sabe sobre o professor;</p><p>3. O usuário seleciona a opção “Buscar”;</p>|
|Pós Condições|x|
|<p>CRITÉRIO DE SUCESSO:</p><p></p>|<p>Segurança: O Sistema exibe a tela de busca de professores com os campos a serem preenchidos vazios.</p><p>Segurança: O sistema retorna uma lista de possíveis professores de acordo com os dados fornecidos pelo usuário.</p>|

### 6. Atualizar Professor

|IDENTIFICADOR DO CASO DE TESTE:|E6 - Atualizar Professor|
| :- | :- |
|DESCRIÇÃO:|Atualiza os dados pessoais de um professor previamente cadastrado no sistema.|
|Pré-Condições|<p>1. O usuário sabe o número de registro do Professor;</p><p>2. O usuário está com o sistema iniciado na tela principal.</p>|
|Fluxo de ações|<p>1. O usuário seleciona a opção “Atualizar Professor” no sistema;</p><p>2. O usuário fornece ao sistema o número de registro do Professor a ser atualizado;</p><p>3. O usuário fornece os novos dados do Professor;</p><p>4. O usuário seleciona a opção “Atualizar Dados</p>|
|Pós Condições|x|
|CRITÉRIO DE SUCESSO:|<p>Segurança: O sistema exibe a tela de atualização de professores com os campos a serem preenchidos vazios</p><p>Segurança: O sistema exibe apenas os dados do professor a ser atualizado.</p><p>Segurança: O sistema confirma a atualização dos dados do professor.</p>|

### 7. Adicionar Entidade

|IDENTIFICADOR DO CASO DE TESTE:|E7 - Adicionar Entidade|
| :- | :- |
|DESCRIÇÃO:|Registra uma Entidade no sistema|
|Pré Condições|1. O usuário está com o sistema iniciado na tela principal.|
|Fluxo de ações|<p>1. O usuário seleciona a opção “Cadastrar Entidade” no sistema;</p><p>2. O usuário insere os dados da Entidade no Sistema;</p><p>3. O usuário seleciona a opção “Confirmar Cadastro”;</p>|
|Pós Condições|x|
|<p>CRITÉRIO DE SUCESSO:</p><p></p>|<p>Segurança: O Sistema exibe a tela de cadastro de entidades com os campos a serem preenchidos vazios;</p><p>Segurança: O Sistema confirma o cadastro da Entidade.</p>|



### 8. Buscar Entidade

|IDENTIFICADOR DO CASO DE TESTE|E8 – Buscar Entidade|
| :- | :- |
|DESCRIÇÃO:|Pesquisa por entidades cadastradas no sistema|
|Pré-Condições|<p>1. Já existem entidades cadastradas no sistema;</p><p>2. O usuário já sabe qual entidade vai buscar;</p><p>3. O usuário está com o sistema iniciado na tela principal.</p>|
|Fluxo de ações|<p>1. O usuário seleciona a opção “Pesquisar Entidades” no sistema;</p><p>2. O usuário fornece ao sistema os dados que ele já sabe sobre a entidade;</p><p>3. O usuário seleciona a opção “Buscar”;</p>|
|Pós Condições|x|
|CRITÉRIO DE SUCESSO:|<p>Segurança: O Sistema exibe a tela de busca de entidades com os campos a serem preenchidos vazios.</p><p>Segurança: O sistema retorna uma lista com as entidades procuradas pelo usuário</p>|

### 9. Atualizar Entidade

|IDENTIFICADOR DO CASO DE TESTE|E9 – Atualizar Entidade|
| :- | :- |
|DESCRIÇÃO|Atualiza os dados de uma Entidade previamente cadastrada no sistema.|
|Pré Condições|1. O usuário está com o sistema iniciado na tela principal.|
|Fluxo de ações|<p>1. O usuário seleciona a opção “Atualizar Entidade” no sistema;</p><p>2. O usuário fornece ao sistema o número de registro da Entidade a ser atualizada;</p><p>3. O usuário fornece os novos dados da Entidade;</p><p>4. O usuário seleciona a opção “Atualizar Dados”</p>|
|Pós Condições|x|
|CRITÉRIO DE SUCESSO|<p>Segurança: O sistema exibe a tela de atualização de entidades com os campos a serem preenchidos vazios</p><p>Segurança: O sistema exibe os dados da entidade que a serem atualizados</p><p>Segurança: O sistema confirma a atualização dos dados da Entidade</p>|




