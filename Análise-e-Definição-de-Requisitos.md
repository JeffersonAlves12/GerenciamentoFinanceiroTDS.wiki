# Análise do "Sistema de Gerenciamento Financeiro"
A análise é uma etapa crucial no desenvolvimento do "Aplicativo de Gerenciamento Financeiro". Durante essa fase, o escopo e os requisitos do projeto são claramente definidos para garantir que todas as necessidades sejam atendidas. Aqui estão alguns dos principais artefatos e resultados que podem ser derivados durante a análise:

## Lista de Requisitos
Este é um documento que enumera todos os requisitos do sistema. Para que o projeto seja considerado concluído, todos esses requisitos devem ser atendidos. No contexto do nosso sistema, alguns requisitos poderiam incluir:

- Rastreamento detalhado de receitas e despesas.
- Visualização de finanças por meio de gráficos interativos segmentados por categorias e períodos.
- Envio de lembretes e alertas sobre pagamentos agendados.
- Monitoramento e análise de investimentos.
- Otimização para dispositivos móveis e acesso via web.

## Diagrama de Casos de Uso

**Nome do Caso de Uso: Registrar Transação**

**Ator Principal:** Usuário

**Breve Descrição:** O usuário adiciona uma nova transação (receita ou despesa) ao aplicativo.

**Fluxo Principal:**
- O usuário seleciona a opção 'Adicionar Transação'.
- O usuário especifica se é uma receita ou despesa.
- O usuário insere o valor e seleciona a categoria correspondente.
- O aplicativo confirma e registra a transação.


***


**Nome do Caso de Uso:** Visualizar Gráfico Financeiro

**Ator Principal:** Usuário

**Breve Descrição:** O usuário visualiza gráficos relacionados às suas finanças.

**Fluxo Principal:**

- O usuário seleciona a opção 'Gráficos Financeiros'.
- O usuário escolhe o tipo de gráfico que deseja visualizar (por exemplo, gastos por categoria).
- O aplicativo exibe o gráfico solicitado.


***


**Nome do Caso de Uso:** Monitorar Investimentos

**Ator Principal:** Usuário

**Breve Descrição:** O usuário visualiza e analisa o desempenho de seus investimentos.

**Fluxo Principal:**

- O usuário seleciona a opção 'Meus Investimentos'.
- O aplicativo exibe uma lista dos investimentos do usuário.
- O usuário seleciona um investimento específico.
- O aplicativo exibe detalhes e análises relacionadas ao investimento selecionado.


## Diagrama de Classes
O Diagrama de Classes é uma representação visual das classes em um sistema e suas relações. Ele é uma ferramenta essencial em OOP (Programação Orientada a Objetos) para visualizar a estrutura do sistema. A descrição a seguir pode ser usada como base para criar o diagrama usando uma ferramenta de modelagem UML:

- Classe Usuário:
  - Propriedades: Nome (string), HistóricoTransações (lista), Investimentos (lista).
  - Métodos: ConfigurarLembrete(), VisualizarGraficoFinanceiro().

- Classe Transação:
  - Propriedades: Tipo (Receita/Despesa), Valor (float), Categoria (string).
  - Métodos: AdicionarTransação(), RemoverTransação().

- Classe Investimento:
  - Propriedades: Tipo (Ação/Fundo/Tesouro), ValorInvestido (float), Retorno (float).
  - Métodos: AdicionarInvestimento(), AnalisarPerformance().
