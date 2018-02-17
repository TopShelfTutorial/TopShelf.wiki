## Top Shelf Seccionada (Sectioned)

Passo a Passo:

Para fazer uso da Top Shelf Seccionada deverá adicionada como Target do seu projeto a extensão TV Services Extension  que irá disponibilizar uma arquivo chamado Service Provider, o qual, será utilizado para configurar sua Top Shelf Interativa.

1. **Adicionar a extensão TV Service Extension como Target do Projeto**

[![Screen_Shot_2018-02-15_at_17.17.46.png](https://s13.postimg.org/z9a34uh6v/Screen_Shot_2018-02-15_at_17.17.46.png)](https://postimg.org/image/54lmjhc3n/)
[![Screen_Shot_2018-02-15_at_17.18.10.png](https://s13.postimg.org/ckkw58a2v/Screen_Shot_2018-02-15_at_17.18.10.png)](https://postimg.org/image/nwxhn0irn/)
[![Screen_Shot_2018-02-15_at_17.18.26.png](https://s13.postimg.org/n7epamnd3/Screen_Shot_2018-02-15_at_17.18.26.png)](https://postimg.org/image/nk63gt5mr/)
[![Screen_Shot_2018-02-15_at_17.18.36.png](https://s13.postimg.org/4f2u70w3r/Screen_Shot_2018-02-15_at_17.18.36.png)](https://postimg.org/image/4ru8d7edf/)

2. **Garantir que a variável topShelfStyle do protocolo TVTopShelfProvider está retornando a opção secioned. Caso não esteja habilitado isso, altere para:**
```swift
   var topShelfStyle: TVTopShelfContentStyle {
     return .sectioned
   }
```
3. **Configurar e criar os items.**

* Configurar os item
```swift
  // Cria um identificar para uma secção
  let sectionIdentifier = TVContentIdentifier(identifier: "id", container: nil)!

  // Cria um secção a partir de um identificador previamente definido
  let section = TVContentItem(contentIdentifier: sectionIdentifier)!

  // Define o título da secção
  section.title = "Section Title"
```
* Criar os  items
```swift
  // Cria um identificador para o item (este identificador tem que ser único para cada item)
  let itemIdentifier = TVContentIdentifier(identifier: "Item Identifier", container: nil)!

  // Cria um item a partir de um identificador previamente definido
  let item = TVContentItem(contentIdentifier: sectionIdentifier)!
```

* Adiciona os itens em uma seção existente
```swift
  section.topShelfItems = [item]
```
4. **Pronto, agora teste!**
5. **Para mais detalhes, veja o código fonte.**