**2	MODELAGEM NUMÉRICA**

O presente capítulo tem a finalidade de esclarecer a metodologia numérica utilizada para a solução do problema discutido ao longo dos capítulos anteriores. Explicando de forma sucinta o método dos volumes finitos, a discretização do domínio e o procedimento de solução através dos métodos para interpolação das variáveis.

**2.1	MÉTODO DOS VOLUMES FINITOS** 

Na literatura as equações que descrevem o processo de sedimentação, em sua grande maioria, possuem características hiperbólica, parabólica ou hiperbólica-parabólica (BURGER e CONCHA, 1998; BUGER, CONCHA E TILLER, 2000; ROCHA, 2020). Segundo Arouca (2007) e Rocha (2020), os resultados numéricos para problemas que envolvem as equações do tipo hiperbólica-parabólica tendem a ser mais eficientes quando os métodos das diferenças finitas (MDF) ou volumes finitos (MVF) são aplicados. Devido a escassez de trabalhos na literatura sobre sedimentação em batelada utilizando o MVF e a praticidade do método, o presente trabalho utiliza o método dos volumes finitos.

**2.1.1	GERAÇÃO DE MALHA**

O domínio da solução do problema é dividido em diversos volumes de controle (VC) entre as fronteiras (base e topo da coluna), como pode ser visto na Figura 2.Os valores dos parâmetros podem ser observados tanto nos pontos nodais (P, W, E) como nas faces (w, e), a fronteira da base e do topo possuem o fluxo de sólidos nulo devido a condição de contorno já apresentada. Por praticidade a malha utilizada é uniforme, de forma que as distancias entre os pontos nodais Δzw e Δze são iguais.


![image](https://user-images.githubusercontent.com/93991458/155239472-7deba83a-f12e-456a-9595-aa51ee68f699.png)

 Figura 2 - Esquema de malha unidimensional.

**2.1.2	DISCRETIZAÇÃO ESPACIAL E TEMPORAL**

Para problemas 1D, a realização da discretização espacial pode ser feita integrando a equação governante de uma face a outra do volume de controle, por exemplo no nó central P:

![image](https://user-images.githubusercontent.com/93991458/155240564-fe2fd6bb-0b8b-4188-aae6-6fb51e3c30f7.png)(15)

Para discretização temporal primeiramente foi aplicado o Teorema do Valor Médio:

![image](https://user-images.githubusercontent.com/93991458/155250747-e0195533-3324-48f3-86cf-44fd1838d266.png) (16)

onde 
![image](https://user-images.githubusercontent.com/93991458/155250922-29cc45e1-4c4d-4c06-9795-a03495b7a5f0.png)
 é o valor médio e 
![image](https://user-images.githubusercontent.com/93991458/155250938-6eb24098-f656-42a9-a0a0-2fc6715118c8.png)
  é a aproximação no ponto P do volume de controle.

Substituindo a equação (16) na (15) e resolvendo a integração espacial, obtém-se a equação da continuidade discretizada no ponto P:

 ![image](https://user-images.githubusercontent.com/93991458/155251625-a493e6f0-398c-44fa-a797-1a990cbc71bb.png) (17)

Nos volumes de controles localizados nas extremidades da coluna, ou seja, nas fronteiras, é aplicado as condições de contorno já mencionadas, obtendo as seguintes equações diferenciais:

					 
![image](https://user-images.githubusercontent.com/93991458/155251905-84a64b8b-e14b-438f-81ac-8587c2251c6a.png)
, para x=0			    (18)
					 
![image](https://user-images.githubusercontent.com/93991458/155251917-87d196bf-aed8-4931-81d4-5964c84302c2.png)
, para x=1			    (19)

Um esquema de interpolação análogo ao esquema upwind, que aproxima o valor da concentração ou fluxo sólido na face desconhecida para o valor do nó central do volume de controle adjacente à direita é utilizado para garantir o acúmulo de partículas sólidas no fundo da coluna, para melhor entendimento as equações ficam da seguinte forma:

![image](https://user-images.githubusercontent.com/93991458/155253672-59a78403-70e7-437f-b3e3-eca1991435d9.png) (20)

O termo diferencial da concentração ao longo da coluna na equação da velocidade da fase sólida Eq. (11) também deve ser discretizado, aplicando o método das diferenças finita da seguinte forma:

![image](https://user-images.githubusercontent.com/93991458/155253783-01887f18-b3a6-4bba-91d5-c8db72e39c08.png)(21)

logo, a equação da velocidade dos sólidos nas faces dos volumes de controles e e w  são dadas, respectivamente, por:

![image](https://user-images.githubusercontent.com/93991458/155253904-837fcc74-0fb0-4b20-9237-dc0822cdf910.png)(22)

![image](https://user-images.githubusercontent.com/93991458/155253937-2e2968a4-a7f3-4e1a-9da5-f835812a371b.png)(23)

Por fim, ao discretizar todos os termos independentes e inserir a equação da velocidade dentro da equação da continuidade é utilizado o método de Runge-kutta de 4ª ordem para obter dados da concentração e velocidade em cada intervalo de tempo.