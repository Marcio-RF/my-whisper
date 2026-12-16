# my-whisper

Aplicação gratuita e de código aberto que transforma a voz do usuário em texto no aplicativo que ele estiver usando.

## Language

**Ditado**:
A captação da fala do usuário e sua conversão em texto no campo em foco, ao vivo.
_Avoid_: Transcrição (como nome da funcionalidade), gravação

**Limpeza**:
A etapa que remove os ruídos da fala de um texto ditado (palavras mal ouvidas, pontuação ausente, hesitações, repetições e autocorreções faladas) sem mudar seu sentido, tom ou escolha de palavras.
_Avoid_: Correção, reescrita, polimento

**Idiomas do usuário**:
Os idiomas em que o usuário declara que dita, em ordem de preferência. Não têm relação com o idioma da interface.
_Avoid_: Idiomas do app, idioma da interface

**Idioma principal**:
O primeiro dos Idiomas do usuário: aquele que vale quando o idioma de um Ditado não puder ser determinado entre os declarados.
_Avoid_: Idioma padrão
