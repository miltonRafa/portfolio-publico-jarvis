# Jarvis

Assistente de voz em português para conversar e controlar dispositivos domésticos pelo Home Assistant.

## Sobre

O microfone é a interface do Jarvis. Depois de chamar o assistente, a pessoa pode pedir que ele ligue a luz ou fazer uma pergunta e ouvir a resposta. O tipo de pedido determina como o assistente vai atendê-lo.

## Principais funcionalidades

- **Ativação por voz.** O assistente reconhece a chamada e captura a fala para transcrição.
- **Controle da casa.** Comandos de ligar e desligar acionam luzes, TV e ar-condicionado conforme os dispositivos configurados.
- **Conversa.** A integração com a Groq usa o histórico recente para responder a perguntas de acompanhamento.
- **Resposta falada.** A síntese de voz permite ouvir o retorno sem consultar uma tela.

## Demonstração visual

Percurso ilustrativo após a ativação por voz.

~~~mermaid
flowchart TD
 A["Pedido falado"] --> B["Transcrição"]
 B --> C["Comando doméstico reconhecido"]
 C --> D["Ação pelo Home Assistant"]
 B --> E["Pergunta de conversa"]
 E --> F["Resposta com contexto"]
 F --> G["Síntese de voz"]
~~~

## Tecnologias

Aplicação em Python com processamento de áudio, integração com Home Assistant e geração de respostas pela API da Groq. O projeto inclui síntese de voz com Piper e ElevenLabs.

## Mais detalhes

[Visão geral do produto](docs/PRODUCT_OVERVIEW.md)

## Desenvolvimento

Projeto de Milton Rafael de Souza Garcia. Este portfólio reúne documentação pública de apresentação.
