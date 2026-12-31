# Licença dos dados da liga

O arquivo `ligas/ficticia-2026.liga.json` (a "Liga Horizonte") é disponibilizado sob a licença **Creative Commons Atribuição-CompartilhaIgual 4.0 Internacional (CC BY-SA 4.0)**: https://creativecommons.org/licenses/by-sa/4.0/deed.pt-br

Os atributos dos jogadores foram calculados a partir de estatísticas públicas:

- **nflverse** (nflverse-data), licença CC BY 4.0: https://github.com/nflverse/nflverse-data
- **FTN Data**, via nflverse, licença CC BY-SA 4.0, usada nos atributos da linha ofensiva.

## Exceção: classe inicial do draft (bloco `classesIniciais`)

O bloco `classesIniciais` do mesmo arquivo (a primeira classe de calouros do draft) é **derivado de dados do CollegeFootballData.com** (https://collegefootballdata.com) e **não é licenciado para redistribuição**. Ele fica **fora** da licença CC BY-SA 4.0 acima. Os atletas aparecem só com as iniciais do nome real, com o restante do nome alterado; as universidades aparecem com letras trocadas e a cidade real. **Sem vínculo com as universidades citadas.** Nenhuma estatística do college nem medida exata da fonte está no arquivo: só atributos calculados.

## Tabela de frequências de formação (desde a v0.12.0)

O jogo traz, dentro do código do motor (arquivo `assets/entrada-jogo-*.js`), uma tabela com a frequência de cada formação de ataque e de defesa por situação de jogo (descida, distância e posição no campo) e o efeito médio de cada uma. Ela tem **só agregados da liga**: nenhum jogador, jogo, lance ou time.

- **Fonte:** dados de participação de 2023 a 2025 da **FTN Data, via nflverse**, licença CC BY-SA 4.0, cruzados com o play-by-play do nflverse (nflfastR, CC BY 4.0).
- **Mudanças:** os dados foram agregados por situação, com as formações agrupadas por pessoal em campo e as situações com poucos lances herdando a distribuição de uma situação mais ampla.
- **Licença:** essa tabela, que é material adaptado, é disponibilizada sob a mesma licença **CC BY-SA 4.0**: https://creativecommons.org/licenses/by-sa/4.0/deed.pt-br

Essa licença cobre só a tabela. O restante do código do jogo continua sem licença concedida.

## Nomes

Os nomes de times, jogadores, liga e competições são fictícios. A semelhança com pessoas ou organizações reais é proposital e não indica vínculo, licença nem apoio.

As licenças acima valem só para o arquivo de dados e para a tabela de formações. Nenhuma outra licença é concedida sobre o código do jogo.

## Tabelas da mira do passe (3ª e 4ª descidas)

O motor do jogo leva duas tabelas de quanto o passe vai além da marca da primeira descida, por distância. São contagens agregadas da liga, sem nome nem identificação de atleta.

- **Fonte:** nflverse, `play_by_play`, temporadas regulares de 2023 a 2025 (https://github.com/nflverse/nflverse-data), licença CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/).
- **Adaptação:** passes de 3ª e de 4ª descida agrupados por faixa de jardas e convertidos em quantis. A tabela da 4ª descida está no jogo desde a v0.18.0; a da 3ª, desde a v0.20.0.
