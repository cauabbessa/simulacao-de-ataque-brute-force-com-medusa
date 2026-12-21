
# 🐍 Simulação de ataque Brute Force FTP Utilizando Medusa 🐍

Repositório desenvolvido como parte da conclusão de um Desafio de Projeto da DIO (Digital Innovation One), com o objetivo de demonstrar, de forma prática e didática, o funcionamento de diferentes técnicas de autenticação e exploração de credenciais em ambientes controlados.

O projeto contempla três simulações:

- Brute Force FTP: automação de tentativas de autenticação utilizando listas de usuários e senhas.
- Brute Force HTTP: simulação de tentativas automatizadas em um formulário de autenticação web utilizando DVWA.
- Password Spraying SMB: demonstração de tentativas de autenticação utilizando uma senha comum contra diferentes usuários.

Para a realização das atividades, foram utilizadas ferramentas como Medusa, Kali Linux, Metasploitable2 e DVWA, em máquinas virtuais configuradas para a criação de um laboratório isolado. Todas as simulações foram realizadas exclusivamente para fins educacionais, em ambiente próprio e controlado.

### Configuração do ambiente

As máquinas virtuais foram configuradas utilizando uma rede Host-Only (rede exclusiva entre o host e as máquinas virtuais), permitindo a comunicação entre os sistemas sem expor diretamente o laboratório à rede externa.

Para identificar o endereço IP da máquina Metasploitable2, acesse o terminal utilizando as credenciais padrão do laboratório:

**Usuário**: msfadmin

**Senha**: msfadmin

Em seguida, execute:

**ip a**

Localize a interface de rede ativa e identifique o endereço apresentado após inet. Esse será o IP utilizado nas simulações.

### Comandos utilizados: 

### - Kali Linux

#### Para o ataque pelo Kali Linux

- ftp <host_ou_ip>
- echo -e "user\nmsfadmin\nadmin\nroot" > users.txt
- echo -e "123456\npassword\nqwerty\nmsfadmin" > pass.txt
- medusa -h <host_ou_ip> -U users.txt -P pass.txt -M ftp -t 6

#### Para o ataque pelo DVWA

- ftp <host_ou_ip>
- echo -e "user\nmsfadmin\nadmin\nroot" > users.txt
- echo -e "123456\npassword\nqwerty\nmsfadmin" > pass.txt
- medusa -h <host_ou_ip> -U users.txt -P pass.txt -M http  \
-m PAGE:'/dvwa/login.php' \  
-m FORM:'username=^USER^&password=^PASS^&Login=Login' \
-m 'FAIL=Login failed' -t 6

#### Para o ataque password spraying em SMB

- echo -e "user\nmsfadmin\nservice" > smb_users.txt
- echo -e "password\n123456\nWelcome123\nmsfadmin" > senhas_spray.txt
- medusa -h <host_ou_ip> -U users.txt -P pass.txt -M smbnt -t 2 -T 50
- smbclient -L //<host_ou_ip> -U msfadmin

## 🕹️ Brute force com automação de tentativas 

Dentro do Kali Linux, use o comando **ftp <host_ou_ip>** Ele vai pedir o login e a senha para ingressar no sistema, como você ainda não tem conhecimento dessa senha, você vai realizar o brute force

Para realiza-lo, utilize o comando **echo -e "user\nmsfadmin\nadmin\nroot" > users.txt** para criar a wordlist, que vai ser a base de dados de possíveis usuários que o medusa vai usar para fazer as tentativas, que são justamente as informações separadas pelas barras invertidas, dentro do comando.

Para as senhas, utilize do mesmo mecanismo com o comando **echo -e "123456\npassword\nqwerty\nmsfadmin" > pass.txt**, para criar a base de dados que vai ser usada para a automação.

Depois disso, utilize o comando **medusa -h <host_ou_ip> -U users.txt -P pass.txt -M ftp -t 6**, que vai dar início as tentativas de acesso.

Com a resposta desse comando, em determinado momento o medusa vai acertar o login e a senha, que são ambas "msfadmin".

#### Entendendo os parâmetros:

-h: endereço IP do equipamento de destino.

-U: arquivo contendo a lista de usuários.

-P: arquivo contendo a lista de senhas.

-M: módulo utilizado, neste caso, FTP.

-t: quantidade de tentativas paralelas por host.

**Observação importante:** o fato desse Repositório se tratar de uma simulação, as wordlists são claramente rasas e extremamente curtas. Em um ambiente real, hackers podem possuir base de dados de logins e senhas gigantescas, contendo milhares e até milhões de possibilidades.

## 📋 Brute force em formulário de login web

Pesquise em um navegador **<ip>/dvwa/login.php**. Um site será aberto, pedindo um login e uma senha. Se você tentar acesar com qualquer informação de acesso, o login será negado. Para entender melhor o processo, pressione F12 ou Fn+F12 ou Ctrl+F12, para acessar a área do desenvolvedor. Coloque um login e senha aleatório, e clique em login. Após isso vá em "network" na área do desenvolvedor e lá estará a sua tentativa. Se você estiver pelo chrome, clique na tentativa e vá em "payload", e lá estará o caminho da sua tentativa, por exemplo: 

| | |
| :--- | :--- |
| username | user123 |
| password | 123 |
| Login | Login

Então, para descobrir o login e a senha do ip do Metasploitable2 utilize os comandos  **echo -e "user\nmsfadmin\nadmin\nroot" > users.txt** e **echo -e "123456\npassword\nqwerty\nmsfadmin" > pass.txt** para criar a wordlist de usuários e senhas. Depois use o comando:  

**medusa -h <host_ou_ip> -U users.txt -P pass.txt -M http  \
-m PAGE:'/dvwa/login.php' \  
-m FORM:'username=^USER^&password=^PASS^&Login=Login' \
-m 'FAIL=Login failed' -t 6**

Assim, ele começara as tentativas e a primeira tentativa que der sucesso, é o login e a senha de acesso. 

## 🔑 Brute Force com password spraying em SMB

Para esse ataque use os comandos **echo -e "user\nmsfadmin\nservice" > smb_users.txt** e **echo -e "password\n123456\nWelcome123\nmsfadmin" senhas_spray.txt** para criar as wordlists. 

Após isso utilize o comando **medusa -h <host_ou_ip> -U users.txt -P pass.txt -M smbnt -t 2 -T 50** para começar as tentativas. A grande diferença é que um ataque de password spraying envolvem um ator de ameaças usar uma única senha contra várias contas na mesma aplicação. Isso evita que as contas sejam bloqueadas, o que geralmente ocorre quando um invasor ataca uma única conta com brute force, testando várias senhas diferentes.

Depois desse comando, a resposta que tiver "ACCOUNT FOUND" é a que detém do login e senhas de acesso corretas. Para testar, use o comando smbclient -L //<host_ou_ip> -U msfadmin e digite a senha que ele deu como resposta, se logar, é porque o a invasão foi feita. 

#### Entendendo os parâmetros:

-h: endereço IP do destino.

-U: arquivo contendo os usuários.

-p: senha única utilizada nas tentativas.

-M: módulo SMB NT.

-t: quantidade de tentativas paralelas por host.

## 🖊️ Considerações Finais

A realização deste projeto permitiu compreender, de forma prática, o funcionamento de diferentes técnicas de tentativa de autenticação, além de proporcionar contato com ferramentas utilizadas em atividades de análise de segurança e testes de invasão.

Também foi possível observar a importância de mecanismos de proteção, como autenticação multifator (MFA), políticas de senhas fortes, limitação de tentativas de login, monitoramento de logs e bloqueio de atividades suspeitas.

O Medusa demonstrou como a automação pode facilitar a identificação de credenciais vulneráveis, reforçando a necessidade de implementar boas práticas de segurança nos serviços e sistemas.

Aviso: Todo o conteúdo deste repositório possui finalidade exclusivamente educacional. As simulações devem ser realizadas apenas em ambientes próprios, isolados ou com autorização explícita, nunca contra sistemas de terceiros.

## 🙆‍♂️ Contato e redes profissionais

LinkedIn: [Meu perfil profissional](https://www.linkedin.com/in/cau%C3%A3-bezerra-bessa-3164a7405/)

E-mail: cauabezerrabessa@gmail.com
