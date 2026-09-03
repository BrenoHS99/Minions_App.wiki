## Imagens do Protótipo da Página
<img width="325" height="450" alt="image" src="https://github.com/user-attachments/assets/6045f100-fda5-49e1-b9da-903676a289c0" />

## Descrição
Essa página possui a finalidade de mostrar quais foram as pessoas que trabalharam na produção do filme, seja na equipe de direção ou até mesmo na dublagem.

## Widgets
- Será utilizado o *SingleChildScrollView* junto do *Column* para fazer com que o conteúdo continue abaixo da tela estática.
- Para cada imagem será utilizado o *Image*.
- Será utilizado a *AppBar* para fazer a barra superior do aplicativo.
- Para o símbolo de casa, será utilizado o *IconButton* para poder adicionar a função de retornar à página inicial do aplicativo.
- Será utilizado o *Container* para o fundo de cada cartão do elenco.
- Será utilizado o *Text* junto do *Container*.
- Para deixar os cartões em forma de grade será utilizado o widget *GridView*.
- Cada cartão dos artistas terão o widget *InkWell* que irá detectar o clique do usuário para redirecioná-lo para a página oficial deles.

## Classes e JSON
Será criada uma classe *CastCard* para facilitar a forma de instanciar os cartões do elenco. A classe *CastCard* irá possuir os atributos *CastName* (que definirá o nome de cada pessoa do elenco), *CastFunction* (que definirá a função de cada um) e *CastLink* (que será um link que redireciona para o site oficial do artista). Além disso, será utilizado um arquivo ***JSON*** para facilitar a criação da lista.

### Estrutura do JSON
```json
{"CastName":"<nome>","CastFunction":"<funcao>","CastLink":"<link>"}
```