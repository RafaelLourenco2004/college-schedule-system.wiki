# Endpoints

## Curso

   ### Endpoints
    
   1. Consultar os cursos do sistemas

      GET /course

      GET /course/{id}

      | Parâmetro  | Tipo     | Descrição |
      |------------|---------|-------------|
      | `id`     | uuid  | Id do curso |

      #### Resposta esperada (200 OK)

      ![image](https://github.com/user-attachments/assets/8f6dd3ae-b50d-427c-a0de-cc096f0cc00d)

      #### Possíveis erros

      - (404 NOT FOUND)
      
         Se o id passado como parâmetro não existir no sistema
         
        ![image](https://github.com/user-attachments/assets/bb922195-0ba7-46b8-847b-ce0d6cce9e2d)

   2. Criar um novo curso

       POST /course

       #### Corpo da requisição

      | Atributo   | Tipo     | Obrigatório | Descrição |
      |------------|---------|-------------|------------|
      | `name`    | string  | ✅ Sim       | Nome do curso |
      | `totalCredits` | number  | ✅ Sim       | Número de créditos que deve ser atingido para um aluno se formar em determinado curso |
      | `acronymId` | string | ✅ Sim | Sigla que representa o curso |


       ![image](https://github.com/user-attachments/assets/9bfda5b4-45fd-405b-a2f3-6b7c1897b961)

       #### Resposta esperada (201 CREATED)
     
       ![image](https://github.com/user-attachments/assets/9dc1a967-60c3-480d-a7c5-3e0e3566765e)

       #### Possíveis erros

       - (400 BAD REQUEST)
   
          Se faltar algum parametro obrigatório no corpo da requisição
          
          ![image](https://github.com/user-attachments/assets/701a7bec-c852-4a85-9aab-c41f97124fef)

      
## Disciplina 

   ### Endpoints

   1. Consultar as disciplinas do sistema

      GET /subject

      GET /subject/{id}

      | Parâmetro   | Tipo     | Descrição |
      |------------|---------|-------------|
      | `id`     | uuid  |  Id do surso |

      #### Resposta esperada (200 OK)

      ![image](https://github.com/user-attachments/assets/4f5b2e24-8f01-4dd1-a4f2-53317354cb8c)

      #### Possíveis erros

      - (404 NOT FOUND)

      Se o id passado como parâmetro não existir no sistema

      ![image](https://github.com/user-attachments/assets/f998e6ce-be23-4ab4-b733-bb2ae6c1e25d)

   2. Criar uma nova disciplina

      POST /subject/{courseId}

      #### Corpo da requisição

      | Atributo   | Tipo     | Obrigatório | Descrição |
      |------------|---------|-------------|------------|
      | `name`  | uuid | ✅ Sim  | Nome da disciplina |
      | `credit` | number | ✅ Sim | Numero de créditos da disciplina que contam para a conclusão do curso |
      | `semester` | char |  ✅ Sim | Semestre do qual a disciplina pertence (Valores aceitos: 1, 2, 3, 4, 5, 6, 7 ou 8) |
      | `dependenciesId` | [disciplina] | ❌ Não | Ids das disciplinas das quais uma disciplina possui uma pré-dependência |
   
      ![image](https://github.com/user-attachments/assets/ee391750-97a5-466d-a6c0-f3d55fb5cff4)

      #### Resposta esperada (201 CREATED)
      
      ![image](https://github.com/user-attachments/assets/af81d6c9-2887-4c32-a821-572db09b4bc5)

      ####  Possíveis erros

      - (400 BAD REQUEST)

         Se faltar algum parametro obrigatório no corpo da requisição
         
         ![image](https://github.com/user-attachments/assets/a8aa7a76-ba34-4569-92eb-0e6d4bd7f513)

      - (404 NOT FOUND)

         . Se o id do curso passado como parâmetro não existir
         
         ![image](https://github.com/user-attachments/assets/fccc26ac-7a90-4c4c-a70c-6605f0a42ab5)

         . Se o id de alguma dependência passada no corpo da requisição não existir

         ![image](https://github.com/user-attachments/assets/fbe39c49-1545-420a-8919-70d877936f17)
 
## Classe

   ### Endpoints

   1. Consultar as classes do sistema

      GET /classes

      GET /classes/{id}

      | Parâmetro   | Tipo      | Descrição |
      |------------|---------|-------------|
      | `id` | uuid |  Id atribuído pelo sistema |

      #### Resposta esperada (200 OK)
    
      ![image](https://github.com/user-attachments/assets/df5b63d8-cb96-44a1-9f71-49c3bc0c6411)

      #### Possíveis erros

      - (404 NOT FOUND)

         Se o id passado como parâmetro não existir no sistema

         ![image](https://github.com/user-attachments/assets/af7df93a-6f74-47b9-b1a0-58694d776d50)

   2. Criar uma nova classe

      POST /classes/{courseId}

      #### Corpo de requisição

      | Atributo   | Tipo     | Obrigatório | Descrição |
      |------------|---------|-------------|------------|
      | `name` | string | ✅ Sim | Nome da classe |
      | `capacity` | number | ✅ Sim | Capacidade máxima da classe |
      | `semester` | char | ✅ Sim | Semestre do qual a classe pertence (Valores aceitos: 1, 2, 3, 4, 5, 6, 7 ou 8)

      ![image](https://github.com/user-attachments/assets/f02e2613-4331-41b6-bd87-3cb424300932)

      #### Resposta esperada (201 CREATED)

      ![image](https://github.com/user-attachments/assets/cb7b9930-e2fc-4d9a-ae4b-2877cb314319)

      #### Possíveis erros

         - (400 BAD REQUEST)

            Se faltar algum parametro obrigatório no corpo da requisição
          
            ![image](https://github.com/user-attachments/assets/73dd38af-075c-417a-83d9-7ee179692bb3)

         - (404 NOT FOUND)

            Se o id do curso passado como parâmetro não existir

            ![image](https://github.com/user-attachments/assets/12975263-23fc-4d20-984e-edbc187a57e7)

## Aula

   ### Endpoints

   1. Criar uma nova aula

      POST /lesson/{subjectId}/{classroomId}

      | Parâmetro   | Tipo  | Descrição |
      |------------|---------|-------------|
      | `subjectId`| uuid | Id da disciplina da qual aula está associada |
      | `classroomId`| uuid | Id da classe da qual a aula está associada |

      #### Corpo da requisição

      | Atributo   | Tipo     | Obrigatório | Descrição |
      |------------|---------|-------------|------------|
      | `weekday` | string | ✅ Sim | Dia da semana que a aula será ministrada |
      | `startTime` | string | ✅ Sim | Horário previsto para a aula começar|
      | `endTime` | string | ✅ Sim | Horário previsto para a aula terminar|
      

      ![image](https://github.com/user-attachments/assets/12bd2313-e4c2-4857-a565-f47403742cb2)

      #### Resposta esperada (201 CREATED)

      ![Captura de tela 2025-03-08 214627](https://github.com/user-attachments/assets/c4d4591a-d976-4269-a52e-26e00c69f9a0)

      #### Possíveis erros

         - (404 NOT FOUND)

            . Se o subjectId passado como parâmetro não existir
            
            ![image](https://github.com/user-attachments/assets/4af7d6bd-9596-4ba1-9359-88494fd415c0)

            . Se o classroomId passado como parâmetro não existir

            ![image](https://github.com/user-attachments/assets/76e68fca-ae90-4643-b558-0b1e75df9e57)

         - (400 BAD REQUEST)

            . Ao tentar relacionar uma disciplina e uma classe de diferentes semestres
            
            ![image](https://github.com/user-attachments/assets/20aa1a39-4782-443b-8175-4db7479fe979)

            . Se weekday não for um dos valores validos (monday, tuesday, wednesday, thursday, friday, saturday, sunday)

            ![image](https://github.com/user-attachments/assets/4eac96de-32fd-46ad-9c02-bce94f854830)

            . Se startTime ou endTime não seguir o formato HH:mm

            ![image](https://github.com/user-attachments/assets/77fbace9-2503-4d93-b47e-df97dfcb73ff)


   2. Consultar as aulas do sistema

      GET /lesson

      #### Resposta esperada (200 OK)

      ![Captura de tela 2025-03-08 214627](https://github.com/user-attachments/assets/c4d4591a-d976-4269-a52e-26e00c69f9a0)

## Estudante

   ### Endpoints

   1. Registrar um novo estudante

      POST /student/{courseId}

      | Parâmetro   | Tipo     |  Descrição |
      |------------|---------|-------------|
      | `courseId` | uuid | Curso do estudante |

      #### Corpo da requisição

      | Atributo   | Tipo     | Obrigatório | Descrição |
      |------------|---------|-------------|------------|
      | `id` | uuid | ✅ Sim | Identificador escolhido pelo estudante | 
      | `name` | string | ✅ Sim | Nome do estudante |

      ![image](https://github.com/user-attachments/assets/ea51f52e-ccf1-43dd-ba65-148e4a10ab95)

      #### Resposta esperada (201 CREATED)

      ![image](https://github.com/user-attachments/assets/107654d9-a69e-4aa7-b594-fbf7881f7030)

      #### Possíveis erros

         - (404 NOT FOUND)

            . Se o courseId passado não existir

            ![image](https://github.com/user-attachments/assets/618347ca-391f-4150-b020-0874c8541d8e)

         - (400 BAD REQUEST)

            . Se o id não corresponder ao formato requerido

            ![image](https://github.com/user-attachments/assets/f8ca6458-746c-4a8f-9031-e32a18ddf49b)

            . Se o id já estiver sendo usado
    
            ![image](https://github.com/user-attachments/assets/a520cdbc-3ee8-4239-9e09-6fb0498a56e6)

   2. Consultar os estudantes do sistema

      GET /student

      GET /student/{studentId}

      | Parâmetro   | Tipo     |  Descrição |
      |------------|---------|-------------|
      | `studentId` | uuid | Id do student |

      #### Resposta esperada (200 0K)

      ![Captura de tela 2025-03-08 222849](https://github.com/user-attachments/assets/f3192ab6-03e9-440f-934b-af136ff3396a)

## Grade Horária

   ### Endpoints

   1. Montar grade horaria

      Gera uma proposta de grade horária com a maior quantidade possível de disciplinas sem haver conflito de horário entre elas.

      GET /schedule

      #### Corpo da requisição

      | Atributo   | Tipo     | Obrigatório | Descrição |
      |------------|---------|-------------|------------|
      | `requiredLessonIds` | {} | ❌ Não | Id das aulas que o usuário deseja incluir na grade, independentemente se essas aulas fazem parte da grade com a maior quantidade de aulas atribuídas |
      | `startTime` | string | ✅ Sim | Limite inferior da faixa horária das aulas | 
      | `endTime` | string | ✅ Sim | Limite superior da faixa horária das aulas | 


      ![image](https://github.com/user-attachments/assets/1b4c7f5a-6269-4690-9dee-1377114f55bc)

      #### Resposta esperada (200 OK)

      ![image](https://github.com/user-attachments/assets/2868bb9c-a608-4956-8e86-f93de341496f)

      #### Possíveis erros

         - (400 BAD REQUEST)

            . Se startTime ou endTime não forem passados
 
            ![image](https://github.com/user-attachments/assets/7860a73f-cd1a-45ea-b1f5-2e525ad4f820)

            . Se startTime ou endTime não seguirem o padrão HH:mm

            ![image](https://github.com/user-attachments/assets/17ab9ba1-2ed4-4f9e-bc10-b51fc4843ac1)

## Matrícula 

   ### Endpoints

   1. Matricular estudante nas aulas desejadas

      POST /enrollment/{studentId}

      | Parâmetro   | Tipo     |  Descrição |
      |------------|---------|-------------|
      | `studentId` | uuid | Id do student |

      #### Corpo da requisição

      | Atributo   | Tipo     | Obrigatório | Descrição |
      |------------|---------|-------------|------------|
      | `subjectId` | uuid | ✅ Sim | Id da disciplina correspondente a aula desejada | 
      | `classroomId` | uuid | ✅ Sim | Id da classe correspondente a aula desejada | 

      ![image](https://github.com/user-attachments/assets/6726ae08-2725-4137-906b-0a83601e7193)

      #### Resposta esperada (200 OK)

      ![Captura de tela 2025-03-08 222849](https://github.com/user-attachments/assets/f3192ab6-03e9-440f-934b-af136ff3396a)

      #### Possíveis erros 

         - (404 NOT FOUND)

         . Se o studentId passado não existir

         ![image](https://github.com/user-attachments/assets/1b2ebc97-f04f-4bd6-8084-fa84d4ceef1a)

         - (400 BAD REQUEST)

         . Ao tentar matricular-se em uma disciplina da qual nem todas as dependências foram concluidas

         ![image](https://github.com/user-attachments/assets/65b9c9b4-5dd2-45e7-ab24-a948025f7641)

         













      


