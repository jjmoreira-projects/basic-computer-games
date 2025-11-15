# Capítulo 1: Introdução

## 1.1 Introdução

A distribuição de serviço docente nas universidades representa um desafio complexo que envolve a alocação equilibrada de recursos humanos, considerando restrições múltiplas como disponibilidade de docentes, competências específicas, preferências pessoais e necessidades institucionais. Tradicionalmente, este processo é realizado de forma manual, o que pode levar a ineficiências, conflitos e insatisfação entre os envolvidos. Com o avanço das tecnologias de inteligência artificial, surge a oportunidade de automatizar este processo através de sistemas multiagente, permitindo uma abordagem mais eficiente e equitativa.

Este trabalho de tese propõe o desenvolvimento de um sistema multiagente para a distribuição automática de serviço docente, incorporando mecanismos de formação de coligações entre docentes. A formação de coligações permite que os docentes colaborem em tarefas conjuntas, otimizando a utilização de recursos e promovendo a cooperação institucional. Esta abordagem não só aborda os desafios operacionais da distribuição docente, mas também explora aspectos sociais e cooperativos no contexto académico.

## 1.2 Contextualização

As universidades enfrentam pressões crescentes para otimizar a gestão de recursos, incluindo o tempo e as competências dos docentes. A distribuição de serviço docente envolve a atribuição de aulas, turmas, projetos e outras atividades académicas, assegurando que as necessidades curriculares sejam satisfeitas sem sobrecarregar os docentes. No entanto, fatores como a diversidade de competências, preferências individuais e restrições institucionais tornam este processo intrinsecamente complexo.

Sistemas multiagente (SMA) emergem como uma solução promissora para problemas de coordenação distribuída. Nestes sistemas, agentes autónomos representam entidades com interesses próprios, comunicando e negociando para alcançar objetivos comuns. No contexto da distribuição docente, os agentes podem representar docentes, departamentos e disciplinas, facilitando uma negociação descentralizada que respeita a autonomia individual enquanto otimiza o resultado global.

A formação de coligações, inspirada na teoria dos jogos cooperativos, permite que grupos de agentes formem alianças para maximizar benefícios mútuos. No caso docente, coligações podem surgir para partilhar cargas de trabalho pesadas, complementar competências ou otimizar horários, promovendo uma distribuição mais justa e eficiente.

## 1.3 Problema

O problema central desta tese é a distribuição automática e equitativa de serviço docente numa universidade, considerando múltiplas restrições e objetivos conflitantes. Especificamente, busca-se:

- Alocar docentes a disciplinas de forma a satisfazer requisitos curriculares.
- Respeitar restrições de disponibilidade, competências e carga horária máxima.
- Incorporar preferências dos docentes para aumentar a satisfação.
- Permitir a formação de coligações para otimizar a cooperação.

Este problema é classificado como NP-difícil devido à sua complexidade combinatorial, envolvendo otimização multi-objetivo e negociação entre agentes. Além disso, aspectos dinâmicos, como mudanças de última hora ou preferências incertas, adicionam camadas de complexidade.

## 1.4 Objetivos

Os objetivos principais desta tese são:

1. **Objetivo Geral**: Desenvolver um sistema multiagente capaz de distribuir automaticamente o serviço docente, incorporando formação de coligações, de forma a maximizar a eficiência institucional e a satisfação dos docentes.

2. **Objetivos Específicos**:
   - Modelar o problema de distribuição docente como um sistema multiagente cooperativo.
   - Implementar algoritmos de negociação e formação de coligações baseados em teoria dos jogos.
   - Avaliar o desempenho do sistema através de métricas de equidade, eficiência e satisfação.
   - Validar o sistema com dados reais ou simulados de uma instituição académica.

## 1.5 Metodologia

A metodologia adotada combina revisão bibliográfica, modelação formal, desenvolvimento de software e experimentação. Inicialmente, será realizada uma revisão do estado da arte em sistemas multiagente, otimização combinatorial e teoria dos jogos aplicados à educação. Em seguida, o problema será formalizado matematicamente, definindo agentes, protocolos de comunicação e mecanismos de decisão.

O desenvolvimento do sistema será realizado em Python, utilizando frameworks como SPADE para agentes e bibliotecas de otimização como OR-Tools. Serão implementados protótipos iterativos, começando por uma versão básica sem coligações e progredindo para versões mais complexas. A avaliação envolverá simulações com dados sintéticos e, se possível, dados reais anonimizados, comparando o sistema proposto com abordagens existentes.

## 1.6 Estrutura da Tese

Esta tese está organizada da seguinte forma:

- **Capítulo 2**: Revisão da Literatura – Apresenta o estado da arte em sistemas multiagente, distribuição de recursos e formação de coligações.
- **Capítulo 3**: Formalização do Problema – Define o modelo matemático e a arquitetura do sistema.
- **Capítulo 4**: Desenvolvimento do Sistema – Detalha a implementação dos algoritmos e componentes.
- **Capítulo 5**: Experimentação e Resultados – Descreve os testes realizados e analisa os resultados.
- **Capítulo 6**: Conclusões – Sintetiza as contribuições, limitações e sugestões para trabalho futuro.

Esta introdução estabelece o contexto e os fundamentos para o desenvolvimento subsequente, preparando o terreno para uma exploração aprofundada do tema.