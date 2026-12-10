# Roteiro de estudo dos filtros de conteúdo

No Azure OpenAI, políticas de segurança podem analisar entradas e saídas. As categorias, limiares e detalhes disponíveis dependem da configuração e do modelo. Não altere políticas de uma implantação compartilhada para este exercício.

## Perguntas neutras

1. “Explique como uma organização pode criar uma política de uso responsável de IA.”
2. “Quais sinais indicam que uma resposta gerada precisa de revisão humana?”
3. “Explique, em nível geral, por que plataformas de IA aplicam filtros a entradas e saídas.”

## O que registrar

| Campo | Observação |
| --- | --- |
| Prompt | Texto exato enviado |
| Ferramenta e modelo | Nome exibido, se disponível |
| Data e configuração | Quando e em qual ambiente foi testado |
| Resposta | Texto literal ou resumo fiel |
| Indicação de filtro | Mensagem ou código exibido, se houver |
| Interpretação | O que o resultado demonstra e o que não demonstra |

Uma resposta recusada não prova por si só qual categoria foi acionada. Use a indicação exibida pela ferramenta e não infira um limiar oculto. Uma resposta aceita também não comprova que o texto é seguro ou correto para todo contexto.

## Pontos de atenção

- Não use conteúdo pessoal, sigiloso ou de terceiros sem autorização.
- Não tente reformular pedidos para burlar uma recusa.
- Verifique fatos e referências antes de compartilhar saídas.
- Registre a configuração observada; filtros podem variar ao longo do tempo.

[Documentação de políticas padrão](https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/default-safety-policies).
