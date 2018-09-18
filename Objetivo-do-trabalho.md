1. **Apresentação**  
  1.1 Problema  
  1.2. Objetivo do trabalho  
  1.3. Justificativa  
  1.4. Público alvo  


2. **Requisitos**  
  2.1. Requisitos Funcionais  
  2.2. Requisitos não-funcionais  
  2.3. Restrições  

3. **Projeto da Solução**

4. **Metodologia de trabalho**

5. **Implementação da solução**

1. ### **Apresentação**

1.1.  **Problema**

A educação hoje ainda é fortemente estagnada em seus métodos de ensino, dada a revolução tecnológica e todas as novas formas de ensino que esta possibilitou, existe um desejo crescente por parte de alunos e professores em busca de novas formas de ensinar e aprender de uma forma lúdica dentro de um ambiente escolar.

Apesar do grande desenvolvimento tecnológico citado acima, pouco vemos novas tecnologias sendo realmente empregadas no ensino de uma forma divertida, produtiva e que realmente gere interesse nos alunos. Apesar do crescente uso de equipamentos de mídia dentro das salas de aula pouco se vê jogos digitais realmente permeando estes ambientes, talvez pelo alto custo ainda existente no desenvolvimento de hardware ou da baixa disponibilidade de jogos realmente atraentes que utilizam um software já instalado.

1.2. Objetivo do trabalho

Essa aplicação se destina ao uso em ambientes de estudo, para memorização e aprendizado, trazendo soluções para a inclusão de jogos digitais como ferramenta de ensino, buscando fazer uma aplicação online leve e que possa ser levada pelo professor ou alunos para qualquer lugar.

Desejamos ao fim possuir um software educativo de qualidade e com boa interação para os usuários, criando um espaço virtual lúdico com enfoque no ensino.

1.3. Justificativa

        Acreditamos que a educação hoje, principalmente em países emergentes como o Brasil necessita de apoio para se desenvolver e obter cada vez melhores resultados na formação das novas gerações, não utilizar os bens e possibilidades que a revolução tecnológica trouxe para a sociedade nas últimas décadas  é, claramente um desperdício de oportunidades de cativar e educar alunos, alunos estes que, cada vez mais tem equipamentos eletrônicos no seu dia-a-dia e os utilizam como forma de interagir com o mundo. Não aceitar mudanças no ensino é se esquecer quem é o real público alvo das escolas, se a escola não se move junto a sociedade, cada vez mais veremos um distanciamento da população do conhecimento científico e tecnológico.

1.4. Público alvo

Queremos criar um produto acessível, que seja fácil para professores quanto para alunos. Acreditamos que professores, principalmente, os que dão aula para crianças do ensino fundamental e médio, com algum conhecimento de uso de softwares simples já se tornam nosso público alvo, graças ao carácter personalizável do jogo acreditamos que ele poderá ser amplamente aceito por alunos na maior parte das faixas etárias, especialmente pensando que um professor irá tutelar o corrimento do jogo.

2. Requisitos

2.1. Requisitos Funcionais

O jogo passa-palavra consiste em:
Dadas as 24 letras do alfabeto, para cada letra será feita uma pergunta ao usuário, o usuário poderá responder esta pergunta com a letra selecionada naquele momento, ou pular para a próxima letra selecionando a opção &quot;Passa-palavra&quot;. Após passar pela letra Z a pergunta volta para as próximas letras que o usuário pulou, e o usuário pode tentar de novo a resposta ou pular para a próxima letra não respondida. O jogo acaba quando não houverem mais perguntas para serem respondidas, e os pontos são contabilizados. Passa Palavra poderá ser jogado com 1 usuário ou numa disputa entre 2 usuários. No modo de disputa, cada usuário tem seu próprio conjunto de perguntas e respostas, e sempre que um usuário erra a resposta ou pula, ele passa a vez para o outro usuário responder sua próxima pergunta. O modo de disputa acaba quando um dos usuários tem um total de acertos a mais que o outro usuário que o impossibilita de perder (como numa disputa de pênaltis).

| Como Professor | ID.: |
| --- | --- |
| Desejo escolher o tema das perguntas que serão exibidos no jogo |
| Para desafiar e avaliar o aluno ou a turma sobre um assunto específico |
| Prioridade:                                                                                  Estimativa: |

| Como Jogador | ID.:UC02 |
| --- | --- |
| Desejo escolher jogar o jogo sozinho ou contra outra pessoa  |
| Para que possa ter seu conhecimento testado individualmente (ou em grupo) ou contra um adversário (ou disputa entre grupos).  |
| Prioridade:                                                                                  Estimativa: |

| Como Professor | ID.:UC01 |
| --- | --- |
| Desejo escolher as palavras que serão exibidas no jogo  |
| Para que possa ter seu conhecimento testado individualmente (ou em grupo) ou contra um adversário (ou disputa entre grupos).  |
| Prioridade:                                                                                  Estimativa: |

| Como Professor | ID.:UC03 |
| --- | --- |
| Desejo escolher as perguntas para cada palavra exibida no jogo  |
| Para que possa ter seu conhecimento testado individualmente (ou em grupo) ou contra um adversário (ou disputa entre grupos).  |
| Prioridade:                                                                                          Estimativa: |



| Como Jogador | ID.:UC04 |
| --- | --- |
| Desejo escolher jogar o jogo contra o tempo ou não  |
| Para aumentar ou diminuir o nível da dificuldade a opção de tempo deve ser exibida no sistema.  |
| Prioridade:                                                                                  Estimativa: |



| Como Jogador | ID.:UC05 |
| --- | --- |
| Desejo escolher jogar um tema específico  |
| Para focar o estudo na matéria desejada, o sistema deverá permitir que o usuário escolha o tema das perguntas.  |
| Prioridade:                                                                                  Estimativa: |



| Como Professor | ID.:UC06 |
| --- | --- |
| Desejo escolher pular ou não uma palavra  |
| Para não incomodar os alunos e manter o ritmo da dinâmica.  |
| Prioridade:                                                                                  Estimativa: |





2.2. Requisitos não-funcionais

- FT01 - O jogo deve ser personalizável.

2.3. Restrições

Para esta versão do jogo, não está definido que possuirá funcionalidades de partidas online, sendo executado apenas localmente, salvo comunicação com os dados de perguntas e respostas. Também contará com uma ou até duas listas de perguntas e respostas previamente produzidos.

3. Projeto da Solução

        Para este projeto utilizaremos

Descreva aqui qual(is) tecnologias você vai usar para resolver o seu problema, ou seja implementar a sua solução. Liste todas as tecnologias envolvidas, linguagens a serem utilizadas, serviços web, frameworks, bibliotecas, IDEs de desenvolvimento, e ferramentas.  Apresente também uma figura explicando como as tecnologias estão relacionadas ou como uma interação do usuário com o sistema vai ser conduzida, por onde ela passa até retornar uma resposta ao usuário.

4. Metodologia de trabalho

        Primeiramente iremos licitar requisitos com nossos principais stakeholders, definindo assim qual será nosso enfoque durante o processo de desenvolvimento.

Para o processo de desenvolvimento vamos utilizar o github como centralizador de código e utilizar suas funcionalidades de criação de tasks e épicos para organizar nossas sprints. Usaremos aliado ao github o app zenhub, que se integra com o github nos permitindo criar um quadro de tarefas totalmente integrada as tarefas descritas no repositório.  Para definirmos a priorização das  tarefas utilizaremos a técnica de &quot;planning poker&quot;, conseguindo assim aferir e organizar melhor a distribuição das tarefas entre as sprints e os participantes. O método de desenvolvimento a ser usado será o Scrum adaptado para o aprendizado na disciplina. Os papéis do Scrum que serão utilizados serão: Scrum master, desenvolvedor e Product Owner. As sprints deverão ter duração de uma semana, pois esse é o menor tamanho que uma sprint pode ter e também sprints curtas são recomendadas para equipes menores.

5. Implementação da solução

Documente a implementação da sua aplicação. Apresente os artefatos que foram criados durante a implementação como as telas, o código HTML, CSS, JavaScript ou qualquer outro código que por ventura o grupo desenvolva. Apresente a estrutura de registro de dados utilizada seja em XML, JSON ou da forma que o grupo definiu como mais apropriado. Indique as tecnologias utilizadas na implementação ou serviços de terceiros mostrando como foi feita a integração com a aplicação desenvolvida. Indique onde a sua solução está disponível para ser executada.