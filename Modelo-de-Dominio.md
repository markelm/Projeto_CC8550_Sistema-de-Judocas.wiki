### DIAGRAMA DE CLASSES

![image](https://user-images.githubusercontent.com/28612838/172082577-7d1b5cfc-eed8-4e77-8620-f14b2de9c5eb.png)


### MODELO DE DOMÍNIO

1.  1.  No Sistema haverá cadastro de alunos e professores. As duas
        entidades possuem atributos em comum que foram colocados na
        classe Filiado.
    
    2.  Foi preferido agregação ao invés de herança devido às
        associações das classes. Um aluno pode ser “promovido” a
        professor, e nesse caso ele deverá continuar com o mesmo número
        de filiado. No sistema deverá ser cadastrado um professor,
        relacionando-o a um filiado (aluno) já cadastrado no sistema. Um
        professor poderá se associar com várias entidades, enquanto um
        aluno só pode se associar com uma.
        

![image](https://user-images.githubusercontent.com/28612838/172082621-5c7b562f-eb0f-43a3-9f73-efff7631ad10.png)


### DIAGRAMA DE COMUNICAÇÃO (OU COLABORAÇÃO)

1.  1.  Diagrama para o caso de uso “Cadastrar Aluno”.
    2.  Os outros casos de uso são semelhantes, mundando a apenas as
        classes 

![image](https://user-images.githubusercontent.com/28612838/172082707-0dde1ed5-3e41-4681-acb7-538b58ac5c8e.png)
