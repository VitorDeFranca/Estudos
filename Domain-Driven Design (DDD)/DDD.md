# Domain-Driven Design
___

## O que é?
(melhorar a introdução posteriormente)
Domain-Driven Design é uma abordagem de concepção de sistemas que tem o **negócio** como o centro do processo de desenvolvimento desse software. ou como o subtítulo do livro de Eric Evans diz, devemos atacar a complexidade no **coração** do software.
___

## Conceitos

### Domínio
O **Domínio** é o **negócio da empresa**. Geralmente é a atividade que nos vêm em mente quando pensamos nela.
Correios -> Entregas;
Renner -> Venda de roupas;
Apple -> Venda de artigos de tecnologia;

O **especialista de domínio** é a pessoa que possui uma sólida compreensão do negócio, é a **referência técnica** sobre o assunto. No processo de concepção do software, ele será o responsável por comunicar ao corpo técnico os casos de uso necessários para que o sistema solucione o problema posto. Vale dizer que para negócios complexos é importante conversar com mais de um especialista.
<br>

### Subdomínios
Sabemos que negócios de empresas são complexos e multifacetados, por isso, dividimos o domíno em pedaços chamados de **subdomínios**, que podem ser classificados das seguintes formas:
* **Subdomínio Principal**: É a atividade que gera vantagem competitiva para a empresa em relação aos seus concorrentes. É a solução que pessoas pagariam por e costuma ser a parte mais confidencial do negócio.
* **Subdomínio Genérico**: É a atividade que é feita de maneira semelhante à outras empresas no geral e não oferece margem competitiva. Costumam ser soluções externas/terceirizadas.
* **Subdomínio de Suporte**: São subdomínios que oferecem apoio ao subdomínio principal e são atividades usuais e que resultam na maior parte do tempo em CRUDs (criação, leitura, edição e deleção de registros).

Os tipos de subdomínios também podem ser visualizados da seguinte forma:


| Tipo de subdomínio | Complexidade lógica | Diferenciação do negócio |
| ------ | ----------- | ------------ |
| **Principal** | Alta | Alta |
| **Genérico** | Baixa/Alta | Baixa |
| **Suporte**    | Baixa/Alta | Baixa/Alta |

<br>

### Linguagem Onipresente (Ubíqua)
No processo tradicional de modelagem de um sistema, o negócio é traduzido em requisitos, que são traduzidos em modelos e diagramas que por sua vez serão traduzidos em código. Assim como nas linguagens naturais, toda vez que algo é traduzido de uma linguagem para outra, **conteúdo é perdido**. Grande parte dos softwares fracassam por falha na comunicação entre os especialistas de domínio e os engenheiros de software.

Portanto, nota-se a necessidade da adoção de todas as partes de uma única linguagem sempre que falarem sobre o domínio. Essa linguagem é chamada de **linguagem onipresente** ou **linguagem ubíqua** e deve ser consistente. O seu desenvolvimento ocorre enquanto o especialista de domínio explica as operações e processos envolvidos no negócio.
<br>

### Contextos Delimitados
É comum que em uma empresa um mesmo termo seja usado para representar coisas diferentes. Por exemplo, o mesmo termo "Pedido" pode ter um significado para o setor comercial que seja diferente do significado para o setor de TI. DDD entende que isso é normal e não deve ser um empecilho para a comunicação entre os integrantes do projeto. Tentar forçar uma única linguagem ubíqua para todo o sistema leva a ambiguidades e complexidades adicionais.
Os **Contextos Delimitados** (Bounded Contexts) resolvem esse impasse, permitindo que cada contexto tenha sua própria linguagem. São limites físicos dentro do qual um modelo de domínio é definido e aplicado de forma consistente. Além disso, um contexto delimitado pode abrigar múltiplos subdomínios (limites lógicos), desde que sejam subdomínios do tipo genérico/suporte. Os subdomínios principais são a vantagem competitiva da empresa e requerem uma atenção maior no desenvolvimento de seus contexto delimitados (relação de 1:1).
Os **subdomínios são definidos pelo negócio**, portanto devem ser **descobertos** pelo corpo técnico baseado nos relatos do especialista de domínio. Já os **contextos delimitados** são **projetados pelos engenheiros de software** para agrupar casos de uso coerentes e que operam sobre os mesmos conjuntos de dados.
<br>

### Integração entre Contextos Delimitados
Um projeto complexo costuma ter mútliplos contextos delimitados que são interdependentes uns dos outros. As integrações entre os contextos (Context Map) podem ocorrer das seguintes formas:

*Cooperação*
* **Parceria**: A integração entre os contextos é coordenada entre as equipes que os desenvolvem. Para isso ocorrer, os times envolvidos deve manter uma colaboração estreita.
* **Núcleo compartilhado**: Os contextos delimitados possuem uma parte do modelo que é compartilhada, desenvolvido e mantido por todas as equipes envolvidas. Alterações no núcleo são refletidas em todos os contextos. Deve ser usado com muita parcimônia. Ex: Uma biblioteca vinculada.

*Cliente-fornecedor*
* **Conformista**: O fornecedor (ascendente) disponibiliza o contrato de integração e só resta ao cliente (descendente) aceitar ou não. Ex: SAP
* **Camada anticorrupção**: O cliente implementa uma camada de tradução que impede que um modelo externo "corrompa" seu próprio domínio. Ex: Renomear campos ao integrar com um sistema externo.
* **Serviço de Host Aberto**: O fornecedor separa o modelo de implementação da sua interface pública, suportando múltiplas versões e disponibilizando uma boa documentação para que terceiros integrem sem precisar conhecer detalhes internos da aplicação. Ex: API de CEP.

**Caminhos separados**: Não colaboração, útil especialmente para equipes que têm dificuldades em acordar ou para utilizar soluções genéricas de fácil implementação. Ex: Biblioteca de logs.
<br>
___

## Implementações da Lógica de Negócio
A lógica de negócio é a parte chave do sistema e sua implementação pode ser feita das seguintes formas:

**Script de Transação**
Padrão que organiza a lógica de negócio em **procedimentos simples**. Cada procedimento é responsável por executar uma única ação ou transação completa. É a ferramenta certa para projetos menores e simples, entretanto resulta em duplicação de código e dificuldade de evolução conforme o crescimento do sistema.
```c#
// Classe responsável por toda a lógica relacionada a produtos
public class ProductManagerService
{
    // Método que é o nosso Transaction Script
    public decimal CalculateDiscountedPrice(int productId, decimal discountPercentage)
    {
        // 1. Buscar o produto no banco de dados ou em memória(finge)
        Produto produto = Product.Find(productId);
        // Simulando a descoberta do produto
        produto = new Product { Price = 100.00m };

        // 2. Aplicar as regras de desconto
        decimal discountedPrice = produto.Price - (produto.Price * discountPercentage / 100);

        // 3. Retornar o resultado
        return discountedPrice;
    }
}
```

**Registro Ativo**
Padrão em que um objeto representa uma linha no banco e abriga tanto os dados quanto as operações (consultar, salvar, atualizar, deletar). Esse objeto também pode conter regras de negócios simples.
Recomendado para projetos pequenos ou médios e com lógica de negócio simples. Evita a duplicação de código mas ainda falha com regras de negócio complexas e possui forte acomplamento com o banco de dados.
```c#
// A classe Product representa UMA linha da tabela "Products"
// e carrega tanto os dados quanto os métodos de persistência
public class Product
{
    public int Id { get; set; }
    public decimal Price { get; set; }

    // O próprio objeto sabe se buscar no banco
    public static Product Find(int id)
    {
        // Simulando a busca no banco de dados
        return new Product { Id = id, Price = 100.00m };
    }

    // O próprio objeto sabe se salvar no banco
    public void Save()
    {
        // UPDATE Products SET Price = this.Price WHERE Id = this.Id
    }

    // Regra de negócio vive dentro do próprio objeto
    public decimal CalculateDiscountedPrice(decimal discountPercentage)
    {
        return this.Price - (this.Price * discountPercentage / 100);
    }
}

// Como usar:
Product product = Product.Find(1);
decimal finalPrice = product.CalculateDiscountedPrice(10); // 10% off
```

**Modelo de Domínio**
Modelo de domínio é um padrão criado para grandes projetos lidarem com lógicas desafiadoras, transições de estado complexas e regras de negócio que devem ser cumpridas o tempo todo. São os padrões táticos do DDD que compõem esse modelo.

* **Objeto de valor**
Conceitos do negócio que são identificados pelo seu valor, não precisam de um identificador. São imutáveis porque qualquer mudança geraria um novo objeto diferente de si.
```c#
public class Money
{
    public decimal Amount { get; }
    public string Currency { get; }

    public Money(decimal amount, string currency)
    {
        if (amount < 0) throw new ArgumentException("Valor não pode ser negativo.");
        Amount = amount;
        Currency = currency;
    }

    public Money Add(Money other)
    {
        if (other.Currency != Currency) throw new InvalidOperationException("Moedas diferentes.");
        return new Money(Amount + other.Amount, Currency);
    }

    public Money ApplyDiscount(decimal percentage)
    {
        return new Money(Amount - (Amount * percentage / 100), Currency);
    }

    // Dois Money são iguais se têm o mesmo valor e moeda
    public override bool Equals(object obj)
    {
        if (obj is not Money other) return false;
        return Amount == other.Amount && Currency == other.Currency;
    }

    public override int GetHashCode() => HashCode.Combine(Amount, Currency);

    public override string ToString() => $"{Currency} {Amount:F2}";
}
```

***Entidade***
Uma entidade é o contrário de um objeto de valor. Ela **exige** um campo de identificação explícito para distinguir entre as diferentes instâncias. Além disso, espera-se que uma entidade mude ao longo do tempo. Objetos de valor descrevem as propriedades da entidade.
**Em Domain-Driven Design, entidades não são implementadas de modo independente**, elas são incorporadas à um Agregado.
```c#
public class Product
{
    public int Id { get; }
    public string Name { get; private set; }
    public Money Price { get; private set; }

    public Product(int id, string name, Money price)
    {
        Id = id;
        Name = name;
        Price = price;
    }

    public void ApplyDiscount(decimal percentage)
    {
        Price = Price.ApplyDiscount(percentage);
    }

    public override bool Equals(object obj)
    {
        if (obj is not Product other) return false;
        return Id == other.Id; // Entidade: igualdade pelo Id, não pelo valor
    }

    public override int GetHashCode() => Id.GetHashCode();
}

// Como usar:
var price = new Money(100.00m, "BRL");
var product = new Product(1, "Cadeira", price);

Console.WriteLine(product.Price);        // BRL 100,00

product.ApplyDiscount(10);
Console.WriteLine(product.Price);        // BRL 90,00
```
Percebe-se no exemplo acima que produtos diferentes podem ter um mesmo nome e um mesmo preço, exigindo o campo de identificação para diferenciá-los

* **Agregado**
Um agregado é uma hierarquia de entidades e objetos de valor que compartilham um limite transacional. Os seus campos de dados são somente de leitura e só podem ser modificados pela sua interface pública, presente na entidade **raiz** do agregado.

Pode ser desafiador determinar quais componentes pertencem à um mesmo agregado, por isso tenha em mente que um agregado deve ser composto por uma entidade raiz e entidades/objetos de valor que orbitam essa raiz e fora dela não possuem muito significado de existência. Todos devem ser vinculados à **mesma lógica de negócio**.

> Exemplo: Order ---> OrderItem <--- Price (Money)

Um agregado pode se comunicar com entidades externas através da publicação de **eventos de domínio**.

* **Serviços de Domínio**
Um serviço de domínio é um objeto sem estado que hospeda uma lógica de negócio que lida com **múltiplos agregados ou um agente externo**. Essa lógica de negócio não pode ser hospedada dentro de uma entidade pelo fato de lidar ou com mais de uma instância de uma mesma entidade ou entidades de agregados diferentes, o que foge dos limites transacionais de um único agregado.
```c#
// Serviço de domínio — orquestra regras que não pertencem a uma entidade específica
public class OrderDiscountService
{
    // Regra: o desconto depende tanto do pedido quanto do cliente,
    // por isso não cabe nem em Order nem em Customer isoladamente
    public Money CalculateDiscount(Order order, Customer customer)
    {
        decimal percentage = customer.IsPremium ? 15m : 5m;

        if (order.Total.Amount > 1000m)
            percentage += 10m; // Desconto extra para pedidos grandes

        return new Money(order.Total.Amount * percentage / 100, order.Total.Currency);
    }

    public Money ApplyDiscount(Order order, Customer customer)
    {
        Money discount = CalculateDiscount(order, customer);
        return order.Total.Subtract(discount);
    }
}

// Entidade Customer — referenciada pelo serviço mas fora do agregado Order
public class Customer
{
    public int Id { get; }
    public string Name { get; }
    public bool IsPremium { get; }

    public Customer(int id, string name, bool isPremium)
    {
        Id = id;
        Name = name;
        IsPremium = isPremium;
    }
}

// Como usar:
var customer = new Customer(1, "João Silva", isPremium: true);

var order = new Order(1, customer.Name);
order.AddItem(new OrderItem(1, "Cadeira", new Money(100.00m, "BRL"), quantity: 2));
order.AddItem(new OrderItem(2, "Mesa",    new Money(850.00m, "BRL"), quantity: 1));

var discountService = new OrderDiscountService();
Money finalPrice = discountService.ApplyDiscount(order, customer);

Console.WriteLine($"Total sem desconto: {order.Total}");  // BRL 1050,00
Console.WriteLine($"Total com desconto: {finalPrice}");   // BRL 867,00 (25% off)
```

**Modelo de Domínio + *Event Sourcing* (Modelo de Domínio Orientado a Eventos)**

O padrão **Event Sourcing** consiste em **armazenar no banco de dados (armazenamento de eventos) todas as versões de uma determinada entidade**. Isso é útil para análises em que é importante saber todo o processo que foi percorrido até a última versão (setores como inteligência comercial se aproveitam disso).

Esse padrão pode ser incorporado ao modelo de domínio, resultando no modelo de domínio orientado a eventos.
Ao invés de atualizar um registro existente no banco de dados quando ocorrer uma mudança de estado, todas essas mudanças são salvas como eventos.
Esse modelo oferece a flexibilidade de **projetar os eventos em múltiplos modelos de representação**, cada um otimizado pra uma tarefa específica. Esse padrão se encaixa nos casos em que é crucial ter uma visão profunda dos dados no sistema, seja para **insights valiosos** ou para **auditorias**.

(INSERIR AQUI UMA TABELA RESUMO PAG 162)

## Arquitetura do Software
Uma vez abordado as diferentes maneiras de se implementar a lógica de negócio do domínio, devemos pensar na melhor forma de **orquestrar as interações e as dependências** entre os componentes do sistema. Essas formas organizacionais são chamadas de **padrões de arquitetura**.

**Arquitetura em Camadas**
Arquitetura de software que organiza o código em 3 (as vezes 4) camadas diferentes, cada uma com suas devidas responsabilidades:

* **Camada de Apresentação**
Implementa a **UI (interface de usuário)** do programa para as interações com seus clientes. Pode ser uma interface gráfica, uma interface de linha de comando, API para integração, assinatura de eventos, etc. São todos os meios pelo qual o programa **recebe inputs e comunica outputs**.

* **Camada de Serviço (opcional)**
Age como um intermediário entre a apresentação do programa e suas lógicas de negócio. Essa camada **orquestra objetos de domínio** para executar uma tarefa específica do sistema (um "caso de uso").

* **Camada de Lógica de Negócio**
É a camada responsável por **implementar e encapsular a lógica de negócio do domínio**. Essa camada abriga as entidades (repletas de regras e validações), objetos de valor e serviços de domínio.

* **Camada de Acesso à Dados**
Camada que fornece acesso aos mecanismos de persistência e que também é responsável pela integração com provedores externos necessários para implementar a funcionalidade do programa. Liga o modelo de domínio à bancos de dados, filas, APIs, armazenamento de objetos, etc.

As camadas são integradas em um modelo de comunicação de cima para baixo. Cada uma depende apenas da camada diretamente abaixo, o que traz ao sistema um certo desacoplamento e divisão de responsabilidades mas também uma dependência da Camada de Acesso à Dados para a camada de Lógica de Negócio. Essa dependência atende sistemas que tem sua lógica de negócio implementada com o padrão script de transação ou o padrão do registro ativo, entretanto para implementações com modelo de domínio e modelo de domínio orientado a eventos é recomendado outras arquiteturas que tornassem o modelo de domínio completamente desassociado da infraestrutura.

**Arquitetura de Portas e Adaptadores**
Semelhantes, a arquitetura de portas e adaptadores resolve falhas da arquitetura em camadas, aplicando o Princípio da Inversão de Dependências. Ele estabelece que módulos de alto nível (que implementam lógica de negócio) não devem depender de módulos de baixo nível (infraestrutura).

**CQRS**



