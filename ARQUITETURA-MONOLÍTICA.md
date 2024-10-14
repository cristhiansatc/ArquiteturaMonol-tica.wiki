**1 INTRODUÇÃO**

A arquitetura monolítica tem sido uma abordagem tradicional no desenvolvimento de software, caracterizada pela construção de aplicações como um único sistema coeso. Essa estrutura permite que todos os componentes de um aplicativo sejam integrados em um único código-fonte. Este modelo de arquitetura é viável, principalmente, para projetos de menor escala e para equipes que desejam um desenvolvimento simplicidade. Este artigo traz os fundamentos teóricos da arquitetura monolítica e suas principais vantagens e desvantagens, mostrando como ela se encaixa no âmbito do desenvolvimento de software atualmente.

**2 FUNDAMENTAÇÃO TEÓRICA**

A arquitetura monolítica é definida como uma abordagem onde todos os componentes estão interligados, o que pode facilitar a compreensão do sistema. Eric Evans, em seu livro "Design Orientado a Domínio", destaca que a simplicidade de um monólito pode facilitar a manutenção, especialmente quando o domínio do problema é bem definido. Essa abordagem pode ser especialmente útil em fases iniciais de desenvolvimento, onde a velocidade e a agilidade são prioritárias.

**2.1 VANTAGENS DA ARQUITETURA MONOLÍTICA**

Simplicidade de Desenvolvimento: Um sistema monolítico permite que os desenvolvedores trabalhem de forma mais coordenada, uma vez que todos os componentes estão interligados. Isso pode levar a um ciclo de desenvolvimento mais rápido, especialmente em equipes menores.

Desdobramentos e Implementações: A implantação de uma aplicação monolítica é frequentemente mais simples do que em arquiteturas de microserviços. Uma única unidade de deploy reduz a complexidade envolvida na gestão de várias partes independentes, como descrito por Sam Newman em "Building Microservices".

Menor Sobrecarga Operacional: A gestão de um único código-fonte significa que há menos sobrecarga em termos de infraestrutura e ferramentas de monitoramento. Isso é particularmente vantajoso para pequenas empresas ou startups que não possuem recursos para manter múltiplos serviços. A centralização de recursos permite que a equipe se concentre no desenvolvimento e na melhoria contínua do produto.

**2.1 DESVANTAGENS DA ARQUITETURA MONOLÍTICA**

Escalabilidade: À medida que a aplicação cresce, a arquitetura monolítica pode se tornar um obstáculo. Pois a escalabilidade pode ser complexa quando todos os componentes estão fortemente acoplados. Isso significa que se houver uma falha em qualquer componente, toda a aplicação será afetada, o que muitas vezes se transforma em uma arquitetura com baixa resiliência.

Dificuldades na Manutenção: Manter um código monolítico pode se tornar um desafio à medida que a aplicação se expande. A refatoração e a adição de novas funcionalidades podem ser complicadas.

Adoção de Novas Tecnologias: A adoção de novas tecnologias também pode ser um ponto crítico. Integrar novas tecnologias em um sistema monolítico pode ser mais difícil, pois a alteração de uma parte do código pode impactar outras áreas. Isso limita a flexibilidade e a capacidade de inovação, pois pode ser desafiador qualquer tipo de substituição ou atualização de tecnologias.

**3 CONCLUSÃO**

Apesar da arquitetura monolítica ter certas desvantagens, ela continua sendo uma escolha válida para muitos projetos, principalmente quando se busca uma estrutura simples e rápida para se desenvolver. Portanto, a natureza do projeto, a escala e as necessidades da equipe de desenvolvimento devem guiar a decisão entre adotar esta estrutura ou migrar para uma arquitetura de microsserviços. Levando em consideração todas as suas características, é fundamental ter conhecimento de ambas, seja ela uma vantagem ou uma desvantagem, para que as suas limitações não sejam uma surpresa ao construir sistemas eficazes e sustentáveis.

**4 REFERÊNCIAS BIBLIOGRÁFICAS**

EVANS, Eric. Design Orientado a Domínio: Enfrentando a Complexidade no Coração do Software. Addison-Wesley, 2004.

Amazon Web Services. 2024. Principais diferenças: monolítico versus microsserviços. Disponível em: https://aws.amazon.com/pt/compare/the-difference-between-monolithic-and-microservices-architecture/#:~:text=Uma%20arquitetura%20monolítica%20é%20um,de%20dados%20dentro%20do%20sistema. Acesso em: 09 out. 2024.

PRESSMAN, Roger. Engenharia de Softawre: Uma Abordagem Profissional - Sétima Edição. AMGH, 2011.

NEWMAN, Sam. Criando Microsserviços – 2ª Edição: Projetando sistemas com componentes menores e mais especializados. Novatec Editora, 2022.

FOWLER, Martin. Padrões de Arquitetura de Aplicações Corporativas. Bookman, 2006.