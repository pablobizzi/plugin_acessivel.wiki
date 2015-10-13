Bem-vindo(a) ao Wiki do plug-in de acessibilidade.

O funcionamento do plug-in é muito simples, basta importar o Javascript em seu projeto e identificar os elementos acessíveis do seu website via classes HTML e PRONTO!

Até a presente versão do plug-in, é possível tornar acessível elementos como:
* Elementos genéricos;
* Menus (ordenados ou não);
* Botões;
* Textos;
* Cabeçalhos;
* Links;
* Imagens;
* Tabelas;
* Formulários.

Instalação:

Para começar a utilizar o plugin, incluir no código fonte do projeto os seguintes arquivos:

`<script src="//code.jquery.com/jquery-1.11.3.min.js"></script>`

`<script type="text/javascript" src="//www.pablobizzi.com/plugin_acessivel/plugin.js"></script>`

Como alternativa, o plugin pode ser baixado diretamente do GitHub e importado no projeto para funcionamento Offline.

Agora você pode verificar como tornar acessível os elementos mapeados no plugin.

Elementos genéricos:

`<div class="acessivel"> 
Teste 
</div>`


Menus (ordenados ou não):

`<ul class="menu-acessivel">
            <li>
                <a href="#">Menu 1</a>
            </li>
</ul>`


Botões:

`<button class="botao-acessivel">
Button
</button>`


Textos:

`<div class="texto-acessivel">
            Lorem Ipsum is simply dummy text of the printing and typesetting industry. Lorem Ipsum has been the industry's standard dummy text ever since the 1500s, when an unknown printer took a galley of type and scrambled it to make a type specimen book. It has survived not only five centuries, but also the leap into electronic typesetting, remaining essentially unchanged. It was popularised in the 1960s with the release of Letraset sheets containing Lorem Ipsum passages, and more recently with desktop publishing software like Aldus PageMaker including versions of Lorem Ipsum.
</div>`


Cabeçalhos:

`<h1 class="texto-acessivel">
            Alert Header
</h1>`


Links:

`<a href="#" class="link-acessivel"> 
            Link 
</a>`


Imagens:

`<img src="img.jpg" class="imagem-acessivel" alt="image’s text " />`


Tabelas:

`<table class="tabela-acessivel">
            <thead>
                <tr>
                    <th>Title 1</th>
                    <th>Title 2</th>
                </tr>
            </thead>
            <tbody>
                <tr>
                    <td>Line 1 column 1</td>
                    <td>Line 1 column 2</td>
                </tr>
            </tbody>
</table>`


Formulários:

`<form class="form-acessivel" action="">
            <input name="teste" type="text" placeholder="Nome">
            <input name="teste1" type="email" placeholder="E-mail">
            <input name="teste2" type="password" placeholder="Senha">
            <textarea name="textarea" placeholder="Digite sua Mensagem"></textarea>
            <select name="select">
                <option value="1">Opção 1</option>
                <option value="2">Opção 2</option>
                <option value="3">Opção 3</option>
            </select>
            <input name="teste3" type="radio" placeholder="Homem">
            <input name="teste4" type="radio" placeholder="Mulher">
            <input name="teste5" type="checkbox" placeholder="Homem">
            <input name="teste6" type="checkbox" placeholder="Mulher">
            <button type="reset">Resetar</button>
            <button type="submit">Enviar</button>
</form>`
