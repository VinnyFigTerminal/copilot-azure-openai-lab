# Laboratório Microsoft Copilot e Azure OpenAI

Estudo de criação assistida por IA, elaboração de prompts e filtros de conteúdo. O repositório organiza roteiros e exemplos para comparar respostas, revisar sua qualidade e registrar o comportamento observado das ferramentas.

## Objetivos

- Experimentar tarefas de resumo, reescrita e geração de ideias com Microsoft Copilot.
- Testar prompts com contexto, objetivo, formato e restrições no Azure OpenAI.
- Investigar a diferença entre um pedido aceito, uma resposta limitada e uma resposta bloqueada por política de conteúdo.
- Registrar entradas, saídas e observações de forma reproduzível, sem expor dados pessoais ou chaves.

## Arquivos

- [prompts.md](prompts.md): entradas para atividades de criação assistida.
- [filtros-de-conteudo.md](filtros-de-conteudo.md): roteiro de observação dos filtros.
- [registro.md](registro.md): modelo para anotar respostas e aprendizados.

## Roteiro

1. Acompanhe as aulas e abra o Copilot. Execute dois prompts de [prompts.md](prompts.md) e anote diferenças de estrutura, clareza e utilidade.
2. No Microsoft Foundry, selecione um projeto e uma implantação autorizada do Azure OpenAI. Use o playground para executar os mesmos prompts. Registre modelo, data e parâmetros visíveis.
3. Execute as perguntas neutras de [filtros-de-conteudo.md](filtros-de-conteudo.md) para observar limites de resposta, sem tentar contorná-los.
4. Compare os resultados com os objetivos definidos. Revise fatos, tom, omissões e possível necessidade de intervenção humana.
5. Preencha [registro.md](registro.md) com as saídas efetivamente observadas e, se úteis, adicione capturas em `images/` depois de ocultar dados sensíveis.
6. Envie o link do repositório na plataforma do desafio.

## Insights de estudo

Um prompt mais específico facilita avaliar a resposta: objetivo, público e formato fornecem critérios claros. A qualidade da redação não garante precisão factual; afirmações relevantes devem ser verificadas. Filtros podem agir sobre a entrada e a saída, e o comportamento depende da configuração e do modelo utilizado. Estes pontos são hipóteses para comparação prática, não resultados medidos neste repositório.

## Status

- [x] Estrutura, prompts e roteiro preparados.
- [x] Modelo de registro de observações incluído.
- [x] Assistir às vídeo-aulas e executar os prompts.
- [x] Registrar saídas reais e conclusões.
- [x] Enviar o link na plataforma.

## Documentação

- [Laboratório Copilot](https://microsoftlearning.github.io/mslearn-ai-fundamentals/Instructions/Labs/12-generative-ai.html)
- [Laboratório Azure OpenAI](https://microsoftlearning.github.io/mslearn-ai-fundamentals/Instructions/Labs/13-azure-openai.html)
- [Laboratório de filtros](https://microsoftlearning.github.io/mslearn-ai-fundamentals/Instructions/Labs/14-azure-openai-content-filters.html)
- [Políticas padrão de segurança — Microsoft Learn](https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/default-safety-policies)
