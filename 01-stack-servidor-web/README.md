# Stack 01: Servidor Web (EC2 + Apache)

Este template (`template-webserver.yaml`) cria a infraestrutura base da aplicação.

## Recursos Criados

1.  **`AWS::EC2::SecurityGroup` (WebServerSecurityGroup):**
    * Funciona como o "firewall" da instância.
    * Libera a porta `80` (HTTP) para o mundo (`0.0.0.0/0`).
    * Libera a porta `22` (SSH) apenas para o IP fornecido no parâmetro `MyIP`.

2.  **`AWS::EC2::Instance` (WebServerInstance):**
    * Uma instância `t2.micro` (Free Tier).
    * Usa um `Mapping` para encontrar a AMI do Amazon Linux 2 correta para a região.
    * Usa `UserData` para instalar o Apache e criar uma página `index.html` de teste.

## Parâmetros na Criação (O que será perguntado)

* **`KeyName`:** (Obrigatório) O nome do seu Key Pair (chave `.pem` ou `.ppk`) já existente na AWS para que você possa acessar a máquina.
* **`MyIP`:** (Opcional) Seu IP no formato `x.x.x.x/32`. Se não for preenchido, usará `0.0.0.0/0` (não recomendado para SSH). Para descobrir seu IP, pesquise "meu ip" no Google.