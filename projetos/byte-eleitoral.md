# Byte Eleitoral | São Paulo, 2018

**Projeto acadêmico em equipe · SQL Server · Power BI · Modelagem dimensional**

O projeto explora o comparecimento e a abstenção nas eleições de 2018 em São Paulo. A proposta é comparar o primeiro e o segundo turno e entender como os indicadores variam entre municípios, graus de escolaridade e perfis de eleitorado.

## O que o painel busca responder

- Em quais municípios houve mais abstenções? Onde a **taxa** foi maior?
- Como a taxa muda por escolaridade e entre os turnos?
- Qual é o peso do voto facultativo no eleitorado analisado?

## Da fonte ao painel

1. **Fonte:** bases públicas de [Comparecimento e Abstenção 2018 do TSE](https://dadosabertos.tse.jus.br/dataset/comparecimento-e-abstencao-2018), com recorte para São Paulo.
2. **Tratamento em SQL Server:** importação para uma área de preparação, padronização de textos e tipos, identificação de duplicatas e conferência de contagens e valores nulos.
3. **Modelo no Power BI:** duas tabelas de fatos, de perfil do eleitorado e de comparecimento, conectadas a dimensões compartilhadas de município, escolaridade, faixa etária, gênero e estado civil. O turno faz parte do detalhe da tabela de comparecimento.
4. **Indicadores:** a taxa de abstenção divide as abstenções pelos eleitores aptos no mesmo recorte. A comparação entre turnos é apresentada em pontos percentuais. Os dois turnos não são somados como se fossem eleitorados distintos.

## Status

Este é um estudo de caso da versão inicial do painel, não uma publicação de resultados eleitorais nem um painel interativo. A documentação aponta medidas e filtros que ainda precisam de validação no arquivo editável do Power BI. Por isso, não reproduzi os totais da versão inicial como resultados finais.
