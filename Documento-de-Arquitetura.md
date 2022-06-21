# 1.Introdução
## 1.1 Finalidade
Este documento possui como finalidade a elucidação das questões relacionadas à implementação arquitetural do projeto Reserva de laboratório, desenvolvido na disciplinas de Análise de projeto de sistema , que possui como cliente principal a diretoria do Instituto Federal  do Piauí.
## 1.2 Escopo
Este artefato documenta assuntos relacionados a visões de casos de uso e de lógica do projeto.
## 2. Visão dos Casos de Uso
![Untitled Diagram drawio (1)](https://user-images.githubusercontent.com/102624462/167486504-a061705d-c603-41c1-b19d-e62c320532ff.png)




## 2.1 Atores de Casos de Uso
| Nome | Descrição |
|--|--|
| Alunos | O aluno irá visualizar as informações do laboratório e poderá fazer o seu login no sistema | 
| Servidor técnico |O servidor pode consular os dados do laboratório , também poderá fazer o login 
| Servidor docente|O docente pode consultar os dados do laboratório,fazer login e reserva|
| Sistema |  No sistema será gerado uma notificação quando o técnico fazer a reserva |

## 2.2  Descrições de Casos de Uso
|Caso de Uso          |  Descrição  |
| ------------------- | ------------------- |
|Visualizar informação do laboratório |  Visualizar dados do laboratório (tipo, local e disponibilidade) |
|Verificar a disponibilidade do laboratório |Verificar se o laboratório está disponível |
|Ver itens do laboratório |  A quantidade de itens e qual deles contém no laboratório |
| Login do sistema |  Acesso ao site para logar a conta  |
| Reserva de laboratório | Registrar a hora e dia de entrada e saída dos usuários  |
| Gerar notificação de reserva | Notifica o usuário por e-mail que uma reserva foi feita | 

# 3. Visão Lógica
## 3.1 Classes

![Untitled Diagram drawio (1)](https://user-images.githubusercontent.com/102925827/174860441-3e1be4ed-6908-4e2c-9b25-d8ed30a67556.png)


