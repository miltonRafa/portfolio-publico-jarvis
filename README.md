# Jarvis — assistente de voz em português

Depois de ouvir “Hey Jarvis”, o assistente pode acender a luz da sala ou responder a uma pergunta. O projeto combina áudio em tempo real, reconhecimento de comandos em Python e integração com o Home Assistant. A decisão sobre qual automação acionar acontece localmente.

## Da frase à ação

Ao ouvir **“ligar a luz da sala”**, o faster-whisper transcreve a fala em português. O interpretador reconhece a ação de ligar, o dispositivo e o cômodo. “Ligue a lâmpada da sala” produz a mesma combinação. Já uma pergunta como “Como as estrelas se formam?” segue para o serviço de conversa.

Este recorte simplificado reúne a decisão do controlador e a chamada ao interpretador. A entrada já é o texto transcrito.

```python
def atender(texto):
    if is_thanks(texto):
        encerrar_assistente()
        return

    intent, comodo = detectar_intent(texto)
    if intent:
        executar_intent(intent, comodo)
        return

    resposta = perguntar(texto)
    falar(resposta)
```

| Entrada verificada no interpretador | Caminho escolhido |
| --- | --- |
| “Ligar a luz da sala” | Ação `acender_luz`, cômodo `sala` |
| “Ligue a lâmpada da sala” | A mesma ação e o mesmo cômodo |
| “Como as estrelas se formam?” | Consulta à Groq, seguida de síntese de voz |
| “Obrigado” | Encerramento da sessão e retorno à escuta da chamada |

Para a lâmpada, o executor procura a automação cadastrada para aquele cômodo e envia a solicitação ao Home Assistant. Essa divisão permite conferir a interpretação de uma frase sem microfone e sem acionar equipamentos. O vocabulário e as associações cadastradas delimitam quais comandos domésticos o Jarvis reconhece.

## Decisões de implementação

- **Escuta contínua.** A captura do microfone, a detecção de “Hey Jarvis” e o processamento dos trechos de fala rodam em tarefas separadas. Uma fila entrega o áudio ao transcritor enquanto a captura continua.
- **Conversa com continuidade.** A Groq recebe até dez mensagens recentes. Assim, depois de perguntar sobre uma estrela, a pessoa pode perguntar “E como ela se forma?” na mesma conversa.
- **Retorno por voz.** O projeto usa ElevenLabs para falar a resposta e prevê Piper local quando a chamada de síntese lança uma exceção. Um agradecimento curto ou a inatividade encerra a sessão.

[Percurso completo do áudio e ambiente de execução](docs/PRODUCT_OVERVIEW.md)

**Desenvolvido por Milton Rafael de Souza Garcia.**
