# Coluna Calculada

É uma nova coluna adicionada ao seu modelo e que é criada através de DAX, ao invés de vir direto da fonte de dados. A DAX utilizada nas Colunas Calculadas opera em um contexto de linha, o que significa que qualquer referência à uma coluna retorna o valor daquela coluna na linha atual, não sendo possível acessar diretamente o valor de outras linhas.

## Quando usar uma Coluna Calculada?

Se seu dado vai servir para **classificar**, **agrupar** **ou filtrar** o relatório, o uso de uma Coluna Calculada é a melhor opção.

### Exemplo Prático

Podemos criar uma Coluna Calculada na tabela fVendas para classificar o tempo de envio dos pedidos utilizando as colunas de Data da Venda e Data do Envio e depois usá-la no eixo X de um gráfico de colunas:

![Coluna Calculada](./imagens/coluna-calculada.png)

# Medida

É um cálculo dinâmico adicionado ao seu modelo através de DAX, mas que não ocupa espaço físico na tabela. A DAX utilizada nas Medidas opera em um contexto de filtro, o que significa que ela realiza agregações (como exemplo soma e média) sobre um conjunto de dados que reage de acordo os filtros aplicados no relatório. Sempre que possível, é preferível o uso de Medidas ao invés de Colunas Calculadas.

## Quando utilizar Medidas?

Sempre que queremos mostrar cálculos que serão afetados por filtros definidos pelos usuários e que vão fazer operações de agregação em uma tabela. Geralmente são utilizadas na área de valores visuais, como cartões, gráficos e tabelas.

### Exemplo Prático

Ainda pensando na fVendas, podemos criar uma Medida para calcular a % da Margem de Lucro para entender quais produtos de fato geram mais receita para a empresa.

![Coluna Calculada](./imagens/medida.png)