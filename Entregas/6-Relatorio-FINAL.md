# 📚 Relatório Final do Projeto — Zonall

**👩‍🏫 Professora:** Christiane Quaresma  
**👥 Alunos:** Amanda Aziz, Lucas Possídio e Lóren Gabriela  
**🎓 UNICAP 2026.2**  

---

## 🎯 1. Visão Geral e ODS 4 — Educação de Qualidade

O projeto **Zonall** tem como objetivo desenvolver uma solução digital que facilite o acesso a livros e materiais de estudo, incentive a reutilização e circulação de obras, dê visibilidade a sebos, livrarias e iniciativas locais, e centralize informações sobre pontos de troca, compra, venda e doação.

A proposta está alinhada à **ODS 4 — Educação de Qualidade**, especialmente à **Meta 4.5**, que busca eliminar as disparidades na educação e garantir igualdade de acesso aos diferentes níveis de educação e formação profissional para pessoas em situação de vulnerabilidade.

> **Evolução do projeto:** Inicialmente fundamentado na **ODS 11 — Cidades e Comunidades Sustentáveis** (com foco em valorização cultural), o projeto foi reformulado para a **ODS 4 (Meta 4.5)**, direcionando o foco para a redução de barreiras financeiras e de acesso a livros e materiais de apoio aos estudos.

---

## ⚠️ 2. Problemática e Fundamentação em Dados

### 2.1. Problemática
Apesar da existência de sebos, livrarias independentes, bibliotecas, escolas, feiras e pontos de troca ou doação, essas iniciativas nem sempre possuem visibilidade e informações centralizadas. Paralelamente, estudantes e famílias enfrentam dificuldades diante do preço de exemplares novos, enquanto muitos livros em bom estado permanecem parados sem uso. Identifica-se, portanto, uma **desconexão** entre quem possui livros, quem procura por eles e os pontos locais que viabilizam sua circulação.

### 2.2. Dados da Pesquisa *Retratos da Leitura no Brasil* (2024)
Os dados do Instituto Pró-Livro reunidos em `2-Dados/2.1-dados.md` sustentam a proposta:

- **Compra de livros:** 35% declararam nunca ter comprado livros e 22% compraram há mais de dois anos (apenas 22% compraram há menos de três meses). Nos últimos três meses, 91% não compraram livros didáticos indicados, 93% não compraram literatura indicada pela escola e 88% não compraram literatura por vontade própria — reforçando a importância de alternativas como troca, doação e reutilização.
- **Presença de estudantes e escolaridade:** 77% dos leitores estavam estudando, distribuídos entre Ensino Fundamental I (40%), Fundamental II (49%), Ensino Médio (48%) e Ensino Superior (63%).
- **Classe social:** As classes D/E representam 35% dos leitores e a classe C, 46%, evidenciando a necessidade de opções gratuitas ou mais acessíveis.
- **Hábitos de leitura:** Média de 4,36 livros lidos nos últimos três meses (0,91 indicado pela escola e 1,08 de literatura integral). Entre estudantes, 30% leem livros didáticos diariamente ou quase diariamente e 30% ao menos uma vez por semana.

---

## 👤 3. Persona

Para compreender diferentes perspectivas do problema, foram desenvolvidas quatro personas (incluindo perfis como **José**, estudante de vestibular com restrições financeiras), tendo como foco principal **Camila Oliveira**:

![Camila Oliveira](2-Dados/img/persona.png)

- **Perfil:** Camila Oliveira, 37 anos, analista de marketing, moradora de Boa Viagem (Recife) e mãe de dois filhos em idade escolar.
- **Necessidades principais:**
  - 💸 Encontrar livros escolares e paradidáticos por preços mais acessíveis;
  - 🤝 Localizar outras famílias próximas interessadas em comprar, vender, trocar ou receber doações de materiais já utilizados;
  - 🔍 Verificar o estado de conservação dos livros;
  - 📍 Encontrar pontos e opções próximas de sua região.

**Fontes:** NICOLAU, André. *Volta às aulas: 80% dos pais reaproveitam material escolar, revela estudo*. CNN Brasil, 6 jan. 2026.

---

## 🧭 4. Declaração dos Desafios e Ideação

### 4.1. Desafios Levantados e Selecionado
- **Desafio geral:** *"Como podemos facilitar o acesso da comunidade a livros e incentivar a circulação de obras, aproximando estudantes, leitores e iniciativas locais?"*
- **Seis desafios específicos:** (1) Acesso financeiro, (2) Visibilidade dos pontos locais, (3) Circulação de livros parados, (4) Visibilidade de estabelecimentos, (5) Interação entre leitores e (6) Repasse de materiais escolares.
- **Desafio selecionado:** *"Como podemos mapear e dar visibilidade aos pontos locais de doação, feiras e trocas comunitárias de livros, facilitando o acesso físico para leitores do próprio bairro?"*

### 4.2. Geração de Ideias e Matrizes de Lewrick
A equipe gerou **9 ideias iniciais** (3 por integrante):
- **Lóren:** Catálogo de eventos e pontos de circulação; **Gamificação** *(refinada — moedas por trocas/doações para descontos)*; Passaporte Literário (QR Code para rastrear o percurso do livro).
- **Amanda:** Pontos Literários Parceiros; Rota Literária; **Ficha dos Pontos** *(refinada — informações detalhadas de funcionamento, modalidades aceitas, horários e regras)*.
- **Lucas:** Troca Online; **Sugestões de livros/trocas/pontos** *(refinada — recomendações e notificações personalizadas por interesse e localização)*; Eventos literários da comunidade.

As alternativas foram avaliadas nas **4 Matrizes de Lewrick** (*Importância × Urgência*, *Sustentabilidade × Retorno de Investimento*, *Inovação × Conformidade Normativa* e *Impacto no Cliente × Facilidade de Implementação*), destacando **Ficha dos Pontos**, **Pontos Literários Parceiros** e **Troca Online** nos quadrantes mais favoráveis.

---

## 📱 5. Solução Proposta, Funcionalidades e Mapas

A solução consolidada é o aplicativo **Zonall**, que conecta pessoas físicas e organizações (escolas, bibliotecas, sebos, livrarias e acervos) para troca, venda, revenda, doação de livros e divulgação de eventos literários.

### 5.1. Funcionalidades Principais (`3.1-funcionalidades.md`)
- **Cadastro e acesso:** contas para usuário individual e organização via e-mail, login (incluindo provedores sociais no protótipo) e recuperação de senha/usuário.
- **Navegação e Feed:** barra inferior fixa (*Home*, *Caixa de Entrada*, *Mapa*, `+` *Publicar* e *Perfil*), abas de conteúdo (*Página Inicial*, *Eventos*, *Interesses*, *Seguindo*, *Salvos*) e atalhos superiores (*Configurações*, *Pesquisa* e *Suas Mensagens*).
- **Publicações:** criação com texto, imagens, tags e categorias literárias nas 5 modalidades (*Troca*, *Venda*, *Revenda*, *Doação* e *Eventos*), com aviso de confirmação (*"Seu Post foi enviado"*).
- **Mapa:** visualização de pontos literários, organizações cadastradas e eventos próximos com pinos coloridos, cards informativos, filtros e gestão de permissão de localização.
- **Perfil, Caixa de Entrada e Configurações:** estatísticas de interesse e transações no perfil; filtros de notificações e mensagens; configurações divididas em *Conta*, *Privacidade e Segurança*, *Notificações*, *Acessibilidade e Aparência* e *Recursos Adicionais*.

### 5.2. Mapa de Telas e Fluxo de Tarefas (`3.2` e `3.3`)
- **Mapa de Telas (`3.2-mapa-de-telas.md`):** estruturado em fluxogramas Mermaid a partir das telas do protótipo no Figma, cobrindo *Visão Geral*, *Acesso e Onboarding*, *Navegação Principal* e *Configurações*.
- **Mapa de Fluxo de Tarefas (`3.3-mapa-de-fluxo-tarefas.md`):** detalha 8 fluxos sequenciais com decisões e respostas do sistema (Cadastro/Onboarding, Login/Redefinição de senha, Publicação, Exploração do Mapa, Gerenciamento de Localização, Acessibilidade/Aparência, Conta/Privacidade/Notificações e Caixa de Entrada/Mensagens).

---

## 🎨 6. Identidade Visual

Definida na pasta `4-Identidade Visual/`, a identidade do **Zonall** busca fugir da estética rígida de plataformas educacionais tradicionais, adotando uma linguagem jovem, acessível e comunitária:

- **Conceito e Nome (`4.1`):** junção de **"Zona"** (proximidade, bairro, pontos locais) e **"All"** (*todos*, inclusão e acesso democrático). Tom de voz direto, acolhedor e incentivador.
- **Paleta de Cores (`4.2`):** baseada em **modo escuro (`#201F1F`)** e **off-white (`#F7F7F6`)** para leitura confortável, tendo o **Rosa Principal (`#FF65C4`)** como cor de destaque nas ações primárias, além de cores secundárias funcionais e personalizáveis: **Azul Pervinca (`#7F94FD`)**, **Verde Menta (`#87E493`)**, **Amarelo Âmbar (`#FEBD59`)** e **Roxo Lavanda (`#B894FF`)**.
- **Tipografia (`4.3`):** família **Be Vietnam** (Google Fonts), escolhida pela alta leiturabilidade em telas mobile, estética amigável, variedade de pesos e suporte completo ao português.
- **Iconografia (`4.4`):** biblioteca **Stratis UI Icons** (estilo linear/`24 × 24 px`), compatível com *color overrides* no Figma para suportar a personalização da cor principal do aplicativo.

---

## 🧪 7. Testes de Usabilidade

Conforme documentado em `5-Testes de Usabilidade/5.1-testes-usabilidade.md`, foram realizados testes exploratórios com **2 participantes** no protótipo do Figma, com tempo pretendido de **20 segundos** por tarefa:

| Usuário | Tarefa | Objetivo atingido? | Percurso previsto? | Compreensão | Dificuldade | Tempo real |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: |
| **1** | 1 — Trocar o idioma | Sim | Não | Sim | Pouca | `31.52s` |
| **1** | 2 — Fazer uma publicação | Sim | Sim | Sim | Não | `10.85s` |
| **1** | 3 — Modificar a aparência (cor azul) | Sim | Não | Sim | Pouca | `21.18s` |
| **2** | 1 — Trocar o idioma | Sim | Não | Média | Média | `1 min 32s` |
| **2** | 2 — Fazer uma publicação | Sim | Não | Sim | Média | `38.91s` |
| **2** | 3 — Modificar a aparência (cor azul) | Sim | Não | Sim | Pouca | `19.88s` |

### Principais Achados e Oportunidades de Melhoria
- **Ambiguidade nas configurações:** ambos os usuários confundiram as seções *"Acessibilidade e Aparência"* e *"Recursos Adicionais"* ao buscar a troca de idioma e a alteração de cor, indicando necessidade de rótulos e ícones mais distintos.
- **Reconhecimento inicial de ícones:** embora o fluxo tenha se tornado fluido após o aprendizado inicial, o Usuário 2 teve dispersão antes de localizar o ícone de configurações e o botão `+` de publicação — reforçando a recomendação de usar rótulos de texto curtos na barra inferior e maior destaque hierárquico no botão `+`.

---

## 📌 8. Considerações Finais

Ao longo do projeto, o **Zonall** evoluiu da investigação do problema e alinhamento à **ODS 4 (Meta 4.5)**, passando pela fundamentação quantitativa (*Retratos da Leitura no Brasil*), construção de personas, definição de desafios, ideação e priorização com as **Matrizes de Lewrick**, até a especificação funcional, mapeamento de telas e fluxos de tarefas, definição da identidade visual, prototipação no Figma e validação inicial por meio de testes de usabilidade.

Os resultados dos testes exploratórios confirmam a viabilidade da proposta e fornecem insumos diretos para refinamentos de navegação e clareza visual nas próximas iterações do protótipo.
