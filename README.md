# Índice Remissivo em Java (Inverted Index)

Aplicação desenvolvida em Java que gera um índice remissivo a partir de um arquivo de texto, mapeando palavras-chave e registrando todas as linhas em que cada termo ocorre.

O diferencial deste projeto é a **implementação própria das estruturas de dados do zero** (sem depender das coleções nativas como `java.util.HashMap` ou `java.util.LinkedList`), aplicando conceitos de Generics, manipulação de memória e complexidade de algoritmos.

## 🚀 Funcionalidades

- Leitura e tokenização de arquivos de texto (`texto.txt`).
- Indexação alfabética das palavras utilizando a inicial como chave de espalhamento.
- Registro dinâmico das linhas de ocorrência de cada palavra sem duplicação de termos.
- Consulta de palavras-chave a partir de um arquivo de entrada (`entrada.txt`) retornando suas respectivas posições no texto.

## 🛠️ Estruturas de Dados Implementadas

- **Tabela Hash (`Hash<K, V>`):** Implementada com função de dispersão própria (`hash % 37`) para acesso rápido aos grupos de palavras por letra inicial.
- **Lista Ligada (`ListaLigada<T>` e `No<T>`):** Estrutura encadeada genérica utilizada tanto para armazenar as palavras de cada letra (tratamento de agrupamento) quanto para registrar a lista de linhas onde cada palavra aparece.

## 📂 Estrutura do Projeto

```text
├── App.java            # Classe principal com a lógica de leitura e indexação
├── Palavra.java        # Modelo que representa o termo e suas ocorrências
├── Hash.java           # Implementação própria de Tabela Hash
├── ListaLigada.java    # Implementação própria de Lista Encadeada
├── No.java             # Nó genérico da lista
├── texto.txt           # Texto base a ser indexado
├── entrada.txt         # Palavras-chave para consulta no índice
└── pom.xml             # Gerenciador de dependências e build (Maven)
```

## ⚙️ Como Executar

**Pré-requisitos:** Java (JDK 8+) e Maven instalados.

1. Clone o repositório:
   ```bash
   git clone https://github.com
   ```

2. Acesse a pasta do projeto e compile com o Maven:
   ```bash
   cd indice-remissivo-java-
   mvn compile
   ```

3. Execute a classe principal (`projeto.faculdade.App`):
   ```bash
   mvn exec:java -Dexec.mainClass="projeto.faculdade.App"
   ```

