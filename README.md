# Gerenciamento de eventos

Protótipo web de cadastro e organização de eventos, feito com HTML, CSS e JavaScript puro.

## Funcionalidades

- Cadastrar eventos com nome, data e descrição.
- Listar e buscar por nome ou pela data exata.
- Limpar a lista em memória e salvar manualmente os eventos no `localStorage`.

## Como executar

Abra [index.html](index.html) no navegador. Para uma origem local consistente, com Python 3 instalado, execute `python -m http.server 8000` na raiz e acesse http://localhost:8000.

O layout está em [styles.css](styles.css) e a lógica em [scripts.js](scripts.js).

## Limites

O botão "Armazenar em Banco de Dados" usa apenas armazenamento do navegador, não um banco de dados remoto. Após limpar a lista, salve novamente para persistir a alteração. Não há backend nem sincronização entre aparelhos. Os arquivos de imagem referenciados pelo HTML/CSS não foram encontrados no repositório; a fonte Roboto usa Google Fonts. Use dados fictícios para testar.
