# 📦 Catalog Service — Microserviço de Vitrine, Produtos e Categorias

Microserviço desenvolvido em **Java 21 + Spring Boot 3.4.5** responsável pela gestão do catálogo da loja: categorias de produtos, produtos disponíveis e vitrines de destaque. Funciona como uma extensão do serviço principal (`projeto-web`), com banco de dados próprio e integração via **Apache Kafka** para sincronização de estoque em tempo real.

---

## 🏗️ Arquitetura

```
catalog-service/
├── dockerfile
├── docker-compose.yml
├── pom.xml
└── src/main/java/com/example/category/
    ├── CatalogApplication.java
    ├── model/
    │   ├── Categoria.java
    │   ├── Produto.java
    │   └── Vitrine.java
    ├── repository/
    │   ├── CategoriaRepository.java
    │   ├── ProdutoRepository.java
    │   └── VitrineRepository.java
    ├── service/
    │   ├── CategoriaService.java
    │   ├── ProdutoService.java
    │   └── VitrineService.java
    ├── controller/
    │   ├── CategoriaController.java
    │   ├── ProdutoController.java
    │   └── VitrineController.java
    ├── dto/
    │   ├── ProdutoDTO.java
    │   ├── VitrineDTO.java
    │   └── PedidoEventDTO.java
    └── kafka/
        └── EstoqueEventConsumer.java
```

---

## 🛠️ Tecnologias

| Tecnologia | Versão | Uso |
|---|---|---|
| Java | 21 | Linguagem principal |
| Spring Boot | 3.4.5 | Framework base |
| Spring Data MongoDB | — | Persistência de dados |
| Spring Kafka | — | Consumo de eventos |
| Spring Cache | — | Cache em memória das vitrines |
| MongoDB | 7 | Banco de dados (NoSQL) |
| Apache Kafka | 7.5.0 | Mensageria entre microserviços |
| Docker / Docker Compose | — | Containerização |

---

## ▶️ Como Executar

### Pré-requisitos

- Docker Desktop instalado e em execução
- Java 21
- Maven 3.9+

### Subir com Docker Compose

```bash
# Na raiz do projeto
docker-compose up --build
```

Isso sobe automaticamente: **MongoDB** (porta `27018`), **Zookeeper**, **Kafka** (porta `9092`) e a **aplicação** (porta `8080`).

### Rodar localmente (fora do Docker)

```bash
# Sobe apenas a infraestrutura
docker-compose up mongodb kafka zookeeper

# Roda a aplicação pela IDE ou via Maven
./mvnw spring-boot:run
```

> Ao rodar localmente, certifique-se que o `application.properties` aponta para `mongodb://localhost:27018/catalog-db`.

---

## ⚙️ Configuração

```properties
# application.properties
spring.application.name=catalog-service
server.port=8080

# MongoDB — banco separado do serviço principal
spring.data.mongodb.uri=mongodb://localhost:27018/catalog-db

# Kafka
spring.kafka.bootstrap-servers=localhost:9092
spring.kafka.consumer.group-id=grupo-catalog
spring.kafka.consumer.auto-offset-reset=earliest
spring.kafka.consumer.key-deserializer=org.apache.kafka.common.serialization.StringDeserializer
spring.kafka.consumer.value-deserializer=org.springframework.kafka.support.serializer.JsonDeserializer
spring.kafka.consumer.properties.spring.json.trusted.packages=com.example.category.dto
```

> Quando rodando via Docker Compose, as variáveis de ambiente do `docker-compose.yml` sobrescrevem as propriedades acima automaticamente (`mongodb://mongodb:27017/catalog-db` e `kafka:9092`).

---

## 📋 Endpoints da API

### Categorias — `/catalog/categorias`

| Método | Endpoint | Descrição |
|---|---|---|
| `GET` | `/catalog/categorias` | Lista todas as categorias ativas |
| `POST` | `/catalog/categorias` | Cria uma nova categoria |
| `PUT` | `/catalog/categorias/{id}` | Atualiza uma categoria existente |
| `DELETE` | `/catalog/categorias/{id}` | Desativa uma categoria |

**Exemplo de body (POST):**
```json
{
  "nome": "Streetwear",
  "descricao": "Roupas urbanas e casuais",
  "imagemUrl": "https://exemplo.com/streetwear.jpg",
  "ativa": true
}
```

---

### Produtos — `/catalog/produtos`

| Método | Endpoint | Descrição |
|---|---|---|
| `GET` | `/catalog/produtos` | Lista todos os produtos disponíveis |
| `GET` | `/catalog/produtos/categoria/{categoriaId}` | Lista produtos disponíveis por categoria |
| `GET` | `/catalog/produtos/busca?nome=` | Busca produtos por nome |
| `POST` | `/catalog/produtos` | Cadastra um novo produto |
| `PUT` | `/catalog/produtos/{id}` | Atualiza um produto existente |
| `DELETE` | `/catalog/produtos/{id}` | Remove um produto |

**Exemplo de body (POST):**
```json
{
  "nome": "Moletom Oversized",
  "descricao": "Moletom oversized unissex com capuz",
  "preco": 189.90,
  "estoque": 50,
  "tamanhos": ["P", "M", "G", "GG"],
  "categoriaId": "ID_DA_CATEGORIA",
  "tipo": "avulso",
  "imagensUrl": ["https://exemplo.com/moletom.jpg"],
  "disponivel": true
}
```

---

### Vitrines — `/catalog/vitrines`

| Método | Endpoint | Descrição |
|---|---|---|
| `GET` | `/catalog/vitrines` | Lista todas as vitrines ativas (com cache) |
| `POST` | `/catalog/vitrines` | Cria uma nova vitrine |
| `PUT` | `/catalog/vitrines/{id}` | Atualiza uma vitrine existente |
| `DELETE` | `/catalog/vitrines/{id}` | Desativa uma vitrine e invalida o cache |

**Exemplo de body (POST):**
```json
{
  "titulo": "Lançamentos",
  "tipo": "LANCAMENTO",
  "produtoIds": ["ID_PRODUTO_1", "ID_PRODUTO_2"],
  "dataInicio": "2025-06-01",
  "dataFim": "2025-06-30",
  "ativa": true
}
```

---

## 🗂️ Descrição das Classes

### `CatalogApplication.java`
Ponto de entrada da aplicação. Inicializa o contexto Spring Boot e habilita o sistema de cache com a anotação `@EnableCaching`.

---

### Models

#### `Categoria.java`
Representa uma categoria de produtos da loja (ex: Streetwear, Terno, Casual). Mapeada para a coleção `categorias` no MongoDB.

| Campo | Tipo | Descrição |
|---|---|---|
| `id` | String | Identificador único gerado pelo MongoDB |
| `nome` | String | Nome da categoria |
| `descricao` | String | Descrição da categoria |
| `imagemUrl` | String | URL da imagem de capa |
| `ativa` | boolean | Controla visibilidade no catálogo |

#### `Produto.java`
Representa um produto do catálogo. Mapeado para a coleção `produtos` no MongoDB. Suporta a **Regra de Grade Órfã** por meio dos campos `tipo` e `parId`.

| Campo | Tipo | Descrição |
|---|---|---|
| `id` | String | Identificador único gerado pelo MongoDB |
| `nome` | String | Nome do produto |
| `descricao` | String | Descrição detalhada |
| `preco` | Double | Preço de venda |
| `estoque` | Integer | Quantidade em estoque |
| `tamanhos` | List\<String\> | Tamanhos disponíveis (P, M, G, GG) |
| `categoriaId` | String | Referência à categoria pai |
| `tipo` | String | `"conjunto"` ou `"avulso"` |
| `parId` | String | ID do produto par (para conjuntos) |
| `imagensUrl` | List\<String\> | URLs das imagens do produto |
| `disponivel` | boolean | `false` automaticamente quando estoque = 0 |

#### `Vitrine.java`
Representa uma curadoria de produtos em destaque na loja. Mapeada para a coleção `vitrines`.

| Campo | Tipo | Descrição |
|---|---|---|
| `id` | String | Identificador único gerado pelo MongoDB |
| `titulo` | String | Título da vitrine (ex: "Mais Vendidos") |
| `tipo` | String | `LANCAMENTO`, `DESTAQUE` ou `PROMOCAO` |
| `produtoIds` | List\<String\> | IDs dos produtos em destaque |
| `dataInicio` | LocalDate | Data de início da exibição |
| `dataFim` | LocalDate | Data de término da exibição |
| `ativa` | boolean | Controla visibilidade no catálogo |

---

### Repositories

#### `CategoriaRepository`
Estende `MongoRepository<Categoria, String>`. Métodos customizados:
- `findByAtiva(boolean)` — busca categorias ativas ou inativas
- `findByNome(String)` — busca uma categoria pelo nome exato

#### `ProdutoRepository`
Estende `MongoRepository<Produto, String>`. Métodos customizados:
- `findByCategoriaId(String)` — todos os produtos de uma categoria
- `findByDisponivelTrue()` — apenas produtos com estoque disponível
- `findByTipo(String)` — filtra por `"conjunto"` ou `"avulso"`
- `findByNomeContainingIgnoreCase(String)` — busca por nome (case-insensitive)
- `findByCategoriaIdAndDisponivelTrue(String)` — produtos disponíveis de uma categoria

#### `VitrineRepository`
Estende `MongoRepository<Vitrine, String>`. Métodos customizados:
- `findByAtivaTrue()` — todas as vitrines ativas
- `findByTipo(String)` — vitrines por tipo
- `findByTipoAndAtivaTrue(String)` — vitrine ativa de um tipo específico

---

### Services

#### `CategoriaService`
Camada de negócio para categorias.
- `listarAtivas()` — retorna apenas categorias com `ativa = true`
- `listarTodas()` — retorna todas as categorias independente do status
- `salvar(Categoria)` — valida se o nome está preenchido antes de persistir
- `atualizar(String, Categoria)` — verifica se o ID existe antes de atualizar
- `desativar(String)` — realiza soft delete (seta `ativa = false` em vez de remover)

#### `ProdutoService`
Camada de negócio para produtos.
- `listarDisponiveis()` — retorna produtos com `disponivel = true`
- `listarPorCategoria(String)` — retorna produtos disponíveis de uma categoria
- `buscarPorNome(String)` — busca textual por nome
- `salvar(Produto)` — valida nome e preço; define `disponivel` automaticamente pelo estoque
- `atualizar(String, Produto)` — verifica existência antes de atualizar; recalcula `disponivel`
- `deletar(String)` — verifica existência antes de remover
- `atualizarDisponibilidade(String, int)` — atualizado via evento Kafka; sincroniza estoque e flag `disponivel`

#### `VitrineService`
Camada de negócio para vitrines, com suporte a cache.
- `listarAtivas()` — retorna vitrines ativas com os produtos resolvidos (`@Cacheable`)
- `salvar(Vitrine)` — valida se todos os `produtoIds` existem antes de persistir
- `atualizar(String, Vitrine)` — verifica existência antes de atualizar
- `desativar(String)` — soft delete + invalida o cache (`@CacheEvict`)
- `toDTO(Vitrine)` — método privado que resolve os IDs e monta o `VitrineDTO`

---

### DTOs

#### `ProdutoDTO`
Record Java com versão reduzida do produto para uso em listagens: `id`, `nome`, `preco`, `tamanhos`, `categoriaId`, `disponivel`.

#### `VitrineDTO`
Record Java que representa uma vitrine com os produtos já resolvidos (não apenas IDs): `titulo`, `tipo`, `List<Produto>`.

#### `PedidoEventDTO`
Record Java espelho do evento publicado pelo serviço principal via Kafka. Contém os campos `idPedido`, `fornecedor`, `total` e a lista `itens`. Cada item (`ItemEventDTO`) carrega `produtoId`, `quantidade` e `estoqueRestante` — este último campo é essencial para atualizar a disponibilidade no catalog.

---

### Kafka

#### `EstoqueEventConsumer`
Consumer Kafka que escuta o tópico `loja-pedido-criado` com o group-id `grupo-catalog` (independente do `grupo-email` do serviço principal). Quando um pedido é criado no serviço principal:
1. Recebe o `PedidoEventDTO` com a lista de itens comprados
2. Para cada item, chama `ProdutoService.atualizarDisponibilidade()`
3. O produto tem seu estoque atualizado e o campo `disponivel` recalculado automaticamente

---

## 🔄 Fluxo de Integração com o Serviço Principal

```
Serviço Principal (porta 8080)
    │
    │  POST /pedidos → pedido criado, estoque decrementado
    │
    ▼
Apache Kafka — tópico: "loja-pedido-criado"
    │
    ├──► grupo-email     → PedidoEmail (envia e-mail ao cliente)
    │
    └──► grupo-catalog   → EstoqueEventConsumer
                              │
                              ▼
                         ProdutoService.atualizarDisponibilidade()
                              │
                              ▼
                         MongoDB catalog-db
                         (estoque e disponivel atualizados)
```

> Os dois serviços utilizam **bancos MongoDB separados**: `loja-vestuario` (serviço principal) e `catalog-db` (este serviço). A comunicação entre eles ocorre **exclusivamente via Kafka**.

---

## 🧪 Testando a API

### Criar uma categoria

```bash
curl -X POST http://localhost:8080/catalog/categorias \
  -H "Content-Type: application/json" \
  -d '{"nome": "Streetwear", "descricao": "Roupas urbanas", "imagemUrl": "https://exemplo.com/img.jpg", "ativa": true}'
```

### Listar categorias ativas

```bash
curl http://localhost:8080/catalog/categorias
```

### Criar um produto

```bash
curl -X POST http://localhost:8080/catalog/produtos \
  -H "Content-Type: application/json" \
  -d '{"nome": "Moletom Oversized", "preco": 189.90, "estoque": 50, "tamanhos": ["P","M","G"], "categoriaId": "SEU_ID_AQUI", "tipo": "avulso", "disponivel": true}'
```

### Listar vitrines ativas

```bash
curl http://localhost:8080/catalog/vitrines
```

---

## 👥 Equipe

Projeto desenvolvido como microserviço de extensão do trabalho de **Arquitetura Web** — Instituto / Universidade.
