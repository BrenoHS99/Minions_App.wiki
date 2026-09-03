## Imagens do Protótipo da Página
<img width="325" height="450" alt="image" src="https://github.com/user-attachments/assets/b17ca711-2a23-4670-bb83-0be7066df92a" />

## Descrição
Essa página possui a finalidade de apresentar algumas curiosidades sobre o filme **Minions**, curiosidades que envolvem tanto a equipe de produção quanto ao filme em si.

## Widgets
- Será utilizado o *SingleChildScrollView* junto do *Column* para fazer com que o conteúdo continue abaixo da tela estática.
- Para cada imagem será utilizado o *Image*.
- Será utilizado a *AppBar* para fazer a barra superior do aplicativo.
- Para o símbolo de casa, será utilizado o *IconButton* para poder adicionar a função de retornar à página inicial do aplicativo.
- Serão utilizados 2 *Container*s, um para a parte de cima da caixa e outro para a parte do texto.
- Será utilizado o *Text* dentro dos *Container*s para o título e o conteúdo das caixas.

## Classes e JSON
Será criada uma classe *CuriosityBox* que facilita a forma de instanciar as caixas de texto sobre as curiosidades. Essa classe terá os atributos *CuriosityTitle* (que definirá o título da caixa) e *CuriosityText* (que definirá o conteúdo de texto de cada caixa). Além disso, será criado um arquivo ***JSON*** para ajudar na forma de criação da lista de curiosidades.
### Estrutura do JSON
```json
{"CuriosityTitle":"<titulo>","CuriosityText":"<texto>"}
```
