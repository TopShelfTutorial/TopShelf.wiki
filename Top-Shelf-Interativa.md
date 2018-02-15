## Top Shelf Seccionada (Sectioned)

Passo a Passo:

Para fazer uso da Top Shelf Seccionada deverá adicionada como Target do seu projeto a extensão TV Services Extension  que irá disponibilizar uma arquivo chamado Service Provider, o qual, será utilizado para configurar sua Top Shelf Interativa.

1. Adicionar a extensão TV Service Extension como Target do Projeto
2. Garantir que a variável topShelfStyle do protocolo TVTopShelfProvider está retornando a opção secioned. Caso não esteja habilitado isso, altere para:
```swift
   var topShelfStyle: TVTopShelfContentStyle {
     return .sectioned
   }
```
3. Configurar e criar os items.

3.1 Configurar os item
```swift
  // Cria um identificar para uma secção
  let sectionIdentifier = TVContentIdentifier(identifier: "id", container: nil)!

  // Cria um secção a partir de um identificador previamente definido
  let section = TVContentItem(contentIdentifier: sectionIdentifier)!

  // Define o título da secção
  section.title = "Section Title"
```
3.2 Criar os  items:

  let item = TVContentItem(contentIdentifier:
    sectionIdentifier)!

3.3 Adiciona os itens em uma seção existente

  section.topShelfItems = [item]

4. Pronto, agora teste!
5. Para mais detalhes, veja o código fonte onde cada etapa também é definida.
