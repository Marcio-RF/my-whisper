# Modelos e prompts em um arquivo público no repositório

A Groq tira modelos de linha com avisos de 8 a 60 dias, cada modelo de Limpeza precisa do seu próprio prompt testado, e o projeto não tem servidor. Por isso o app lê de um arquivo público no `main` deste repositório (`models.v1.json`) os modelos padrão e reserva de transcrição e de Limpeza, com prompts e parâmetros, e traz uma cópia embutida para quando o arquivo não chegar ou vier inválido. Assim, a troca de um modelo chega a todos sem novo build, o que importa sobretudo no Android, onde a atualização do APK é manual.

## Considered Options

- **Só em nova versão do app:** quem não atualizasse ficaria sem Limpeza.
- **Escolha do usuário nas configurações:** exigiria um prompt testado para cada modelo oferecido.

## Consequences

- O arquivo nunca contém endereços, só IDs de modelo, prompts e uma lista fechada de parâmetros. O endereço da Groq é fixo no app, para que uma alteração no arquivo não consiga desviar a chave nem o áudio.
- A leitura do arquivo vai ao GitHub sem a chave Groq: o adaptador HTTP nativo só acrescenta `Authorization` nas chamadas à Groq.
- Apps instalados dependem do endereço e do formato. Uma mudança incompatível cria `models.v2.json`, e o `v1` continua publicado enquanto houver quem o use. Renomear o repositório ou o branch exige cuidado com esse endereço.
