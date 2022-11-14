# Um pouco sobre as Features:
- **Feature de Cadastro.**
   - Nesta feature é possível cadastrar usuários utilizando um E-mail e Senhas.
   - Nesta feature existem validações:
     - Obrigatoriedade de preencher o E-mail.
     - Obrigatoriedade de que a Senha e a Confirmação da Senha sejam iguais.
     - Caso já exista algum usuário com o E-mail inserido, retornará uma mensagem do Firebase informando.
- **Feature de Login.**
   - Nesta feature é possível autenticar usuários utilizando E-mail e Senha.
   - Nesta feature existem validações que obrigam preencher o E-mnail e Senha.
   - Caso não exista o usuário que está tentando logar, retornará uma mensagem do Firebase informando.
- **Feature de Beers.**
   - Nesta feature é exibida uma listagem de Beers (Cervejas) disponibilizada pela <a href="https://punkapi.com/documentation/v2">Punk Api</a>.
   - É possível realizar pesquisar pelo nome das Beers, a RecyclerView será atualizada com a nova lista após a pesquisa.
- **Feature de Detalhes:**
   - Nesta feature são exibidos alguns detalhes da Beer selecionada.
   - É possível salvar ou remover a Beer dos Favoritos através de um SwitchCompat.
   - É possível visualizar uma listagem de Beers semelhantes em uma RecyclerView.
     - Essa lista de semelhantes não existe de forma nativa na API.
     - Para obter essa lista primeiro é obtido o primeiro nome da Beer e em seguida feito uma pesquisa por este nome, as Beers encontradas são as semelhantes.
- **Feature de Favoritos.**
  - Nesta feature é exibida uma listagem das Beers salvas como favoritas.
  - A listagem desta feature possui animação com ItemTouchHelper para remover itens.
  - Os itens apresentados nesta listagem também possuem a ação de ir para a feature de Detalhes.
- **Feature de Conta.**
  - Nesta feature são exibidos o Nome e E-mail do usuário logado.
    - Não existe a possibilidade de inserir nome ao cadastrar um usuário, por isso com usuários novos o nome inicialmente estará null.
  - Nesta feature é possível clicar em um botão de edição em que é aberto um Dialog possibilitando a edição do Nome e E-mail.
- **Feature Navegação:**
  - Esta não é exatamente uma feature, mas sim dois componentes:
    - Bottom Navigation e NavGraph, que são os responsáveis por toda a nevagação do App.

# Imagens:
### Imagem Login:
<img width=300px src="https://user-images.githubusercontent.com/80295127/201791668-e49221b5-a951-4e51-86b3-9fd2e76f4392.png"/><br>
### Imagem Cadastro:
<img width=300px src="https://user-images.githubusercontent.com/80295127/201791858-021fe3a1-ebaa-4886-92ee-240a228eab63.png"/><br>
### Imagem Beers:
<img width=300px src="https://user-images.githubusercontent.com/80295127/201791901-bf8f8935-7185-4f32-aff9-66cdeb26d09e.png"/><br>
### Imagem Detalhes:
<img width=300px src="https://user-images.githubusercontent.com/80295127/201791933-daff2e75-61e7-46b5-8bf8-41f772e37ca3.png"/><br>
<br>
<img width=300px src="https://user-images.githubusercontent.com/80295127/201791950-f09d04b8-ce4b-49aa-8325-3b490a27ed92.png"/><br>
### Imagem Favoritos:
<img width=300px src="https://user-images.githubusercontent.com/80295127/201791964-ff2165b1-5923-439e-8cb5-0cee993d0c1a.png"/><br>
### Imagem Conta:
<img width=300px src="https://user-images.githubusercontent.com/80295127/201791979-753958b7-fd50-4eb0-b37d-56783d72478f.png"/><br>
### Imagem Edição Conta:
<img width=300px src="https://user-images.githubusercontent.com/80295127/201791993-52ddc616-de19-4f74-a170-cbe855500999.png"/><br>
