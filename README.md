# 🍪 Brookiê — Projeto Integrador

Plataforma de comércio eletrônico para venda de cookies e brownies, desenvolvida no Curso Técnico em Informática para Internet Integrado ao Ensino Médio do **Instituto Federal Catarinense — Campus Araquari**.

## Acesso para avaliação

**Site:** https://frontend-brookie.vercel.app/

Os professores podem utilizar a seguinte conta para testar o sistema:

- **E-mail:** `professoreslegais@gmail.com`
- **Senha:** `senhadosprofs`

Após entrar, acesse **Painel** para consultar as funcionalidades administrativas e o dashboard financeiro.

> O sistema possui dados fictícios para demonstração acadêmica. Os pagamentos registrados não representam transações financeiras reais.

**Professor:** [Marco André Mendes](https://github.com/marrcandre)

**Equipe:**

- [Clara Tesser Carvalho](https://github.com/claratesser)
- [Maria Heloiza Vitoreti](https://github.com/mariavitoreti2)

**Links do projeto:**

- [Documentação](https://github.com/EquipePI-3info2/DocumentacaoBrookie)
- [Repositório do backend](https://github.com/EquipePI-3info2/backend)
- [Repositório do frontend](https://github.com/EquipePI-3info2/frontend)
- [Backend publicado](https://brookie-backend.vercel.app/)
- [Frontend publicado](https://frontend-brookie.vercel.app/)

## 1. Desenvolvimento

O Brookiê surgiu da proposta de desenvolver um sistema de vendas online para cookies e brownies artesanais, reunindo a experiência de compra do cliente e as ferramentas de gestão da loja.

O projeto aplica os conhecimentos do curso na construção de uma aplicação com interface web, API e banco de dados integrados. Seu desenvolvimento abrange desde os cadastros básicos até o gerenciamento de pedidos, estoque e indicadores financeiros.

| Área | Tecnologias utilizadas |
| --- | --- |
| Frontend | Vue 3, Vite, Vue Router, Pinia e Axios |
| Backend | Python, Django e Django REST Framework |
| Autenticação | JWT com Simple JWT |
| Banco de dados | PostgreSQL no Supabase |
| Imagens | Cloudinary |
| Hospedagem | Vercel |
| Ferramentas | Git, GitHub, PDM e npm |

O frontend consome a API do Django, responsável por validar as operações, aplicar as regras de negócio e acessar o banco de dados.

## 2. Situação-problema

O cenário adotado pelo projeto considera uma pequena loja de doces artesanais que recebe pedidos por redes sociais e aplicativos de mensagens.

Nesse modelo, informações sobre produtos, quantidades, endereços e pagamentos ficam distribuídas em conversas e anotações. Isso dificulta o acompanhamento dos pedidos, aumenta o risco de erros e prejudica o controle do estoque.

A ausência de dados consolidados também torna mais difícil identificar os produtos mais vendidos, acompanhar o faturamento e calcular os resultados do negócio.

Diante dessas dificuldades, o Brookiê propõe centralizar o processo de venda e disponibilizar informações que auxiliem a administração da loja.

## 3. Descrição da proposta

A aplicação possui dois perfis principais: **cliente** e **administrador**.

### 3.1. Área do cliente

O cliente pode criar uma conta, acessar seu perfil, gerenciar endereços, consultar produtos e kits, pesquisar itens e montar seu carrinho. Após registrar uma compra, pode consultar o histórico e os detalhes dos próprios pedidos.

### 3.2. Área administrativa

O administrador pode gerenciar produtos, categorias, sabores e kits, informar preços e custos, acompanhar pedidos, administrar os registros de pagamento e consultar o dashboard financeiro.

A consulta e o gerenciamento de usuários cadastrados também estão disponíveis no **Django Admin**, conforme as permissões da conta.

### 3.3. Dashboard financeiro

O dashboard apresenta filtros **diário, semanal, mensal e anual**. Os cálculos consideram os **pagamentos aprovados**, utilizando a **data do pagamento**.

| Indicador | Descrição |
| --- | --- |
| Faturamento bruto | Valor dos produtos e kits vendidos, antes dos descontos e sem frete. |
| Receita líquida | Faturamento bruto menos os descontos. |
| Total recebido | Soma dos pagamentos aprovados, incluindo frete quando houver. |
| Descontos | Valor e percentual dos descontos concedidos. |
| Lucro bruto | Receita líquida menos os custos registrados nos itens vendidos. |
| Margem bruta | Percentual da receita líquida correspondente ao lucro bruto. |
| Receita de frete | Valores cobrados pelas entregas. |

Também são apresentados gráficos de recebimentos, rankings de produtos e kits e distribuição dos valores por forma de pagamento.

A comparação utiliza o período atual até a data da consulta e o período anterior completo. O lucro bruto não desconta despesas operacionais, impostos ou taxas de pagamento. Vendas antigas sem custos registrados podem impedir o cálculo completo de lucro e margem.

### 3.4. PWA

O Brookiê possui configuração de **Progressive Web App**, com manifesto, service worker e cache de recursos da interface. A instalação está disponível em navegadores compatíveis.

Login, pedidos, consultas atualizadas e dashboard continuam dependendo de conexão com a internet.

## 4. Modelagem de dados

As principais entidades do sistema são:

| Entidade | Responsabilidade |
| --- | --- |
| Usuário | Dados de acesso, perfil e permissões. |
| Endereço | Endereços cadastrados pelo cliente. |
| Categoria e sabor | Organização dos produtos. |
| Produto | Nome, descrição, preço, custo, imagem e estoque. |
| Kit e componentes | Composição e preço promocional de conjuntos de produtos. |
| Pedido | Cliente, valores, forma de recebimento e andamento da compra. |
| Item do pedido | Produto, quantidade, preço e custo registrados na venda. |
| Kit do pedido e componentes | Composição e valores do kit no momento da compra. |
| Pagamento | Método, estado, valor pago e data do pagamento. |
| Movimentação de estoque | Registro das movimentações dos produtos. |

O diagrama abaixo resume os relacionamentos centrais:

```mermaid
erDiagram
    USUARIO ||--o{ ENDERECO : possui
    USUARIO ||--o{ PEDIDO : realiza
    CATEGORIA ||--o{ PRODUTO : organiza
    SABOR o|--o{ PRODUTO : caracteriza
    KIT ||--o{ COMPONENTE_KIT : contem
    PRODUTO ||--o{ COMPONENTE_KIT : integra
    PEDIDO ||--o{ ITEM_PEDIDO : contem
    PRODUTO ||--o{ ITEM_PEDIDO : referencia
    PEDIDO ||--o{ KIT_PEDIDO : contem
    KIT ||--o{ KIT_PEDIDO : referencia
    KIT_PEDIDO ||--o{ COMPONENTE_KIT_PEDIDO : preserva
    PRODUTO ||--o{ COMPONENTE_KIT_PEDIDO : referencia
    PEDIDO o|--o| PAGAMENTO : vincula
    PRODUTO ||--o{ MOVIMENTACAO_ESTOQUE : possui
    PEDIDO o|--o{ MOVIMENTACAO_ESTOQUE : origina
```

Os campos e as restrições completos estão definidos nos modelos e nas migrações do backend.

## 5. Regras de negócio

| Código | Regra |
| --- | --- |
| RN01 | Cada usuário deve possuir um e-mail único. |
| RN02 | Clientes acessam seus próprios pedidos e endereços; operações administrativas exigem permissões específicas. |
| RN03 | O backend valida os preços, as quantidades, a disponibilidade e os totais dos pedidos. |
| RN04 | As quantidades dos itens devem ser positivas e o estoque não pode ficar negativo. |
| RN05 | A disponibilidade de um kit depende do estoque de seus componentes. |
| RN06 | Os itens preservam os preços e os custos registrados na venda, evitando alterações retroativas ao editar o produto. |
| RN07 | O pedido preserva o endereço utilizado na compra, independentemente de alterações posteriores no cadastro. |
| RN08 | O total do pedido corresponde ao subtotal menos o desconto, acrescido do frete. O desconto não pode ultrapassar o subtotal. |
| RN09 | O fluxo de pagamento controla a baixa e a devolução do estoque, evitando movimentações duplicadas. |
| RN10 | Os indicadores financeiros consideram pagamentos aprovados e suas datas de pagamento. |
| RN11 | Na versão acadêmica, os estados dos pagamentos são administrados no sistema, sem cobrança automática por um provedor financeiro. |

## 6. Requisitos funcionais

| Código | Requisito |
| --- | --- |
| RF01 | Permitir cadastro e autenticação por e-mail e senha. |
| RF02 | Permitir consulta e atualização do perfil do cliente. |
| RF03 | Permitir cadastro, consulta, edição e exclusão dos endereços do usuário. |
| RF04 | Exibir o catálogo e permitir a busca de produtos. |
| RF05 | Apresentar detalhes, preços e disponibilidade de produtos e kits. |
| RF06 | Permitir adicionar, alterar e remover itens do carrinho. |
| RF07 | Registrar pedidos com produtos avulsos e kits. |
| RF08 | Exibir o histórico e os detalhes dos pedidos do cliente autenticado. |
| RF09 | Permitir ao administrador gerenciar produtos, categorias, sabores e kits. |
| RF10 | Permitir ao administrador acompanhar pedidos e atualizar seu andamento. |
| RF11 | Registrar e gerenciar os estados dos pagamentos. |
| RF12 | Controlar movimentações de estoque relacionadas aos pedidos. |
| RF13 | Apresentar indicadores financeiros e comparações por período. |
| RF14 | Exibir rankings de produtos e kits e recebimentos por forma de pagamento. |

## 7. Requisitos não funcionais

| Código | Requisito |
| --- | --- |
| RNF01 | Disponibilizar uma interface web responsiva. |
| RNF02 | Possuir configuração de PWA para instalação em navegadores compatíveis. |
| RNF03 | Manter frontend, backend e persistência de dados separados. |
| RNF04 | Utilizar autenticação JWT e verificar permissões no backend. |
| RNF05 | Utilizar o mecanismo do Django para armazenamento protegido de senhas. |
| RNF06 | Manter credenciais de infraestrutura em variáveis de ambiente. |
| RNF07 | Disponibilizar a aplicação publicada por HTTPS. |
| RNF08 | Aplicar validações e transações para preservar a consistência dos pedidos e do estoque. |

## 8. Casos de uso

| Ator | Principais casos de uso |
| --- | --- |
| Visitante | Consultar o catálogo, pesquisar produtos e visualizar detalhes. |
| Cliente autenticado | Gerenciar perfil e endereços, montar o carrinho, registrar pedidos e consultar seu histórico. |
| Administrador | Gerenciar catálogo e kits, acompanhar pedidos, administrar pagamentos e consultar indicadores financeiros. |
| Usuário autorizado no Django Admin | Consultar e administrar usuários e demais registros, conforme suas permissões. |

## 9. Testes e dados de demonstração

Na preparação da versão apresentada, foram aprovados **35 testes automatizados do backend**, as verificações do Django e o build de produção do frontend. Também foram realizados testes manuais no site publicado.

Para demonstrar gráficos e comparativos históricos, foram criados **329 pedidos fictícios**, identificados por códigos iniciados em `DEMO-`.

Esses pedidos não realizaram cobranças nem movimentaram o estoque. Enquanto permanecerem no banco, compõem os indicadores do dashboard e não devem ser usados para testar estornos.

## 10. Limitações e melhorias futuras

### 10.1. Integração com uma API de pagamentos

A principal melhoria proposta pela equipe é integrar o backend à API de um provedor como o **Mercado Pago**, permitindo que o cliente conclua o pagamento durante a compra.

O projeto já possui uma API própria para comunicação entre frontend e backend. A evolução consiste em conectá-la a um serviço financeiro externo para criar cobranças e receber confirmações de pagamento.

Essa integração deverá contemplar notificações do provedor, atualização dos pedidos, tratamento de recusas e estornos e prevenção de processamento duplicado.

**Na versão atual, o sistema registra e administra pagamentos, mas não realiza cobranças ou transferências financeiras reais.**

### 10.2. Outras melhorias

- Cadastro de despesas operacionais, impostos e taxas para cálculo de resultados líquidos.
- Cálculo de frete por região.
- Notificações sobre o andamento dos pedidos.
- Relatórios com períodos personalizados e exportação.
- Ampliação dos testes do frontend e das verificações de acessibilidade.
- Aprimoramento do monitoramento, dos backups e da disponibilidade da aplicação.

## 11. Disponibilidade

A aplicação depende dos serviços da Vercel, do Supabase e do Cloudinary.

O plano gratuito do Supabase pode pausar projetos com pouca atividade. Durante a avaliação, a equipe acompanha a disponibilidade do banco e do site. Um plano pago elimina a pausa automática por inatividade, mas não representa garantia contra qualquer indisponibilidade.

---

**Clara Tesser Carvalho e Maria Heloiza Vitoreti**  
Projeto Integrador — **IFC, Campus Araquari**
