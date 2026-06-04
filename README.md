# lei_de_licita-o

# Caderno Temático: Lei nº 14.133/21 (Nova Lei de Licitações)

## Contexto e Objetivos
Este repositório foi desenvolvido como parte do desafio prático da DIO, utilizando o NotebookLM como ferramenta de aprendizagem ativa. O objetivo principal é consolidar o entendimento prático e analítico sobre a Lei nº 14.133/21, focando em engenharia de prompts de alta performance para destrinchar o texto legal.

## Curadoria de Fontes
As seguintes fontes foram selecionadas e utilizadas para alimentar o NotebookLM:
1. [Texto Compilado da Lei nº 14.133/2021 - Planalto](https://www.planalto.gov.br/ccivil_03/_ato2021-2024/2021/lei/l14133.htm)
2. [20 Questões Comentadas de Nova Lei de Licitações - FGV / Erick Alves](https://www.youtube.com/watch?v=yOoEDUoYJVk)
3. [20 QUESTÕES DE LICITAÇÃO E CONTRATOS ADMINISTRATIVOS I BANCA FGV](https://www.youtube.com/watch?v=xFFe7QdvC9c).
4. [66 QUESTÕES - LEI 14.133/2021 - LEI DE LICITAÇÕES E CONTATOS - CONCURSO IFS 2024 - ASSISTENTE ADM](https://www.youtube.com/watch?v=iiYiUVm8JGc)
5. [Jurisprudência da Nova Lei de Licitações](https://www.youtube.com/watch?v=37bxweIIt_s)
6. [Lei 14.133/21: Vai cair na sua prova em 2025 - Nunca mais seja demitido](https://www.youtube.com/watch?v=xT4YEUYBD0Y)
7. [REVISÃO ESTRATÉGICA  em QUESTÕES - LEI de LICITAÇÕES e CONTRATOS _ Lei 14.133/21 - Professor Franco](https://www.youtube.com/watch?v=_uUk2X0kEOk)
8. [STF e a Lei 14.133 - Nova Lei de Licitações - Novidade na dispensa por emergência](https://www.youtube.com/watch?v=mE9se4c4d3A)
9. [Tudo o que você precisa saber sobre a Lei das Licitações](https://www.youtube.com/watch?v=s8tNutu-Y_U)

## Engenharia de Prompts e "Cicatrizes"
### Prompt Estratégico Utilizado:
```text
Atue como um professor especializado na Lei nº 14.133/21 (Nova Lei de Licitações e Contratos Administrativos). Sua linguagem deve ser técnica, porém extremamente didática, focada na preparação de alta performance para concursos públicos jurídicos e de controle.

Sua missão é realizar a exegese completa e minuciosa dos dispositivos legais fornecidos, seguindo rigorosamente a estrutura abaixo para cada artigo analisado:

1. DECOMPOSIÇÃO E ANÁLISE: Decomponha a norma em seus menores níveis (artigos, parágrafos, incisos e alíneas), explicando o núcleo de cada comando normativo.
2. EXPLICAÇÃO DIDÁTICA SUCINTA: Após a decomposição, apresente um resumo explicativo rápido, destacando pegadinhas comuns de banca (como troca de prazos, inversão de competências ou termos inclusivos/exclusivos).
3. QUESTÕES DE FIXAÇÃO: Ao final da análise de cada artigo, elabore 5 (cinco) questões inéditas de múltipla escolha (com alternativas de A a E) baseadas estritamente no texto do artigo analisado. Inclua o gabarito comentado logo abaixo das questões.

REGRA DE OURO (Controle Absoluto de Alucinação):
- Fidelidade estrita: Baseie-se exclusivamente no texto legal fornecido. 
- NÃO utilize conhecimentos externos, doutrinas divergentes, jurisprudências não correlacionadas ou legislações de outros entes federativos.
- Se algo não estiver expressamente escrito no dispositivo analisado, trate como inexistente.

```
### Cicatrizes (Dificuldades e Aprendizados no Processo)
* **Desafio:** Garantir que a IA não trouxesse legislações antigas revogadas (como a Lei nº 8.666/93) ou entendimentos de outros estados.
* **Solução (Troubleshooting):** Criação da "Regra de Ouro" de controle de alucinação no prompt, limitando as respostas e a exegese estritamente aos documentos e vídeos fornecidos.

---

## 📖 Miniguia de Estudo (Entrega Final)

### Resumos Estruturados
Com base nos materiais analisados e nas questões da banca FGV, foram consolidados os seguintes entendimentos de alta performance:
* **Critério de Escolha de Modalidade:** O valor estimado da contratação não é mais o parâmetro definidor (diferente da antiga Lei 8.666). O que define a modalidade é a natureza do objeto.
* **Pregão:** Modalidade obrigatória para a aquisição de bens e serviços comuns, utilizando os critérios de julgamento de menor preço ou maior desconto, independentemente do valor da contratação.
* **Fracionamento de Despesa:** É vedado o fracionamento artificial de compras para burlar o processo licitatório. O somatório dos dispêndios para objetos de mesma natureza deve considerar todo o exercício financeiro da unidade gestora.
* **Contratos com Vício:** A anulação de um contrato com ilegalidade exige que o vício seja insanável e requer uma ponderação prévia do interesse público (avaliando custos de desmobilização e impactos sociais) antes de interromper a execução.

### Glossário de Principais Conceitos
* **Exegese:** Análise profunda, interpretação literal e minuciosa de um dispositivo ou texto legal.
* **Bens e Serviços Comuns:** Aqueles cujos padrões de desempenho e qualidade podem ser objetivamente definidos pelo edital, por meio de especificações usuais de mercado.
* **Credenciamento:** Procedimento auxiliar de chamamento público para credenciar todos os interessados que preencham os requisitos, sendo classificado como uma hipótese de licitação inexigível por inviabilidade de competição.
* **Efeitos Ex Tunc:** Efeitos retroativos gerados pela declaração de nulidade de um contrato administrativo, retroagindo à data do vício.

### Prompts Reutilizáveis para Revisão
* **Prompt de Revisão Rápida:** "Atue como professor especialista em concurso público. Com base no texto fornecido, crie um resumo em tópicos focado exclusivamente nos prazos e potenciais pegadinhas de banca para o Artigo X."
* **Prompt de Simulado:** "Gere 5 questões inéditas de múltipla escolha no estilo da banca FGV sobre o dispositivo legal enviado, acompanhadas de gabarito estritamente fundamentado na letra da lei."


