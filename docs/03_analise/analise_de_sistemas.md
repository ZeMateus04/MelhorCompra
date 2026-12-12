# ETAPA 3: ANÁLISE DE SISTEMAS

**Projeto:** MelhorCompra

> Esta etapa traduz o [Backlog Refinado (Etapa 2)](../02_refinamento/PRODUCT_BACKLOG.md) em uma modelagem orientada a objetos. As personas estão em [`PERSONAS.md`](../01_refinamento/PERSONAS.md).

---

## 1. CARTÕES CRC (ANÁLISE DE RESPONSABILIDADES)

> **Foco:** Descobrir e validar as classes do domínio antes de desenhar a UML. As classes saíram dos substantivos das histórias de usuário (`HU-001` a `HU-015`): usuário, endereço, supermercado, panfleto, produto, oferta, lista de interesse, preço de varejo e atacado, e combustível.

#### Cartão CRC: `Usuario`

| Responsabilidades (O que sabe / O que faz) | Colaboradores |
| :---- | :---- |
| Conhece seu e-mail, senha (hash) e data de cadastro | `EnderecoUsuario` |
| Valida o formato do e-mail e a força da senha (mínimo de 8 caracteres) | `ListaInteresse` |
| Cria a conta e autentica as credenciais de acesso | `ServicoEmail` |
| Solicita a recuperação de senha e define a nova senha | |

#### Cartão CRC: `EnderecoUsuario`

| Responsabilidades (O que sabe / O que faz) | Colaboradores |
| :---- | :---- |
| Conhece rua, número, bairro, cidade e se é o endereço principal | `Usuario` |
| Valida os campos obrigatórios (rua e cidade) | `CalculadoraDeslocamento` |
| Marca-se como endereço principal, desmarcando o anterior | |

#### Cartão CRC: `Supermercado`

| Responsabilidades (O que sabe / O que faz) | Colaboradores |
| :---- | :---- |
| Conhece seu nome, CNPJ, perfil no Instagram e se está ativo | `EnderecoSupermercado` |
| Informa seus endereços, seus panfletos e suas ofertas | `Panfleto` |
| | `Oferta` |

#### Cartão CRC: `EnderecoSupermercado`

| Responsabilidades (O que sabe / O que faz) | Colaboradores |
| :---- | :---- |
| Conhece rua, número, bairro e cidade do supermercado | `Supermercado` |
| Informa o local para o cálculo do deslocamento | `CalculadoraDeslocamento` |

#### Cartão CRC: `Panfleto`

| Responsabilidades (O que sabe / O que faz) | Colaboradores |
| :---- | :---- |
| Conhece a imagem do panfleto e a data em que foi coletado | `Supermercado` |
| Informa as ofertas extraídas dele | `Oferta` |
| Disponibiliza a imagem para o usuário conferir o preço | |

#### Cartão CRC: `Produto`

| Responsabilidades (O que sabe / O que faz) | Colaboradores |
| :---- | :---- |
| Conhece seu nome, categoria e imagem | `Oferta` |
| Informa todas as ofertas em que aparece | `ListaInteresse` |
| Responde se corresponde ao texto de uma busca (sem diferenciar maiúsculas e acentos) | |

#### Cartão CRC: `Oferta`

| Responsabilidades (O que sabe / O que faz) | Colaboradores |
| :---- | :---- |
| Conhece o preço de varejo, o preço de atacado (opcional) e o período de validade | `Produto` |
| Informa se está vigente (validade igual ou posterior a hoje) | `Supermercado` |
| Informa o preço pedido (varejo ou atacado) e se possui preço de atacado | `Panfleto` |
| Informa o supermercado e o panfleto de origem | `ComparadorPrecos` |

#### Cartão CRC: `ListaInteresse`

| Responsabilidades (O que sabe / O que faz) | Colaboradores |
| :---- | :---- |
| Conhece os produtos que o usuário quer acompanhar | `Usuario` |
| Adiciona produtos, sem repetir, e remove produtos | `Produto` |
| Obtém o menor preço vigente de cada produto e calcula o total estimado | `ComparadorPrecos` |

#### Cartão CRC: `ComparadorPrecos`

| Responsabilidades (O que sabe / O que faz) | Colaboradores |
| :---- | :---- |
| Reúne as ofertas vigentes de um produto, ignorando as vencidas | `Produto` |
| Ordena as ofertas do menor para o maior preço (varejo ou atacado) | `Oferta` |
| Identifica a(s) oferta(s) de menor preço, inclusive em caso de empate | |
| Avisa quando o produto está em oferta em apenas um supermercado | |

#### Cartão CRC: `CalculadoraDeslocamento`

| Responsabilidades (O que sabe / O que faz) | Colaboradores |
| :---- | :---- |
| Conhece os parâmetros do cálculo (preço do combustível e consumo médio) | `EnderecoUsuario` |
| Estima o gasto com combustível entre o endereço principal do usuário e o supermercado | `EnderecoSupermercado` |
| Identifica o valor como estimado | |

#### Cartão CRC: `ServicoEmail` (sistema externo)

| Responsabilidades (O que sabe / O que faz) | Colaboradores |
| :---- | :---- |
| Envia o link de redefinição de senha ao e-mail do usuário | `Usuario` |

> **Validação rápida do CRC:**
>
> - [x] Cada classe possui um papel único e bem definido (não está sobrecarregada)?
> - [x] Todo colaborador listado realmente existe como um Cartão CRC (ou é um sistema externo)?
> - [x] Todas as entidades citadas nas `HU` do MVP foram contempladas?

**Rastreabilidade entre histórias e classes:**

| Funcionalidade | Histórias | Classes envolvidas |
| :---- | :---- | :---- |
| FN-01: Cadastro e Acesso | HU-001, HU-002, HU-003 | `Usuario`, `ServicoEmail` |
| FN-02: Consulta de Ofertas | HU-004, HU-005, HU-006 | `Oferta`, `Produto`, `Supermercado`, `Panfleto` |
| FN-03: Comparação de Preços | HU-007, HU-008, HU-009 | `ComparadorPrecos`, `Oferta`, `Produto` |
| FN-04: Lista de Interesse | HU-010, HU-011, HU-012 | `ListaInteresse`, `Produto`, `ComparadorPrecos` |
| FN-05: Endereço e Deslocamento | HU-013, HU-014, HU-015 | `EnderecoUsuario`, `EnderecoSupermercado`, `CalculadoraDeslocamento` |

---

## 2. MODELO DE DOMÍNIO (DIAGRAMA DE CLASSES DE ANÁLISE)

> **Foco:** Consolidar visualmente os Cartões CRC em um diagrama UML do problema de negócio, sem detalhes de framework ou banco de dados.
> O diagrama abaixo é escrito em Mermaid e o GitHub o desenha automaticamente.

```mermaid
classDiagram
    class Usuario {
        -String email
        -String senhaHash
        -Date dataCadastro
        +validarEmail(email) boolean
        +validarSenha(senha, confirmacao) boolean
        +criarConta(email, senha, confirmacao) Usuario
        +autenticar(email, senha) boolean
        +recuperarSenha(email) void
        +definirNovaSenha(novaSenha) void
    }

    class EnderecoUsuario {
        -String rua
        -String numero
        -String bairro
        -String cidade
        -boolean principal
        +validarCamposObrigatorios() boolean
        +definirComoPrincipal() void
    }

    class Supermercado {
        -String nome
        -String cnpj
        -String instagram
        -boolean ativo
        +obterOfertas() Oferta[]
        +obterPanfletos() Panfleto[]
    }

    class EnderecoSupermercado {
        -String rua
        -String numero
        -String bairro
        -String cidade
    }

    class Panfleto {
        -String imagem
        -Date dataColeta
        +obterOfertas() Oferta[]
        +exibirImagem() String
    }

    class Produto {
        -String nome
        -String categoria
        -String imagem
        +obterOfertas() Oferta[]
        +corresponde(texto) boolean
    }

    class Oferta {
        -Decimal precoVarejo
        -Decimal precoAtacado
        -Date dataInicio
        -Date dataFim
        +estaVigente() boolean
        +obterPreco(tipo) Decimal
        +possuiAtacado() boolean
    }

    class ListaInteresse {
        +adicionarProduto(produto) void
        +removerProduto(produto) void
        +listarComMelhorPreco() Oferta[]
        +calcularTotalEstimado() Decimal
    }

    class ComparadorPrecos {
        +compararPrecos(produto, tipo) Oferta[]
        +ordenarPorPreco(ofertas) Oferta[]
        +destacarMenorPreco(ofertas) Oferta[]
        +ofertaUnica(ofertas) boolean
    }

    class CalculadoraDeslocamento {
        -Decimal precoCombustivel
        -Decimal consumoMedio
        +estimarGasto(origem, destino) Decimal
    }

    class ServicoEmail {
        +enviarLinkRedefinicao(email) void
    }

    Usuario "1" --> "0..*" EnderecoUsuario : possui
    Usuario "1" --> "1" ListaInteresse : tem
    ListaInteresse "0..*" --> "0..*" Produto : acompanha
    ListaInteresse "1" --> "1" ComparadorPrecos : consulta menor preço
    Supermercado "1" --> "1..*" EnderecoSupermercado : localizado em
    Supermercado "1" --> "0..*" Panfleto : publica
    Supermercado "1" --> "0..*" Oferta : oferece
    Panfleto "1" --> "0..*" Oferta : origina
    Produto "1" --> "0..*" Oferta : aparece em
    ComparadorPrecos "1" --> "1" Produto : compara ofertas de
    ComparadorPrecos "1" --> "0..*" Oferta : ordena
    CalculadoraDeslocamento "0..*" --> "1" EnderecoUsuario : parte de
    CalculadoraDeslocamento "0..*" --> "1" EnderecoSupermercado : vai até
    ServicoEmail "1" --> "0..*" Usuario : envia link para
```

> **Validação rápida:**
>
> - [x] Todas as classes e colaborações dos Cartões CRC aparecem no diagrama com os mesmos nomes?
> - [x] Não há classes desconectadas (órfãs)?
> - [x] Todas as associações possuem multiplicidade definida nas duas pontas?

---

## 3. DIAGRAMAS DE SEQUÊNCIA (FLUXOS CRÍTICOS DO MVP)

> **Foco:** Demonstrar a troca de mensagens entre o ator, a interface e as classes do domínio nos fluxos principais do sistema, testando na prática as colaborações do CRC.
> Foram escolhidas duas histórias de prioridade 🔴 CRÍTICA: **HU-001**, porta de entrada do aplicativo, e **HU-007**, que entrega a principal proposta de valor do produto.

### 3.1 HU-001: Criar conta de usuário

> Os blocos `alt` representam os cenários 2, 3 e 4 do Gherkin da Etapa 2 (e-mail já registrado, senha fraca e senhas que não conferem). O cenário 1 é o caminho feliz.

```mermaid
sequenceDiagram
    actor V as Visitante
    participant T as TelaCadastro
    participant U as Usuario
    participant A as Supabase Auth - sistema externo

    V->>T: informa e-mail, senha e confirmação
    V->>T: toca em "Criar Conta"
    T->>U: criarConta(email, senha, confirmacao)
    U->>U: validarEmail(email)
    U->>U: validarSenha(senha, confirmacao)

    alt Senha fraca ou senhas diferentes [Cenários 3 e 4 - Validação]
        U-->>T: erro de validação
        T-->>V: exibe "A senha deve ter no mínimo 8 caracteres" ou "As senhas não conferem"
    else Dados válidos
        U->>A: registrar(email, senha)
        alt E-mail já registrado [Cenário 2 - Exceção]
            A-->>U: erro de e-mail duplicado
            U-->>T: erro
            T-->>V: exibe "E-mail já registrado" e mantém na tela de cadastro
        else Cadastro realizado [Cenário 1 - Caminho feliz]
            A-->>U: conta criada
            U-->>T: sucesso
            T-->>V: exibe "Conta criada com sucesso!" e redireciona para o login
        end
    end
```

> **Validação rápida:**
>
> - [x] Os nomes das classes e mensagens batem com os Cartões CRC e o Modelo de Domínio?
> - [x] O bloco `alt` (alternativo) reflete um cenário de exceção documentado no Gherkin da Etapa 2?

### 3.2 HU-007: Comparar preço de um produto entre supermercados

> O bloco `alt` representa o cenário 2 do Gherkin da Etapa 2 (produto com oferta em um único supermercado). O cenário 3 (oferta vencida não aparece) é tratado no `loop`, que descarta as ofertas não vigentes. O cenário 1 é o caminho feliz.

```mermaid
sequenceDiagram
    actor C as Consumidor
    participant T as TelaComparacao
    participant CP as ComparadorPrecos
    participant P as Produto
    participant O as Oferta

    C->>T: abre a comparação de um produto
    T->>CP: compararPrecos(produto, tipo)
    CP->>P: obterOfertas()
    P-->>CP: lista de ofertas do produto

    loop Para cada oferta
        CP->>O: estaVigente()
        O-->>CP: verdadeiro ou falso
    end

    CP->>CP: ordenarPorPreco(ofertasVigentes)
    CP->>CP: destacarMenorPreco(ofertasVigentes)

    alt Oferta vigente em apenas um supermercado [Cenário 2 - Exceção]
        CP-->>T: uma oferta e indicação de oferta única
        T-->>C: exibe a oferta e "Este produto está em oferta em apenas um supermercado"
    else Ofertas em vários supermercados [Cenário 1 - Caminho feliz]
        CP-->>T: lista ordenada do menor para o maior preço, com o menor em destaque
        T-->>C: exibe os supermercados com o preço e o selo "Melhor preço"
    end
```

> **Validação rápida:**
>
> - [x] Os nomes das classes e mensagens batem com os Cartões CRC e o Modelo de Domínio?
> - [x] O bloco `alt` (alternativo) reflete um cenário de exceção documentado no Gherkin da Etapa 2?