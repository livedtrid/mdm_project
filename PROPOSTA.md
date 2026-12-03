# Proposta de experiências interativas — [Nome da proposta]

> **Projeto final MDM** · Proposta da agência para um dos clientes do briefing  
> **Estado:** proposta e protótipos académicos

> **Instruções:** substituam os textos entre `[parênteses retos]`, preencham as tabelas e eliminem estas instruções antes da entrega. Este documento deve ser breve e permitir ao cliente compreender as experiências, enquanto o `README.md` contém as regras completas do projeto.

## 1. Identificação da equipa

**Nome da agência / grupo:** [Nome]  
**Cliente escolhido:** [LUMI Cosmetics / PULSE Sports]  
**Título da proposta:** [Título]  

| Nome completo | Número de aluno | Contributos principais |
|---|---|---|
| [Aluno 1] | [Número] | [Tarefas realizadas] |
| [Aluno 2] | [Número] | [Tarefas realizadas] |
| [Aluno 3, se aplicável] | [Número] | [Tarefas realizadas] |

## 2. Conceito da proposta

**Ideia central:** [Descrevam o conceito em 3 a 5 frases. O que pretendem que o visitante experimente? Como é que as três Lenses e a galeria de objetos 3D se relacionam com a marca?]

**Experiência do visitante:** [Expliquem brevemente como o público descobre e utiliza as Lenses Snapchat e acede à página Web dos modelos 3D. Por exemplo: QR codes junto aos produtos, demonstração no espaço da marca, partilha de resultados.]

> Não é necessário elaborar orçamento, plano de meios ou estratégia de marketing detalhada.

## 3. Lenses Snapchat

### Lens 1 — [Nome]

- **Produto / tema:** [Ex.: batom, óculos desportivos, boné]
- **Conceito e objetivo:** [O que vê e experimenta o utilizador?]
- **Interação:** [O que acontece quando o utilizador move a cabeça, sorri, toca no ecrã, move os pés, etc.?]
- **Funcionalidades técnicas:** [Ex.: Face Tracking, Foot Tracking, materiais, animações, seleção de variantes]
- **Como experimentar:** [Instruções curtas]
- **Localização do projeto:** `Lens Studio/Lens Project 1/`
- **Estado dos testes:** [Simulador: OK/pendente | Telemóvel: OK/pendente]

![Captura da Lens 1](CAMINHO_PARA_IMAGEM_1)

### Lens 2 — [Nome]

- **Produto / tema:** [Preencher]
- **Conceito e objetivo:** [Preencher]
- **Interação:** [Preencher]
- **Funcionalidades técnicas:** [Preencher]
- **Como experimentar:** [Preencher]
- **Localização do projeto:** `Lens Studio/Lens Project 2/`
- **Estado dos testes:** [Simulador: OK/pendente | Telemóvel: OK/pendente]

![Captura da Lens 2](CAMINHO_PARA_IMAGEM_2)

### Lens 3 — [Nome]

- **Produto / tema:** [Preencher]
- **Conceito e objetivo:** [Preencher]
- **Interação:** [Preencher]
- **Funcionalidades técnicas:** [Preencher]
- **Como experimentar:** [Preencher]
- **Localização do projeto:** `Lens Studio/Lens Project 3/`
- **Estado dos testes:** [Simulador: OK/pendente | Telemóvel: OK/pendente]

![Captura da Lens 3](CAMINHO_PARA_IMAGEM_3)

> **Nota:** substituam os caminhos das imagens por ficheiros reais do repositório, ou eliminem as linhas de imagem. As três Lenses devem ser propostas distintas, e os projetos completos devem ser entregues em ZIP nas pastas indicadas.

## 4. Modelos 3D por fotogrametria

Os três modelos abaixo foram produzidos a partir de **objetos físicos reais**, através de fotogrametria. Em cada pasta existe **uma fotografia de validação** com o objeto e um papel manuscrito com os nomes, números de aluno e data. Apenas os modelos finais limpos são incluídos no repositório; as fotografias de captura e os ficheiros brutos de reconstrução não são entregues.

| Modelo | Objeto físico | Principal desafio de captura | Limpeza / otimização realizada | Pasta |
|---|---|---|---|---|
| **3D Model 1** | [Objeto] | [Ex.: reflexos, áreas sem textura] | [Ex.: remoção do fundo, correção de malha, redução de polígonos] | `3DModels/3D Model 1/` |
| **3D Model 2** | [Objeto] | [Desafio] | [Operações efetuadas] | `3DModels/3D Model 2/` |
| **3D Model 3** | [Objeto] | [Desafio] | [Operações efetuadas] | `3DModels/3D Model 3/` |

**Observações técnicas gerais:** [Descrevam em poucas linhas o software utilizado, os critérios de limpeza, o formato de exportação e as decisões tomadas para equilibrar qualidade visual e desempenho Web.]

## 5. Galeria Web 3D / AR

**Link público do GitHub Pages:** [https://UTILIZADOR.github.io/mdm_project/](https://UTILIZADOR.github.io/mdm_project/)

**Como usar:** [Expliquem como abrir os três modelos, rodá-los e ativar AR num dispositivo compatível.]

**Integração técnica:** página publicada a partir da pasta `/docs` do fork, utilizando o template fornecido e o Google `<model-viewer>`.

**Resultado dos testes:** [Indiquem se os três modelos carregam corretamente, se as texturas aparecem e se foi possível testar a visualização em AR. Descrevam eventuais limitações.]

## 6. Testes e limitações

| Experiência | Dispositivo / ambiente de teste | Resultado | Limitações identificadas |
|---|---|---|---|
| Lens 1 | [Simulador + modelo do telemóvel] | [OK / problema] | [Descrição ou «Nenhuma»] |
| Lens 2 | [Simulador + modelo do telemóvel] | [OK / problema] | [Descrição ou «Nenhuma»] |
| Lens 3 | [Simulador + modelo do telemóvel] | [OK / problema] | [Descrição ou «Nenhuma»] |
| Web 3D / AR | [Browser + dispositivo] | [OK / problema] | [Descrição ou «Nenhuma»] |

**Principais decisões técnicas / dificuldades superadas:** [Resumo de 3 a 6 frases sobre o processo de desenvolvimento.]

## 7. Recursos de terceiros e créditos

Indiquem os recursos externos usados nas Lenses (por exemplo, Asset Browser, Sketchfab, texturas, imagens e sons), incluindo o link de origem e a licença ou condição de utilização. Caso não tenham utilizado recursos externos, escrevam «Não aplicável».

| Recurso | Onde foi utilizado | Autor / origem | Link e licença |
|---|---|---|---|
| [Nome do recurso] | [Lens 1, 2 ou 3] | [Autor] | [URL / licença] |

## 8. Links finais

- **Repositório GitHub (fork):** [URL do fork]
- **GitHub Pages:** [URL da galeria]
- **Projetos Lens Studio:** `Lens Studio/Lens Project 1/`, `Lens Studio/Lens Project 2/`, `Lens Studio/Lens Project 3/`
- **Modelos 3D:** `3DModels/3D Model 1/`, `3DModels/3D Model 2/`, `3DModels/3D Model 3/`

---

**Antes da entrega:** confirmem que todos os links funcionam, os três ZIPs estão completos, as demonstrações em telemóvel estão incluídas, cada modelo tem a sua fotografia de validação e a galeria Web está publicada. A entrega oficial é o **link do fork no Moodle**.
