# 🚨 Lab: Natty or Not — Comunicação de Incidentes com IA

## 🎯 Objetivo do Projeto
Este repositório documenta a criação de um fluxo de trabalho utilizando Inteligência Artificial Generativa para transformar alertas técnicos complexos em comunicados claros, empáticos e realistas para clientes finais (no formato de *Status Page*).

O desafio **Natty or Not** consiste em utilizar engenharia de prompt avançada para que o resultado gerado pela IA pareça ter sido escrito por um especialista humano sênior, evitando respostas genéricas ou excessivamente robotizadas.

---

## 🛠️ Engenharia de Prompt Aplicada

Para alcançar um resultado natural, o prompt foi estruturado com três pilares fundamentais: **Papel (Persona)**, **Entrada (Contexto Técnico)** e **Formato de Saída (Restrições de Linguagem)**.

### O Prompt Utilizado:
> Atue como um Especialista Sênior em Comunicação de Incidentes e Confiabilidade de Sistemas (SRE). 
> 
> Recebemos o seguinte alerta técnico interno:
> `[ALERTA: High latency and intermittent 504 Gateway Timeout errors on checkout-service-cluster-02. Database connection pool saturated at 98%.]`
> 
> Com base nesse erro, redija um comunicado oficial para a nossa Status Page pública direcionado aos clientes finais. 
> 
> **Diretrizes do texto:**
> - **Tom de voz:** Calmo, transparente, empático e seguro (evite soar alarmista ou defensivo).
> - **Linguagem:** Simples e acessível. Traduza o problema técnico para o impacto real no usuário, sem usar jargões como "504", "cluster" ou "connection pool".
> - **Estrutura obrigatória:** 
>   1. Um título curto e claro indicando o status (ex: "Identificado" ou "Investigando").
>   2. Um parágrafo breve explicando o que o cliente pode estar sentindo agora (ex: lentidão ou erro ao finalizar compras).
>   3. Uma frase informando que a equipe de engenharia já identificou a causa e está atuando na correção, seguida de uma previsão de quando daremos a próxima atualização.

---

## 📄 Resultado Gerado pela IA

**Identificado – Instabilidade na finalização de compras**

Estamos enfrentando uma lentidão temporária e algumas falhas intermitentes no processo de pagamento e conclusão de pedidos em nossa plataforma. Caso você tente finalizar uma compra neste momento, pode notar que a página demora mais do que o normal para carregar ou apresenta um erro antes de concluir.

Nossa equipe de engenharia já identificou a origem dessa instabilidade e está trabalhando ativamente para normalizar o serviço o mais rápido possível. Publicaremos uma nova atualização sobre o andamento da solução em até 30 minutos.

---

## 💡 Conclusão ("Natty or Not?")
* **Por que funciona?** Ao fornecer um log real como entrada e impor restrições negativas (proibindo termos técnicos), a IA deixa de atuar como um gerador de texto genérico e passa a agir como um tradutor de impacto de negócio.
* **Aplicabilidade:** Esse modelo pode ser integrado via API diretamente em ferramentas de monitoramento (como Datadog ou Grafana) para agilizar a resposta a incidentes reais.
