# Stack 02: Firewall de Aplicação (AWS WAF)

Este template (`template-waf.yaml`) cria um "firewall" mais avançado, focado na camada 7 (aplicação).

## Recursos Criados

1.  **`AWS::WAFv2::WebACL` (WAFWebACL):**
    * Cria um Web Application Firewall (WAF) com o nome `waf-desafio-dio`.
    * O escopo é `REGIONAL` (pronto para ser acoplado a um Application Load Balancer).
    * A ação padrão é `Allow` (permitir tudo), exceto o que for bloqueado pelas regras.

## Regras de Firewall Ativadas

Este WAF vem com dois conjuntos de regras gerenciadas pela própria AWS, que são atualizadas automaticamente:

1.  **`AWSManagedRulesCommonRuleSet`:** A regra mais importante. Ela bloqueia uma vasta gama de ataques comuns, como:
    * Cross-Site Scripting (XSS)
    * SQL Injection (SQLi)
    * Travessia de Diretório
    * E outros...

2.  **`AWSManagedRulesAmazonIpReputationList`:** Bloqueia IPs que a Amazon já identificou como sendo fontes de bots maliciosos ou atividades suspeitas.

## Próximo Passo (Insight)

O `Output` desta stack é o `ARN` (Amazon Resource Name) do WAF. Em um projeto real, o próximo passo seria criar uma terceira stack (ex: `stack-load-balancer.yaml`) e, nela, associar este WAF ao Load Balancer usando o ARN exportado.