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

**Dicionário**:
Os Termos que o usuário quer que o Ditado escreva com uma grafia específica. Um só por usuário, sem idioma por Termo.
_Avoid_: Vocabulário, glossário do usuário

**Termo**:
Uma palavra ou expressão do Dicionário: a grafia correta e, opcionalmente, suas Formas ouvidas.
_Avoid_: Palavra personalizada, entrada

**Forma ouvida**:
Uma grafia errada que o Ditado costuma produzir para um Termo e que é sempre trocada pela grafia correta. Só o usuário a define.
_Avoid_: Variante, apelido, regra de substituição

**Termo aprendido**:
Um Termo que entrou no Dicionário porque o usuário corrigiu, no próprio campo, uma palavra que acabara de ditar.
_Avoid_: Sugestão, termo automático

**Widget**:
O controle flutuante do Ditado, em qualquer estado: em repouso, gravando, processando, concluído ou com erro.
_Avoid_: Pílula, overlay, bolha

**FAB**:
A forma em repouso do Widget: o botão que o usuário toca para começar um Ditado.
_Avoid_: Botão flutuante (como nome), ícone
