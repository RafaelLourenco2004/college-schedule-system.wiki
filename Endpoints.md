# Endpoints

## Curso

   ### Atributos

   | Atributo   | Tipo     | Obrigatório | Descrição |
   |------------|---------|-------------|------------|
   | `id`     | uuid  | ❌ não       | Id atribuído pelo sistema |
   | `name`    | string  | ✅ Sim       | Nome do curso |
   | `totalCredits` | number  | ✅ Sim       | Número de créditos que deve ser atingido para um aluno se formar em determinado curso |
   | `acronymId` | string | ✅ Sim | sigla que representa o curso |

   ### Endpoints
    
   1. Consultar as disciplinas do sistemas

      GET /course

      GET /course/{id}

      #### Resposta esperada (200 OK)

      ![image](https://github.com/user-attachments/assets/8f6dd3ae-b50d-427c-a0de-cc096f0cc00d)

      #### Possíveis erros

      - (404 NOT FOUND)
      
         Se o id passado como parametro não existir no sistema
         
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

      
