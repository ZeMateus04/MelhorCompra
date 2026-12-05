# ETAPA 2: BACKLOG DO PRODUTO REFINADO - FUNCIONALIDADES

**Projeto:** MelhorCompra

> As personas citadas nas histórias estão descritas em [`PERSONAS.md`](../01_refinamento/PERSONAS.md).

---

## 1. Artefatos da Etapa 1

Consulte os seguintes artefatos da etapa anterior para alinhar o contexto e as decisões que fundamentarão esta etapa.

| Artefato | Localização | Propósito |
| :---- | :---- | :---- |
| **Visão do Produto** | [`README.md`](../README.md) | Descreve o projeto, a proposta de valor, o público-alvo e os objetivos |
| **Personas** | [`PERSONAS.md`](../01_refinamento/PERSONAS.md) | Descreve as personas usadas nas histórias de usuário desta etapa |

---

## 2. BACKLOG DO PRODUTO REFINADO

> Esta tabela consolida todas as histórias de usuário do MVP, priorizada por funcionalidades e sequência de desenvolvimento.

### 2.1 Legenda de prioridade da tabela

- 🔴 **CRÍTICA**: Essencial para MVP; sem ela o produto não funciona
- 🟠 **ALTA**: Muito importante; afeta experiência do usuário ou negócio significativamente
- 🟡 **MÉDIA**: Importante; agrega valor complementar
- 🟢 **BAIXA**: Implementar se houver tempo no sprint

### 2.2. Tabela Consolidada

| ID | Funcionalidade | História de Usuário (Connextra) | Prioridade | Estimativa | Status |
| :---- | :---- | :---- | :---- | :---- | :---- |
| **HU-001** | FN-01 | Como um consumidor de baixa renda, eu quero criar uma conta com e-mail e senha, para que eu possa acessar as ofertas dos supermercados. | 🔴 CRÍTICA | 5 | ⬜ Não iniciado |
| **HU-002** | FN-01 | Como um usuário cadastrado, eu quero entrar no aplicativo com meu e-mail e senha, para que eu acesse minhas informações e as ofertas. | 🔴 CRÍTICA | 3 | ⬜ Não iniciado |
| **HU-003** | FN-01 | Como um usuário cadastrado, eu quero recuperar minha senha por e-mail, para que eu volte a acessar minha conta caso a esqueça. | 🟡 MÉDIA | 3 | ⬜ Não iniciado |
| **HU-004** | FN-02 | Como um consumidor de baixa renda, eu quero ver a lista de ofertas vigentes dos supermercados, para que eu saiba o que está em promoção sem precisar visitar cada mercado. | 🔴 CRÍTICA | 5 | ⬜ Não iniciado |
| **HU-005** | FN-02 | Como um consumidor de baixa renda, eu quero buscar um produto pelo nome, para que eu encontre rapidamente o item que preciso comprar. | 🔴 CRÍTICA | 3 | ⬜ Não iniciado |
| **HU-006** | FN-02 | Como um consumidor de baixa renda, eu quero ver os detalhes de uma oferta e o panfleto de origem, para que eu confirme o preço e a validade da promoção. | 🟠 ALTA | 3 | ⬜ Não iniciado |
| **HU-007** | FN-03 | Como um consumidor de baixa renda, eu quero comparar o preço de um produto entre os supermercados, para que eu descubra onde comprar mais barato. | 🔴 CRÍTICA | 5 | ⬜ Não iniciado |
| **HU-008** | FN-03 | Como um consumidor de baixa renda, eu quero que o menor preço apareça em destaque, para que eu identifique a melhor oferta de forma imediata. | 🟠 ALTA | 2 | ⬜ Não iniciado |
| **HU-009** | FN-03 | Como um comprador institucional, eu quero ver separadamente o preço de varejo e o de atacado, para que eu escolha a melhor condição para compras em grande quantidade. | 🟠 ALTA | 3 | ⬜ Não iniciado |
| **HU-010** | FN-04 | Como um consumidor de baixa renda, eu quero adicionar produtos à minha lista de interesse, para que eu acompanhe os preços dos itens que mais compro. | 🟠 ALTA | 3 | ⬜ Não iniciado |
| **HU-011** | FN-04 | Como um consumidor de baixa renda, eu quero remover produtos da minha lista de interesse, para que a lista mostre apenas o que ainda me interessa. | 🟡 MÉDIA | 1 | ⬜ Não iniciado |
| **HU-012** | FN-04 | Como um consumidor de baixa renda, eu quero ver minha lista de interesse com o melhor preço atual de cada produto, para que eu planeje minhas compras com economia. | 🟠 ALTA | 5 | ⬜ Não iniciado |
| **HU-013** | FN-05 | Como um consumidor de baixa renda, eu quero cadastrar o endereço da minha casa, para que o aplicativo calcule o custo de deslocamento até os mercados. | 🟡 MÉDIA | 3 | ⬜ Não iniciado |
| **HU-014** | FN-05 | Como um consumidor de baixa renda, eu quero ver uma estimativa do gasto com combustível até cada supermercado, para que eu avalie se a economia compensa o deslocamento. | 🟡 MÉDIA | 5 | ⬜ Não iniciado |
| **HU-015** | FN-05 | Como um usuário cadastrado, eu quero definir qual dos meus endereços é o principal, para que as estimativas usem o ponto de partida correto. | 🟢 BAIXA | 2 | ⬜ Não iniciado |

> **Personas utilizadas:** consumidor de baixa renda (Maria) e comprador institucional (Carlos). Veja [`PERSONAS.md`](../01_refinamento/PERSONAS.md).

---

## 2.3. ESPECIFICAÇÃO DETALHADA DAS HISTÓRIAS DE USUÁRIO

### FN-01: Cadastro e Acesso de Usuários

> **Valor de Negócio:** O acesso ao aplicativo exige login. Sem conta, o usuário não consulta as ofertas, não cria lista de interesse e não guarda seu endereço. Esta funcionalidade é a porta de entrada de todas as outras.

#### HU-001: Criar conta de usuário

**Descrição (Padrão Connextra):**

```
Como um consumidor de baixa renda,
eu quero criar uma conta com e-mail e senha,
para que eu possa acessar as ofertas dos supermercados.
```

**Dependências:**

- [x] Nenhuma (história independente)

**Estimativa (Planning Poker):** `5` pontos

**Prioridade:** 🔴 CRÍTICA

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Criar conta de usuário

  Cenário 1: Usuário cria conta com dados válidos
    Dado que o usuário está na tela de cadastro
    E o e-mail "maria@exemplo.com" não está registrado no sistema
    Quando o usuário preenche os campos:
      | Campo                | Valor             |
      | E-mail               | maria@exemplo.com |
      | Senha                | Senha@123         |
      | Confirmação de Senha | Senha@123         |
    E toca no botão "Criar Conta"
    Então o sistema cria a conta
    E exibe a mensagem "Conta criada com sucesso!"
    E redireciona o usuário para a tela de login

  Cenário 2: E-mail já registrado [Exceção]
    Dado que o e-mail "maria@exemplo.com" já está registrado
    Quando o usuário tenta criar uma conta com esse e-mail
    Então o sistema exibe a mensagem "E-mail já registrado"
    E não cria uma nova conta
    E mantém o usuário na tela de cadastro

  Cenário 3: Senha fraca [Validação]
    Dado que o usuário está na tela de cadastro
    Quando o usuário informa a senha "123" e a confirmação "123"
    E toca no botão "Criar Conta"
    Então o sistema exibe a mensagem "A senha deve ter no mínimo 8 caracteres"
    E não cria a conta

  Cenário 4: Senhas não conferem [Validação]
    Dado que o usuário está na tela de cadastro
    Quando o usuário informa a senha "Senha@123" e a confirmação "Senha@124"
    E toca no botão "Criar Conta"
    Então o sistema exibe a mensagem "As senhas não conferem"
    E não cria a conta
```

---

#### HU-002: Entrar no aplicativo

**Descrição (Padrão Connextra):**

```
Como um usuário cadastrado,
eu quero entrar no aplicativo com meu e-mail e senha,
para que eu acesse minhas informações e as ofertas.
```

**Dependências:**

- [x] Depende de: HU-001

**Estimativa (Planning Poker):** `3` pontos

**Prioridade:** 🔴 CRÍTICA

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Entrar no aplicativo

  Cenário 1: Login com credenciais corretas
    Dado que o usuário possui uma conta com o e-mail "maria@exemplo.com"
    E está na tela de login
    Quando informa o e-mail "maria@exemplo.com" e a senha correta
    E toca no botão "Entrar"
    Então o sistema autentica o usuário
    E exibe a tela inicial com a lista de ofertas

  Cenário 2: Credenciais incorretas [Exceção]
    Dado que o usuário está na tela de login
    Quando informa um e-mail válido e uma senha incorreta
    E toca no botão "Entrar"
    Então o sistema exibe a mensagem "E-mail ou senha incorretos"
    E mantém o usuário na tela de login

  Cenário 3: Campos vazios [Validação]
    Dado que o usuário está na tela de login
    Quando toca no botão "Entrar" sem preencher os campos
    Então o sistema exibe a mensagem "Preencha e-mail e senha"
    E não tenta autenticar

  Cenário 4: Acesso sem login [Exceção]
    Dado que o usuário não está autenticado
    Quando tenta abrir a tela de ofertas
    Então o sistema redireciona para a tela de login
```

---

#### HU-003: Recuperar senha

**Descrição (Padrão Connextra):**

```
Como um usuário cadastrado,
eu quero recuperar minha senha por e-mail,
para que eu volte a acessar minha conta caso a esqueça.
```

**Dependências:**

- [x] Depende de: HU-001

**Estimativa (Planning Poker):** `3` pontos

**Prioridade:** 🟡 MÉDIA

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Recuperar senha

  Cenário 1: Solicitação com e-mail cadastrado
    Dado que o usuário está na tela "Esqueci minha senha"
    E o e-mail "maria@exemplo.com" está cadastrado
    Quando informa esse e-mail e toca em "Enviar link"
    Então o sistema envia um link de redefinição para o e-mail
    E exibe a mensagem "Enviamos um link para o seu e-mail"

  Cenário 2: E-mail não cadastrado [Exceção]
    Dado que o usuário está na tela "Esqueci minha senha"
    Quando informa um e-mail que não está cadastrado
    Então o sistema exibe a mensagem "Se o e-mail estiver cadastrado, você receberá um link"
    E não revela se a conta existe

  Cenário 3: Definição de nova senha
    Dado que o usuário abriu o link de redefinição recebido por e-mail
    Quando informa uma nova senha válida e a confirma
    Então o sistema atualiza a senha
    E exibe a mensagem "Senha alterada com sucesso!"
    E redireciona para a tela de login
```

---

#### **Especificação de Interface para a Funcionalidade (Wireframe):**

> **Localização da imagem:** `02_refinamento/img/wireframe-cadastro-e-acesso.png`

![Wireframe - Cadastro e Acesso](./img/wireframe-cadastro-e-acesso.png)

---

### FN-02: Consulta de Ofertas

> **Valor de Negócio:** É o núcleo do aplicativo. Reúne em um só lugar as ofertas que hoje estão espalhadas em panfletos e publicações de Instagram de cada mercado, poupando tempo de pesquisa do usuário.

#### HU-004: Listar ofertas vigentes

**Descrição (Padrão Connextra):**

```
Como um consumidor de baixa renda,
eu quero ver a lista de ofertas vigentes dos supermercados,
para que eu saiba o que está em promoção sem precisar visitar cada mercado.
```

**Dependências:**

- [x] Depende de: HU-002

**Estimativa (Planning Poker):** `5` pontos

**Prioridade:** 🔴 CRÍTICA

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Listar ofertas vigentes

  Cenário 1: Exibição das ofertas dentro da validade
    Dado que o usuário está autenticado
    E existem ofertas com data de validade igual ou posterior a hoje
    Quando o usuário abre a tela inicial
    Então o sistema exibe a lista de ofertas vigentes
    E cada item mostra o nome do produto, o preço e o supermercado

  Cenário 2: Oferta vencida não aparece [Regra de negócio]
    Dado que existe uma oferta com data de validade anterior a hoje
    Quando o usuário abre a tela inicial
    Então essa oferta não é exibida na lista

  Cenário 3: Nenhuma oferta disponível [Exceção]
    Dado que não há ofertas vigentes cadastradas
    Quando o usuário abre a tela inicial
    Então o sistema exibe a mensagem "Nenhuma oferta disponível no momento"

  Cenário 4: Falha de conexão [Exceção]
    Dado que o dispositivo está sem acesso à internet
    Quando o usuário abre a tela inicial
    Então o sistema exibe a mensagem "Não foi possível carregar as ofertas"
    E oferece o botão "Tentar novamente"
```

---

#### HU-005: Buscar produto por nome

**Descrição (Padrão Connextra):**

```
Como um consumidor de baixa renda,
eu quero buscar um produto pelo nome,
para que eu encontre rapidamente o item que preciso comprar.
```

**Dependências:**

- [x] Depende de: HU-004

**Estimativa (Planning Poker):** `3` pontos

**Prioridade:** 🔴 CRÍTICA

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Buscar produto por nome

  Cenário 1: Busca com resultados
    Dado que o usuário está na tela de ofertas
    E existem ofertas do produto "arroz"
    Quando digita "arroz" no campo de busca
    Então o sistema exibe apenas as ofertas de produtos cujo nome contém "arroz"

  Cenário 2: Busca sem diferenciar maiúsculas e acentos [Regra de negócio]
    Dado que existe a oferta do produto "Feijão Carioca"
    Quando o usuário digita "feijao carioca" no campo de busca
    Então o sistema exibe a oferta de "Feijão Carioca"

  Cenário 3: Busca sem resultados [Exceção]
    Dado que o usuário está na tela de ofertas
    Quando digita um nome que não corresponde a nenhum produto
    Então o sistema exibe a mensagem "Nenhum produto encontrado"

  Cenário 4: Limpar a busca
    Dado que o usuário realizou uma busca
    Quando toca no botão de limpar o campo
    Então o sistema volta a exibir a lista completa de ofertas vigentes
```

---

#### HU-006: Ver detalhes da oferta e panfleto de origem

**Descrição (Padrão Connextra):**

```
Como um consumidor de baixa renda,
eu quero ver os detalhes de uma oferta e o panfleto de origem,
para que eu confirme o preço e a validade da promoção.
```

**Dependências:**

- [x] Depende de: HU-004

**Estimativa (Planning Poker):** `3` pontos

**Prioridade:** 🟠 ALTA

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Ver detalhes da oferta

  Cenário 1: Abrir os detalhes de uma oferta
    Dado que o usuário está na lista de ofertas
    Quando toca em uma oferta
    Então o sistema exibe o nome do produto, o preço, o supermercado e o período de validade

  Cenário 2: Visualizar o panfleto de origem
    Dado que o usuário está na tela de detalhes da oferta
    Quando toca em "Ver panfleto"
    Então o sistema exibe a imagem do panfleto de onde o preço foi extraído
    E mostra a data em que o panfleto foi coletado

  Cenário 3: Panfleto indisponível [Exceção]
    Dado que a imagem do panfleto não pôde ser carregada
    Quando o usuário toca em "Ver panfleto"
    Então o sistema exibe a mensagem "Panfleto indisponível no momento"
```

---

#### **Especificação de Interface para a Funcionalidade (Wireframe):**

> **Localização da imagem:** `02_refinamento/img/wireframe-consulta-de-ofertas.png`

![Wireframe - Consulta de Ofertas](./img/wireframe-consulta-de-ofertas.png)

---

### FN-03: Comparação de Preços

> **Valor de Negócio:** Responde à pergunta central do usuário: "onde esse produto está mais barato?". Gera economia direta para quem tem orçamento apertado e para instituições que precisam comprar em maior volume.

#### HU-007: Comparar preço de um produto entre supermercados

**Descrição (Padrão Connextra):**

```
Como um consumidor de baixa renda,
eu quero comparar o preço de um produto entre os supermercados,
para que eu descubra onde comprar mais barato.
```

**Dependências:**

- [x] Depende de: HU-004

**Estimativa (Planning Poker):** `5` pontos

**Prioridade:** 🔴 CRÍTICA

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Comparar preço entre supermercados

  Cenário 1: Comparação com vários supermercados
    Dado que o produto "Arroz 5kg" possui ofertas vigentes em três supermercados
    Quando o usuário abre a comparação desse produto
    Então o sistema lista os três supermercados com o respectivo preço
    E ordena a lista do menor para o maior preço

  Cenário 2: Produto com oferta em um único supermercado [Exceção]
    Dado que o produto possui oferta vigente em apenas um supermercado
    Quando o usuário abre a comparação desse produto
    Então o sistema exibe a oferta disponível
    E informa "Este produto está em oferta em apenas um supermercado"

  Cenário 3: Apenas ofertas vigentes entram na comparação [Regra de negócio]
    Dado que o produto possui uma oferta vencida em um supermercado
    Quando o usuário abre a comparação desse produto
    Então a oferta vencida não aparece na comparação
```

---

#### HU-008: Destacar o menor preço

**Descrição (Padrão Connextra):**

```
Como um consumidor de baixa renda,
eu quero que o menor preço apareça em destaque,
para que eu identifique a melhor oferta de forma imediata.
```

**Dependências:**

- [x] Depende de: HU-007

**Estimativa (Planning Poker):** `2` pontos

**Prioridade:** 🟠 ALTA

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Destacar o menor preço

  Cenário 1: Marcação da melhor oferta
    Dado que o usuário está na comparação de um produto com vários preços
    Quando a lista é exibida
    Então a oferta de menor preço aparece com o selo "Melhor preço"

  Cenário 2: Empate de preços [Regra de negócio]
    Dado que dois supermercados têm o mesmo menor preço
    Quando a lista é exibida
    Então ambos recebem o selo "Melhor preço"

  Cenário 3: Destaque acessível [Validação]
    Dado que a oferta de menor preço está em destaque
    Quando a lista é exibida
    Então o destaque usa selo com texto, e não apenas cor, para ser compreendido por qualquer usuário
```

---

#### HU-009: Ver preço de varejo e de atacado

**Descrição (Padrão Connextra):**

```
Como um comprador institucional,
eu quero ver separadamente o preço de varejo e o de atacado,
para que eu escolha a melhor condição para compras em grande quantidade.
```

**Dependências:**

- [x] Depende de: HU-007

**Estimativa (Planning Poker):** `3` pontos

**Prioridade:** 🟠 ALTA

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Ver preço de varejo e de atacado

  Cenário 1: Oferta com os dois preços
    Dado que uma oferta possui preço de varejo e preço de atacado
    Quando o usuário abre a comparação do produto
    Então o sistema exibe os dois valores rotulados como "Varejo" e "Atacado"

  Cenário 2: Oferta apenas com preço de varejo [Exceção]
    Dado que uma oferta não possui preço de atacado
    Quando o usuário abre a comparação do produto
    Então o sistema exibe apenas o preço de varejo
    E não exibe o campo de atacado vazio

  Cenário 3: Alternar o tipo de preço usado na comparação
    Dado que o usuário está na comparação de um produto
    Quando seleciona o filtro "Atacado"
    Então o sistema ordena os supermercados pelo preço de atacado
    E exibe apenas os que possuem esse preço
```

---

#### **Especificação de Interface para a Funcionalidade (Wireframe):**

> **Localização da imagem:** `02_refinamento/img/wireframe-comparacao-de-precos.png`

![Wireframe - Comparação de Preços](./img/wireframe-comparacao-de-precos.png)

---

### FN-04: Lista de Interesse

> **Valor de Negócio:** Permite que o usuário acompanhe os produtos que realmente compra. Com isso, ele não precisa pesquisar tudo de novo a cada ida ao mercado e planeja o orçamento com mais previsibilidade.

#### HU-010: Adicionar produto à lista de interesse

**Descrição (Padrão Connextra):**

```
Como um consumidor de baixa renda,
eu quero adicionar produtos à minha lista de interesse,
para que eu acompanhe os preços dos itens que mais compro.
```

**Dependências:**

- [x] Depende de: HU-002

**Estimativa (Planning Poker):** `3` pontos

**Prioridade:** 🟠 ALTA

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Adicionar produto à lista de interesse

  Cenário 1: Adicionar um produto
    Dado que o usuário está autenticado e visualiza o produto "Café 500g"
    E o produto não está na sua lista
    Quando toca no ícone "Adicionar à lista"
    Então o sistema adiciona o produto à lista de interesse do usuário
    E exibe a mensagem "Produto adicionado à sua lista"

  Cenário 2: Produto já está na lista [Exceção]
    Dado que o produto "Café 500g" já está na lista do usuário
    Quando o usuário visualiza esse produto
    Então o ícone aparece como "Na lista"
    E o sistema não permite adicioná-lo novamente

  Cenário 3: Lista individual [Regra de negócio]
    Dado que dois usuários diferentes adicionaram produtos
    Quando cada um abre a sua lista de interesse
    Então cada usuário vê somente os produtos que ele mesmo adicionou
```

---

#### HU-011: Remover produto da lista de interesse

**Descrição (Padrão Connextra):**

```
Como um consumidor de baixa renda,
eu quero remover produtos da minha lista de interesse,
para que a lista mostre apenas o que ainda me interessa.
```

**Dependências:**

- [x] Depende de: HU-010

**Estimativa (Planning Poker):** `1` ponto

**Prioridade:** 🟡 MÉDIA

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Remover produto da lista de interesse

  Cenário 1: Remover um produto
    Dado que o produto "Café 500g" está na lista do usuário
    Quando o usuário toca em "Remover" nesse produto
    Então o sistema remove o produto da lista
    E exibe a mensagem "Produto removido da lista"

  Cenário 2: Confirmação antes de remover [Validação]
    Dado que o usuário tocou em "Remover"
    Quando o sistema pede a confirmação
    E o usuário escolhe "Cancelar"
    Então o produto continua na lista

  Cenário 3: Lista vazia após a remoção
    Dado que a lista possui apenas um produto
    Quando o usuário remove esse produto
    Então o sistema exibe a mensagem "Sua lista está vazia"
```

---

#### HU-012: Ver lista de interesse com o melhor preço atual

**Descrição (Padrão Connextra):**

```
Como um consumidor de baixa renda,
eu quero ver minha lista de interesse com o melhor preço atual de cada produto,
para que eu planeje minhas compras com economia.
```

**Dependências:**

- [x] Depende de: HU-010 e HU-007

**Estimativa (Planning Poker):** `5` pontos

**Prioridade:** 🟠 ALTA

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Ver lista de interesse com o melhor preço

  Cenário 1: Exibição do melhor preço de cada item
    Dado que o usuário possui três produtos na lista de interesse
    E cada um tem ofertas vigentes
    Quando abre a lista de interesse
    Então o sistema exibe cada produto com o menor preço vigente e o nome do supermercado

  Cenário 2: Produto sem oferta vigente [Exceção]
    Dado que um produto da lista não possui oferta vigente
    Quando o usuário abre a lista de interesse
    Então o sistema exibe o produto com a indicação "Sem oferta no momento"

  Cenário 3: Total estimado da lista [Regra de negócio]
    Dado que a lista possui produtos com ofertas vigentes
    Quando o usuário abre a lista de interesse
    Então o sistema exibe o total estimado somando o menor preço de cada produto com oferta
```

---

#### **Especificação de Interface para a Funcionalidade (Wireframe):**

> **Localização da imagem:** `02_refinamento/img/wireframe-lista-de-interesse.png`

![Wireframe - Lista de Interesse](./img/wireframe-lista-de-interesse.png)

---

### FN-05: Endereço e Custo de Deslocamento

> **Valor de Negócio:** A economia de um mercado mais barato pode ser anulada pelo gasto com combustível para chegar até ele. Mostrar essa estimativa ajuda o usuário a decidir com base no custo total, e não só no preço da prateleira.

#### HU-013: Cadastrar endereço de casa

**Descrição (Padrão Connextra):**

```
Como um consumidor de baixa renda,
eu quero cadastrar o endereço da minha casa,
para que o aplicativo calcule o custo de deslocamento até os mercados.
```

**Dependências:**

- [x] Depende de: HU-002

**Estimativa (Planning Poker):** `3` pontos

**Prioridade:** 🟡 MÉDIA

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Cadastrar endereço de casa

  Cenário 1: Cadastro com dados válidos
    Dado que o usuário está na tela "Meu endereço"
    Quando preenche rua, número, bairro e cidade
    E toca em "Salvar"
    Então o sistema salva o endereço no perfil do usuário
    E exibe a mensagem "Endereço salvo com sucesso!"

  Cenário 2: Campos obrigatórios vazios [Validação]
    Dado que o usuário está na tela "Meu endereço"
    Quando deixa a rua ou a cidade em branco
    E toca em "Salvar"
    Então o sistema exibe a mensagem "Preencha os campos obrigatórios"
    E não salva o endereço

  Cenário 3: Endereço salvo como localização fixa [Regra de negócio]
    Dado que o usuário salvou o endereço de casa
    Quando abre o aplicativo em outro local
    Então o sistema continua usando o endereço cadastrado e não a localização atual do dispositivo
```

---

#### HU-014: Ver estimativa de gasto com combustível

**Descrição (Padrão Connextra):**

```
Como um consumidor de baixa renda,
eu quero ver uma estimativa do gasto com combustível até cada supermercado,
para que eu avalie se a economia compensa o deslocamento.
```

**Dependências:**

- [x] Depende de: HU-013 e HU-007

**Estimativa (Planning Poker):** `5` pontos

**Prioridade:** 🟡 MÉDIA

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Ver estimativa de gasto com combustível

  Cenário 1: Estimativa exibida na comparação
    Dado que o usuário possui endereço de casa cadastrado
    E está na comparação de preços de um produto
    Quando a lista de supermercados é exibida
    Então cada supermercado mostra o valor estimado de combustível para ir até ele

  Cenário 2: Usuário sem endereço cadastrado [Exceção]
    Dado que o usuário não cadastrou o endereço de casa
    Quando abre a comparação de preços
    Então o sistema exibe o convite "Cadastre seu endereço para ver o custo de deslocamento"
    E mostra a comparação normalmente, sem a estimativa

  Cenário 3: Estimativa identificada como aproximada [Validação]
    Dado que a estimativa de combustível está sendo exibida
    Quando o usuário visualiza o valor
    Então o sistema o identifica como "valor estimado"
```

---

#### HU-015: Definir endereço principal

**Descrição (Padrão Connextra):**

```
Como um usuário cadastrado,
eu quero definir qual dos meus endereços é o principal,
para que as estimativas usem o ponto de partida correto.
```

**Dependências:**

- [x] Depende de: HU-013

**Estimativa (Planning Poker):** `2` pontos

**Prioridade:** 🟢 BAIXA

**Critérios de Aceitação (Formato BDD - Gherkin):**

```gherkin
História: Definir endereço principal

  Cenário 1: Marcar um endereço como principal
    Dado que o usuário possui dois endereços cadastrados
    Quando marca o segundo como "Principal"
    Então o sistema passa a usar o segundo endereço nas estimativas

  Cenário 2: Apenas um endereço principal [Regra de negócio]
    Dado que o usuário já possui um endereço principal
    Quando marca outro endereço como principal
    Então o endereço anterior deixa de ser o principal

  Cenário 3: Primeiro endereço vira principal [Regra de negócio]
    Dado que o usuário não possui nenhum endereço
    Quando cadastra o primeiro endereço
    Então o sistema o define automaticamente como principal
```

---

#### **Especificação de Interface para a Funcionalidade (Wireframe):**

> **Localização da imagem:** `02_refinamento/img/wireframe-endereco-e-deslocamento.png`

![Wireframe - Endereço e Deslocamento](./img/wireframe-endereco-e-deslocamento.png)

---

## 3. VALIDAÇÃO INVEST

| Critério | Como o backlog atende |
| :---- | :---- |
| **Independente** | As dependências estão declaradas em cada história. A sequência de entrega é FN-01, depois FN-02, depois FN-03 e FN-04, e por último FN-05. |
| **Negociável** | Os critérios descrevem o comportamento esperado sem fixar detalhes de tela, que ficam abertos para discussão com o Product Owner. |
| **Valiosa** | Cada história entrega algo ao usuário: acessar, encontrar, comparar, acompanhar ou decidir com base no custo total. |
| **Estimável** | Todas as histórias têm escopo claro e foram estimadas com a escala de Fibonacci (de 1 a 5 pontos). |
| **Pequena** | Nenhuma história passou de 5 pontos, então todas cabem em um sprint. |
| **Testável** | Cada história tem de 3 a 4 cenários em Gherkin, com caminho principal, exceções e validações observáveis. |