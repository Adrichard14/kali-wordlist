# Obtendo a wordlist FastTrack

A `fasttrack.txt` é uma wordlist disponibilizada no Kali Linux
que contém uma lista de senhas comuns e previsíveis.

## Localizando o arquivo

Para listar as wordlists disponíveis, podemos utilizar:

```bash
ls /usr/share/wordlists/
```

A FastTrack está disponível no seguinte caminho:

`/usr/share/wordlists/fasttrack.txt`


## Verificando a quantidade de senhas

Para verificar a quantidade de entradas presentes na wordlist,
podemos utilizar:

```bash
wc -l /usr/share/wordlists/fasttrack.txt
```

Por se tratar de um arquivo disponível no Kali Linux, não adicionamos o arquivo no repositório.

## Referência

- [Kali Linux - Wordlists](https://www.kali.org/tools/wordlists/)