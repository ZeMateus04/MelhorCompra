# ETAPA 2: BACKLOG DO PRODUTO REFINADO - FUNCIONALIDADES

**Projeto:** MelhorCompra

> As personas citadas nas histórias estão descritas em [`01_personas.md`](./01_personas.md).

---

## 1. Artefatos da Etapa 1

Consulte os seguintes artefatos da etapa anterior para alinhar o contexto e as decisões que fundamentarão esta etapa.

| Artefato | Localização | Propósito |
| :---- | :---- | :---- |
| **Visão do Produto** | [`../01_descoberta/01_visao_do_produto.md`](../01_descoberta/01_visao_do_produto.md) | Estabelece a proposta de valor e diferencial competitivo |
| **Personas (Etapa 1)** | [`../01_descoberta/02_personas.md`](../01_descoberta/02_personas.md) | Define os públicos-alvo, dores e expectativas |
| **Personas (detalhadas)** | [`01_personas.md`](./01_personas.md) | Descreve as personas usadas nas histórias de usuário desta etapa |
| **Product Backlog (v1)** | [`../01_descoberta/03_product_backlog.md`](../01_descoberta/03_product_backlog.md) | Lista as funcionalidades preliminares e sua priorização |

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

> **Personas utilizadas:** consumidor de baixa renda (Maria) e comprador institucional (Carlos). Veja [`01_personas.md`](./01_personas.md).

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
    Então o sistema