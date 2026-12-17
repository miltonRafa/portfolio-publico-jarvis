# Como o Jarvis atende um pedido

## Da chamada ao texto

O microfone alimenta a detecção de “Hey Jarvis”. Depois da ativação, a captura separa a fala em trechos. O faster-whisper transcreve cada trecho em português na CPU. Filas de áudio permitem que o microfone continue sendo processado enquanto outra tarefa interpreta a fala.

## Um comando doméstico

Ao ouvir “ligar a luz da sala”, o assistente normaliza o texto, reconhece sinônimos e procura três informações: a ação de ligar, o alvo luz e o cômodo sala. A configuração associa essa combinação a uma automação do Home Assistant. Quando o cômodo não tem uma associação específica, o sistema procura a opção padrão daquele comando.

O retorno sonoro acompanha o processamento da solicitação. A confirmação do estado físico da lâmpada depende dos dispositivos e sensores da instalação.

## Uma pergunta com continuidade

“O que é uma estrela?” inicia uma conversa. Em seguida, “E como ela se forma?” pode aproveitar o contexto anterior. O serviço de conversa conserva até dez mensagens recentes entre perguntas e respostas e salva esse histórico localmente. A consulta à Groq inclui o contexto usado para gerar a resposta.

## Voz e encerramento

A resposta textual passa pela síntese de voz. O projeto integra ElevenLabs e prevê Piper como alternativa local quando a chamada de síntese lança uma exceção. Um agradecimento curto ou a inatividade encerra a sessão. O detector volta a aguardar a próxima chamada.

## Ambiente de execução

O projeto reúne tarefas de microfone, ativação, captura de fala, interpretação e controle de inatividade. Pode ser iniciado como serviço do systemd no Linux conforme a configuração da instalação. O controle doméstico exige acesso ao Home Assistant e automações associadas aos dispositivos. A conversa depende de acesso à Groq, e o áudio depende de microfone, saída de som e modelos disponíveis.
