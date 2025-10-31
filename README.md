# Desafio de Projeto: AWS CloudFormation - Infraestrutura como Código

Este repositório é o entregável do Desafio de Projeto da DIO sobre AWS CloudFormation. O objetivo foi criar e gerenciar infraestrutura na AWS de forma automatizada (IaC), explorando versionamento e boas práticas.

## 🚀 Sobre o Projeto

O projeto consiste em duas Stacks de CloudFormation independentes, demonstrando a separação de interesses (Separation of Concerns), uma boa prática de IaC:

1.  **Stack `servidor-web`:** Provisiona a infraestrutura base da aplicação, contendo uma instância EC2 com um servidor Apache, e seu respectivo "firewall" de instância (Security Group).
2.  **Stack `firewall-waf`:** Provisiona um firewall de aplicação web (AWS WAF) para proteger a aplicação contra ataques comuns da camada 7 (ex: XSS, SQL Injection).

## 📂 Estrutura do Repositório

* `/01-stack-servidor-web`: Contém o template YAML e as instruções para a stack da EC2.
* `/02-stack-firewall-waf`: Contém o template YAML e as instruções para a stack do WAF.

## 💡 Insights e Análises (O Ponto Principal do Desafio)

Aqui estão os principais aprendizados adquiridos durante esta prática:

* **Poder do IaC:** Escrever a infraestrutura em YAML/JSON permite 100% de reprodutibilidade. Eu posso destruir e recriar todo o ambiente em minutos, sem erros manuais.
* **Versionamento:** Tratar a infraestrutura como código significa que posso versioná-la no Git. É fácil ver quem mudou o quê (ex: "quem abriu a porta 22 no firewall?") e reverter se necessário.
* **Separação de Stacks:** Foi um insight importante não colocar tudo em um só template. A rede pode ser uma stack, a aplicação outra, e a segurança uma terceira. Elas podem ser atualizadas de forma independente, reduzindo o risco.
* **Parâmetros e Mapeamentos:** O uso de `Parameters` torna o template reutilizável (eu posso lançar o mesmo template em ambientes de "Dev" e "Prod" mudando apenas os parâmetros). O uso de `Mappings` ajuda a lidar com AMIs diferentes em regiões diferentes.
* **Outputs:** A seção `Outputs` é crucial para "ligar" uma stack na outra. Por exemplo, a stack do WAF gera um ARN que pode ser consumido pela stack do Load Balancer (não inclusa neste projeto, mas seria o próximo passo).

## ⚙️ Como Executar no Console da AWS

1.  Navegue até o serviço **AWS CloudFormation**.
2.  Clique em **Create stack** > **With new resources (standard)**.
3.  Em "Specify template", escolha **Upload a template file**.
4.  Faça o upload do arquivo `.yaml` de um dos projetos (ex: `01-stack-servidor-web/template-webserver.yaml`).
5.  Clique em **Next**.
6.  Dê um nome para a Stack (ex: `meu-servidor-web`) e preencha os parâmetros solicitados.
7.  Clique em **Next**, **Next** novamente, aceite o "IAM capabilities" (se houver) e clique em **Create stack**.
8.  Aguarde o status mudar para **CREATE_COMPLETE**.