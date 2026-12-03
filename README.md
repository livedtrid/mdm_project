# Projeto Final — Experiências de Realidade Aumentada para Marcas

> **Unidade curricular:** MDM · **Modalidade:** projeto em grupo (máximo de 3 alunos)  
> **Entrega:** link para o fork do repositório no Moodle  
> **Repositório-base obrigatório:** https://github.com/livedtrid/mdm_project

## 1. Contexto do desafio

Uma agência criativa especializada em experiências digitais recebeu dois pedidos de proposta (*Request for Proposal — RFP*) para ativações interativas de marca. A vossa equipa representa essa agência e deverá **escolher um dos dois clientes** e preparar uma proposta acompanhada de protótipos funcionais.

O objetivo **não** é conceber ou organizar o evento, nem desenvolver uma campanha de marketing completa. O foco está na **conceção, produção, implementação e demonstração técnica** de experiências digitais relacionadas com os produtos da marca.

Cada grupo deverá desenvolver, para o cliente escolhido:

- **3 Lenses/filtros de realidade aumentada** em Snapchat Lens Studio;
- **3 modelos 3D originais por fotogrametria**, produzidos a partir de objetos reais (recomendam-se cerca de 250 fotografias por objeto para favorecer uma boa reconstrução, sem quantidade mínima obrigatória);
- **1 página Web pública no GitHub Pages**, construída a partir do template fornecido, com visualização dos 3 modelos através de **Google `<model-viewer>`** e opção de AR em dispositivos compatíveis;
- **1 proposta breve da agência**, que explique como as experiências se relacionam com a marca e como seriam utilizadas pelo público.

As três Lenses e os três modelos 3D são entregáveis distintos. **Não é obrigatório que os modelos obtidos por fotogrametria sejam usados nas Lenses**, embora essa integração seja valorizada quando tecnicamente adequada.

## 2. Escolha do cliente — RFP

Escolham **apenas um** dos seguintes briefings.

### RFP A — LUMI Cosmetics | Beleza em tempo real

**Cliente fictício:** LUMI Cosmetics, marca de cosmética e acessórios de beleza.

**Cenário:** a LUMI estará presente numa feira de beleza e lifestyle. A marca procura uma agência capaz de criar experiências digitais que permitam aos visitantes experimentar diferentes visuais e explorar produtos de uma forma divertida e partilhável.

**Pedido do cliente:** desenvolver três propostas de interação para Snapchat e uma galeria Web de três produtos digitalizados em 3D. A experiência deve ser visualmente cuidada, intuitiva e coerente com o universo da cosmética.

**Exemplos de possíveis Lenses:** maquilhagem virtual, aplicação de batom, variação de cores ou estilos, acessórios de beleza, elementos gráficos ou efeitos faciais criativos.

**Exemplos de objetos para fotogrametria:** embalagem de perfume, boião de creme, estojo de maquilhagem, frasco com acabamento mate, acessório de beleza ou outro objeto real relacionado com cosmética.

> Os exemplos são sugestões, não uma lista fechada. Escolham objetos que sejam tecnicamente viáveis para fotogrametria; superfícies transparentes, refletoras e muito brilhantes são especialmente difíceis.

### RFP B — PULSE Sports | Experimenta o movimento

**Cliente fictício:** PULSE Sports, marca de artigos e acessórios desportivos.

**Cenário:** a PULSE participará numa exposição de desporto, tecnologia e lifestyle. Pretende proporcionar aos visitantes formas rápidas e interativas de experimentar visualmente os seus produtos e conhecer a marca.

**Pedido do cliente:** desenvolver três propostas de interação para Snapchat e uma galeria Web de três artigos desportivos digitalizados em 3D. A experiência deve transmitir movimento, energia e exploração dos produtos.

**Exemplos de possíveis Lenses:** óculos desportivos, bonés, sapatilhas com *foot tracking*, roupa ou acessórios virtuais, efeitos associados a modalidades desportivas.

**Exemplos de objetos para fotogrametria:** sapatilha, bola com textura, cantil opaco, boné, luva, equipamento ou acessório desportivo.

> A viabilidade de filtros de roupa, *foot tracking* ou outros tipos de tracking depende dos recursos disponíveis na versão utilizada do Lens Studio e do dispositivo de teste. Validem a funcionalidade antes de fechar o conceito.

### O que a agência deve propor

A proposta deverá dar resposta, de forma sucinta, a quatro questões:

1. Qual é o **cliente escolhido** e qual o **conceito** que liga as seis peças produzidas?
2. O que faz o público em cada uma das **três Lenses**?
3. Que **três produtos reais** serão digitalizados e porquê?
4. Como poderá um visitante aceder às Lenses e à **galeria WebAR** durante o evento?

A proposta não precisa de incluir orçamento, plano de meios ou estratégia de marketing detalhada.

## 3. Requisitos técnicos obrigatórios

### 3.1. Snapchat Lens Studio — três projetos

Desenvolver **três Lenses diferentes** e relacionadas com a marca selecionada.

Cada Lens deve:

- apresentar uma interação ou transformação reconhecível e adequada ao briefing;
- utilizar tracking e/ou mecanismos interativos relevantes para a experiência proposta;
- estar **funcional no simulador do Lens Studio e num telemóvel compatível**;
- demonstrar cuidado no alinhamento, escala, materiais, iluminação e estabilidade dos elementos;
- ter o projeto-fonte organizado e editável, sem recursos em falta;
- ser entregue num **ficheiro ZIP independente**, incluindo o ficheiro de projeto e todos os recursos necessários à sua abertura.

Os elementos gráficos e objetos 3D utilizados nas Lenses **podem** ser obtidos através do **Asset Browser do Lens Studio** ou de bibliotecas como o **Sketchfab**, desde que as respetivas licenças permitam a utilização pretendida e que seja indicada a origem. Não é obrigatório modelar estes objetos de raiz.

**Importante:** três variações triviais do mesmo filtro (por exemplo, apenas mudar a cor de um batom) não serão consideradas três propostas suficientemente distintas. Deve existir diferenciação na interação, no produto ou no tratamento visual.

**Exportação:** guardar o projeto completo e criar um ZIP da pasta do projeto (incluindo o ficheiro `.lsproj` e os recursos). Confirmar que o ZIP abre corretamente depois de extraído. Não entregar apenas um vídeo, uma Lens publicada ou um ficheiro isolado sem os recursos.

**Evidência de funcionamento:** adicionar, em cada pasta, um vídeo curto de demonstração no telemóvel e, se necessário, capturas do simulador. A publicação pública da Lens **não é obrigatória**; a demonstração num dispositivo é.

### 3.2. Fotogrametria — três modelos 3D originais

Produzir **três modelos 3D distintos**, cada um a partir de um **objeto físico real** adequado ao cliente escolhido.

Para **cada** modelo, é obrigatório:

1. Capturar fotografias suficientes para obter uma reconstrução de qualidade, com boa cobertura do objeto, sobreposição e variedade de ângulos. **Cerca de 250 fotografias por objeto é uma recomendação, não um requisito obrigatório.** Não é necessário entregar as fotografias usadas na captura.
2. Incluir **uma única fotografia de validação por modelo**, que mostre claramente **o objeto físico e, na mesma fotografia, um papel com o nome, o número de aluno de cada elemento do grupo e a data, escritos à mão**. Não são aceites montagens digitais para esta prova.
3. Gerar um modelo por **fotogrametria**. **Não são aceites** modelos criados por modelação manual, geração por IA, digitalização por outra técnica, descarregados de bibliotecas ou comprados como substitutos destes três modelos.
4. Entregar **apenas o modelo final limpo e otimizado**, acompanhado das texturas e dos recursos necessários à sua correta visualização. Não é necessário incluir ficheiros brutos (*raw*) da reconstrução.
5. **Limpar o modelo**: remover fundo e superfícies que não pertencem ao objeto, elementos do ambiente, fragmentos, geometria solta, pontos isolados e artefactos de reconstrução.
6. Corrigir, sempre que possível, problemas evidentes de malha e textura, e garantir orientação, escala e apresentação adequadas.
7. Exportar uma versão otimizada para utilização na Web, preferencialmente **GLB**, com texturas incorporadas ou corretamente referenciadas.

**Qualidade esperada:** o modelo deve representar o objeto com fidelidade visual, geometria coerente, textura legível, contorno limpo e sem resíduos evidentes do cenário de captura. A sugestão de 250 fotografias é apenas uma referência prática, **não um requisito nem uma garantia de qualidade**.

> A única fotografia de validação obrigatória de cada modelo serve para documentar o objeto físico utilizado. Os três objetos devem ser distintos. **Não é necessário anexar o conjunto de fotografias de captura.**

### 3.3. Página Web — GitHub Pages + Google Model Viewer

Utilizar o **template Web fornecido pelo docente**, localizado na pasta `/docs` do repositório. O objetivo é integrar os modelos criados e publicar a página, **não** desenvolver um website de raiz.

A página publicada deve:

- incluir os **três modelos 3D de fotogrametria**;
- utilizar **Google `<model-viewer>`**;
- permitir rodar e observar cada objeto em 3D;
- disponibilizar a opção de visualização em **AR em dispositivos compatíveis**;
- carregar corretamente os modelos, texturas e restantes recursos através de URLs públicas;
- ser acessível através de um link GitHub Pages funcional.

**Configuração:** em `Settings > Pages`, escolher `Deploy from a branch`, a branch principal do fork (normalmente `main`) e a pasta **`/docs`**. Confirmar que o site abre e que os três modelos aparecem. A disponibilidade do modo AR depende do browser e dispositivo utilizados; testar num telemóvel compatível.


#### 3.3.1. Preparar os modelos e criar os posters (PNG)

Para cada um dos três modelos, devem preparar **um ficheiro `.glb`** (modelo 3D final) e **uma imagem `.png`** (poster). A mesma imagem PNG é utilizada como **poster durante o carregamento do modelo** e como **miniatura do botão correspondente no carrossel**.

**Regras obrigatórias para os nomes dos ficheiros:**

- Usar apenas **letras minúsculas**, sem acentos e sem espaços. Preferir nomes simples, como `sapatilha-1.glb` e `sapatilha-1.png`.
- O ficheiro `.glb` e o respetivo `.png` devem ter **exatamente o mesmo nome de base**, mudando apenas a extensão. Exemplo: `perfume.glb` e `perfume.png`.
- Respeitar os nomes e as extensões nos caminhos escritos no código: o GitHub Pages distingue maiúsculas de minúsculas (`modelo.glb` não é o mesmo que `Modelo.glb`).

**Como criar o poster no editor oficial do Model Viewer:**

1. Abrir o [Model Viewer Editor](https://modelviewer.dev/editor/) num computador.
2. **Arrastar o ficheiro `.glb`** do modelo para a área de visualização do editor.
3. Ajustar o enquadramento do objeto (rotação e zoom), de modo a apresentá-lo claramente e sem cortes na imagem.
4. No painel lateral direito, procurar a secção **File Manager** e localizar os controlos **Poster**.
5. No campo de formato do poster, selecionar **PNG** e manter a resolução **Height: 512** (512 píxeis de altura).
6. Clicar em **DOWNLOAD POSTER**. **Não é necessário descarregar a cena** (`DOWNLOAD SCENE`): o `.glb` já foi exportado no processo de fotogrametria.
7. Dar ao PNG descarregado o **mesmo nome de base do GLB**, em minúsculas e sem acentos, e guardar ambos na pasta de modelos do website (por exemplo, `docs/assets/models/`).
8. Repetir o processo para os três modelos.

**Como configurar o template:**

No ficheiro JavaScript do template, localizar a secção assinalada com `INÍCIO DA ÁREA EDITÁVEL PELOS ALUNOS`. É necessário substituir **apenas os seis caminhos** do array `MODELS`: um `glb` e um `png` para cada um dos três modelos. O mesmo `png` é automaticamente utilizado no poster e no botão do carrossel.

Exemplo de um dos três elementos do array:

```javascript
{
  // ALUNO: caminho relativo para o modelo 3D final.
  glb: "assets/models/perfume.glb",
  // ALUNO: imagem PNG usada como poster e miniatura do carrossel.
  png: "assets/models/perfume.png",
}
```

Os caminhos são **relativos ao `index.html` situado em `/docs`**: não devem começar com `/` nem incluir `docs/` no início quando os ficheiros estão em `docs/assets/models/`. **Não é necessário alterar o restante JavaScript ou CSS.**

Depois de publicar o GitHub Pages, confirmar que os três modelos carregam, que as três miniaturas mostram as imagens corretas e que é possível alternar entre modelos e ativar AR num dispositivo compatível.

## 4. Estrutura obrigatória do repositório

O trabalho será desenvolvido num **fork** do repositório-base. Preservem os ficheiros fornecidos pelo docente e organizem as entregas nas pastas indicadas abaixo.

```text
mdm_project/
├── README.md
├── PROPOSTA.md
├── Lens Studio/
│   ├── Lens Project 1/
│   │   ├── lens-project-1.zip
│   │   └── demo-mobile.mp4
│   ├── Lens Project 2/
│   │   ├── lens-project-2.zip
│   │   └── demo-mobile.mp4
│   └── Lens Project 3/
│       ├── lens-project-3.zip
│       └── demo-mobile.mp4
├── 3DModels/
│   ├── 3D Model 1/
│   │   ├── validation.jpg          # objeto + papel com nomes, numeros de aluno e data
│   │   └── final/                  # modelo limpo e texturas
│   ├── 3D Model 2/
│   │   ├── validation.jpg
│   │   └── final/
│   └── 3D Model 3/
│       ├── validation.jpg
│       └── final/
└── docs/
    ├── index.html                 # template fornecido
    ├── assets/
    │   └── models/                # 3 ficheiros GLB e 3 posters PNG
    └── ...                        # restantes recursos do template
```

A estrutura representa a organização **esperada no final** do projeto. Os ficheiros e subpastas internos do template `/docs` podem ter outros nomes; **não apagar nem quebrar referências do template existente**. A pasta `final` guarda exclusivamente o modelo final limpo e os recursos necessários à sua visualização; `validation.jpg` é a única fotografia obrigatória por modelo. **Não devem ser submetidos ficheiros brutos da fotogrametria.** Podem ser acrescentados ficheiros de documentação e atribuição de créditos.

**Atenção ao tamanho dos ficheiros:** não incluam os projetos brutos de reconstrução nem as fotografias utilizadas na captura. Entreguem apenas os modelos finais otimizados, as três fotografias de validação e os restantes recursos obrigatórios. Os ZIPs do Lens Studio também devem ser organizados de forma a evitar ficheiros desnecessários. O objetivo é manter o repositório leve, sem necessidade de Git LFS.

## 5. Guidelines de fotogrametria

### Antes da captura

- Preferir objetos **opacos, com textura visível e detalhes distintos**. Evitar, sempre que possível, objetos transparentes, espelhados, muito brilhantes, totalmente lisos ou deformáveis.
- Escolher um local com **iluminação difusa e uniforme**. Evitar reflexos especulares, sombras duras e alterações de luz durante a sessão.
- Preparar um fundo que ajude o software a encontrar correspondências sem confundir o objeto com o ambiente.
- Manter o objeto **imóvel** enquanto a câmara muda de posição. Evitar mover ou rodar o objeto com fundo estático sem um método de captura adequado.

### Durante a captura

- Como referência para uma boa reconstrução, procurar obter **cerca de 250 fotografias por objeto**, com nitidez e exposição consistentes. Este número é apenas indicativo; a qualidade e a cobertura são mais importantes do que a quantidade.
- Fotografar em **voltas sucessivas** em diferentes alturas (baixa, média, elevada), com sobreposição elevada entre imagens consecutivas; como referência prática, procurar cerca de **70–80% de sobreposição**.
- Incluir ângulos adicionais para as partes difíceis, reentrâncias e detalhes importantes; sempre que possível, captar também a parte inferior do objeto com uma estratégia de captura apropriada.
- Evitar fotografias desfocadas, zoom variável, filtros automáticos excessivos e mudanças acentuadas na distância ao objeto.
- Verificar as imagens antes de terminar a sessão; é mais fácil repetir a captura do que corrigir posteriormente uma reconstrução incompleta.

### Depois da reconstrução

- Inspecionar o resultado inicial antes da limpeza; podem conservar uma cópia de trabalho **localmente**, mas não a incluam na entrega.
- Isolar apenas o objeto: eliminar plano de apoio, partes do cenário, nuvens de pontos soltas, fragmentos desconectados e geometria irrelevante.
- Corrigir a orientação e a escala; avaliar buracos e irregularidades sem inventar detalhes inexistentes.
- Otimizar número de polígonos, resolução de texturas e tamanho do GLB para uso no browser, preservando a qualidade visual.
- Abrir o **GLB final** no `<model-viewer>` e confirmar que os materiais, UVs, texturas, transparências e orientação são apresentados corretamente.
- Comparar o resultado final com o objeto real e incluir no `PROPOSTA.md` uma nota breve sobre dificuldades e decisões de limpeza/otimização.

## 6. Proposta da agência (`PROPOSTA.md`)

Criar um ficheiro `PROPOSTA.md` na raiz do fork, com **informação concisa**:

1. **Equipa:** nomes dos alunos e contributo de cada elemento.
2. **Cliente escolhido:** LUMI Cosmetics ou PULSE Sports.
3. **Conceito:** título da proposta e um parágrafo que explique a experiência pretendida.
4. **Três Lenses:** nome, objetivo de interação, funcionalidades e breve instrução de utilização de cada uma.
5. **Três modelos 3D:** objeto original escolhido, dificuldade principal de captura e trabalho de limpeza realizado.
6. **Acesso e testes:** link do GitHub Pages e indicação dos dispositivos utilizados para testar as Lenses e a experiência WebAR.
7. **Créditos:** lista dos recursos de terceiros utilizados e respetivas licenças/links de origem.

Podem acrescentar capturas de ecrã, imagens ou um vídeo de apresentação, mas o essencial é que a proposta permita a um cliente compreender e **experimentar** as experiências desenvolvidas.

## 7. Critérios de avaliação (100 pontos)

| Componente | Pontos | O que será observado |
|---|---:|---|
| **Lenses Snapchat — funcionalidade** | **24** | Funcionamento efetivo das 3 Lenses no simulador **e** em telemóvel; tracking, interações, estabilidade e ausência de erros impeditivos (8 pontos por Lens). |
| **Lenses Snapchat — qualidade e acabamento** | **15** | Integração visual, alinhamento/escala, materiais, consistência e diferenciação das propostas (5 pontos por Lens). |
| **Fotogrametria — reconstrução e fidelidade** | **18** | Qualidade da reconstrução, cobertura visível e fidelidade dos 3 objetos (6 pontos por modelo); sem número mínimo de fotografias. |
| **Fotogrametria — limpeza e otimização** | **18** | Remoção de cenário e artefactos, qualidade da malha/texturas e ficheiro final adequado à Web (6 pontos por modelo). |
| **GitHub Pages e Model Viewer** | **10** | Publicação funcional, correta integração dos três GLB, visualização 3D e acesso a AR quando suportado. |
| **Conceito e proposta ao cliente** | **10** | Coerência com o briefing escolhido, clareza das interações, diferenciação entre Lenses e qualidade da comunicação. |
| **Organização e documentação da entrega** | **5** | Estrutura de pastas, ZIPs completos, fotografias de validação e evidências de teste, créditos e `PROPOSTA.md`. |
| **TOTAL** | **100** | |

**Condições de validação:**

- Cada modelo de fotogrametria deve incluir **uma fotografia de validação** com o objeto real e um papel manuscrito contendo **os nomes, números de aluno e data**. Não existe número mínimo de fotografias de captura e essas fotografias não têm de ser entregues. A ausência da fotografia de validação compromete a validação do modelo.
- Um modelo criado por uma técnica **diferente da fotogrametria** não será aceite como um dos três modelos obrigatórios e não receberá pontuação nos critérios de fotogrametria correspondentes.
- Uma Lens que apenas funciona no simulador, mas não no telemóvel, **não cumpre integralmente** o requisito de funcionalidade; será pontuada apenas pelos aspetos que for possível demonstrar.
- A página Web deve ser pública e operacional no momento da avaliação. Um ficheiro HTML que só abre localmente não substitui a publicação no GitHub Pages.
- Cada elemento do grupo deve conseguir explicar os seus contributos. A avaliação pode considerar evidências de participação individual.

## 8. Submissão no Moodle

A entrega é feita **exclusivamente através do Moodle**, submetendo **um link para o repositório GitHub do grupo**. O repositório deve ser um **fork** de:

**https://github.com/livedtrid/mdm_project**

**Não entregar apenas um ZIP no Moodle.** Os ZIPs dos projetos Lens Studio devem estar nas pastas correspondentes **dentro do repositório**.

Antes de submeter:

- [ ] O grupo tem **no máximo 3 alunos**.
- [ ] O repositório tem commits de todos os integrantes do grupo. O integrante que não tiver registado no repositório será desconsiderado.
- [ ] Foi escolhido **um único cliente**.
- [ ] O repositório é um **fork** do template e está acessível ao docente.
- [ ] O ficheiro `PROPOSTA.md` está completo.
- [ ] Existem **3 ZIPs de projetos Lens Studio** nas respetivas pastas.
- [ ] As **3 Lenses** foram testadas no simulador e no telemóvel; existem demonstrações de teste.
- [ ] Existem **3 modelos originais por fotogrametria**; as aproximadamente 250 fotografias de captura por objeto são apenas uma sugestão e não fazem parte da entrega.
- [ ] Cada modelo inclui **uma única fotografia** do objeto com papel manuscrito contendo **nomes, números de aluno e data**.
- [ ] Cada modelo inclui **apenas a versão final limpa e otimizada** e os recursos necessários (sem ficheiros *raw*).
- [ ] A página GitHub Pages, publicada a partir de **`/docs`**, abre corretamente.
- [ ] Os **3 modelos** são visualizáveis no `<model-viewer>` e a funcionalidade AR foi testada num dispositivo compatível.
- [ ] Cada modelo Web tem **um poster PNG** criado no Model Viewer Editor (`Height: 512`), com o mesmo nome de base do GLB, em minúsculas e sem acentos.
- [ ] Os **seis caminhos** (`glb` e `png` dos três modelos) estão corretamente configurados no array `MODELS`.
- [ ] Foram indicadas as fontes e licenças dos recursos de terceiros.
- [ ] O link submetido no Moodle corresponde ao **fork final do grupo**.

## 9. Recursos de apoio

- [Template obrigatório do projeto](https://github.com/livedtrid/mdm_project)
- [Documentação do Lens Studio](https://docs.lensstudio.com/)
- [Google `<model-viewer>`](https://modelviewer.dev/)
- [GitHub Docs — publicação com GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

---

**Nota:** Os nomes LUMI Cosmetics e PULSE Sports e os respetivos briefings são fictícios e destinam-se apenas a fins académicos. A data-limite e outras indicações administrativas serão comunicadas pelo docente através do Moodle.
