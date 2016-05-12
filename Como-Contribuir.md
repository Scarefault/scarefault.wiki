# Primeiros Passos
Para dar início ao desenvolvimento do *framework* deve-se seguir os passos que se seguem:

1. Ler o [Guia de Estilo][stylesheet] (*Stylesheet*) utilizado pela equipe do projeto.


# Preparação do Ambiente de Desenvolvimento
O **Scarefault** possui um ambiente de desenvolvimento automatizado. Para levantar o ambiente é necessário a instalação de algumas dependências, listadas a seguir:

1. __*Git*:__ ferramenta de controle de versão.
2. __*VirtualBox*:__ ferramenta de virtualização de máquinas virtuais.
3. __*Vagrant*:__ ferramenta de criação e configuração de ambientes virtuais de desenvolvimento.

## Git
Para a instalação do Git no sistema Ubuntu utilize a linha de comando:

```
$ sudo apt-get install git
```

## VirtualBox
Para a instalação do VirtualBox é aconselhável o *download* da versão mais recente diretamente do [site oficial][virtualbox-site].

Após o *download*, clique com o botão direito sobre o pacote e abra-o com a Central de Programas para a instalação.

## Vagrant
Para a instalação do Vagrant é aconselhável o *download* da versão mais recente diretamente do [site oficial][vagrant-site].

Após o *download*, clique com o botão direito sobre o pacote e abra-o com a Central de Programas para a instalação.

# Iniciando Ambiente de Desenvolvimento
Com as dependências instaladas basta seguir os seguintes passos:

1. Clone o repositório: `$ git clone git@github.com:Scarefault/scarefault.git`.
2. Abra o terminal e rode o comando abaixo: `$ vagrant up`
3. Espere as dependências serem instaladas.
4. Execute o comando `$ vagrant ssh`.
5. Execute o comando `$ sdk install grails 2.2.4`.
6. Execute o comando `$ exit`.

Pronto! Ambiente levantado! \o/

# Utilização do ambiente
Algumas coisas devem ser lembradas para usar o ambiente com o `vagrant`.

## Entrando no Ambiente
Para entrar no ambiente criado pelo `vagrant` basta estar no diretório do projeto e executar o comando `$ vagrant ssh`.

## Desenvolvendo no Ambiente
Dessa forma você entra dentro da máquina virtual criada pelo `vagrant`. Observe que agora você está como o usuário **vagrant**, dentro do diretório `/vagrant`. Esse diretório é sincronizado (compartilhado) com o seu próprio ambiente (a sua máquina). Isso permite que você utilize seu editor de texto e outras coisas de fora da máquina virtual, mas ainda dentro dela.

## Saindo do Ambiente
Para sair da máquina virtual execute `$ exit`.

## Desligando a Máquina Virtual (Ambiente de Desenvolvimento)
Execute o comando `$ vagrant halt`. Assim você desliga a máquina virtual.


[virtualbox-site]:https://www.virtualbox.org
[vagrant-site]:www.vagrantup.com/downloads.html
[stylesheet]: https://github.com/Scarefault/scarefault/wiki/Guia-de-Estilo