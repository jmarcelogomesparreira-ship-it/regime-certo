# Regime Certo · Simples, Presumido ou Real?

**Comparador de regimes tributários para pequenas empresas.** Você coloca os números do mês (faturamento, compras, despesas, salários e pró-labore) e vê, lado a lado, quanto a empresa pagaria no **Simples Nacional**, no **Lucro Presumido** e no **Lucro Real**, além do efeito da **reforma tributária (CBS em 2027)**.

🔗 **Acesse:** https://jmarcelogomesparreira-ship-it.github.io/regime-certo/

![Comparar regimes](prints/comparar.png)

## O que ele faz

- **Compara os 3 regimes** com IRPJ, CSLL, PIS/Cofins, ICMS ou ISS e INSS patronal, mostrando o mais barato, a economia por ano e quanto sobra na empresa por mês.
- **Fator R:** para consultoria, TI, engenharia e saúde, calcula o pró-labore que leva a empresa do Anexo V para o Anexo III e quanto isso economiza, já descontando o INSS e o IR do sócio.
- **Faixas do Simples:** curva da alíquota efetiva dos Anexos I a V, com a posição da sua empresa.
- **Modo 2027 · Reforma:** troca o PIS/Cofins por CBS 10,4% + IBS 0,1% com créditos das compras.
- **Alertas automáticos:** MEI (R$ 81 mil em 2026, R$ 110 mil em 2027), sublimite de R$ 3,6 milhões, limite de R$ 4,8 milhões, acréscimo do Presumido acima de R$ 5 milhões (LC 224/2025), retenção sobre lucros acima de R$ 50 mil por mês (Lei 15.270/2025), produtos monofásicos.
- **Feito para leigos:** exemplos prontos (mercadinho, restaurante, consultoria, salão, construtora, indústria), tour guiado, botão "?" em cada campo.
- **Relatório para o contador** (imprimir ou salvar em PDF) e **link compartilhável** com a simulação.

## Telas

| Fator R | Faixas do Simples |
|---|---|
| ![Fator R](prints/fator-r.png) | ![Faixas](prints/faixas.png) |

| Tour guiado | Celular |
|---|---|
| ![Tour](prints/tour.png) | ![Celular](prints/celular.png) |

## Regras usadas (conferidas em dez/2026)

| Regime | O que entra |
|---|---|
| Simples Nacional | Tabelas dos Anexos I a V (LC 123/2006); alíquota efetiva = (RBT12 × alíquota − parcela a deduzir) ÷ RBT12; Fator R ≥ 28% para Anexo III; INSS patronal por fora no Anexo IV; ICMS/ISS por fora acima de R$ 3,6 mi |
| Lucro Presumido | Presunção de 8% (comércio/indústria) ou 32% (serviços) para IRPJ e 12%/32% para CSLL; +10% na presunção sobre a receita acima de R$ 5 mi (LC 224/2025); IRPJ 15% + 10% acima de R$ 240 mil/ano; CSLL 9%; PIS 0,65% + Cofins 3% |
| Lucro Real | IRPJ e CSLL sobre o lucro calculado; PIS 1,65% + Cofins 7,6% com créditos de compras e parte das despesas |
| 2027 | CBS de referência de 10,5% fixada pelo Senado (10,4% + IBS 0,1% de teste), não cumulativa |
| Pró-labore | INSS 11% até o teto e IRPF 2026 com isenção até R$ 5 mil (Lei 15.270/2025), simplificado |

**Fora do cálculo:** produtos monofásicos e substituição tributária, IPI, incentivos estaduais, presunções especiais (1,6%, 16%), exportação.

> ⚠️ Estimativa gerencial e educativa. A escolha oficial do regime, a escrituração e a apuração são do contador com CRC.

## Tecnologia

Um único `index.html` com HTML, CSS e JavaScript puro, gráficos em SVG feitos à mão com valor ao passar o mouse. Não usa bibliotecas nem servidor e funciona no GitHub Pages.

---
Feito por **Marcelo Parreira** · [LinkedIn](https://www.linkedin.com/in/marcelo-jos%C3%A9-gomes-parreira-101b352ab)
