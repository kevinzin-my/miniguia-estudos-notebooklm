# miniguia-estudos-notebooklm

## Contexto:
Este projeto explora a intersecção entre a segurança do trabalho e a inteligência artificial, focando nos temas de **Biossegurança** e **Riscos Ocupacionais**. A escolha desses temas justifica-se pela sua complexidade normativa e pela densidade de dados técnicos, o que exige um método de estudo que favoreça a organização hierárquica e a memorização visual, como os **Mapas Mentais**.
## Objetivos:
O objetivo central é utilizar o **NotebookLM** como uma ferramenta de aprendizagem ativa, aproveitando sua capacidade de Source Grounding (ancoragem em fontes) para mitigar as alucinações comuns em modelos de linguagem genéricos. Ao "treinar" a IA em documentos específicos de órgãos reguladores, garantimos que o material gerado seja tecnicamente fidedigno às Normas Regulamentadoras (NRs).
### O Papel do Pensamento Crítico:
Embora a IA acelere a síntese de informações, a curadoria humana permanece como o "último filtro" de segurança. Em saúde ocupacional, uma alucinação da IA pode levar a interpretações errôneas de limites de tolerância ou níveis de biossegurança. Portanto, este guia documenta o processo de validação técnica indispensável para qualquer profissional de engenharia de segurança.

## Curadoria de Fontes:
As fontes abaixo foram selecionadas para servir como o Ground Truth (verdade absoluta) para o caderno temático no NotebookLM:
1. **[Classificação de Riscos Agentes Biológicos (Ministério da Saúde, 2022)](https://bvsms.saude.gov.br/bvs/publicacoes/classificacao_risco_agentes_biologicos_1ed.pdf)**: Essencial para definir os critérios de patogenicidade e os níveis de contenção biológica.
2. **[NR-9 - Avaliação e Controle das Exposições Ocupacionais (Portaria SEPRT n.º 6.735)](https://www.gov.br/trabalho-e-emprego/pt-br/acesso-a-informacao/participacao-social/conselhos-e-orgaos-colegiados/comissao-tripartite-partitaria-permanente/normas-regulamentadora/normas-regulamentadoras-vigentes/nr-09-atualizada-2026.pdf)**: Fonte primária para a taxonomia dos riscos ambientais (físicos, químicos e biológicos).
3. [Manual de Biossegurança Laboratorial (OMS/OPAS - 4ª Edição)](https://ctbio.fiocruz.br/wp-content/uploads/2023/08/Manual-de-Biosseguranca-Laboratorial-Quarta-Ed.-2021-OPAS.pdf): Referência internacional para protocolos de proteção e boas práticas em ambientes controlados.
4. [Técnicas de Mapeamento Mental e Organização de Informações (Buzan, 2018)](https://pt.wikipedia.org/wiki/Mapa_mental):Base teórica para transformar resumos textuais em estruturas radiais e hierárquicas eficientes.

## Engenharia de Prompts e "Cicatrizes" (Troubleshooting):
Nesta seção, apresentamos o registro da evolução técnica na interação com o NotebookLM, detalhando como as falhas iniciais foram corrigidas através de ajustes semânticos e estruturais.
### Registro de Prompts:
* **V1 (Zero-shot)**: "Resuma o que é biossegurança e riscos ocupacionais conforme as fontes."
* **V2 (Contextualizado)**: "Atue como um Engenheiro de Segurança do Trabalho. Com base nas fontes carregadas, explique a relação entre biossegurança e riscos biológicos, utilizando a classificação da NR-9."
* **V3 (Chain of Thought + Structured Output)**: "Analise os documentos sobre biossegurança. Primeiro, identifique as diferenças entre os níveis NB-1 e NB-4. Em seguida, formate a resposta como uma lista indentada pronta para ser convertida em um mapa mental, destacando agentes e medidas de contenção."
## Miniguia de Estudo Final (Entrega Consolidada)
### Resumos Estruturados
1. Biossegurança (Níveis de Contenção):
   - NB-1: Baixo risco individual e para a coletividade. Trabalho em bancada aberta.
   - NB-2: Risco moderado. Exige uso de Cabines de Segurança Biológica (CSB) Classe I ou II.
   - NB-3: Risco individual alto, risco coletivo moderado. Exige pressão negativa no laboratório.
   - NB-4: Risco elevado para indivíduo e comunidade. Máxima contenção, uso de roupas pressurizadas.
2. Classificação de Riscos (NR-9):
   - Riscos Físicos: Ruído, vibrações, pressões anormais, temperaturas extremas.
   - Riscos Químicos: Poeiras, fumos, névoas, gases ou vapores.
   - Riscos Biológicos: Bactérias, fungos, bacilos, parasitas, protozoários e vírus.
### Glossário de Conceitos
- EPC (Equipamento de Proteção Coletiva): Dispositivos que protegem o ambiente e o grupo (ex: chuveiro de emergência, lavador de olhos, CSB).
- EPI (Equipamento de Proteção Individual): Dispositivos de uso pessoal para proteger a integridade física do trabalhador (ex: respirador N95, protetor auricular).
- Agentes Biológicos: Entidades microbiológicas, incluindo as geneticamente modificadas, capazes de provocar infecções ou alergias.
- Limite de Tolerância (LT): Concentração ou intensidade máxima ou mínima, relacionada com a natureza e o tempo de exposição, que não causará dano à saúde do trabalhador.
### Mapas Mentais Textuais
Para transformar este conteúdo em um mapa mental em ferramentas como XMind ou MindMeister, utilize a seguinte estrutura de tópicos:
1. Riscos Ocupacionais (Conceito Central)
   1. Ambientais (NR-9)
      * Físicos (Energia)
      * Químicos (Substâncias)
      * Biológicos (Microrganismos)
   2. Biossegurança (Contenção)
      * Barreiras Primárias (EPI/EPC)
      * Barreiras Secundárias (Desenho do Lab)
      * Níveis de Risco (1 a 4)
### Biblioteca de Prompts Reutilizáveis (Master Prompts)
> **[PERSONA]** *: Atue como um especialista em Segurança do Trabalho e Engenharia de Prompt.*  
> **[CONTEXTO]** *: Com base exclusivamente nas fontes fornecidas sobre a NR-9 e Manuais de Biossegurança.*  
> **[TAREFA]** *: Gere um questionário de 5 questões de múltipla escolha com gabarito comentado, focando na diferenciação entre EPC e EPI em ambientes de NB-3.*  
> **[FORMATO]** *: Saída em blocos de código Markdown.*
>   
> *Compare as definições de 'Risco' e 'Perigo' nas fontes carregadas e crie uma analogia técnica que facilite a memorização para profissionais de saúde, estruturando em formato de tabela.*

--------------------------------------------------------------------------------
Instruções para Replicação: Para utilizar este modelo em seus próprios estudos:
1. Clone este repositório:
2. Carregue as fontes citadas na [Curadoria de Fontes](https://github.com/kevinzin-my/miniguia-estudos-notebooklm/edit/main/README.md#biblioteca-de-prompts-reutiliz%C3%A1veis-master-prompts) no seu NotebookLM.
3. Utilize a Biblioteca de Prompts para interagir com os documentos de forma estruturada.
