# Arte Sobre as Cordas

Site institucional de avaliação, em português brasileiro, com dez páginas estáticas, conteúdo renderizado no HTML e pequenas interações em JavaScript. Node.js 20 ou superior; nenhuma dependência de aplicação para instalar.

## Executar

```bash
npm run build
npm run check
npm run dev
```

Abra `http://localhost:4173`. O servidor serve cada URL diretamente, inclusive após atualizar a página. Para publicar, use a pasta `dist` como raiz pública; o host precisa servir `index.html` dentro de cada diretório. As rotas são `/`, `/a-escola`, `/cursos`, `/suporte-ao-aluno`, `/rota-musical`, `/eventos`, `/galeria`, `/aulas-online`, `/pagamentos` e `/contato`.

Os links internos usam a barra final dos diretórios gerados. A navegação é nativa do navegador, sem espera imposta por JavaScript.

## Editar

- `src/content.mjs`: escola, endereço, redes, cursos, professores, opções de suporte pós-aula, galeria e eventos. Todos os dados pendentes usam `null`, coleção vazia ou confirmação explícita.
- `src/components.mjs`: cabeçalho, menu, rodapé, cards, endereço, galeria e modal.
- `src/pages.mjs`: composição e textos de cada página.
- `public/styles.css`: cores, fontes, grades, responsividade e movimento.
- `public/app.js`: menus, foco, modal, abas e contatos contextuais.
- `public/assets`: imagens WebP extraídas dos materiais fornecidos e fontes locais.

Títulos usam Sora 600; textos e interface usam Manrope. Violão tem um único destaque com Popular e Clássico separados. As imagens dos cursos possuem dimensões intrínsecas e variantes responsivas de 640px, preservando os arquivos originais. As imagens das abas de suporte são antecipadas quando a seção se aproxima da tela; o texto permanece visível durante as animações.

Após qualquer alteração, rode `npm run build`. O build gera também `dist/site-config.js` com os contatos usados pelas interações; não contém o telefone antigo.

### Contatos

O WhatsApp administrativo confirmado é +55 11 98297-3432. Os contatos oficiais estão em `school.contacts`: WhatsApp, YouTube e Instagram. Os botões de cursos e pagamentos personalizam a mensagem pelo nome do curso selecionado.

Cada item de `studentSupport` tem instrumento, descrição, professor, WhatsApp, mensagem inicial e `contactConfirmed`. O WhatsApp do professor só é aberto quando o número está preenchido e o contato foi confirmado. Não há vínculo automático com o contato da escola.

### Galeria

As dez fotos são registros reais extraídos da página de eventos do PDF. Cada item possui `id`, `image`, `alt`, `caption`, `category`, `postUrl` e `postType`. Apenas itens com imagem **e URL exata verificada de publicação** tornam-se links. Sem URL, continuam figuras estáticas. Não substitua o post pelo perfil geral. Várias imagens de um carrossel podem compartilhar a URL quando a correspondência estiver comprovada.

### Eventos

Para um evento confirmado, adicione em `events`: `id`, `title`, `description`, `date` (ISO), `time`, `location`, `image`, `url` e `confirmationStatus: 'confirmed'`. Antes de acrescentar eventos completos, adaptar a apresentação da data para pt-BR e incluir a imagem se fornecida. Os conceitos editoriais não constituem uma programação anunciada.

### SEO e publicação

Cada página tem título, descrição, Open Graph e metadados textuais de compartilhamento. Favicon provisório musical. Não há canonical, domínio oficial, coordenadas, telefone ou dados estruturados inferidos. Quando o domínio oficial for confirmado, adicionar canonical, URLs absolutas de compartilhamento e sitemap com esse domínio. Imagem de compartilhamento não foi solicitada nem gerada.

Consulte [pendências](docs/pendencias.md), [materiais](docs/materiais.md), [referências internacionais](docs/referencias-internacionais.md), [verificação](docs/verificacao.md) e [investigação de desempenho](docs/desempenho-v2.md).

O menu de três pontos e o movimento lateral da página inicial estão descritos em [ajustes de menu e movimento](docs/ajustes-menu-movimento.md).

A rota `/aulas-online/` apresenta as aulas online e o contato administrativo. A paleta atual combina superfícies marrons, vinho e texto claro.

## Verificação no navegador

Com `npm run dev` em execução e Playwright/Chromium disponíveis no ambiente, execute `node tests/browser.mjs`. Para instalações externas, configure `PLAYWRIGHT_MODULE` com o caminho do módulo Playwright e `CHROMIUM_PATH` com o executável. O teste valida as dez rotas em celular e desktop, menu, pesquisa, filtros e as mensagens dos seis cursos e pagamentos sem enviar mensagens. Execute também `node src/security-check.mjs` após o build.


## O que foi testado

Este projeto já contém verificações automatizadas em `src/check.mjs` e um teste de navegação no navegador em `tests/browser.mjs`.

- `npm run check`: verifica conteúdo e configuração do site.
- O teste de navegador percorre as dez páginas em tamanhos de tela de celular e desktop e verifica elementos e interações, como menu, busca, filtros e links de contato.
- Para executar o teste de navegador, é necessário iniciar `npm run dev` e ter Playwright e Chromium instalados no ambiente. Veja o comentário no início de `tests/browser.mjs`.

Os testes descrevem comportamentos que o projeto tenta preservar; não significam que todo erro possível foi verificado.

## Exemplo pequeno de lógica em JavaScript

A função de busca do site Vila Parque remove acentos e transforma o texto em minúsculas antes de comparar. Assim, a busca por “planta” também pode encontrar um rótulo com maiúsculas ou acentos.

Exemplo para estudar:

```js
function normalizar(texto) {
  return texto
    .normalize('NFD')
    .replace(/[\\u0300-\\u036f]/g, '')
    .toLocaleLowerCase('pt-BR');
}

console.log(normalizar('Árvore') === normalizar('arvore')); // true
```

Tente explicar o papel de cada etapa antes de usar esse exemplo em uma entrevista.
