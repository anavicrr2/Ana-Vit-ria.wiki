# 1. Introdução
## 1.1 Finalidade
Este documento possui como finalidade a elucidação das questões relacionadas à implementação arquitetural do projeto Escola-X, desenvolvido nas disciplinas de Métodos de Desenvolvimento de Software e Gestão de Portfólios e Projetos de Software, que possui como cliente principal a diretoria da escola CEM 01 do Gama.
## 1.2 Escopo
Este artefato documenta assuntos relacionados a visões de casos de uso e de lógica do projeto.
# 2. Visão dos Casos de Uso
![Diagrama caso de uso drawio (1)](https://github.com/anavicrr2/Ana-Vit-ria/assets/163913059/40958286-8ef1-42d4-872b-35bff3e9e632)

# 2.1 Atores de Casos de Uso
|Ator   |Descrição|
--------|---------|
|Usuário|Alunos e terceirizados|
|Servidor|Docentes e técnicos administrativos|
|Vigilante|O responsável por consultar a posse das chaves|
## 2.2 Descrições de Casos de Uso
|Caso de Uso|Descrição|



|-----------|---------|
|UC01 -Cadastrar a posse das chaves|cadastrar a entrega da chave para o usuário|
|UC02 - Consultar a posse das chaves|Identificar qual o usuário está com o uso das chaves|
|UC03 - Transferir posse das chaves|Tranferir passar a posse da chave para um usuário|	
|UC04 - Solicitar autorização|Solicitar altorização da  posse de uma chave|
|UC05 - Autorizar posse das chaves|altorizar uma solicitação de pose de chave|
|UC06 - Retirar posse das chaves|retirar cadastrar a devolução de uma  chave de um o usuário|
|UC07 - Mover chave|cadastrar,editar,remover e atualizar os dados de uma chave|
# Visão Lógica
## 3.1 Classes


![Diagrama sem nome drawio (2)](https://github.com/user-attachments/assets/26aee834-9f76-40af-9fe8-24f59c175e4a)

## 3.2 Colaboração entre Classes
O objetivo deste tópico é apresentar as principais colaborações entre as classes para executar suas funções dentro do sistema.
### 3.2.1 Cartão CRC


![3](https://github.com/user-attachments/assets/07302ed7-abbb-4d51-bc29-6101ef1606fc)


###  3.2.2 Lógica das Responsabilidades
**Classe**: Posse

**Responsabilidades**: cadastrar() - cadastrar a posse de uma chave para um usuário.
- Verificar se o usuário existe.
- Criar objeto usuário com a matrícula do usuário repassada.
- Verificar se a chave(código) existe.
- Criar objeto chave.
- Verificar se chave está disponível.
- Verificar se o usuário tem autorização.
- Validar usuário com senha.
- Add data de entrega da chave.
- Mudar a chave para indisponível.

**Responsabilidade**: devolver() - Retirar a posse da chave de um usuário.
- Verificar se a chave existe.
- Cadastrar data  de devolução.
- Mudar  chave  para  disponível.

**Responsabilidade**: Pesquisar() - Pesquisar à posse da chave.
- Se uma chave for informada, Verificar se a chave existe
- Exibir os dados do usuário que está com á chave.
- Caso contrario, se um usuário for informado,Verificar se esse usuário existe
- Exibir os dados da chave que está de posse do usuário.

**Responsabilidade**:emAberto() -Listar todas as chaves não devolvidas.
- Filtrar as posses que não tem  data de devolução registradas
- Retornar as posses que estão em aberto.
  

**Responsabilidade**: notificação() - Gerar notificação para todos os usuários que não devolveram as chaves.
- Verificar se a chave foi devolvida verificando a data de devolução.
- gerar uma notificação,que pode ser enviada  por e-mail.
- enviar notificação aos usuários.

**Responsabilidade**: tranferir() - Transferir a posse de uma chave para outro usuário.
- Exibir lista de pessoas
- Informar data de entrega
- Mudar posse da chave do antigo usuario par o novo usuario
- Informar novo usuário.







