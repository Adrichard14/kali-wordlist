# Ataque de dicionário em SSH com Kali Linux e Medusa

Para este projeto, iremos explorar o serviço SSH (porta 22/TCP) de um servidor vulnerável, no nosso caso, o Metasploitable 2 com usuários personalizados. Utilizaremos uma wordlist disponibilizada pelo Kali Linux (`fasttrack.txt`) para simular tentativas de autenticação e verificar se é possível identificar uma credencial válida.

O objetivo é demonstrar como senhas comuns podem comprometer o acesso a um serviço, mesmo quando não utilizamos apenas os usuários e as senhas padrões do Metasploitable 2.

## Ambiente e ferramentas utilizadas

- Kali Linux: máquina utilizada para realizar os testes.
- Metasploitable 2: máquina alvo, com endereço IP `192.168.56.101`.
- VirtualBox: ambiente de virtualização, com rede Host-Only para isolar o laboratório.
- Nmap: identificação do serviço SSH.
- Medusa: execução do ataque de dicionário.
- FastTrack: wordlist utilizada como base para as senhas.

## 1. Preparação da wordlist

O Kali Linux disponibiliza diferentes wordlists no diretório `/usr/share/wordlists/`.

Para acessar esse diretório e listar os arquivos disponíveis, podemos utilizar:

```bash
cd /usr/share/wordlists/
ls
```

Para visualizar o conteúdo da FastTrack, utilizei:

```bash
cat fasttrack.txt
```

Também é possível verificar a quantidade de entradas presentes no arquivo:

```bash
wc -l /usr/share/wordlists/fasttrack.txt
```

Para este teste, decidi utilizar apenas as 20 primeiras entradas da FastTrack. Como o objetivo é demonstrar o funcionamento do ataque em um laboratório, não é necessário utilizar uma lista extensa de senhas.

Para criar uma amostra da wordlist no diretório pessoal do Kali, utilizei:

```bash
cd ~
head -n 20 /usr/share/wordlists/fasttrack.txt > passwords-lab.txt
```

O comando `head` seleciona as 20 primeiras linhas do arquivo original, e o operador `>` direciona o conteúdo para o novo arquivo `passwords-lab.txt`. A wordlist original permanece intacta.

Para conferir o conteúdo do arquivo criado:

```bash
cat passwords-lab.txt
```

Mais informações sobre a wordlist estão disponíveis na [documentação das wordlists](./wordlists/README.md).


## 2. Identificação do serviço SSH

Após preparar a wordlist, utilizei o Nmap para verificar o serviço SSH no Metasploitable 2.

```bash
nmap -sV -p 22 192.168.56.101
```

- `-sV`: identifica as informações e a versão do serviço.
- `-p 22`: limita a verificação à porta 22, utilizada pelo SSH.
- `192.168.56.101`: endereço IP do Metasploitable 2 no laboratório.

Com o serviço identificado, podemos prosseguir para a preparação dos usuários do teste.

## 3. Criação dos usuários no Metasploitable 2

Em vez de utilizar apenas as contas padrões do Metasploitable 2, criei usuários personalizados para simular um cenário com diferentes contas de acesso.

A criação de usuários foi realizada no terminal do próprio Metasploitable 2 utilizando o comando `adduser`. Por exemplo:

```bash
sudo adduser mariana
```

Durante a criação, é solicitada a definição de uma senha. Para o teste, foi utilizada uma senha fictícia presente na amostra da wordlist, permitindo reproduzir o cenário de uma conta com senha previsível.

O mesmo procedimento pode ser repetido para as demais contas fictícias do laboratório.


## 4. Criação da lista de usuários

Após criar as contas no Metasploitable 2, preparei uma lista de usuários no Kali Linux.

No mesmo diretório em que salvei o arquivo de senhas:

```bash
cd ~
nano users.txt
```

O arquivo deve conter um nome de usuário por linha, correspondente às contas criadas no laboratório. A lista utilizada deve ser registrada em [users.txt](./wordlists/users.txt).

Para verificar o conteúdo:

```bash
cat users.txt
```

## 5. Execução do ataque de dicionário com Medusa

Com o serviço SSH identificado e as duas listas preparadas, utilizei o Medusa para realizar as tentativas de autenticação no Metasploitable 2.

```bash
medusa -h 192.168.56.101 -U users.txt -P passwords-lab.txt -M ssh -t 5 -f
```

### Parâmetros utilizados

| Parâmetro | Descrição |
| --- | --- |
| `-h 192.168.56.101` | Endereço IP da máquina alvo. |
| `-U users.txt` | Arquivo com a lista de usuários. |
| `-P passwords-lab.txt` | Arquivo com a amostra de senhas da FastTrack. |
| `-M ssh` | Módulo utilizado para testar a autenticação SSH. |
| `-t 5` | Limita a cinco as tentativas de autenticação simultâneas. |
| `-f` | Interrompe a auditoria no host após encontrar a primeira credencial válida. |

Decidi utilizar a flag `-f` para parar a execução do Medusa quando encontrássemos um usuário e uma senha válidos, tendo em vista que, no nosso teste, não precisamos identificar mais de uma credencial para validar a conexão SSH.

## 6. Resultado do teste

Durante a execução, o Medusa identificou uma credencial válida para uma das contas personalizadas. A conta utilizada para validar o acesso foi `mariana`.

A captura de tela da execução deve apresentar o resultado do Medusa, incluindo a identificação da credencial válida.

Como foi utilizado o parâmetro `-f`, o resultado demonstra a identificação de pelo menos uma credencial válida, não a quantidade total de contas vulneráveis do servidor.

## 7. Validação do acesso SSH

Após identificar a credencial, tentei validar o acesso ao servidor diretamente pelo terminal do Kali Linux:

```bash
ssh mariana@192.168.56.101
```

Entretanto, durante a conexão, foi retornado o seguinte erro:

```text
Unable to negotiate with 192.168.56.101 port 22: no matching host key type found. Their offer: ssh-rsa,ssh-dss
```

Isso ocorreu porque o Metasploitable 2 utiliza uma versão antiga do SSH, que disponibiliza algoritmos desabilitados por padrão nos clientes modernos.

Para realizar a conexão no ambiente controlado, utilizei:

```bash
ssh -oHostKeyAlgorithms=+ssh-rsa mariana@192.168.56.101
```

O parâmetro habilita temporariamente o algoritmo legado para essa conexão, sem alterar a configuração global do cliente SSH.

Após informar a senha identificada pelo Medusa, foi possível validar o acesso ao servidor com a conta personalizada.

## 8. Medidas de prevenção

Algumas medidas que podem reduzir a exposição de um serviço SSH a ataques contra credenciais são:

- Utilizar senhas fortes e exclusivas, evitando senhas comuns ou previsíveis.
- Priorizar a autenticação por chave SSH e desabilitar a autenticação por senha quando possível.
- Limitar tentativas de autenticação e monitorar falhas de login.
- Restringir o acesso ao serviço de acordo com a necessidade.
- Manter o servidor SSH atualizado e utilizar algoritmos criptográficos modernos.


Conferir a pasta /docs do mesmo repositório para acessar screenshots com demonstração dos comandos utilizados.
