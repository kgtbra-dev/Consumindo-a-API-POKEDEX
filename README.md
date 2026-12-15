
# 🔴 Pokédex
<p>
  Portal interativo para explorar Pokémon de diferentes tipos elementais, utilizando a PokéAPI.
</p>

---

## 📖 Sobre o projeto

O **Pokémon Explorer** é um projeto desenvolvido com o objetivo de apresentar Pokémon de diferentes categorias elementais por meio de cartas colecionáveis geradas dinamicamente.

O sistema utiliza a [PokéAPI](https://pokeapi.co/) para obter informações dos personagens, permitindo visualizar características como nome, imagem, altura, peso e tipo elemental.

O projeto busca proporcionar uma experiência intuitiva e responsiva, adaptando-se a diferentes dispositivos.

## 🛠️ Tecnologias utilizadas

- HTML
- CSS
- JavaScript
- CSS Grid / Flexbox
- PokéAPI (API REST)

## ⚙️ Requisitos funcionais (RF)

| Código | Descrição |
|---|---|
| RF01 | Cada página de tipo elemental deve consultar o endpoint de tipos da PokéAPI e renderizar dinamicamente pelo menos 6 cartas de Pokémon pertencentes à categoria selecionada. |
| RF02 | O sistema deve consumir a PokéAPI para obter os dados dos Pokémon e apresentar suas informações na interface. |

## 📱 Requisitos não funcionais (RNF)

| Código | Descrição |
|---|---|
| RNF01 | A listagem de cartas deve ser responsiva, utilizando CSS Grid ou Flexbox, com 3 colunas em desktops, 2 em tablets e 1 em smartphones. |
| RNF02 | O site deve apresentar um layout responsivo, adaptando seus elementos às diferentes resoluções de tela. |
| RNF03 | O sistema deve exibir um indicador visual de carregamento, como spinner ou skeleton cards, durante as requisições assíncronas à API, removendo-o após a renderização dos cards. |
| RNF04 | Todos os recursos estáticos, incluindo imagens, folhas de estilo e scripts, devem utilizar caminhos relativos padronizados, garantindo o funcionamento em servidores locais e no GitHub Pages. |

## 📋 Regras de negócio (RN)

| Código | Descrição |
|---|---|
| RN01 | Como a PokéAPI retorna a altura em decímetros e o peso em hectogramas, o sistema deve converter ambos os valores dividindo-os por 10, exibindo altura em metros e peso em quilogramas nas cartas. |
| RN02 | Ao consultar um tipo elemental, o sistema deve limitar a exibição aos 6 primeiros Pokémon válidos retornados pela API, utilizando o método `.slice(0, 6)`. |

## ✨ Funcionalidades

- Consulta dinâmica de Pokémon por tipo elemental.
- Integração com a PokéAPI.
- Exibição de cartas colecionáveis.
- Conversão automática de altura e peso.
- Indicador visual durante o carregamento dos dados.
- Layout responsivo para computadores, tablets e smartphones.

## 🌐 API utilizada

O projeto utiliza a **PokéAPI**, uma API REST gratuita que disponibiliza informações sobre Pokémon.

**Endpoint de tipos:**

```text
https://pokeapi.co/api/v2/type/{tipo}
```

**Endpoint de Pokémon:**

```text
https://pokeapi.co/api/v2/pokemon/{id-ou-nome}
```
---
| Integrante | Função |
|---|---|
| Kevin Goulart Trevisan | Scrum Master |
| Maria Eduarda Rosa | Product Owner |
| Maria Eduarda Faria da Silva | Desenvolvedora Front-End |
| Thiago | Desenvolvedor Front-End e Back-End |
| Isabella Mayumi | Desenvolvedora Front-End |
| Victória Brito | Desenvolvedora Front-End |
---
## 🚀 Como executar o projeto

1. Faça o download ou clone este repositório.
2. Abra a pasta do projeto no Visual Studio Code.
3. Execute o arquivo `index.html` utilizando a extensão Live Server.
4. Acesse o projeto pelo navegador.

## 👨‍💻 Desenvolvedores

Projeto desenvolvido como atividade acadêmica, com foco na integração de APIs, manipulação de dados com JavaScript e desenvolvimento de interfaces responsivas.

---

