# Git e GitHub

<p>Aula sobre versionamento de codigo e colaboração.</p>

<h2>Comandos Git</h2>

<h3>Iniciar repositório Git</h3>

~~~ bash
git init
~~~

<h3>Adicionar arquivo ao controle de Git</h3>

~~~ bash
git add nome-do-arquivo

git add .
~~~

<h3>Configurar credenciais Git</h3>

~~~ bash
git config.user.name 'Seu Nome'
git config.user.email 'Seu Email'
~~~

<h3>Criar ponto na história do versionamento Git</h3>

~~~bash
git commit -m 'descrição do commit'
~~~

<h3>Modificar nome da ramificação do Git</h3>

~~~ bash
git branch -M nome-da-branch
~~~

<h3> Vincular o repositório local com o remoto</h3>

~~~bash
git remote add origin https://github.com/luanaalmadar/aprendendo-git-gihub.git
~~~

<h3>Empurrar alterações locais para repositório remoto Git </h3>

~~~ bash
git push -u origin nome-da-branch

~~~