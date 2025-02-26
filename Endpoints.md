# Endpoints

## Curso

   ### Atributos

   | Atributo   | Tipo     | Obrigatório | Descrição |
   |------------|---------|-------------|------------|
   | `id`     | uuid  | ❌ Não       | Id atribuído pelo sistema |
   | `name`    | string  | ✅ Sim       | Nome do curso |
   | `totalCredits` | number  | ✅ Sim       | Número de créditos que deve ser atingido para um aluno se formar em determinado curso |
   | `acronymId` | string | ✅ Sim | Sigla que representa o curso |

   ### Endpoints
    
   1. Consultar os cursos do sistemas

      GET /course

      GET /course/{id}

      #### Resposta esperada (200 OK)

      ![image](https://github.com/user-attachments/assets/8f6dd3ae-b50d-427c-a0de-cc096f0cc00d)

      #### Possíveis erros

      - (404 NOT FOUND)
      
         Se o id passado como parâmetro não existir no sistema
         
        ![image](https://github.com/user-attachments/assets/bb922195-0ba7-46b8-847b-ce0d6cce9e2d)

   2. Criar uma nova disciplina

       POST /course

       #### Corpo da requisição

       ![image](https://github.com/user-attachments/assets/9bfda5b4-45fd-405b-a2f3-6b7c1897b961)

       #### Resposta esperada (201 CREATED)
     
       ![image](https://github.com/user-attachments/assets/9dc1a967-60c3-480d-a7c5-3e0e3566765e)

       #### Possíveis erros

       - (400 BAD REQUEST)
   
          Se faltar algum parametro obrigatório no corpo da requisição
          
          ![image](https://github.com/user-attachments/assets/701a7bec-c852-4a85-9aab-c41f97124fef)

      
## Disciplina 

   ### Atributos

   | Atributo   | Tipo     | Obrigatório | Descrição |
   |------------|---------|-------------|------------|
   | `id`     | uuid  | ❌ Não       | Id atribuído pelo sistema |
   | 'name'  | uuid | ✅ Sim  | Nome da disciplina |
   | `credit` | number | ✅ Sim | Numero de créditos da disciplina que contam para a conclusão do curso |
   | `semester` | char |  ✅ Sim | Semestre do qual a disciplina pertence (Valores aceitos: 1, 2, 3, 4, 5, 6, 7 ou 8) |
   | `course` | object | ❌ Não | Curso do qual a disciplina pertence | 
   | dependencies | [disciplina] | ❌ Não | Disciplinas das quais uma disciplina possui uma pré-dependencia |

   ### Endpoints

   1. Consultar as disciplinas do sistema

      GET /subject
      GET /subject/{id}

      #### Resposta esperada (200 OK)

      ![image](https://github.com/user-attachments/assets/4f5b2e24-8f01-4dd1-a4f2-53317354cb8c)

      #### Possíveis erros

      - (404 NOT FOUND)

      Se o id passado como parâmetro não existir no sistema

      ![image](https://github.com/user-attachments/assets/f998e6ce-be23-4ab4-b733-bb2ae6c1e25d)



