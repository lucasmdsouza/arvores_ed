# Simulador de Árvores

Simulador interativo de árvores AVL, B e rubro-negras, desenvolvido para consolidar os conhecimentos adquiridos na disciplina de Estruturas de Dados da UFMG e auxiliar outros estudantes na compreensão dessas estruturas.

**[Acessar o simulador](https://lucasmdsouza.github.io/arvores_ed/)**

![Interface do simulador mostrando uma árvore AVL](assets/simulador.jpg)

## Funcionalidades

- Inserção, busca e remoção de chaves nas três estruturas.
- Visualização passo a passo das operações, com histórico, reprodução e controle de velocidade.
- Exibição do fator de balanceamento e das rotações na árvore AVL.
- Escolha entre antecessor e sucessor na remoção de nós AVL com dois filhos.
- Árvore B com ordem ajustável (m de 1 a 4), seguindo a definição usada na disciplina: cada nó não raiz contém de m a 2m chaves.
- Visualização de recolorações e rotações na árvore rubro-negra.
- Validação das propriedades de cada estrutura, geração aleatória de árvores e controle de zoom.
- Interface responsiva para computadores e celulares.

## Como utilizar

1. Escolha uma das três árvores.
2. Digite uma chave inteira entre -999 e 999 ou uma sequência de até 20 chaves separadas por vírgulas.
3. Clique em **Inserir**, **Buscar** ou **Remover**. A busca e a remoção operam sobre uma chave por vez.
4. Acompanhe as etapas da operação na visualização e no histórico.

O simulador utiliza chaves únicas e possui um limite visual de 48 chaves por árvore.

## Tecnologias

HTML, CSS, JavaScript e SVG. O simulador funciona diretamente no navegador, sem bibliotecas externas ou servidor.

Para executá-lo localmente, basta clonar o repositório e abrir o arquivo `index.html` no navegador.

## Autor

Lucas Morais de Souza — Sistemas de Informação, UFMG.

[LinkedIn](https://www.linkedin.com/in/lucas-morais-de-souza-804b3623a/) · [GitHub](https://github.com/lucasmdsouza)
