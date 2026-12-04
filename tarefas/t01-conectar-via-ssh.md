# Tarefa 1: Acessar servidor via SSH

Nessa tarefa, vocês irão acessar o computador que a liga reservou para nós utilizarmos nesse projeto. É uma máquina com Intel Core Ultra 7, 32GB de RAM e uma placa de vídeo NVIDIA GeForce RTX 4060. Ela está ligada na sala do labnet e funcionando a todo vapor, 24 horas e 7 dias por semana.

O computador  está executando um sistema operacional LINUX, do tipo Ubuntu Server. É um sistema que se resume a um terminal, sem interface gráfica, assim, toda a interação com a máquina é feita via terminal Linux. 

Ao fim dessa tarefa, vocês irão ter feito o acesso a máquina via SSH e criado um usuário individual para vocês utilizarem no computador. 

# Passo 1 - Instalar Cliente SSH

SSH é um protocolo de rede utilizado para acessar e controlar um computador via terminal.

## Para Linux

Caso seu computador seja **Linux**, quase sempre já vem instalado. Abra o terminal e teste com ```ssh -V```. Se não retornar nada, dê ```sudo apt install openssh-client``` ou o equivalente a sua distribuição..

## Para Windows

Abra o **Powershell** e teste ```ssh -V``` se aparecer uma versão, pule para o passo 2. Caso o contrário, será necessário instalar.

Não uso Windows, então confesso que não sei como faz. Mas segundo o Claude, você pode instalar na aba: ***Configurações > Sistema (ou Aplicativos) > Recursos opcionais > Adicionar recurso > "Cliente OpenSSH"***.  Tente instalar na aba acima e, depois, teste novamente no powershell com ```ssh -V```.

# Passo 2 - Instalar Tailscale e aceitar o convite

Para o SSH funcionar, precisamos conectar o seu computador ao nosso servidor via rede. O servidor está conectado na rede do NCE/labnet, que não aceita que pessoas de fora (outras redes) falem diretamente com os computadores que estão lá. Portanto, para contornar esse problema, usaremos o **Tailscale**, uma espécie de VPN que cria uma rede especial entre os computadores, contornando a rede do NCE/Labnet.

1. Instale o tailscale em: [https://tailscale.com/download](https://tailscale.com/download)
2. Entre com uma conta, pode ser Google ou Github
3. Abra o link de convite para acessar o servidor, enviado no nosso grupo de zap

# Passo 3 - Conectar no servidor via SSH

Se tudo ocorreu bem no passo 2, o tailscale criou um caminho na rede entre o seu computador e o nosso servidor. Esse caminho é dado pelo **endereço de IP** que o tailscale gerou. Na página do tailscale,  identifique o endereço de IP da máquina green-ai, que é o nosso servidor

Após identificar o endereço de IP, **execute o seguinte comando abaixo** no terminal (Linux) ou powershell (windows), substituindo [IP] pelo número obtido na tela do tailscale e [Usuário] pelo nome que foi informado no grupo de zap.

```bash
ssh [usuario]@[ip]
```

Ao executar o comando acima, você estará tentando logar no servidor pelo usuário informado. Na primeira vez ele pergunta se confia na máquina: digite yes. Em seguida, 
digite a senha (ela não aparece enquanto você digita, é normal).

## Extra: Navegando pelo terminal

Ao entrar no servidor, o terminal que você estará utilizando é um terminal Linux, também chamado de Shell. Para quem nunca utilizou, pode parecer desafiador no começo, mas é tudo sobre costume. Nesse caso, recomendo assistir trechos desse  [vídeo introdutório](https://www.youtube.com/watch?v=SkB-eRCzWIU) (tá em inglês, mas tem legendas). 

Além disso, IAs são bem úteis para ajudar na navegação do terminal, caso esqueça de algum comando ou não saiba como fazer algo, pode pedir ajuda por lá. Só cuidado para não executar qualquer coisa, principalmente comandos com sudo (equivalente ao modo administrador do windows).

# Passo 4: Criar o seu próprio usuário

Você conectou no servidor em um usuário genérico. Agora irá criar o seu próprio. Execute os comandos abaixo:
1. Crie o novo usuário, substituindo SEU_USUARIO pelo nome que quiser. 
```bash
sudo adduser SEU_USUARIO
``` 
2. Digite a senha do usuário atual (informado no grupo do zap) para concluir o comando. Em seguida, digite a nova senha do seu usuário (que você está criando atualmente).
3. Dê privilégios de administrador (sudo) ao seu usuário:
```bash
sudo usermod -aG sudo SEU_USUARIO
```
# Passo 5: Acesse o seu usuário
Após criar seu usuário, encerre a conexão SSH digitando ```exit``` no terminal. Após isso, insira novamente no terminal (linux) ou powershell (windows) o novo comando para se conectar ao seu usuario:
```bash
ssh [usuario]@[ip]
```
Agora, insira no campo [usuario] o nome que você escolheu. O campo [ip] permanece igual. A partir daqui, use sempre seu usuário para se conectar ao servidor. O comando acima será sempre o mesmo.

Ao fim dessa tarefa, seu usuário terá sido criado e, com ele, você consegue dar prosseguimento para as próximas tarefas. Caso tenha tido qualquer problema, manda no nosso grupo de zap que a gente se ajuda!
