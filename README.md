# 🎨 Exercício de Seletores CSS

Este projeto é um exercício prático focado na aplicação de uma ampla variedade de **Seletores CSS**. A partir de um arquivo `index.html` estruturado (o arquivo `Seletores/index.html` fornecido), o objetivo foi criar um conjunto de regras CSS para estilizar a página de acordo com requisitos visuais específicos.

O foco principal não é a complexidade do design, mas sim a habilidade de "mirar" com precisão em qualquer elemento da página usando o seletor correto para a tarefa.

## 🎯 Conceitos Praticados

Este exercício cobre os principais tipos de seletores e conceitos de estilização em CSS:

### 1\. Seletores Básicos

  * **Seletor de Tipo (Elemento):** Usado para estilizar todos os elementos de um mesmo tipo (ex: `body`, `h1`, `p`, `footer`).
  * **Seletor de ID (`#`):** Usado para estilizar um elemento único na página (ex: `#main-header`, `#about`).
  * **Seletor de Classe (`.`):** Usado para estilizar múltiplos elementos que compartilham um mesmo grupo (ex: `.section-info`, `.list-item`).

### 2\. Seletores de Atributo

  * Usados para selecionar elementos com base em seus atributos HTML.
  * Exemplo: `input[type="submit"]` foi usado para estilizar apenas o botão de envio do formulário, diferenciando-o dos campos de texto (`input[type="text"]`).

### 3\. Pseudo-classes

Usadas para estilizar elementos com base em seu estado ou posição.

  * **Pseudo-classes de Interação (Estado Dinâmico):**

      * `:hover`: Aplicado para mudar a aparência de links (`a:hover`) e do botão de envio (`input[type="submit"]:hover`) quando o mouse está sobre eles.
      * `:focus`: Aplicado aos campos de formulário (`input:focus`) para destacá-los quando o usuário clica ou navega para eles (via Tab).
      * `:visited`: Aplicado aos links de navegação (`.menu a:visited`) para que links já visitados tenham uma cor diferente.

  * **Pseudo-classes Estruturais:**

      * `:nth-child()`: Usado para selecionar um elemento específico com base em sua posição entre os "irmãos". (ex: `.list-item:nth-child(3)` para estilizar apenas o terceiro item da lista "Valores").

### 4\. Pseudo-elementos

  * Usados para estilizar partes específicas de um elemento, ou para inserir conteúdo antes ou depois dele.
  * Exemplo: `h2::before` foi usado para inserir um conteúdo decorativo (um traço "— ") antes de cada título de seção.

### 5\. Combinadores

  * Embora de forma implícita, o exercício utiliza **Combinadores Descendentes** (espaço) para aplicar estilos apenas a elementos dentro de outros (ex: `#about .list-item` para estilizar apenas os itens de lista dentro da seção "Sobre Nós").

## 🛠️ Tecnologias

  * **HTML5:** Fornece a estrutura semântica da página.
  * **CSS3:** Fornece as regras de estilo e os seletores para aplicar o design.
    <link rel="stylesheet" href="style.css">
    ```
5.  Abra o arquivo `index.html` em qualquer navegador web.
