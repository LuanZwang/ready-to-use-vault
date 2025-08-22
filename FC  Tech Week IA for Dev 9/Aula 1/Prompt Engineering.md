- IA é determinística, ela não tem margem para ambiguidade
- Prompt enginnering para devs:
	- Desenvolver e manter softwares
	- Explorar possibilidades
	- Automatizar
	- Soluções rápidas
	- Auxiliar em processos complexos
	Ex.:
	- Exploração
	- Contextualização
	- Workflow e Rules
	- Tarefas e expansão
	- Testing, Debugging e Refactoring
	- Performance e benchmarks
	- Commits, PR, CodeReview
	- 

**Exemplos de tipos de Prompts (Pesquisar sobre):**
- Zero-shot, one-shot, few-shot:
	- Zero-Shot: "Quero saber isso"
	- One-shot: "Quero que você faça isso com base nesse (1) exemplo"
	- Few-shot: "Quero que você faça isso com base nesses (mais de 1) exemplos"
- Chain of Thought (CoT):
	- Persona + Objetivo + Estrutura clara:
		- Contextualiza a função do modelo e define o tom da resposta: "Você é um arquiteto de software que entende de sistemas distribuídos"
	- Chamada à reflexão lógica:
		- "Pense nesse passo a passo", "justifique cada etapa"
		- Ajuda a "auditar" o resultado da IA, pra entender exatamente onde ela pode estar alucinando
	- Formato de saída padronizado:
		- Etapas numeradas + conclusão objetiva
	- Autoavaliação embutida:
		- "Verifique se todos os passos estão consistentes".
	- Critério de parada lógico:
		- Encerrar ao atingir o raciocínio final
		- 
	- Utilização de XML (<context />, <thought /> <step /> <answer />);
- Skeleton of Thought (SoT):
	- IA é instruída a seguir com uma estrutura lógica pré-definida (esqueleto);
	- Respostas organizadas e estruturadas;
- Tree of Thought (ToT):
	- Explorar múltriplos caminhos de raciocínio e tome uma decisão final;
	- "Me traga três alternativas para usar o RabbitMQ numa aplicação onde..."
- Self-Consistency:
	- 
- ReActing:
	- 

Prompt Engineering Aplicados a Assistentes:
- ADR Generator (Architecture Decision Record)
- Context Generator
- Mesa Redonda Tech

- IA para produtivade
- IA Arq