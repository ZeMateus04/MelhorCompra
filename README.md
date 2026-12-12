# 🛒 MelhorCompra

> Compare os preços dos supermercados de Poços de Caldas e encontre as melhores ofertas, com uma interface moderna e acessível.

![Status](https://img.shields.io/badge/status-em%20desenvolvimento-yellow)
![Plataforma](https://img.shields.io/badge/plataforma-mobile-blue)
![Banco de dados](https://img.shields.io/badge/banco-Supabase-3ECF8E)
![Python](https://img.shields.io/badge/coletor-Python-3776AB)

## 📖 Sobre o projeto

O **MelhorCompra** é um aplicativo mobile desenvolvido para otimizar as compras do dia a dia. Ele permite que os usuários consultem e comparem preços e encontrem as melhores ofertas em supermercados locais.

Muita gente gasta mais do que precisa nas compras do mês por não ter tempo ou facilidade para pesquisar preços em vários mercados. O MelhorCompra resolve esse problema reunindo as informações em um só lugar, de forma organizada, para que o usuário decida onde comprar cada produto com base em dados reais.

A proposta do projeto é gerar **economia financeira** para o consumidor, unindo **transparência de preços** a uma interface moderna, intuitiva e acessível, pensada para ser fácil de usar por qualquer pessoa, independentemente do nível de familiaridade com tecnologia.

O projeto nasceu como trabalho do **Trabalho Acadêmico Integrado II (TAI II)** do curso de Ciência da Computação da PUC Minas.

## 👥 Público-alvo

- Pessoas de baixa renda que precisam fazer o dinheiro render nas compras
- Instituições que compram para doação e precisam encontrar os melhores preços

## 🎯 Objetivos

- Facilitar a comparação de preços entre diferentes supermercados locais
- Ajudar o usuário a identificar as melhores ofertas de forma rápida
- Promover transparência e acesso à informação sobre preços
- Oferecer uma experiência simples, moderna e acessível

## ✨ Funcionalidades

- [x] Coleta automática de panfletos e promoções publicados no Instagram dos mercados
- [x] Leitura dos panfletos com inteligência artificial, extraindo produtos e preços
- [x] Armazenamento das ofertas em banco de dados, com histórico de panfletos
- [x] Login e cadastro de usuários
- [ ] Comparação de preços entre supermercados
- [ ] Lista de produtos de interesse
- [ ] Estimativa do gasto com combustível a partir do endereço de casa do usuário

## ⚙️ Como funciona

1. Um script em Python acessa o Instagram de cada supermercado cadastrado e tira prints das publicações mais recentes.
2. As imagens dos panfletos são guardadas no banco de dados.
3. A API do Gemini lê cada panfleto e devolve os produtos e preços em JSON.
4. Os dados extraídos são gravados como ofertas, ligadas ao produto, ao supermercado e ao panfleto de origem.
5. O aplicativo consulta essas ofertas para o usuário comparar preços.

## 🛠️ Tecnologias utilizadas

| Camada | Tecnologia |
| --- | --- |
| Banco de dados | [Supabase](https://supabase.com/dashboard/project/lqmvbsxhnbtpzbqppktf) (PostgreSQL) com RLS ativo |
| Autenticação | Supabase Auth |
| Armazenamento de imagens | Supabase Storage |
| Coleta de panfletos | Python + Selenium |
| Leitura dos panfletos | API do Google Gemini (modelo Flash) |
| Modelagem do banco | drawDB |
| Aplicativo mobile | EXPO SNACK |

## 🗄️ Banco de dados

O banco possui 8 tabelas no schema `public`:

| Tabela | Descrição |
| --- | --- |
| `usuario` | Dados do usuário, ligado ao login do Supabase Auth |
| `endereco_usuario` | Endereços cadastrados pelo usuário |
| `supermercado` | Mercados monitorados (nome, CNPJ, Instagram, ativo) |
| `endereco_supermercado` | Endereços dos supermercados |
| `panfleto` | Imagem do panfleto e data da coleta |
| `produto` | Produtos encontrados nos panfletos |
| `oferta` | Preço de varejo/atacado, período de validade e vínculos com produto, supermercado e panfleto |
| `lista_interesse` | Produtos que cada usuário quer acompanhar |

A leitura das tabelas de ofertas é liberada apenas para usuários autenticados. A escrita nessas tabelas é feita somente pelo script de coleta, usando a chave de serviço (`service_role`).

## 📚 Documentação

- [Personas (Etapa 1)](docs/01_refinamento/PERSONAS.md)
- [Backlog do produto refinado (Etapa 2)](docs/02_refinamento/PRODUCT_BACKLOG.md)
- [Analise de sistemas (Etapa 3)](docs/03_analise/analise_de_sistemas.md)

## 🚀 Como executar o projeto

### Pré-requisitos

- Python 3.10 ou superior
- Google Chrome instalado (usado pelo Selenium)
- Projeto criado no Supabase
- Chave de API do Gemini

### Coletor de panfletos

```bash
# Clone o repositório
git clone https://github.com/ICEI-PUC-Minas-PPC-CC/icei-puc-minas-ppc-cc-tai-ii-202602-app-mobile-supermercado.git

# Acesse a pasta do coletor
cd icei-puc-minas-ppc-cc-tai-ii-202602-app-mobile-supermercado/src/coletor

# Instale as dependências
pip install -r requirements.txt
```
Configure as variáveis de ambiente com a URL e a chave de serviço do Supabase e a chave da API do Gemini, e execute o script de coleta.

## 👨‍💻 Colaboradores

| Integrante | Responsabilidades |
| --- | --- |
| Yuta Katagiri | Modelagem do banco de dados e das políticas de acesso, configuração da API para coleta de imagens e inserção dos dados no banco, e criação do script de coleta de informações |
| Jose Mateus Francisco de Oliveira Paula | Front-end e back-end do aplicativo |
| Felipe Teixeira Gonçalves de Oliveira | Documentação |
| Leandro Aparecido de Oliveira | Estudo de caso e personas |